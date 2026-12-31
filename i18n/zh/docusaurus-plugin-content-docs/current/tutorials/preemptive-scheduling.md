---
title: 抢占低优先级工作负载
---

本教程先在 `member1` 上运行一个低优先级 Deployment，再创建一个需要占用其容量的高优先级 Deployment。
两个工作负载位于同一命名空间，并指向同一个成员集群。

## 前提条件

- 使用 [`hack/local-up-karmada.sh`](https://github.com/karmada-io/karmada/blob/master/hack/local-up-karmada.sh)
  创建的本地开发环境。
- 已按照[抢占式调度](../userguide/scheduling/preemptive-scheduling)中的说明配置好基于优先级的抢占式调度和 scheduler-estimator。
- 能够访问 `karmada-apiserver` 和 `member1` 两个 context。下文的命令使用 local-up 默认的 kubeconfig 路径。

## 检查可用容量

查看 local-up 创建的 `member1` 节点上的可用容量。下文的每个 Deployment 都只有一个 Pod，且两个 Pod 必须请求相同数量的 CPU。
请选择一个合适的请求值：任意一个 Pod 都能单独运行，但两个 Pod 无法同时运行。
同时要确保可用内存足够容纳两个 Pod，每个 Pod 请求 `128Mi` 内存。

例如，如果节点可分配的 CPU 为 `10`，现有 Pod 已请求 `1050m`，那么可用 CPU 为 `8950m`。
下文的 YAML 为每个 Pod 请求 `5` 个 CPU：一个 Pod 可以运行，两个 Pod 则需要 `10` 个 CPU。
如果你的可用容量与此不同，请选择一个大于可用 CPU 的一半、且不超过可用 CPU 的请求值。
两个 Deployment 都使用这个值，下文资源模型中的 CPU 边界也使用这个值。

查看节点的可分配资源和已有的资源请求：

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

容量是根据资源请求计算的，而不是根据当前的 CPU 使用量。

## 准备资源模型

调度器会用多种方式估算一个集群能容纳多少副本，并取其中最小的结果。
scheduler-estimator 使用每个节点精确的可用资源。资源模型的估算则把每个节点归入一个等级，并且只按该等级的下限计算。
使用默认等级（CPU `0–1`、`1–2`、`2–4`、`4–8`，依此类推）时，可用 CPU 为 `7` 的节点最多只按 `4` 个 CPU 计算，
因此请求 `5` 个 CPU 的 Pod 即使实际能放下，也不会被调度。

为避免这种情况，本教程自定义了资源模型，使某个等级的边界与所选的 CPU 请求值一致。
详情请参见[集群资源模型](../userguide/scheduling/cluster-resources)。

首先，将原有的资源模型保存为一个 patch 文件，以便教程结束后恢复：

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  get cluster member1 \
  -o 'jsonpath={"{\"spec\":{\"resourceModels\":"}{.spec.resourceModels}{"}}"}' \
  > member1-resource-model-restore.json
```

将以下内容保存为 `resource-model.yaml`。只要资源可用，该模型就能容纳一个请求 `5` 个 CPU 和 `128Mi` 内存的 Pod。
如果你选择了其他的 CPU 请求值，请替换两处值为 `"5"` 的 CPU 边界：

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

应用该模型，并等待 Karmada 上报新的等级：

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

请保留备份文件直到清理环节。即使中途停止本教程，也要恢复原有的资源模型。

## 创建命名空间和 PriorityClass

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  create namespace preemptive-scheduling-example
```

将以下内容保存为 `priorities.yaml`：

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

这些 PriorityClass 由 Karmada 中的分发策略引用。
`Never` 禁止工作负载发起抢占，但并不能保护它不被更高优先级的工作负载抢占。
未设置 `preemptionPolicy` 时，Kubernetes 会将其默认为 `PreemptLowerPriority`，因此创建 PriorityClass 时请显式设置该字段。

## 创建分发策略

将以下内容保存为 `policies.yaml`：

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

即使 `clusterAffinity` 只指定了一个集群，抢占也要求显式设置 `maxGroups: 1`。
`Divided` 搭配 `Aggregated` 使调度时会考虑集群的可用容量。

## 运行低优先级 Deployment

将以下内容保存为 `low-priority.yaml`：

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

这些 wait 命令用于确认 `low-priority` 已存在于 `member1` 上，并且进入 Available 状态。
如果它没有进入 Available 状态，请先解决容量或工作负载方面的问题，再继续后面的步骤。

## 创建高优先级 Deployment

将以下内容保存为 `high-priority.yaml`，其 CPU 请求值与低优先级 Deployment 相同：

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

两个 Deployment 都没有设置 Pod 的 `priorityClassName`，因此它们在成员集群中的 Pod 优先级相同。
二者在 Karmada 中不同的绑定优先级来自分发策略。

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

两个绑定的优先级应分别为 `100` 和 `1000`。高优先级绑定的抢占策略应为 `PreemptLowerPriority`。

## 验证抢占

查看绑定的事件：

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  -n preemptive-scheduling-example get events \
  --field-selector=involvedObject.kind=ResourceBinding --sort-by=.metadata.creationTimestamp
```

确认 `low-priority-deployment` 上有 `Preempted` 事件，`high-priority-deployment` 上有 `PreemptionInitiated` 事件。
驱逐和调度器重试都需要时间，高优先级工作负载可能要等几分钟才能运行起来。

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

受调度器重试间隔的影响，高优先级工作负载可能需要几分钟才能被调度。
待 `high-priority` 进入 Available 状态、`low-priority` 已从 `member1` 上移除后，检查被抢占者的 Pod 是否也已被移除：

```shell
kubectl \
  --kubeconfig="$HOME/.kube/members.config" \
  --context=member1 \
  -n preemptive-scheduling-example get pods -l app=low-priority
```

该命令不应返回任何 Pod。两个源 Deployment 都仍保留在 Karmada 中：

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  -n preemptive-scheduling-example get deployments
```

只要高优先级工作负载占用着可用容量，低优先级工作负载就可能一直无法调度。

## 清理

先删除包含示例工作负载和策略的命名空间，再删除集群级别的 PriorityClass：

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

清理过程中，Karmada 会将已分发的工作负载从成员集群上移除。
使用之前创建的备份文件恢复原有的资源模型：

```shell
kubectl \
  --kubeconfig="$HOME/.kube/karmada.config" \
  --context=karmada-apiserver \
  patch cluster member1 \
  --type=merge --patch-file=member1-resource-model-restore.json
```

## 下一步

关于该特性的行为、配置和限制，请参见[抢占式调度](../userguide/scheduling/preemptive-scheduling)。
