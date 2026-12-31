---
title: Preempting Lower-Priority Workloads
---

This tutorial runs a lower-priority Deployment on `member1`, then creates a higher-priority Deployment that needs its capacity.
Both workloads use the same namespace and target the same member cluster.

## Prerequisites

- A local development environment created with
  [`hack/local-up-karmada.sh`](https://github.com/karmada-io/karmada/blob/master/hack/local-up-karmada.sh).
- Priority-Based Preemptive Scheduling and the scheduler-estimator configured as described in
  [Preemptive Scheduling](../userguide/scheduling/preemptive-scheduling).
- Access to the `karmada-apiserver` and `member1` contexts. The commands below use the default local-up kubeconfig paths.

## Check available capacity

Inspect the available capacity on the `member1` node created by local-up. Each Deployment below has one Pod,
and both Pods must request the same amount of CPU. Choose a request that allows either Pod to run alone but prevents
both from running together. Ensure that there is enough available memory for both Pods, which each request `128Mi`.

For example, if a node has `10` CPUs allocatable and existing Pods request `1050m`, its available CPU is `8950m`.
The YAML below uses `5` CPUs per Pod: one Pod fits, while two would require `10` CPUs.
If your available capacity differs, choose a CPU request greater than half the available CPU and no greater than
the available CPU. Use that value in both Deployments and as the CPU boundary in the resource model below.

Inspect the node's allocatable resources and existing resource requests:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  describe nodes
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  get cluster member1 -o yaml
```

Capacity is based on resource requests, rather than current CPU usage.

## Prepare the resource model

The scheduler estimates how many replicas a cluster can hold in more than one way and takes the smallest result.
The scheduler-estimator uses the exact available resources of each node. The resource-model estimate places each
node into a grade and counts only the lower bound of that grade. With the default grades (CPU `0–1`, `1–2`, `2–4`,
`4–8`, and so on), it counts a node with `7` CPUs available as having at most `4`, so a Pod requesting `5` CPUs
is not scheduled even though it fits.

To avoid this, this tutorial customizes the model so that a grade boundary matches the chosen CPU request.
For details, see [Cluster Resource Modeling](../userguide/scheduling/cluster-resources).

First, save the original models as a patch so you can restore them after the tutorial:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  get cluster member1 \
  -o 'jsonpath={"{\"spec\":{\"resourceModels\":"}{.spec.resourceModels}{"}}"}' \
  > member1-resource-model-restore.json
```

Save the following as `resource-model.yaml`. It admits one Pod requesting `5` CPUs and `128Mi` memory when those
resources are available. If you chose a different CPU request, replace both CPU boundary values of `"5"`:

```yaml
spec:
  resourceModels:
    - grade: 0
      ranges:
        - name: cpu
          min: "0"
          max: "5"
        - name: memory
          min: "0"
          max: 128Mi
    - grade: 1
      ranges:
        - name: cpu
          min: "5"
          max: "9223372036854775807"
        - name: memory
          min: 128Mi
          max: "9223372036854775807"
```

Apply the model and wait for Karmada to report the new grades:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  patch cluster member1 \
  --type=merge --patch-file=resource-model.yaml
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  wait cluster/member1 \
  --for='jsonpath={.status.resourceSummary.allocatableModelings[-1].grade}=1' --timeout=90s
```

Keep the backup file until cleanup. Restore the original models even if you stop before finishing the tutorial.

## Create the namespace and PriorityClasses

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  create namespace preemptive-scheduling-example
```

Save the following as `priorities.yaml`:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: preemptive-scheduling-low
value: 100
globalDefault: false
preemptionPolicy: Never
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: preemptive-scheduling-high
value: 1000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
```

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  apply -f priorities.yaml
```

These PriorityClasses are referenced by the propagation policies in Karmada.
`Never` prevents a workload from initiating preemption; it does not protect it from a higher-priority workload.
Kubernetes defaults an omitted `preemptionPolicy` to `PreemptLowerPriority`, so set it explicitly when creating the classes.

## Create the propagation policies

Save the following as `policies.yaml`:

```yaml
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: low-priority
  namespace: preemptive-scheduling-example
spec:
  resourceSelectors:
    - apiVersion: apps/v1
      kind: Deployment
      name: low-priority
  schedulePriority:
    priorityClassSource: KubePriorityClass
    priorityClassName: preemptive-scheduling-low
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
---
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: high-priority
  namespace: preemptive-scheduling-example
spec:
  resourceSelectors:
    - apiVersion: apps/v1
      kind: Deployment
      name: high-priority
  schedulePriority:
    priorityClassSource: KubePriorityClass
    priorityClassName: preemptive-scheduling-high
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

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  apply -f policies.yaml
```

The explicit `maxGroups: 1` is required for preemption, even when `clusterAffinity` names only one cluster.
`Divided` with `Aggregated` makes scheduling account for available capacity.

## Run the lower-priority Deployment

Save the following as `low-priority.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: low-priority
  namespace: preemptive-scheduling-example
spec:
  replicas: 1
  selector:
    matchLabels:
      app: low-priority
  template:
    metadata:
      labels:
        app: low-priority
    spec:
      containers:
        - name: nginx
          image: nginx:1.19.0
          resources:
            requests:
              cpu: "5"
              memory: 128Mi
```

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  apply -f low-priority.yaml
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example \
  wait --for=create deployment/low-priority --timeout=120s
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example \
  wait --for=condition=Available deployment/low-priority --timeout=180s
```

The waits confirm that `low-priority` exists on `member1` and becomes Available.
If it does not become Available, resolve the capacity or workload issue before continuing.

## Create the higher-priority Deployment

Save the following as `high-priority.yaml`, using the same CPU request as the lower-priority Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: high-priority
  namespace: preemptive-scheduling-example
spec:
  replicas: 1
  selector:
    matchLabels:
      app: high-priority
  template:
    metadata:
      labels:
        app: high-priority
    spec:
      containers:
        - name: nginx
          image: nginx:1.19.0
          resources:
            requests:
              cpu: "5"
              memory: 128Mi
```

Both Deployments leave Pod `priorityClassName` unset, so they have equal Pod priority in the member cluster.
Their different Karmada binding priorities come from the propagation policies.

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  apply -f high-priority.yaml
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  -n preemptive-scheduling-example get resourcebindings \
  -o 'custom-columns=NAME:.metadata.name,PRIORITY:.spec.schedulePriority.priority,PREEMPTION:.spec.schedulePriority.preemptionPolicy'
```

The bindings should have priorities `100` and `1000`. The higher-priority binding should have
`PreemptLowerPriority` set as its preemption policy.

## Verify preemption

Inspect the binding events:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  -n preemptive-scheduling-example get events \
  --field-selector=involvedObject.kind=ResourceBinding --sort-by=.metadata.creationTimestamp
```

Look for `Preempted` on `low-priority-deployment` and `PreemptionInitiated` on `high-priority-deployment`.
Eviction and scheduler retries take time; allow several minutes for the higher-priority workload to run.

```shell
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example \
  wait --for=create deployment/high-priority --timeout=10m
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example \
  wait --for=condition=Available deployment/high-priority --timeout=10m
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example \
  wait --for=delete deployment/low-priority --timeout=120s
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example get deployments
```

The higher-priority workload can take several minutes to be scheduled because of the scheduler's retry interval.
Once `high-priority` is Available and `low-priority` has been removed from `member1`, check that the victim's Pods
have also been removed:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example get pods -l app=low-priority
```

This should return no Pods. Both source Deployments remain in Karmada:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  -n preemptive-scheduling-example get deployments
```

The lower-priority workload can remain unschedulable while the higher-priority workload occupies the available capacity.

## Clean up

Delete the namespace containing the example's workloads and policies, then delete its cluster-scoped PriorityClasses:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  delete namespace preemptive-scheduling-example
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  delete priorityclass preemptive-scheduling-low preemptive-scheduling-high
```

Karmada removes the propagated workloads from the member cluster as part of cleanup.
Restore the original resource models using the backup created earlier:

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  patch cluster member1 \
  --type=merge --patch-file=member1-resource-model-restore.json
```

## What's Next

See [Preemptive Scheduling](../userguide/scheduling/preemptive-scheduling) for the feature's behavior, configuration,
and limitations.
