---
name: k8-planning
description: Generate comprehensive Kubernetes deployment plans for any application architecture. Use this skill whenever users mention Kubernetes, K8s, deployment planning, container orchestration, cluster design, namespace strategy, pod configuration, service mesh, StatefulSet design, Helm charts, or want to plan how to deploy any application to Kubernetes. Also use when users ask about scaling strategies, resource allocation for containers, cloud-native deployment patterns, or infrastructure planning for microservices, even if they don't explicitly say "Kubernetes."
---

# K8s Deployment Planning Skill

## Purpose

This skill generates structured Kubernetes deployment plans from application architecture descriptions. It produces comprehensive documentation covering all critical K8s concerns: workload types, service exposure, resource management, security, and observability. The output is a ready-to-review planning document that teams can use to implement their Kubernetes infrastructure.

## Workflow

1. **Gather Requirements**: Identify all application components, their roles (web server, API, database, cache, queue, etc.), statefulness requirements, and communication patterns (sync HTTP/gRPC, async messaging).
2. **Classify Components**: Determine the appropriate Kubernetes resource type for each component:
   - **Deployment** — Stateless services (APIs, frontends, workers)
   - **StatefulSet** — Databases, message brokers, caches with persistence
   - **DaemonSet** — Node-level agents (log shippers, monitoring, audit)
   - **Job/CronJob** — Batch processing, scheduled tasks, migrations
3. **Generate Structured Plan**: Produce a comprehensive markdown document covering all sections in the output template below.

## Output Template

Every generated plan must include these sections:

### 1. Architecture Overview
An ASCII diagram showing all components and their connections, plus a component inventory table (Component, Type, Replicas, Service Type, Storage).

### 2. Namespaces
Logical groupings with rationale. Common patterns: by concern (app/data/messaging), by security boundary (trusted/untrusted), by team ownership.

### 3. Deployments & StatefulSets
Per-component specifications: resource type, replica count, image placeholder, volume claims, container ports, update strategy.

### 4. Services
Service type selection (ClusterIP, Headless, LoadBalancer, NodePort) with port mappings for each component.

### 5. Resource Requests & Limits
CPU and memory requests/limits per component in table format. Include GPU resources when applicable.

### 6. ConfigMaps
Non-sensitive configuration per component: application settings, feature flags, connection URLs (non-secret).

### 7. Secrets & Expiry
Sensitive data management: secret inventory, rotation policies, External Secrets Operator integration, recommendation to mount as volumes (not env vars).

### 8. RBAC
ServiceAccounts per workload, Roles/RoleBindings scoped per namespace, least-privilege principle, CI/CD service account.

### 9. Inter-Service Communication
Synchronous vs asynchronous patterns, protocol choices (HTTP, gRPC, AMQP, NATS), NetworkPolicies with default-deny, service mesh considerations.

### 10. HPA & Health Checks
Autoscaling targets (CPU, custom metrics), liveness/readiness/startup probes per component with appropriate endpoints and thresholds.

## Decision Framework

### Deployment vs StatefulSet

| Use Deployment when... | Use StatefulSet when... |
|------------------------|------------------------|
| Service is stateless | Service needs persistent storage per pod |
| No need for stable network identity | Pods need stable DNS names (pod-0, pod-1) |
| Any pod can handle any request | Ordered startup/shutdown required |
| Rolling updates are fine | Data replication needs pod identity |
| **Examples:** APIs, web UIs, workers | **Examples:** PostgreSQL, Redis, RabbitMQ, NATS |

### Service Type Selection

| Type | Use When | Example |
|------|----------|---------|
| ClusterIP (default) | Internal-only service | Backend APIs, caches |
| Headless (clusterIP: None) | StatefulSets needing direct pod DNS | Databases, brokers with peer discovery |
| LoadBalancer | External-facing entry point | UI, API Gateway |
| NodePort | Development/testing only | Avoid in production |

### When to Recommend Service Mesh

Recommend Istio or Linkerd when:
- Multiple services need mutual TLS (mTLS)
- Complex traffic routing or canary deployments are required
- Distributed tracing is needed across services
- NetworkPolicies alone are insufficient for security requirements
- The application has 5+ inter-communicating services

### When to Use Headless Services

- StatefulSets that need direct pod-to-pod communication
- Databases with primary/replica topology (clients connect to specific pods)
- Message broker clusters with peer discovery (RabbitMQ, NATS clustering)

## Resource Sizing Guide

| Category | CPU Request | CPU Limit | Memory Request | Memory Limit | Examples |
|----------|------------|-----------|----------------|-------------|----------|
| Lightweight | 100m-250m | 250m-500m | 128Mi-256Mi | 256Mi-512Mi | Sidecars, log shippers, small proxies |
| Medium | 250m-500m | 500m-1000m | 256Mi-512Mi | 512Mi-1Gi | Web UIs, notification services, API gateways |
| Heavy | 500m-1000m | 1000m-2000m | 512Mi-1Gi | 1Gi-4Gi | Application APIs, databases, message brokers |
| GPU-Accelerated | 1000m-2000m | 2000m-4000m | 2Gi-8Gi | 4Gi-16Gi | ML inference, LLM agents (add nvidia.com/gpu) |

**Rules of thumb:**
- CPU limit = 2x CPU request (allows bursting)
- Memory limit = 2x memory request (except for JVM apps where request ≈ limit)
- Always set limits to prevent noisy-neighbor issues

## Security Checklist

Every plan must address these items:

- [ ] NetworkPolicies with default-deny in all namespaces
- [ ] Pod Security Standards applied per namespace (restricted for untrusted workloads)
- [ ] RBAC with per-workload ServiceAccounts (never use default SA)
- [ ] Secrets managed via External Secrets Operator (never plain K8s secrets in Git)
- [ ] Secret rotation policy defined (30-90 day cycles)
- [ ] Secrets mounted as volumes, not environment variables
- [ ] Resource limits set on all containers
- [ ] Read-only root filesystem where possible
- [ ] Non-root containers where possible
- [ ] Audit logging for security-sensitive operations

## Reference Files

- `references/k8s-best-practices.md` — Detailed best practices for each planning section
