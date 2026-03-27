# Kubernetes Deployment Plan — AI Employee using OpenClaw

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Namespaces](#2-namespaces)
3. [Pod Security Standards](#3-pod-security-standards)
4. [Deployments & StatefulSets](#4-deployments--statefulsets)
5. [Services](#5-services)
6. [Resource Requests & Limits](#6-resource-requests--limits)
7. [ConfigMaps](#7-configmaps)
8. [Secrets & Expiry](#8-secrets--expiry)
9. [RBAC](#9-rbac)
10. [Network Policies](#10-network-policies)
11. [Inter-Service Communication](#11-inter-service-communication)
12. [Audit Logging](#12-audit-logging)
13. [HPA & Health Checks](#13-hpa--health-checks)

---

## 1. Architecture Overview

```
                          ┌──────────────────┐
                          │   External Users  │
                          └────────┬─────────┘
                                   │ HTTPS
                          ┌────────▼─────────┐
                          │   API Gateway     │ ◄── LoadBalancer
                          │   (Kong/Custom)   │
                          └────────┬─────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                     │
    ┌─────────▼────────┐ ┌────────▼─────────┐ ┌────────▼─────────┐
    │  Integration Hub  │ │  OpenClaw Runtime │ │  Audit Logger    │
    │  (50+ connectors) │ │  (orchestration)  │ │  (DaemonSet)     │
    └─────────┬────────┘ └──┬────┬────┬──────┘ └──────────────────┘
              │              │    │    │
              │    ┌─────────┘    │    └──────────┐
              │    │              │               │
    ┌─────────▼────▼──┐ ┌────────▼────────┐ ┌───▼──────────────┐
    │   NATS JetStream │ │   LLM Gateway   │ │  Tool Execution  │
    │   (msg broker)   │ │ (Claude/GPT-4o) │ │  (sandboxed)     │
    └─────────────────┘ └─────────────────┘ └──────────────────┘
              │                                      │
              │                              (external HTTPS only)
    ┌─────────▼──────────────────────────────────────┐
    │              Data Layer                         │
    │  ┌────────────┐ ┌───────┐ ┌────────┐ ┌──────┐ │
    │  │ PostgreSQL  │ │ Redis │ │ Qdrant │ │Memory│ │
    │  │ (1+1)      │ │ (3)   │ │ VecDB  │ │ Svc  │ │
    │  └────────────┘ └───────┘ └────────┘ └──────┘ │
    └────────────────────────────────────────────────┘
```

### Component Inventory

| Component | Type | Replicas | Service Type | Storage | Namespace |
|-----------|------|----------|--------------|---------|-----------|
| API Gateway | Deployment | 2 | LoadBalancer | — | openclaw-core |
| OpenClaw Runtime | Deployment | 3 | ClusterIP | — | openclaw-core |
| LLM Gateway | Deployment | 2 | ClusterIP | — | openclaw-core |
| Integration Hub | Deployment | 2 | ClusterIP | — | openclaw-core |
| Tool Execution Service | Deployment | 2-4 | ClusterIP | — | openclaw-execution |
| Memory Service | StatefulSet | 2 | Headless | 20Gi PVC | openclaw-data |
| NATS Message Broker | StatefulSet | 3 | ClusterIP | 30Gi PVC | openclaw-messaging |
| PostgreSQL | StatefulSet | 1+1 | Headless | 100Gi PVC | openclaw-data |
| Redis | StatefulSet | 3 | ClusterIP | 10Gi PVC | openclaw-data |
| Qdrant Vector DB | StatefulSet | 1-3 | ClusterIP | 50Gi PVC | openclaw-data |
| Audit Logger | DaemonSet | 1/node | — | — | openclaw-core |

---

## 2. Namespaces

| Namespace | Purpose | Components |
|-----------|---------|------------|
| `openclaw-core` | Application workloads | API Gateway, OpenClaw Runtime, LLM Gateway, Integration Hub, Audit Logger |
| `openclaw-execution` | Isolated sandbox for untrusted code execution | Tool Execution Service |
| `openclaw-data` | Stateful data services | PostgreSQL, Redis, Qdrant, Memory Service |
| `openclaw-messaging` | Message broker infrastructure | NATS JetStream |

**Rationale:**
- **Security isolation**: `openclaw-execution` is isolated with `restricted` Pod Security Standards because it runs untrusted tool code. A compromise here cannot reach data or core services.
- **Blast radius containment**: Stateful services in `openclaw-data` have their own RBAC and NetworkPolicies, preventing accidental data access from workloads.
- **Independent scaling**: Messaging infrastructure in `openclaw-messaging` can be managed and scaled independently of application workloads.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openclaw-core
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: openclaw-execution
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: openclaw-data
  labels:
    pod-security.kubernetes.io/enforce: baseline
---
apiVersion: v1
kind: Namespace
metadata:
  name: openclaw-messaging
  labels:
    pod-security.kubernetes.io/enforce: baseline
```

---

## 3. Pod Security Standards

### `openclaw-execution` — Restricted

The Tool Execution namespace runs sandboxed, untrusted workloads. It enforces the `restricted` Pod Security Standard:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 65534
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

**Constraints:**
- No host namespaces, host networking, or host ports
- No privileged containers
- Only allowed volume types: configMap, emptyDir, persistentVolumeClaim, projected, secret
- Must run as non-root with a read-only root filesystem

### Other Namespaces — Baseline

`openclaw-core`, `openclaw-data`, and `openclaw-messaging` use the `baseline` standard:
- No privileged containers
- No host namespaces
- Allows running as root where required (e.g., some database init containers)

---

## 4. Deployments & StatefulSets

### API Gateway (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: openclaw-core
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      serviceAccountName: api-gateway-sa
      containers:
        - name: api-gateway
          image: your-registry/openclaw-api-gateway:latest
          ports:
            - containerPort: 8080
            - containerPort: 8443
```

### OpenClaw Runtime (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openclaw-runtime
  namespace: openclaw-core
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    spec:
      serviceAccountName: openclaw-runtime-sa
      containers:
        - name: runtime
          image: your-registry/openclaw-runtime:latest
          ports:
            - containerPort: 8080
              name: grpc
```

### LLM Gateway (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-gateway
  namespace: openclaw-core
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
  template:
    spec:
      serviceAccountName: llm-gateway-sa
      containers:
        - name: llm-gateway
          image: your-registry/openclaw-llm-gateway:latest
          ports:
            - containerPort: 8090
          volumeMounts:
            - name: llm-secrets
              mountPath: /etc/secrets/llm
              readOnly: true
      volumes:
        - name: llm-secrets
          secret:
            secretName: llm-provider-keys
```

### Tool Execution Service (Deployment — Restricted)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tool-execution
  namespace: openclaw-execution
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
  template:
    spec:
      serviceAccountName: tool-executor-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        fsGroup: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: tool-executor
          image: your-registry/openclaw-tool-executor:latest
          ports:
            - containerPort: 8091
          securityContext:
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 100Mi
```

### Integration Hub (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: integration-hub
  namespace: openclaw-core
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
  template:
    spec:
      serviceAccountName: integration-hub-sa
      containers:
        - name: integration-hub
          image: your-registry/openclaw-integration-hub:latest
          ports:
            - containerPort: 8093
          volumeMounts:
            - name: integration-secrets
              mountPath: /etc/secrets/integrations
              readOnly: true
      volumes:
        - name: integration-secrets
          secret:
            secretName: integration-tokens
```

### Memory Service (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: memory-service
  namespace: openclaw-data
spec:
  serviceName: memory-service-headless
  replicas: 2
  podManagementPolicy: OrderedReady
  template:
    spec:
      serviceAccountName: memory-service-sa
      containers:
        - name: memory-service
          image: your-registry/openclaw-memory-service:latest
          ports:
            - containerPort: 8092
  volumeClaimTemplates:
    - metadata:
        name: memory-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi
```

### NATS Message Broker (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nats
  namespace: openclaw-messaging
spec:
  serviceName: nats-headless
  replicas: 3
  podManagementPolicy: Parallel
  template:
    spec:
      containers:
        - name: nats
          image: nats:2.10-alpine
          ports:
            - containerPort: 4222
              name: client
            - containerPort: 6222
              name: cluster
            - containerPort: 8222
              name: monitoring
          args: ["--jetstream", "--store_dir=/data/jetstream"]
  volumeClaimTemplates:
    - metadata:
        name: nats-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 30Gi
```

### PostgreSQL (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgresql
  namespace: openclaw-data
spec:
  serviceName: postgresql-headless
  replicas: 2  # 1 primary + 1 replica
  podManagementPolicy: OrderedReady
  template:
    spec:
      containers:
        - name: postgresql
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: pg-data
              mountPath: /var/lib/postgresql/data
            - name: db-secrets
              mountPath: /etc/secrets/db
              readOnly: true
      volumes:
        - name: db-secrets
          secret:
            secretName: db-credentials
  volumeClaimTemplates:
    - metadata:
        name: pg-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Gi
```

### Redis (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: openclaw-data
spec:
  serviceName: redis-headless
  replicas: 3
  podManagementPolicy: OrderedReady
  template:
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
  volumeClaimTemplates:
    - metadata:
        name: redis-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

### Qdrant Vector DB (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: qdrant
  namespace: openclaw-data
spec:
  serviceName: qdrant-headless
  replicas: 1  # Scale to 3 for production HA
  podManagementPolicy: OrderedReady
  template:
    spec:
      containers:
        - name: qdrant
          image: qdrant/qdrant:v1.9
          ports:
            - containerPort: 6333
              name: http
            - containerPort: 6334
              name: grpc
  volumeClaimTemplates:
    - metadata:
        name: qdrant-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 50Gi
```

### Audit Logger (DaemonSet)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: audit-logger
  namespace: openclaw-core
spec:
  template:
    spec:
      serviceAccountName: audit-logger-sa
      containers:
        - name: audit-logger
          image: your-registry/openclaw-audit-logger:latest
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

---

## 5. Services

| Service | Namespace | Type | Port(s) | Target Port(s) |
|---------|-----------|------|---------|-----------------|
| api-gateway | openclaw-core | LoadBalancer | 80, 443 | 8080, 8443 |
| openclaw-runtime | openclaw-core | ClusterIP | 8080 | 8080 |
| llm-gateway | openclaw-core | ClusterIP | 8090 | 8090 |
| integration-hub | openclaw-core | ClusterIP | 8093 | 8093 |
| tool-execution | openclaw-execution | ClusterIP | 8091 | 8091 |
| memory-service-headless | openclaw-data | Headless | 8092 | 8092 |
| nats | openclaw-messaging | ClusterIP | 4222, 6222, 8222 | 4222, 6222, 8222 |
| postgresql-headless | openclaw-data | Headless | 5432 | 5432 |
| redis | openclaw-data | ClusterIP | 6379 | 6379 |
| qdrant | openclaw-data | ClusterIP | 6333, 6334 | 6333, 6334 |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: openclaw-core
spec:
  type: LoadBalancer
  ports:
    - name: http
      port: 80
      targetPort: 8080
    - name: https
      port: 443
      targetPort: 8443
  selector:
    app: api-gateway
---
apiVersion: v1
kind: Service
metadata:
  name: memory-service-headless
  namespace: openclaw-data
spec:
  type: ClusterIP
  clusterIP: None
  ports:
    - port: 8092
      targetPort: 8092
  selector:
    app: memory-service
```

---

## 6. Resource Requests & Limits

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit |
|-----------|------------|-----------|----------------|-------------|
| API Gateway | 250m | 500m | 256Mi | 512Mi |
| OpenClaw Runtime | 500m | 1500m | 512Mi | 2Gi |
| LLM Gateway | 500m | 1000m | 512Mi | 1Gi |
| Tool Execution | 500m | 2000m | 512Mi | 2Gi |
| Memory Service | 500m | 1000m | 512Mi | 1Gi |
| Integration Hub | 250m | 500m | 256Mi | 512Mi |
| NATS | 250m | 500m | 256Mi | 512Mi |
| PostgreSQL Primary | 500m | 2000m | 1Gi | 4Gi |
| PostgreSQL Replica | 250m | 1000m | 512Mi | 2Gi |
| Redis | 250m | 500m | 256Mi | 512Mi |
| Qdrant | 500m | 1000m | 1Gi | 2Gi |
| Audit Logger | 100m | 200m | 128Mi | 256Mi |

**Note:** Tool Execution has strict CPU/memory limits to contain runaway sandboxed processes. ResourceQuotas should also be applied at the `openclaw-execution` namespace level.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: execution-quota
  namespace: openclaw-execution
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 4Gi
    limits.cpu: "8"
    limits.memory: 8Gi
    pods: "8"
```

---

## 7. ConfigMaps

### openclaw-runtime-config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: openclaw-runtime-config
  namespace: openclaw-core
data:
  AGENT_MAX_STEPS: "100"
  LLM_TIMEOUT: "120s"
  MEMORY_TTL: "86400"
  LOG_LEVEL: "info"
  NATS_URL: "nats://nats.openclaw-messaging.svc.cluster.local:4222"
```

### llm-gateway-config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: llm-gateway-config
  namespace: openclaw-core
data:
  PROVIDER_ENDPOINTS: |
    claude: https://api.anthropic.com/v1
    gpt4o: https://api.openai.com/v1
  RATE_LIMIT_RPM: "60"
  FALLBACK_CHAIN: "claude,gpt4o"
  REQUEST_TIMEOUT: "60s"
```

### Additional ConfigMaps

- **`nats-config`** (`openclaw-messaging`): JetStream max memory/file storage, cluster name, route URLs
- **`postgres-config`** (`openclaw-data`): `max_connections=200`, `shared_buffers=256MB`, `work_mem=4MB`
- **`redis-config`** (`openclaw-data`): `maxmemory 512mb`, `maxmemory-policy allkeys-lru`, sentinel quorum settings
- **`qdrant-config`** (`openclaw-data`): default collection parameters, HNSW index settings, write-ahead log config
- **`integration-hub-config`** (`openclaw-core`): enabled connector list, webhook callback URLs, retry policies

---

## 8. Secrets & Expiry

### Secret Inventory

| Secret Name | Namespace | Contents | Rotation Period |
|-------------|-----------|----------|-----------------|
| `llm-provider-keys` | openclaw-core | ANTHROPIC_API_KEY, OPENAI_API_KEY | 90 days |
| `db-credentials` | openclaw-data | POSTGRES_USER, POSTGRES_PASSWORD, connection string | 90 days |
| `redis-auth` | openclaw-data | Redis AUTH password | 90 days |
| `integration-tokens` | openclaw-core | SLACK_BOT_TOKEN, TELEGRAM_BOT_TOKEN, WHATSAPP_API_KEY, etc. | 30 min refresh |
| `tls-certificates` | openclaw-core | TLS cert and key for API Gateway | Auto-renewed by cert-manager |
| `encryption-keys` | openclaw-data | Symmetric keys for data-at-rest encryption | 180 days |

### External Secrets Operator with HashiCorp Vault

All secrets are stored in HashiCorp Vault and synced to Kubernetes via the External Secrets Operator (ESO).

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: llm-provider-keys
  namespace: openclaw-core
spec:
  refreshInterval: 30m
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: llm-provider-keys
    creationPolicy: Owner
  data:
    - secretKey: ANTHROPIC_API_KEY
      remoteRef:
        key: secret/openclaw/llm
        property: anthropic_api_key
    - secretKey: OPENAI_API_KEY
      remoteRef:
        key: secret/openclaw/llm
        property: openai_api_key
```

### Security Policies

- **Mount as volumes, NOT environment variables**: Environment variables appear in process listings (`/proc/*/environ`), crash dumps, and child processes. Volume-mounted files are only accessible within the container filesystem.
- **Encryption at rest**: Enable Kubernetes etcd encryption and Vault's transit engine for all secret data.
- **cert-manager** handles TLS certificate issuance and renewal:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-gateway-tls
  namespace: openclaw-core
spec:
  secretName: tls-certificates
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - api.openclaw.example.com
```

- **Integration tokens** use 30-minute refresh because third-party platforms may rotate tokens frequently.
- **Reloader** watches for secret changes and triggers rolling restarts on dependent workloads.

---

## 9. RBAC

### ServiceAccounts

| ServiceAccount | Namespace | Purpose |
|---------------|-----------|---------|
| `openclaw-runtime-sa` | openclaw-core | Read ConfigMaps/Secrets, publish to NATS |
| `llm-gateway-sa` | openclaw-core | Read LLM provider secrets only |
| `api-gateway-sa` | openclaw-core | Read ConfigMaps only |
| `integration-hub-sa` | openclaw-core | Read integration-tokens secret |
| `tool-executor-sa` | openclaw-execution | **NO secret access**, minimal permissions |
| `memory-service-sa` | openclaw-data | Read/write Qdrant, read PostgreSQL |
| `audit-logger-sa` | openclaw-core | ClusterRole: read pod logs/events across all namespaces |
| `ci-deployer` | — | Manage deployments across all openclaw namespaces |

### Example Role and RoleBinding

```yaml
# tool-executor-sa gets minimal permissions — NO secret access
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tool-executor-role
  namespace: openclaw-execution
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
  # Explicitly NO rules for secrets
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tool-executor-binding
  namespace: openclaw-execution
subjects:
  - kind: ServiceAccount
    name: tool-executor-sa
    namespace: openclaw-execution
roleRef:
  kind: Role
  name: tool-executor-role
  apiGroup: rbac.authorization.k8s.io
---
# Audit logger needs cluster-wide read access
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: audit-logger-role
rules:
  - apiGroups: [""]
    resources: ["pods", "events", "namespaces"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: audit-logger-binding
subjects:
  - kind: ServiceAccount
    name: audit-logger-sa
    namespace: openclaw-core
roleRef:
  kind: ClusterRole
  name: audit-logger-role
  apiGroup: rbac.authorization.k8s.io
```

### Least-Privilege Principles

- Every workload has its own ServiceAccount — never use the `default` SA
- `tool-executor-sa` is the most restricted: zero secret access, read-only ConfigMap access
- Cross-namespace access is avoided; services communicate via DNS, not K8s API
- `ci-deployer` is scoped to deployment-related resources only (Deployments, StatefulSets, Services, ConfigMaps)

---

## 10. Network Policies

### Default Deny-All (Applied to Every Namespace)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: openclaw-core  # Repeat for each namespace
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### Explicit Allow Rules

**API Gateway → OpenClaw Runtime (core namespace ingress):**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-gateway-to-runtime
  namespace: openclaw-core
spec:
  podSelector:
    matchLabels:
      app: openclaw-runtime
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-gateway
      ports:
        - port: 8080
          protocol: TCP
```

### Full Allow Matrix

| Source | Destination | Port | Direction |
|--------|-------------|------|-----------|
| API Gateway | OpenClaw Runtime | 8080 | core → core |
| OpenClaw Runtime | LLM Gateway | 8090 | core → core |
| OpenClaw Runtime | Tool Execution | 8091 | core → execution |
| OpenClaw Runtime | Memory Service | 8092 | core → data |
| OpenClaw Runtime | NATS | 4222 | core → messaging |
| Integration Hub | NATS | 4222 | core → messaging |
| Tool Execution | External HTTPS | 443 | execution → internet |
| Tool Execution | OpenClaw Runtime (callback) | 8080 | execution → core |
| Data namespace | *(from core, messaging only)* | various | core/messaging → data |
| NATS | *(from core, execution)* | 4222 | core/execution → messaging |
| Audit Logger | Elasticsearch/Loki | 9200/3100 | core → monitoring |
| All pods | kube-dns | 53 | all → kube-system |

**Key restriction:** Tool Execution Service can ONLY reach external HTTPS (port 443) and the Runtime callback endpoint. It has NO access to databases, caches, or other internal services.

---

## 11. Inter-Service Communication

### Communication Patterns

```
┌─────────── Synchronous (gRPC) ────────────┐
│                                            │
│  Runtime ◄──► LLM Gateway                 │
│  Runtime ◄──► Tool Execution              │
│  Runtime ◄──► Memory Service              │
│                                            │
└────────────────────────────────────────────┘

┌─────────── Asynchronous (NATS JetStream) ──┐
│                                             │
│  Runtime ──► NATS ──► Integration Hub      │
│  Integration Hub ──► NATS ──► Runtime      │
│  All Services ──► NATS ──► Audit Logger    │
│                                             │
└─────────────────────────────────────────────┘
```

**Synchronous (gRPC):**
- Runtime ↔ LLM Gateway: LLM completion requests with streaming responses
- Runtime ↔ Tool Execution: Tool invocation requests with timeout enforcement
- Runtime ↔ Memory Service: Memory read/write operations (low-latency retrieval)

**Asynchronous (NATS JetStream):**
- Task assignment and status updates
- Integration events (incoming messages from WhatsApp/Slack/Telegram → Runtime)
- Outbound messages (Runtime → Integration Hub → external platforms)
- Audit events (all services → Audit Logger)

**mTLS Recommendation:**
For production deployments, use a service mesh (Istio or Linkerd) to provide:
- Automatic mTLS between all services
- Traffic observability and distributed tracing
- Circuit breaker and retry policies
- Canary deployment support

---

## 12. Audit Logging

### Kubernetes Audit Policy

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Log all access to secrets
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets"]
  # Log all RBAC changes
  - level: RequestResponse
    resources:
      - group: "rbac.authorization.k8s.io"
        resources: ["roles", "rolebindings", "clusterroles", "clusterrolebindings"]
  # Log exec into pods
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["pods/exec", "pods/attach"]
  # Log all changes in execution namespace
  - level: Request
    namespaces: ["openclaw-execution"]
```

### Application-Level Audit

Every agent action is logged with:
- **Timestamp**: ISO 8601
- **Actor**: Agent ID, user ID, service account
- **Action**: tool_call, llm_request, integration_event, memory_write
- **Target**: resource identifier, external service name
- **Result**: success/failure, response summary
- **Metadata**: request duration, token count, cost estimate

### Log Shipping

The Audit Logger DaemonSet collects logs from:
- Kubernetes audit logs (`/var/log/kube-apiserver-audit.log`)
- Application JSON logs from each pod
- NATS audit stream

Logs are shipped to ELK Stack or Grafana Loki for centralized analysis.

### Retention Policy

| Tier | Duration | Storage |
|------|----------|---------|
| Hot | 90 days | Elasticsearch / Loki |
| Cold | 1 year | Object storage (S3/GCS) |
| Archive | 7 years (compliance) | Glacier / Coldline |

---

## 13. HPA & Health Checks

### Horizontal Pod Autoscaler

| Component | Min | Max | Target Metric | Value |
|-----------|-----|-----|---------------|-------|
| API Gateway | 2 | 6 | CPU Utilization | 70% |
| OpenClaw Runtime | 3 | 10 | CPU Utilization | 60% |
| OpenClaw Runtime | 3 | 10 | Custom: active-agents | 50/pod |
| LLM Gateway | 2 | 6 | CPU Utilization | 70% |
| Tool Execution | 2 | 4 | CPU Utilization | 80% |
| Integration Hub | 2 | 6 | CPU Utilization | 70% |

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: openclaw-runtime-hpa
  namespace: openclaw-core
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: openclaw-runtime
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
    - type: Pods
      pods:
        metric:
          name: active_agents
        target:
          type: AverageValue
          averageValue: "50"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

**Note:** Tool Execution has a strict max of 4 replicas as a safety measure to limit concurrent sandboxed executions.

### Health Probes

| Component | Liveness | Readiness | Startup |
|-----------|----------|-----------|---------|
| API Gateway | HTTP GET /health :8080 | HTTP GET /ready :8080 | HTTP GET /health, 10s delay, 30 attempts |
| OpenClaw Runtime | gRPC health check :8080 | gRPC health check :8080 | gRPC, 15s delay, 20 attempts |
| LLM Gateway | HTTP GET /health :8090 | HTTP GET /ready :8090 | — |
| Tool Execution | HTTP GET /health :8091 | HTTP GET /ready :8091 | — |
| Memory Service | HTTP GET /health :8092 | HTTP GET /ready :8092 | — |
| Integration Hub | HTTP GET /health :8093 | HTTP GET /ready :8093 | — |
| NATS | HTTP GET /healthz :8222 | HTTP GET /healthz :8222 | — |
| PostgreSQL | exec: pg_isready -U postgres | exec: pg_isready -U postgres | 10s delay, 30 attempts |
| Redis | exec: redis-cli ping | exec: redis-cli ping | — |
| Qdrant | HTTP GET /healthz :6333 | HTTP GET /readyz :6333 | 10s delay, 20 attempts |

```yaml
# Example: OpenClaw Runtime probes
livenessProbe:
  grpc:
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 15
  failureThreshold: 3
readinessProbe:
  grpc:
    port: 8080
  periodSeconds: 5
  failureThreshold: 2
startupProbe:
  grpc:
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 5
  failureThreshold: 20
```
