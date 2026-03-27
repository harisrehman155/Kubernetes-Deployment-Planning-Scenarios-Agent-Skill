# Kubernetes Deployment Plan — AI Native Task Manager

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Namespaces](#2-namespaces)
3. [Deployments & StatefulSets](#3-deployments--statefulsets)
4. [Services](#4-services)
5. [Resource Requests & Limits](#5-resource-requests--limits)
6. [ConfigMaps](#6-configmaps)
7. [Secrets & Expiry](#7-secrets--expiry)
8. [RBAC](#8-rbac)
9. [Inter-Service Communication](#9-inter-service-communication)
10. [HPA & Health Checks](#10-hpa--health-checks)

---

## 1. Architecture Overview

```
                        ┌──────────────────┐
                        │   External Users  │
                        └────────┬─────────┘
                                 │ HTTPS
                        ┌────────▼─────────┐
                        │   UI Interface    │ ◄── LoadBalancer :80
                        │  (React/Next.js)  │
                        └────────┬─────────┘
                                 │ HTTP
                        ┌────────▼─────────┐
                        │   Backend APIs    │ ◄── ClusterIP :8080
                        │  (REST/GraphQL)   │
                        └──┬─────┬─────┬───┘
                           │     │     │
              ┌────────────┘     │     └────────────┐
              │                  │                   │
    ┌─────────▼──────┐ ┌────────▼────────┐ ┌───────▼───────────┐
    │   PostgreSQL    │ │    RabbitMQ     │ │      Redis        │
    │  (1P + 2R)     │ │   (3-node)      │ │   (3 sentinel)    │
    │  Headless:5432  │ │  ClusterIP:5672 │ │  ClusterIP:6379   │
    └────────────────┘ └───┬─────────┬───┘ └───────────────────┘
                           │         │
              ┌────────────┘         └────────────┐
              │                                    │
    ┌─────────▼──────────┐          ┌──────────────▼──────────┐
    │    Task Agent       │          │  Notification Service   │
    │  (LLM-powered)     │          │  (email/SMS/push)       │
    │  Headless:8081      │          │  ClusterIP:8082         │
    └────────────────────┘          └─────────────────────────┘
```

### Component Inventory

| Component | Type | Replicas | Service Type | Storage |
|-----------|------|----------|--------------|---------|
| UI Interface | Deployment | 2-5 | LoadBalancer | — |
| Backend APIs | Deployment | 3-8 | ClusterIP | — |
| Task Agent | StatefulSet | 2 | Headless ClusterIP | — |
| Notification Service | Deployment | 2-4 | ClusterIP | — |
| PostgreSQL | StatefulSet | 1+2 | Headless | 50Gi PVC |
| Redis | StatefulSet | 3 | ClusterIP | 10Gi PVC |
| RabbitMQ | StatefulSet | 3 | ClusterIP | 20Gi PVC |

---

## 2. Namespaces

| Namespace | Purpose | Components |
|-----------|---------|------------|
| `task-manager` | Application workloads | UI, Backend APIs, Task Agent, Notification Service |
| `task-manager-data` | Stateful data services | PostgreSQL, Redis, RabbitMQ |

**Rationale:**
- **Security boundary**: Data services have separate RBAC and NetworkPolicies, limiting which workloads can access databases and brokers directly.
- **Independent lifecycle**: Stateful services (databases, caches) have different upgrade cadences and backup requirements than application workloads.
- **Resource isolation**: ResourceQuotas per namespace prevent application workloads from starving data services (or vice versa).

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: task-manager
  labels:
    app.kubernetes.io/part-of: task-manager
    pod-security.kubernetes.io/enforce: baseline
---
apiVersion: v1
kind: Namespace
metadata:
  name: task-manager-data
  labels:
    app.kubernetes.io/part-of: task-manager
    pod-security.kubernetes.io/enforce: baseline
```

---

## 3. Deployments & StatefulSets

### UI Interface (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: task-manager-ui
  namespace: task-manager
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      serviceAccountName: ui-sa
      containers:
        - name: ui
          image: your-registry/task-manager-ui:latest
          ports:
            - containerPort: 3000
```

### Backend APIs (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: task-manager-api
  namespace: task-manager
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 2
  template:
    spec:
      serviceAccountName: backend-api-sa
      containers:
        - name: api
          image: your-registry/task-manager-api:latest
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: task-manager-app-config
```

### Task Agent (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: task-agent
  namespace: task-manager
spec:
  serviceName: task-agent-headless
  replicas: 2
  podManagementPolicy: OrderedReady
  template:
    spec:
      serviceAccountName: task-agent-sa
      containers:
        - name: agent
          image: your-registry/task-manager-agent:latest
          ports:
            - containerPort: 8081
          # Optional GPU support:
          # resources:
          #   limits:
          #     nvidia.com/gpu: 1
```

**Note:** The Task Agent uses a StatefulSet because each agent instance maintains in-flight LLM conversation state and needs a stable network identity for graceful task handoff during scaling events.

### Notification Service (Deployment)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-service
  namespace: task-manager
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
  template:
    spec:
      serviceAccountName: notification-sa
      containers:
        - name: notification
          image: your-registry/task-manager-notification:latest
          ports:
            - containerPort: 8082
```

### PostgreSQL (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgresql
  namespace: task-manager-data
spec:
  serviceName: postgresql-headless
  replicas: 3  # 1 primary + 2 read replicas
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
  volumeClaimTemplates:
    - metadata:
        name: pg-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 50Gi
```

### Redis (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: task-manager-data
spec:
  serviceName: redis-headless
  replicas: 3  # Sentinel configuration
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

### RabbitMQ (StatefulSet)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: rabbitmq
  namespace: task-manager-data
spec:
  serviceName: rabbitmq-headless
  replicas: 3
  podManagementPolicy: Parallel
  template:
    spec:
      containers:
        - name: rabbitmq
          image: rabbitmq:3.13-management-alpine
          ports:
            - containerPort: 5672
              name: amqp
            - containerPort: 15672
              name: management
  volumeClaimTemplates:
    - metadata:
        name: rabbitmq-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi
```

---

## 4. Services

| Service | Namespace | Type | Port | Target Port |
|---------|-----------|------|------|-------------|
| task-manager-ui | task-manager | LoadBalancer | 80 | 3000 |
| task-manager-api | task-manager | ClusterIP | 8080 | 8080 |
| task-agent-headless | task-manager | Headless | 8081 | 8081 |
| notification-service | task-manager | ClusterIP | 8082 | 8082 |
| postgresql-headless | task-manager-data | Headless | 5432 | 5432 |
| redis | task-manager-data | ClusterIP | 6379 | 6379 |
| rabbitmq | task-manager-data | ClusterIP | 5672, 15672 | 5672, 15672 |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: task-manager-ui
  namespace: task-manager
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 3000
  selector:
    app: task-manager-ui
---
apiVersion: v1
kind: Service
metadata:
  name: task-manager-api
  namespace: task-manager
spec:
  type: ClusterIP
  ports:
    - port: 8080
      targetPort: 8080
  selector:
    app: task-manager-api
---
apiVersion: v1
kind: Service
metadata:
  name: task-agent-headless
  namespace: task-manager
spec:
  type: ClusterIP
  clusterIP: None
  ports:
    - port: 8081
      targetPort: 8081
  selector:
    app: task-agent
---
apiVersion: v1
kind: Service
metadata:
  name: notification-service
  namespace: task-manager
spec:
  type: ClusterIP
  ports:
    - port: 8082
      targetPort: 8082
  selector:
    app: notification-service
---
apiVersion: v1
kind: Service
metadata:
  name: postgresql-headless
  namespace: task-manager-data
spec:
  type: ClusterIP
  clusterIP: None
  ports:
    - port: 5432
      targetPort: 5432
  selector:
    app: postgresql
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: task-manager-data
spec:
  type: ClusterIP
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: task-manager-data
spec:
  type: ClusterIP
  ports:
    - name: amqp
      port: 5672
      targetPort: 5672
    - name: management
      port: 15672
      targetPort: 15672
  selector:
    app: rabbitmq
```

---

## 5. Resource Requests & Limits

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit | Notes |
|-----------|------------|-----------|----------------|-------------|-------|
| UI Interface | 250m | 500m | 256Mi | 512Mi | |
| Backend APIs | 500m | 1000m | 512Mi | 1Gi | |
| Task Agent | 1000m | 2000m | 1Gi | 4Gi | Optional: `nvidia.com/gpu: 1` |
| Notification Service | 250m | 500m | 256Mi | 512Mi | |
| PostgreSQL Primary | 500m | 1000m | 512Mi | 2Gi | |
| PostgreSQL Replica | 250m | 500m | 256Mi | 1Gi | |
| Redis | 250m | 500m | 256Mi | 512Mi | |
| RabbitMQ | 500m | 1000m | 512Mi | 1Gi | |

**GPU Configuration (optional for Task Agent):**

```yaml
resources:
  requests:
    cpu: 1000m
    memory: 1Gi
    nvidia.com/gpu: 1
  limits:
    cpu: 2000m
    memory: 4Gi
    nvidia.com/gpu: 1
```

Requires the NVIDIA device plugin DaemonSet and GPU-enabled nodes in the cluster.

---

## 6. ConfigMaps

### task-manager-app-config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: task-manager-app-config
  namespace: task-manager
data:
  API_URL: "http://task-manager-api.task-manager.svc.cluster.local:8080"
  LLM_PROVIDER: "anthropic"
  LOG_LEVEL: "info"
  RABBITMQ_QUEUE_NAME: "task-processing"
  REDIS_CACHE_TTL: "3600"
  POSTGRES_HOST: "postgresql-headless.task-manager-data.svc.cluster.local"
  RABBITMQ_HOST: "rabbitmq.task-manager-data.svc.cluster.local"
  REDIS_HOST: "redis.task-manager-data.svc.cluster.local"
```

### postgres-config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  namespace: task-manager-data
data:
  max_connections: "200"
  shared_buffers: "256MB"
  work_mem: "4MB"
  effective_cache_size: "1GB"
  maintenance_work_mem: "64MB"
```

### redis-config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-config
  namespace: task-manager-data
data:
  maxmemory: "256mb"
  maxmemory-policy: "allkeys-lru"
  sentinel-quorum: "2"
```

### rabbitmq-config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: rabbitmq-config
  namespace: task-manager-data
data:
  RABBITMQ_ERLANG_COOKIE: ""  # Managed via Secret, placeholder here
  cluster_formation.peer_discovery_backend: "k8s"
  cluster_formation.k8s.host: "kubernetes.default.svc.cluster.local"
  cluster_formation.k8s.address_type: "hostname"
  queue_master_locator: "min-masters"
```

---

## 7. Secrets & Expiry

### Secret Inventory

| Secret Name | Namespace | Contents | Rotation Period |
|-------------|-----------|----------|-----------------|
| `db-credentials` | task-manager-data | POSTGRES_USER, POSTGRES_PASSWORD, connection string | 90 days |
| `redis-credentials` | task-manager-data | Redis AUTH password | 90 days |
| `rabbitmq-credentials` | task-manager-data | DEFAULT_USER, DEFAULT_PASS, erlang cookie | 90 days |
| `llm-api-keys` | task-manager | OPENAI_API_KEY, ANTHROPIC_API_KEY | 90 days |
| `notification-credentials` | task-manager | SMTP credentials, Twilio tokens, FCM keys | 90 days |

### External Secrets Operator Integration

All secrets are synced from a cloud secret manager via ESO with a **1-hour refresh interval**:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: task-manager-data
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: cloud-secret-store
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: POSTGRES_USER
      remoteRef:
        key: task-manager/database
        property: username
    - secretKey: POSTGRES_PASSWORD
      remoteRef:
        key: task-manager/database
        property: password
    - secretKey: CONNECTION_STRING
      remoteRef:
        key: task-manager/database
        property: connection_string
```

### Rotation & Restart Policy

- **90-day rotation** for all API keys and database credentials
- **Reloader** watches for secret changes and triggers rolling restarts:

```yaml
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```

- **Cloud backend recommendation**: AWS Secrets Manager, GCP Secret Manager, or Azure Key Vault. Never store secrets as plain Kubernetes secrets in version control.

---

## 8. RBAC

### ServiceAccounts

| ServiceAccount | Namespace | Purpose |
|---------------|-----------|---------|
| `task-agent-sa` | task-manager | Read ConfigMaps and Secrets (LLM keys) |
| `backend-api-sa` | task-manager | Read ConfigMaps, limited secret access |
| `notification-sa` | task-manager | Read notification credentials |
| `ui-sa` | task-manager | Read ConfigMaps only |
| `ci-deployer` | both | Create/update Deployments, StatefulSets, Services |

### Example Roles

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: task-agent-role
  namespace: task-manager
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["llm-api-keys"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: task-agent-binding
  namespace: task-manager
subjects:
  - kind: ServiceAccount
    name: task-agent-sa
roleRef:
  kind: Role
  name: task-agent-role
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: backend-api-role
  namespace: task-manager
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["db-credentials"]
    verbs: ["get"]
---
# CI/CD deployer with scoped access
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-deployer-role
  namespace: task-manager
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets"]
    verbs: ["get", "list", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "create", "update", "patch"]
```

### Prometheus Metrics ClusterRole

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus-metrics-reader
rules:
  - nonResourceURLs: ["/metrics"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["pods", "nodes", "endpoints"]
    verbs: ["get", "list", "watch"]
```

---

## 9. Inter-Service Communication

### Communication Flows

**Synchronous (HTTP):**
- UI → Backend API: REST/GraphQL over ClusterIP (`task-manager-api:8080`)
- Backend API → PostgreSQL: TCP over Headless service (`postgresql-headless:5432`)
- Backend API → Redis: TCP over ClusterIP (`redis:6379`)
- Task Agent → PostgreSQL: TCP for task storage
- Task Agent → Redis: TCP for caching LLM responses

**Asynchronous (RabbitMQ):**
- Backend API → RabbitMQ: Publishes task processing requests
- Task Agent → RabbitMQ: Consumes tasks from `task-processing` queue
- Backend API → RabbitMQ: Publishes notification events
- Notification Service → RabbitMQ: Consumes notification events
- Notification Service → External: SMTP (email), Twilio API (SMS), FCM (push)

### NetworkPolicies

**Default deny-all (applied to both namespaces):**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: task-manager  # Also apply to task-manager-data
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

**Allow DNS resolution (both namespaces):**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: task-manager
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

### Allow Matrix

| Source | Destination | Port | Protocol |
|--------|-------------|------|----------|
| UI | Backend API | 8080 | HTTP |
| Backend API | PostgreSQL | 5432 | TCP |
| Backend API | Redis | 6379 | TCP |
| Backend API | RabbitMQ | 5672 | AMQP |
| Task Agent | PostgreSQL | 5432 | TCP |
| Task Agent | Redis | 6379 | TCP |
| Task Agent | RabbitMQ | 5672 | AMQP |
| Notification Service | RabbitMQ | 5672 | AMQP |
| Notification Service | External | 443/587 | HTTPS/SMTP |

---

## 10. HPA & Health Checks

### Horizontal Pod Autoscaler

| Component | Min | Max | Target Metric | Value |
|-----------|-----|-----|---------------|-------|
| UI Interface | 2 | 5 | CPU Utilization | 70% |
| Backend APIs | 3 | 8 | CPU Utilization | 60% |
| Backend APIs | 3 | 8 | Custom: requests-per-second | 500/pod |
| Notification Service | 2 | 4 | CPU Utilization | 70% |

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-api-hpa
  namespace: task-manager
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: task-manager-api
  minReplicas: 3
  maxReplicas: 8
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
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "500"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

### Health Probes

| Component | Liveness | Readiness | Startup |
|-----------|----------|-----------|---------|
| UI Interface | HTTP GET /health :3000 | HTTP GET /ready :3000 | — |
| Backend APIs | HTTP GET /api/health :8080 | HTTP GET /api/ready :8080 | HTTP GET /api/health, 30s delay |
| Task Agent | HTTP GET /health :8081 | HTTP GET /health :8081 | HTTP GET /health, 15s delay |
| Notification Service | HTTP GET /health :8082 | HTTP GET /ready :8082 | — |
| PostgreSQL | exec: pg_isready -U postgres | exec: pg_isready -U postgres | 10s delay, 30 attempts |
| Redis | exec: redis-cli ping | exec: redis-cli ping | — |
| RabbitMQ | HTTP GET /api/health/checks/alarms :15672 | HTTP GET /api/health/checks/alarms :15672 | 15s delay, 20 attempts |

```yaml
# Example: Backend API probes
livenessProbe:
  httpGet:
    path: /api/health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 15
  failureThreshold: 3
  timeoutSeconds: 5
readinessProbe:
  httpGet:
    path: /api/ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 2
  timeoutSeconds: 3
startupProbe:
  httpGet:
    path: /api/health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 5
  failureThreshold: 12
```
