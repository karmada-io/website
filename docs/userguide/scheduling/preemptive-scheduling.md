---
title: Preemptive Scheduling
---

## Overview

Priority-Based Preemptive Scheduling allows a higher-priority workload to make room on a member cluster by evicting
lower-priority workloads. When scheduling fails because of insufficient capacity, Karmada checks whether removing
eligible lower-priority workloads would allow the new workload to run.

`PriorityBasedPreemptiveScheduling` is an **Alpha** feature introduced in Karmada v1.20 and is disabled by default.
It uses the workload priorities configured through [`SchedulePriority`](./priority-scheduling).

## Why Use Preemptive Scheduling?

A critical workload may need to run on a cluster whose capacity is already occupied by less important workloads.
For example, an urgent workload may need a particular cluster's resources while lower-priority applications are using them.

Priority scheduling determines which workload the scheduler processes first. Preemptive scheduling also allows an
eligible higher-priority workload to reclaim capacity from workloads that are already running. This helps operators
prioritize critical applications when adding capacity or choosing another cluster is not an option.

:::warning

Preemption evicts running lower-priority workloads and may interrupt their services.
Before enabling it, make sure the priority of each workload reflects how important
the application is and how much disruption it can tolerate.

:::

## Prerequisites

- A Karmada installation with the `PriorityBasedPreemptiveScheduling` feature available.
- A Ready member cluster with a running scheduler-estimator. Follow the
  [scheduler-estimator setup instructions](./scheduler-estimator), including enabling
  `--enable-scheduler-estimator=true` on `karmada-scheduler`.
- The `PriorityBasedScheduling` feature enabled on `karmada-scheduler` and `karmada-controller-manager`.
  It has been enabled by default since v1.19.
- The `GracefulEviction` feature enabled on `karmada-controller-manager`; it is enabled by default.
- An interpreter that provides Pod selectors for workloads eligible for eviction, so Karmada can identify their Pods.
  See [Built-in Interpreter](https://karmada.io/docs/userguide/globalview/customizing-resource-interpreter#built-in-interpreter)
  for built-in support.

## Enabling the Feature

Enable `PriorityBasedPreemptiveScheduling` on both `karmada-scheduler` and `karmada-controller-manager`.
Add it to each component's existing feature-gate configuration:

```shell
--feature-gates=PriorityBasedScheduling=true,PriorityBasedPreemptiveScheduling=true
```

## Configuring Workload Priority and Preemption

Create a Kubernetes `PriorityClass` in the Karmada control plane and reference it through your propagation policy's
`schedulePriority` field. Higher numeric values represent higher scheduling priority.

The PriorityClass's `preemptionPolicy` determines whether workloads that reference it can initiate preemption:

- `PreemptLowerPriority` allows the workload to preempt eligible lower-priority workloads when capacity is insufficient.
- `Never` prevents the workload from initiating preemption. It can still be preempted by a higher-priority workload.

Kubernetes defaults an omitted `preemptionPolicy` to `PreemptLowerPriority`. Set the field explicitly to express your intent.

For example, the following PriorityClass allows workloads with priority `1000` to initiate preemption:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
```

Reference the class from a `PropagationPolicy` that targets a single member cluster:

```yaml
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: critical-app
spec:
  resourceSelectors:
    - apiVersion: apps/v1
      kind: Deployment
      name: critical-app
  schedulePriority:
    priorityClassSource: KubePriorityClass
    priorityClassName: high-priority
  placement:
    clusterAffinity:
      clusterNames:
        - member1
    spreadConstraints:
      - spreadByField: cluster
        minGroups: 1
        maxGroups: 1
    replicaScheduling:
      replicaSchedulingType: Divided
      replicaDivisionPreference: Aggregated
```

The explicit `maxGroups: 1` declares the single-cluster placement required for preemption.
`Divided` with `Aggregated` makes scheduling account for available capacity.

The PriorityClass referenced by the propagation policy sets the workload's Karmada binding priority. It does not set
`priorityClassName` on the workload's Pod template. See [Priority Scheduling](./priority-scheduling) for more details.

## How It Works

1. A propagation policy assigns a priority and preemption policy to the workload's ResourceBinding.
2. The scheduler tries normal scheduling first. If the workload cannot be placed because of insufficient capacity,
   the scheduler checks whether it is eligible to initiate preemption.
3. The scheduler considers workloads in the same namespace with strictly lower binding priorities. The scheduler-estimator
   simulates removing candidate workloads to find a victim set that would make the new workload fit on a member cluster.
4. If the estimator finds a feasible victim set, Karmada initiates graceful eviction of those workloads from the selected
   member cluster. All replicas of each victim on that cluster are evicted.
5. The scheduler retries the higher-priority workload as resources become available. The source objects of the evicted
   workloads remain in Karmada and can be scheduled again when capacity permits.

Binding events expose the progress: `PreemptionInitiated` is recorded for the higher-priority workload and `Preempted`
for a victim. Eviction, resource observation, and scheduler retries can take several minutes.

## Limitations and Risks

- Preemption requires explicit single-cluster placement with `spreadByField: cluster` and `maxGroups: 1`.
  `ClusterAffinities`, multi-cluster preemption, and multi-component preemptors are not supported.
- Only insufficient capacity triggers preemption. Affinity, taint, and other non-capacity failures do not.
  `Duplicated` mode and static-weight replica division do not trigger capacity-based preemption.
- Victims must be in the preemptor's namespace and have strictly lower binding priority.
- If the scheduler-estimator is unavailable or cannot find a feasible victim set, no eviction is initiated.
  Check estimator availability and binding events when a workload remains unschedulable.
- Preemption removes all of a victim workload's replicas on the selected member cluster, even if fewer replicas would
  release enough capacity. Karmada-level preemption does not take PodDisruptionBudgets into account.
- Evicting a workload does not delete its source object or guarantee immediate scheduling of the higher-priority workload.
  An evicted workload can remain unschedulable while higher-priority workloads occupy the available capacity.

## What's Next

- [Preempting Lower-Priority Workloads](../../tutorials/preemptive-scheduling) - Try preemption in a local development environment.
- [Priority Scheduling](./priority-scheduling) - Configure scheduling priorities.
- [Cluster Resource Modeling](./cluster-resources) - Understand how resource requests affect capacity estimates.
- [Preemption proposal](https://github.com/karmada-io/karmada/blob/master/docs/proposals/scheduling/binding-preemption/binding-preemption.md) - Read the design.
