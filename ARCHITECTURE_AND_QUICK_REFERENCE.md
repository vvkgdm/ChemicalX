# Architecture & Quick Reference Guide

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          GitHub (External)                              │
│  ┌──────────────────────────────────┬──────────────────────────────────┐│
│  │ microservices-demo (source code)  │ ProjectXHelm (Helm charts)      ││
│  │ - 11 services + loadgen          │ - values-dit/uat/prod.yaml      ││
│  │ - CI workflow (build & push)     │ - istio templates               ││
│  │ - Triggers ArgoCD                │ - argocd/applications/          ││
│  └──────────────────────────────────┴──────────────────────────────────┘│
│                                      │                                   │
│                                      ▼                                   │
│                          ┌──────────────────────┐                        │
│                          │ GitHub Container    │                        │
│                          │ Registry (GHCR)     │                        │
│                          │ or GCR              │                        │
│                          └──────────────────────┘                        │
└────────┬─────────────────────────────────────────────────────────────────┘
         │
         │ Push image tags + update values-*.yaml
         │
         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    GCP GKE Cluster (2 CPU, 8GB RAM / node)              │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      ArgoCD Namespace                           │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ ArgoCD Server (watches GitHub repos)                   │   │   │
│  │  │ - Detects changes in ProjectXHelm                      │   │   │
│  │  │ - Manages Application CRDs                             │   │   │
│  │  │ - Triggers sync when values change                     │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                   Istio System Namespace                        │   │
│  │  ┌─────────────────┬─────────────────┬─────────────────────┐   │   │
│  │  │ istiod          │ ingress-gateway │ egress-gateway      │   │   │
│  │  │ (control plane) │ (entry point)   │ (exit traffic)      │   │   │
│  │  └─────────────────┴─────────────────┴─────────────────────┘   │   │
│  │                    mTLS + traffic policy enforcement           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                   Microservices Namespace                       │   │
│  │  ┌──────────┬──────────┬──────────┬──────────┬──────────────┐  │   │
│  │  │ frontend │ cartserv │ checkout │ payment  │ ... (others) │  │   │
│  │  ├─ pod     ├─ pod     ├─ pod     ├─ pod     ├─ pod         │  │   │
│  │  ├─ Envoy   ├─ Envoy   ├─ Envoy   ├─ Envoy   ├─ Envoy       │  │   │
│  │  │ sidecar  │ sidecar  │ sidecar  │ sidecar  │ sidecar      │  │   │
│  │  │          │          │          │          │              │  │   │
│  │  │ OTEL:    │ OTEL:    │ OTEL:    │ OTEL:    │ OTEL: ...   │  │   │
│  │  │ /4317    │ /4317    │ /4317    │ /4317    │ /4317       │  │   │
│  │  │ (traces) │ (traces) │ (traces) │ (traces) │ (traces)    │  │   │
│  │  └──────────┴──────────┴──────────┴──────────┴──────────────┘  │   │
│  │                    gRPC inter-pod communication                 │   │
│  │                    (all encrypted via mTLS)                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                   Monitoring Namespace                          │   │
│  │  ┌──────────┬──────────┬──────────┬──────────────────────────┐  │   │
│  │  │Prometheus│ Grafana  │ Loki     │ OTEL Collector          │  │   │
│  │  │ (metrics)│(visual)  │(logs)    │ (aggregates traces)     │  │   │
│  │  │ 9090     │ 3000     │ 3100     │ 4317 (receive)          │  │   │
│  │  │          │          │          │ 9090 (prometheus export)│  │   │
│  │  └──────────┴──────────┴──────────┴──────────────────────────┘  │   │
│  │                                                                  │   │
│  │  Prometheus scrapes:                                            │   │
│  │  ├─ Kubelet metrics (nodes, pods, containers)                  │   │
│  │  ├─ Istio proxies metrics (traffic matrix)                     │   │
│  │  ├─ KEDA metrics (runner queue, scaler status)                 │   │
│  │  ├─ App endpoints (if exposed)                                 │   │
│  │  └─ OTEL Collector (OTEL instrumentation)                      │   │
│  │                                                                  │   │
│  │  Loki consumes:                                                 │   │
│  │  ├─ Promtail scrapes /var/log/containers/ on each node         │   │
│  │  └─ Adds labels: pod, namespace, container_name               │   │
│  │                                                                  │   │
│  │  Grafana integrates:                                            │   │
│  │  ├─ Prometheus datasource (metrics + OTEL metrics)             │   │
│  │  ├─ Loki datasource (log search & visualization)               │   │
│  │  ├─ Tempo/Jaeger (traces from OTEL)                            │   │
│  │  └─ Custom dashboards (app, istio, infra, keda)                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                   KEDA & External Secrets                       │   │
│  │  ┌──────────────────────┬──────────────────────────────────┐   │   │
│  │  │ KEDA Operators       │ External Secrets Operator        │   │   │
│  │  │ - Monitor GitHub API │ - Sync Doppler → K8s secrets    │   │   │
│  │  │ - Scale gh-runners   │ - GITHUB_PAT, DB creds, etc.   │   │   │
│  │  └──────────────────────┴──────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└──────────────────────────┬───────────────────────────────────────────────┘
                           │
                           │ Pull secrets & watch queue
                           │
                           ▼
            ┌──────────────────────────┐
            │      Doppler (SaaS)      │
            │ - GITHUB_PAT             │
            │ - Database credentials   │
            │ - API keys               │
            │ - Service secrets        │
            └──────────────────────────┘
                           ▲
                           │
                 ┌─────────┴─────────┐
                 │                   │
            GitHub             CI/CD Ops
```

---

## Data Flow: Code Commit to Deployed Service

```
1. Developer commits code
   microservices-demo/src/frontend/app.py
                    │
                    ▼
2. GitHub Actions triggered
   .github/workflows/ci.yaml
   ├─ Build Docker image
   ├─ Run tests
   ├─ Push to GCR: gcr.io/project/frontend:abc123
                    │
                    ▼
3. CI workflow updates ProjectXHelm
   ProjectXHelm/frontend/values-dit.yaml
   image:
     tag: abc123  (← updated by CI)
                    │
                    ▼
4. Git push to ProjectXHelm
   Commit: "ci: update frontend image to abc123"
                    │
                    ▼
5. ArgoCD detects repo change (every 3 min or via webhook)
   ArgoCD Application: microservices-demo
   Triggers sync operation
                    │
                    ▼
6. Helm renders charts with new values
   helm template frontend -f values-dit.yaml
   → deployment.yaml with image: gcr.io/project/frontend:abc123
                    │
                    ▼
7. kubectl apply against cluster
   New Deployment created
   Old pods terminated (rolling update)
   New pod: frontend-abc123... starts
                    │
                    ▼
8. Kubernetes scheduler places pod
   Istio sidecar injected automatically
   OTEL env vars set
   Pod initializes
                    │
                    ▼
9. Metrics/Logs/Traces appear in observability stack
   Prometheus scrapes pod metrics
   Promtail captures logs
   OTEL exports traces to Collector
                    │
                    ▼
10. Grafana dashboards update in real-time
    Shows: new pod, request rate, latency, errors
```

---

## Observability Integration Points

### Metrics Flow
```
App Pod (frontend)
  ├─ Envoy sidecar (generates mesh metrics)
  │  └─ :15000/stats/prometheus (Istio metrics)
  │
  ├─ App process (prometheus /metrics endpoint, if exposed)
  │  └─ :8080/metrics
  │
  └─ OTEL SDK (if instrumented)
     └─ Exports to OTEL Collector:4317

         ↓↓↓

OTEL Collector
  ├─ Receives metrics from all pods
  ├─ Aggregates & exports to Prometheus:9090
  │
  └─ Prometheus scrape job
     ├─ http://otel-collector:8888/metrics (OTEL metrics)
     ├─ http://istio-proxy:15000/stats (Istio mesh metrics)
     └─ http://kubelet:10250/metrics (node metrics)

         ↓↓↓

Prometheus TSDB (time-series database)
  └─ Storage: /prometheus/data (retained 7-14 days)

         ↓↓↓

Grafana Dashboards
  └─ Query: rate(http_requests_total[5m])
```

### Logs Flow
```
App Pod (frontend)
  └─ Container stdout/stderr
     └─ Written to /var/log/containers/frontend-*.log (on node disk)

Node
  └─ DaemonSet: Promtail
     └─ Watches /var/log/containers/
        Adds labels: pod, namespace, container_name
        Sends to Loki:3100

         ↓↓↓

Loki (log aggregation database)
  └─ Stores logs indexed by labels
     Retention: 14 days
     Query: {app="frontend"} |= "error"

         ↓↓↓

Grafana Loki Datasource
  └─ LogQL queries: {namespace="microservices"}
     Shows live logs, search, stats
```

### Traces Flow
```
App Pod (frontend) with OTEL instrumentation
  ├─ Receives HTTP request from Istio ingress gateway
  ├─ Creates span: name="GET /home", trace_id=abc123
  ├─ Calls cartservice via gRPC
  │  └─ Propagates trace_id (W3C Trace Context header)
  │
  └─ Exports span + logs to OTEL Collector

         ↓↓↓

OTEL Collector (receivers: otlp)
  ├─ Receives spans from all services
  ├─ Batch processor (combines spans)
  │
  └─ Exports to Jaeger/Tempo backend:4317

         ↓↓↓

Jaeger (or Tempo) - Trace Backend
  └─ Stores distributed traces
     Allows searching by trace_id, service name, span duration
     Retention: 72 hours (configurable)

         ↓↓↓

Grafana Tempo/Jaeger Datasource
  └─ View trace waterfall: frontend → cartservice → database
     Shows latencies, errors, span hierarchy
     Can correlate with metrics/logs via trace_id
```

### Correlation: Trace ↔ Logs ↔ Metrics
```
Grafana Dashboard shows: High latency spike
  │
  ├─ Metrics tab: Latency graph shows spike at 14:05:30
  │  │
  │  └─ Click spike → View traces during that time range
  │     │
  │     └─ Select trace: trace_id = "abc123def456"
  │        │
  │        └─ View trace waterfall in Tempo/Jaeger
  │           frontend (50ms) → cartservice (45ms) → redis (40ms)
  │           │
  │           └─ Identify: cartservice spent 45ms (slow)
  │              │
  │              └─ Click cartservice span → View logs for that span
  │                 │
  │                 └─ Logs tab: trace_id="abc123def456"
  │                    Shows: "SELECT * FROM cart WHERE user_id=123 (took 40ms)"
  │                    │
  │                    └─ Root cause: Slow DB query on cartservice
  │                       Action: Add index or optimize query
```

---

## Quick Reference: Common Commands

### ArgoCD
```bash
# Get application status
argocd app get microservices-demo

# Sync application
argocd app sync microservices-demo --wait

# View application history
argocd app history microservices-demo

# Rollback to previous version
argocd app rollback microservices-demo 1

# Watch application
argocd app watch microservices-demo

# Logs from sync operation
argocd app logs microservices-demo
```

### Kubernetes
```bash
# Get all pods with image info
kubectl get pods -n microservices -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# Port forward to service
kubectl port-forward svc/frontend 8080:80 -n microservices

# View pod details
kubectl describe pod -n microservices frontend-xxx

# Check pod logs
kubectl logs -n microservices frontend-xxx -c frontend

# Check sidecar logs
kubectl logs -n microservices frontend-xxx -c istio-proxy

# Execute command in pod
kubectl exec -it -n microservices frontend-xxx -- /bin/sh

# Get resource usage
kubectl top pods -n microservices
kubectl top nodes
```

### Monitoring
```bash
# Prometheus
# UI: http://localhost:9090 (after port-forward)
kubectl port-forward -n monitoring svc/prometheus 9090:9090

# Query example: Request rate per second
rate(http_requests_total[5m])

# Grafana
# UI: http://localhost:3000 (after port-forward)
kubectl port-forward -n monitoring svc/grafana 3000:3000

# Loki
# Query: {app="frontend"}
# Filters: {app="frontend"} |= "error"

# Jaeger / Tempo
# UI: http://localhost:16686 (Jaeger)
kubectl port-forward -n monitoring svc/jaeger 16686:16686
```

### Istio
```bash
# Analyze configuration
istioctl analyze

# Check mTLS status
istioctl authn tls-check

# View traffic
istioctl dashboard kiali

# Check virtual services
kubectl get vs -n microservices

# Check destination rules
kubectl get dr -n microservices

# Check authorization policies
kubectl get authorizationpolicy -n microservices
```

### Debugging Traces
```bash
# OTEL Collector status
kubectl logs -n monitoring -l app=otel-collector

# Check OTEL env vars in pod
kubectl exec -it -n microservices <pod> -- env | grep OTEL

# Test OTEL endpoint
kubectl exec -it -n microservices <pod> -- curl http://otel-collector:4317

# View Jaeger traces (port-forward first)
http://localhost:16686 → Search by service name or trace ID
```

---

## Environment Variables Summary

### Injected by Kubernetes
```bash
<SERVICE>_SERVICE_HOST=<pod-ip>
<SERVICE>_SERVICE_PORT=<port>
```

### Injected by Istio (sidecar)
```bash
ISTIO_METAJSON=<proxy-config>
```

### Injected by External Secrets Operator
```bash
GITHUB_PAT=<from-doppler>  # For gh-runner pod
```

### Injected by ProjectXHelm (via values.yaml)
```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_SERVICE_NAME=<service-name>
OTEL_TRACES_EXPORTER=otlp
LOG_LEVEL=debug  # App-specific
DATABASE_URL=postgres://...  # App-specific
```

---

## Cluster Resource Budget

### Requested Resources (Production)
```
ArgoCD:              500m CPU, 512Mi memory
Istio control:       500m CPU, 1Gi memory
Istio sidecars (11): 550m CPU, 1.1Gi memory
Prometheus stack:    500m CPU, 1Gi memory
Loki + Promtail:     250m CPU, 612Mi memory
OTEL Collector:      200m CPU, 256Mi memory
Microservices (11):  1.1 cores, 1.4Gi memory
─────────────────────────────────────────────
TOTAL:              ~3.5 cores, 5.5Gi memory
```

### Available (2 nodes × 2 CPU / 8GB)
```
Allocatable:         ~3 cores, 14Gi memory per node
After system pods:   ~2.8 cores, 13Gi memory per node
─────────────────────────────────────────────
Safe usage:          < 60% = ~1.7 cores, 7.8Gi per node
```

**Status**: Tight but feasible. Monitor closely.

---

## Troubleshooting Matrix

| Symptom | Likely Cause | Debug Command |
|---------|--------------|---------------|
| Pod pending | Resource constraints | `kubectl describe pod` |
| Pod CrashLoop | Image pull failed | `kubectl logs <pod>` |
| Traces not appearing | OTEL endpoint unreachable | `kubectl exec <pod> -- curl http://otel-collector:4317` |
| High latency | Overloaded node | `kubectl top nodes` |
| Logs not in Loki | Promtail not scraping | `kubectl logs -n monitoring -l app=promtail` |
| ArgoCD not syncing | Repo auth failed | `argocd app get <app> --refresh` |
| mTLS errors | Sidecar not injected | `kubectl get pod <pod> -o yaml \| grep istio` |
| Service unreachable | NetworkPolicy blocking | `kubectl get networkpolicy -A` |

---

## Learning Sequence

1. **Week 1**: ArgoCD setup → learn GitOps, Application CRDs
2. **Week 2**: Istio → learn service mesh, mTLS, traffic management
3. **Week 3**: Prometheus + Grafana → learn metrics, dashboarding
4. **Week 4**: Loki → learn log aggregation, LogQL
5. **Week 5**: OTEL → learn distributed tracing, instrumentation
6. **Week 6**: Integration & security hardening
7. **Week 7**: Optional - Artifact repository setup

---

## Resources & Documentation

- **ArgoCD**: https://argoproj.github.io/argo-cd/
- **Istio**: https://istio.io/latest/docs/
- **Prometheus**: https://prometheus.io/docs/
- **Grafana**: https://grafana.com/docs/grafana/
- **Loki**: https://grafana.com/docs/loki/
- **OpenTelemetry**: https://opentelemetry.io/docs/
- **Helm**: https://helm.sh/docs/
- **Kubernetes**: https://kubernetes.io/docs/

