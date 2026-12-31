---
title: 抢占式调度
---

## 概述

基于优先级的抢占式调度允许高优先级工作负载通过驱逐低优先级工作负载，在成员集群上腾出资源。
当调度因容量不足而失败时，Karmada 会检查移除符合条件的低优先级工作负载后，新的工作负载能否运行。

`PriorityBasedPreemptiveScheduling` 是 Karmada v1.20 引入的 **Alpha** 特性，默认关闭。
它使用通过 [`SchedulePriority`](./priority-scheduling) 配置的工作负载优先级。

## 为什么需要抢占式调度？

关键工作负载可能需要运行在某个集群上，而该集群的容量已被不那么重要的工作负载占用。
例如，一个紧急的工作负载需要使用某个集群的资源，而这些资源正被低优先级应用占用。

优先级调度决定调度器先处理哪个工作负载。抢占式调度则更进一步，允许符合条件的高优先级工作负载
从已在运行的工作负载手中回收容量。当无法扩容、也无法选择其他集群时，这有助于运维人员优先保障关键应用。

:::warning

抢占会驱逐正在运行的低优先级工作负载，可能导致其服务中断。
启用之前，请确保每个工作负载的优先级如实反映了应用的重要程度及其可容忍的中断程度。

:::

## 前提条件

- 已安装 Karmada，且其版本提供 `PriorityBasedPreemptiveScheduling` 特性。
- 一个处于 Ready 状态的成员集群，且已运行 scheduler-estimator。请参照
  [scheduler-estimator 的安装说明](./scheduler-estimator)完成配置，包括在 `karmada-scheduler` 上启用
  `--enable-scheduler-estimator=true`。
- `karmada-scheduler` 和 `karmada-controller-manager` 均已启用 `PriorityBasedScheduling` 特性。
  该特性自 v1.19 起默认启用。
- `karmada-controller-manager` 已启用 `GracefulEviction` 特性，该特性默认启用。
- 资源解释器能够为可被驱逐的工作负载提供 Pod 选择器，以便 Karmada 识别其 Pod。
  内置支持情况请参见[内置解释器](https://karmada.io/docs/userguide/globalview/customizing-resource-interpreter#built-in-interpreter)。

## 启用特性

需要在 `karmada-scheduler` 和 `karmada-controller-manager` 上同时启用 `PriorityBasedPreemptiveScheduling`。
将其添加到各组件现有的特性门控配置中：

```shell
--feature-gates=PriorityBasedScheduling=true,PriorityBasedPreemptiveScheduling=true
```

## 配置工作负载的优先级与抢占

在 Karmada 控制面创建 Kubernetes `PriorityClass`，并通过分发策略的 `schedulePriority` 字段引用它。
数值越大，调度优先级越高。

PriorityClass 的 `preemptionPolicy` 决定引用它的工作负载能否发起抢占：

- `PreemptLowerPriority`：容量不足时，允许工作负载抢占符合条件的低优先级工作负载。
- `Never`：禁止工作负载发起抢占，但它仍可能被更高优先级的工作负载抢占。

未设置 `preemptionPolicy` 时，Kubernetes 会将其默认为 `PreemptLowerPriority`。建议显式设置该字段以明确表达意图。

例如，下面的 PriorityClass 允许优先级为 `1000` 的工作负载发起抢占：

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
```

在指向单个成员集群的 `PropagationPolicy` 中引用该 PriorityClass：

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

显式设置的 `maxGroups: 1` 声明了抢占所要求的单集群部署。
`Divided` 搭配 `Aggregated` 使调度时会考虑集群的可用容量。

分发策略引用的 PriorityClass 设置的是工作负载在 Karmada 中的绑定优先级，并不会设置工作负载 Pod 模板中的
`priorityClassName`。更多细节请参见[优先级调度](./priority-scheduling)。

## 工作原理

1. 分发策略为工作负载的 ResourceBinding 指定优先级和抢占策略。
2. 调度器首先尝试正常调度。如果工作负载因容量不足而无法调度，调度器会检查它是否有资格发起抢占。
3. 调度器在同一命名空间中寻找绑定优先级严格低于它的工作负载。scheduler-estimator 模拟移除候选工作负载，
   找出一组被抢占者，使新的工作负载能够运行在某个成员集群上。
4. 如果 scheduler-estimator 找到了可行的被抢占者集合，Karmada 会对这些工作负载发起优雅驱逐，将其从选定的成员集群上移除。
   每个被抢占者在该集群上的所有副本都会被驱逐。
5. 随着资源逐步释放，调度器会重试调度高优先级工作负载。被驱逐工作负载的源对象仍保留在 Karmada 中，
   容量允许时可以再次被调度。

可以通过绑定的事件了解抢占进度：高优先级工作负载上会记录 `PreemptionInitiated` 事件，被抢占者上会记录 `Preempted` 事件。
驱逐、资源状态采集和调度器重试可能需要几分钟。

## 限制与风险

- 抢占要求显式声明单集群部署，即设置 `spreadByField: cluster` 和 `maxGroups: 1`。
  不支持 `ClusterAffinities`、多集群抢占以及多组件的抢占者。
- 只有容量不足才会触发抢占，亲和性、污点等非容量原因导致的调度失败不会触发抢占。
  `Duplicated` 模式和静态权重的副本拆分不会触发基于容量的抢占。
- 被抢占者必须与抢占者位于同一命名空间，且绑定优先级严格低于抢占者。
- 如果 scheduler-estimator 不可用，或找不到可行的被抢占者集合，则不会发起驱逐。
  工作负载一直无法调度时，请检查 scheduler-estimator 是否可用，并查看绑定的事件。
- 抢占会移除被抢占工作负载在选定成员集群上的所有副本，即使只驱逐部分副本就能释放足够的容量。
  Karmada 层面的抢占不会考虑 PodDisruptionBudget。
- 驱逐工作负载不会删除其源对象，也不保证高优先级工作负载能立即被调度。
  只要高优先级工作负载占用着可用容量，被驱逐的工作负载就可能一直无法调度。

## 下一步

- [抢占低优先级工作负载](../../tutorials/preemptive-scheduling)：在本地开发环境中体验抢占。
- [优先级调度](./priority-scheduling)：配置调度优先级。
- [集群资源模型](./cluster-resources)：了解资源请求如何影响容量估算。
- [抢占提案](https://github.com/karmada-io/karmada/blob/master/docs/proposals/scheduling/binding-preemption/binding-preemption.md)：阅读设计方案。
