# Kubernetes Best Practices Reference

A comprehensive reference guide for Kubernetes deployment planning decisions.

---

## 1. Namespace Patterns

### Multi-Namespace Strategies

**By concern** (recommended for most applications):
- `app-name` — application workloads (APIs, UIs, workers)
- `app-name-data` — stateful services (databases, caches, brokers)
- `app-name-messaging` — message broker infrastructure

**By security boundary** (for security-sensitive applications):
- `app-trusted` — verified internal services
- `app-untrusted` — sandboxed or third-party workloads
- `app-data` — data layer with strict access controls

**By team** (for large organizations):
- `team-a-services`, `team-b-services` — workloads owned by each team

### Namespace Configuration

Always apply these to every namespace:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: default-quota
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"
    persistentvolumeclaims: "10"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
spec:
  limits:
    - default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      type: Container
```

### Labeling Conventions

Apply consistent labels to all resources:
- `app.kubernetes.io/name` — component name
- `app.kubernetes.io/part-of` — application name
- `app.kubernetes.io/component` — role (frontend, backend, database)
- `app.kubernetes.io/managed-by` — deployment tool (helm, kustomize)

---

## 2. Resource Quotas

### Calculating Cluster Capacity

1. Sum all node allocatable CPU and memory
2. Reserve 20% for system workloads (kube-system, monitoring)
3. Distribute remaining 80% across namespaces based on workload needs
4. Set ResourceQuota per namespace to enforce limits

### Quota Best Practices

- Always set both `requests` and `limits` quotas
- Include `pods` quota to prevent pod explosion
- Set `persistentvolumeclaims` quota to control storage
- Use `count/` quotas for specific resource types when needed
- Monitor quota usage with Prometheus metrics (`kube_resourcequota`)

---

## 3. Secrets Management & Rotation

### Why Not Plain Kubernetes Secrets

Kubernetes secrets are base64-encoded (not encrypted) by default. Problems:
- Stored in etcd in plaintext unless encryption-at-rest is configured
- Anyone with namespace read access can decode them
- Stored in Git if using GitOps without sealed secrets

### External Secrets Operator (ESO)

ESO syncs secrets from external stores (Vault, AWS Secrets Manager, GCP Secret Manager) into Kubernetes:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "https://vault.example.com"
      path: "secret"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "eso-role"
```

### Mount as Files, Not Environment Variables

**Why files are better:**
- Env vars are visible in `/proc/*/environ`
- Env vars leak into child processes
- Env vars appear in crash dumps and debug output
- File-mounted secrets can be updated without pod restart (when using `subPath` is avoided)

```yaml
# Good: mount as volume
volumeMounts:
  - name: db-secret
    mountPath: /etc/secrets/db
    readOnly: true
volumes:
  - name: db-secret
    secret:
      secretName: db-credentials
```

### Rotation Strategy

| Secret Type | Rotation Period | Method |
|-------------|----------------|--------|
| Database passwords | 90 days | Vault dynamic secrets |
| API keys | 90 days | ESO refresh + Reloader |
| Integration tokens | 30 min - 24 hr | ESO with short refresh |
| TLS certificates | Auto | cert-manager |
| Encryption keys | 180 days | Vault transit backend |

Use **Reloader** to trigger rolling restarts when secrets change:
```yaml
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```

---

## 4. RBAC Principles

### Least Privilege

- Create a unique ServiceAccount for every workload
- Never use the `default` ServiceAccount
- Set `automountServiceAccountToken: false` when K8s API access isn't needed

### Role vs ClusterRole

| Use Role when... | Use ClusterRole when... |
|------------------|------------------------|
| Access scoped to one namespace | Access needed across namespaces |
| Application workload permissions | Monitoring/logging agents |
| Per-team resource management | Cluster-wide metric collection |

### CI/CD Service Account Pattern

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-deployer-role
  namespace: app-namespace
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets"]
    verbs: ["get", "list", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "create", "update", "patch"]
  # Explicitly NO access to secrets — secrets managed via ESO
```

### Common Mistakes

- Granting `*` verbs — always enumerate specific verbs
- Using ClusterRoleBinding when RoleBinding suffices
- Not auditing RBAC changes — set up Kubernetes audit logging for rbac.authorization.k8s.io

---

## 5. NetworkPolicy Patterns

### Default Deny Template

Apply this to every namespace as the first NetworkPolicy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### Allow DNS Egress

After deny-all, pods can't resolve DNS. Add:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### Common Patterns

**Web → API → Database (3-tier):**
```yaml
# Allow web to reach API
- from:
    - podSelector:
        matchLabels:
          app: web
  ports:
    - port: 8080
# Allow API to reach database
- from:
    - podSelector:
        matchLabels:
          app: api
  ports:
    - port: 5432
```

**Cross-namespace access:**
```yaml
- from:
    - namespaceSelector:
        matchLabels:
          name: app-namespace
      podSelector:
        matchLabels:
          app: api
```

### CNI Plugin Considerations

Not all CNI plugins support NetworkPolicies:
- **Calico** — full support (recommended)
- **Cilium** — full support with extended features
- **Flannel** — NO NetworkPolicy support
- **AWS VPC CNI** — requires Calico addon for policies

---

## 6. StatefulSet Considerations

### When to Use StatefulSets

- Databases (PostgreSQL, MySQL, MongoDB)
- Message brokers (RabbitMQ, Kafka, NATS with JetStream)
- Caches with persistence (Redis with AOF/RDB)
- Any service needing stable pod identity (pod-0, pod-1, pod-2)

### volumeClaimTemplates

```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3  # or appropriate storage class
      resources:
        requests:
          storage: 50Gi
```

**Important:** PVCs created by volumeClaimTemplates are NOT deleted when the StatefulSet is deleted. This is intentional — data persists for recovery. Clean up manually when decommissioning.

### Pod Management Policies

- **OrderedReady** (default) — pods created/deleted one at a time, in order. Use for databases where initialization order matters.
- **Parallel** — all pods created simultaneously. Use for brokers/caches where order doesn't matter (e.g., NATS cluster, Redis Sentinel).

### Backup Strategies

- Use VolumeSnapshot for point-in-time backups
- Schedule CronJobs for logical backups (pg_dump, mongodump)
- Replicate to a secondary cluster for disaster recovery

---

## 7. Service Type Selection

### Decision Tree

1. Is the service accessed from outside the cluster?
   - **Yes → LoadBalancer** (or Ingress with ClusterIP)
   - **No → Continue**
2. Does the service need stable per-pod DNS (StatefulSet)?
   - **Yes → Headless** (clusterIP: None)
   - **No → ClusterIP**
3. Is this for development/debugging only?
   - **Yes → NodePort** (avoid in production)

### ExternalName for External Dependencies

Use ExternalName services to reference external databases or APIs:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: mydb.example.com
```

### Multi-Port Services

```yaml
spec:
  ports:
    - name: amqp
      port: 5672
      targetPort: 5672
    - name: management
      port: 15672
      targetPort: 15672
```

Always name ports when a service exposes multiple ports.

---

## 8. Health Check Patterns

### Liveness vs Readiness vs Startup

| Probe | Purpose | Failure Action |
|-------|---------|----------------|
| Liveness | Is the process alive? | Restart the container |
| Readiness | Can it serve traffic? | Remove from service endpoints |
| Startup | Has it finished initializing? | Keep checking until success, then hand off to liveness |

### Common Mistakes

1. **Liveness probe checking dependencies** — If liveness checks the database connection, a database outage restarts all API pods, making recovery harder. Liveness should check if the process itself is healthy.
2. **Missing startup probes for slow-starting apps** — Without a startup probe, a slow-starting app (JVM, large model loading) may be killed by the liveness probe before it finishes starting.
3. **Too-aggressive thresholds** — `failureThreshold: 1` with `periodSeconds: 5` means a single 5-second delay kills the pod. Use `failureThreshold: 3` minimum.

### Recommended Defaults

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 15
  failureThreshold: 3
  timeoutSeconds: 5
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 2
  timeoutSeconds: 3
startupProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 30  # 5s * 30 = 150s max startup time
```

---

## 9. Autoscaling Best Practices

### HPA with CPU vs Custom Metrics

- **CPU-based** — good default for compute-bound services
- **Custom metrics** — better for I/O-bound services (requests-per-second, queue depth, active connections)
- Use **KEDA** for event-driven autoscaling (scale from zero, scale on queue length)

### VPA for Right-Sizing

Use Vertical Pod Autoscaler in **recommendation mode** first:
- Observe recommendations for 1-2 weeks
- Update resource requests/limits based on data
- Avoid VPA in **auto mode** with HPA on the same metric

### Scale-Down Stabilization

Always set a stabilization window to prevent flapping:

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
    policies:
      - type: Percent
        value: 25
        periodSeconds: 60  # Remove max 25% of pods per minute
```

### Cluster Autoscaler Interaction

- HPA scales pods → if no capacity, pods go Pending
- Cluster Autoscaler sees Pending pods → adds nodes
- Set appropriate `maxReplicas` on HPA to cap costs
- Use Pod Disruption Budgets to protect during node scale-down

---

## 10. Inter-Service Communication

### Sync vs Async

| Pattern | Use When | Technologies |
|---------|----------|-------------|
| Synchronous (request/response) | Low-latency, real-time responses needed | HTTP/REST, gRPC |
| Asynchronous (event-driven) | Decoupled workflows, reliability over latency | RabbitMQ, NATS, Kafka |

### gRPC vs REST

- **gRPC** — binary protocol, strongly typed (protobuf), streaming support, ~10x faster than JSON REST. Use for internal service-to-service calls.
- **REST** — universal compatibility, human-readable. Use for external APIs and simple CRUD.

### Retry and Circuit Breaker

- Implement retries with exponential backoff (not infinite retries)
- Use circuit breakers to fail fast when a downstream service is unhealthy
- Service meshes (Istio/Linkerd) provide these automatically

### DNS-Based Service Discovery

Kubernetes provides built-in DNS:
- `service-name.namespace.svc.cluster.local` — ClusterIP services
- `pod-name.service-name.namespace.svc.cluster.local` — Headless service pods

Prefer DNS over hardcoded IPs. Use short names (`service-name`) within the same namespace.
