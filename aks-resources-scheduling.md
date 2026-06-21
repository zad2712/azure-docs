# AKS / Kubernetes Resources & Scheduling Features

A reference guide to core Kubernetes resources and advanced scheduling/placement features used in Azure Kubernetes Service (AKS).

## 1. Core Workload Resources

| Resource | Purpose |
|----------|---------|
| **Pod** | Smallest deployable unit; one or more containers sharing network/storage. |
| **ReplicaSet** | Maintains a stable set of replica pods running at any time. |
| **Deployment** | Declarative updates/rollouts for stateless apps; manages ReplicaSets. |
| **StatefulSet** | Stable network IDs and persistent storage for stateful apps (databases). |
| **DaemonSet** | Runs one pod per node (log collectors, monitoring agents). |
| **Job** | Runs a task to completion (batch processing). |
| **CronJob** | Runs Jobs on a schedule. |
| **ReplicationController** | Legacy predecessor to ReplicaSet. |

## 2. Networking Resources

| Resource | Purpose |
|----------|---------|
| **Service (ClusterIP)** | Internal-only stable virtual IP for a set of pods. |
| **Service (NodePort)** | Exposes a service on each node's IP at a static port. |
| **Service (LoadBalancer)** | Provisions an Azure Load Balancer for external access. |
| **Ingress** | HTTP(S) routing rules, TLS termination, host/path-based routing. |
| **IngressClass** | Selects which ingress controller handles an Ingress. |
| **EndpointSlice** | Scalable tracking of network endpoints behind a Service. |
| **NetworkPolicy** | Firewall rules controlling pod-to-pod and pod-to-external traffic. |

## 3. Configuration & Storage Resources

| Resource | Purpose |
|----------|---------|
| **ConfigMap** | Non-sensitive key-value configuration data. |
| **Secret** | Sensitive data (passwords, tokens, certs); base64-encoded. |
| **PersistentVolume (PV)** | Cluster storage resource provisioned by admin or dynamically. |
| **PersistentVolumeClaim (PVC)** | A user's request for storage, bound to a PV. |
| **StorageClass** | Defines provisioner and parameters for dynamic PV creation. |
| **Volume** | Storage attached to a pod (emptyDir, hostPath, CSI, etc.). |

## 4. Access & Governance Resources

| Resource | Purpose |
|----------|---------|
| **Namespace** | Virtual cluster for isolating resources and applying quotas. |
| **ResourceQuota** | Limits aggregate resource consumption per namespace. |
| **LimitRange** | Default/min/max resource constraints per pod/container. |
| **ServiceAccount** | Identity for processes running in pods. |
| **Role / ClusterRole** | Defines permissions (namespace-scoped / cluster-wide). |
| **RoleBinding / ClusterRoleBinding** | Grants Role permissions to users/groups/service accounts. |
| **PriorityClass** | Assigns scheduling priority to pods. |

---

## 5. Scheduling & Placement Features

These control **where** and **how** pods are scheduled onto nodes.

### Node Selection

- **nodeSelector** — Simplest way to constrain pods to nodes with matching labels.

  ```yaml
  spec:
    nodeSelector:
      disktype: ssd
  ```

- **nodeName** — Bypass the scheduler and bind a pod to a specific node (rarely recommended).

### Node Affinity / Anti-Affinity

Controls pod placement relative to **node labels**, with hard and soft rules.

- **requiredDuringSchedulingIgnoredDuringExecution** — Hard rule; pod won't schedule unless matched.
- **preferredDuringSchedulingIgnoredDuringExecution** — Soft rule; scheduler tries but doesn't guarantee.

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: agentpool
            operator: In
            values:
            - gpupool
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 50
        preference:
          matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values:
            - eastus-1
```

### Pod Affinity / Anti-Affinity

Controls pod placement relative to **other pods** (co-location or separation), using a `topologyKey`.

- **Pod Affinity** — Schedule pods *near* related pods (e.g., app near its cache).
- **Pod Anti-Affinity** — Spread pods *apart* (e.g., replicas across nodes/zones for HA).

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: app
            operator: In
            values:
            - web
        topologyKey: kubernetes.io/hostname   # one pod per node
    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
            - key: app
              operator: In
              values:
              - cache
          topologyKey: topology.kubernetes.io/zone
```

> **Common `topologyKey` values**
> - `kubernetes.io/hostname` — per node
> - `topology.kubernetes.io/zone` — per availability zone
> - `topology.kubernetes.io/region` — per region

### Taints & Tolerations

The inverse of affinity: nodes **repel** pods unless the pod tolerates the taint.

- **Taint** (on node) — Marks a node to repel pods.
- **Toleration** (on pod) — Allows a pod to be scheduled on a tainted node.
- Effects: `NoSchedule`, `PreferNoSchedule`, `NoExecute`.

```bash
# Taint a node
kubectl taint nodes <node> dedicated=gpu:NoSchedule
```

```yaml
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
```

### Topology Spread Constraints

Evenly distribute pods across topology domains (zones, nodes) for balance and HA.

```yaml
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: web
```

### Pod Priority & Preemption

- **PriorityClass** — Higher-priority pods can preempt (evict) lower-priority pods when resources are scarce.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
```

---

## 6. Resource Requests & Limits

Define how much CPU/memory a container needs and its maximum.

```yaml
spec:
  containers:
  - name: app
    resources:
      requests:        # guaranteed / used for scheduling
        cpu: "250m"
        memory: "256Mi"
      limits:          # hard cap; enforced at runtime
        cpu: "500m"
        memory: "512Mi"
```

**Quality of Service (QoS) classes** derived from requests/limits:

| QoS Class | Condition |
|-----------|-----------|
| **Guaranteed** | requests == limits for all containers. |
| **Burstable** | At least one container has requests < limits. |
| **BestEffort** | No requests or limits set. |

---

## 7. Health & Lifecycle Probes

| Probe | Purpose |
|-------|---------|
| **livenessProbe** | Restarts container if it becomes unhealthy. |
| **readinessProbe** | Removes pod from Service endpoints until ready. |
| **startupProbe** | Protects slow-starting containers from premature liveness checks. |

```yaml
spec:
  containers:
  - name: app
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
```

---

## 8. Disruption & Availability

- **PodDisruptionBudget (PDB)** — Limits how many pods can be down during voluntary disruptions (drains, upgrades).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

---

### Quick Reference: Inspecting Scheduling

```bash
# Show node labels (used by nodeSelector / affinity)
kubectl get nodes --show-labels

# Describe why a pod isn't scheduling
kubectl describe pod <pod-name>

# View node taints
kubectl describe node <node> | grep -i taint

# Show pods and the node they landed on
kubectl get pods -o wide
```
