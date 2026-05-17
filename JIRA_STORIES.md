# JIRA Stories: GitOps + Observability Learning Project

## Project Context
- **App**: microservices-demo (11 microservices + load generator)
- **Helm Repo**: ProjectXHelm (individual charts per service + environment values)
- **Target**: GCP GKE Cluster (2 CPU, 8GB RAM per node)
- **Secrets**: Doppler via External Secrets Operator
- **CI**: GitHub Actions with KEDA ephemeral runners
- **Learning Goals**: ArgoCD, Istio, Grafana, Loki, OTEL, Free artifact repo

---

## EPIC-1: ArgoCD GitOps Foundation

### STORY-1.1: Install & Configure ArgoCD
**Type**: Task  
**Story Points**: 5  
**Priority**: P0  

**Description**:
Install and configure ArgoCD on the GKE cluster as the GitOps engine for deploying all application and platform resources.

**Acceptance Criteria**:
- [ ] ArgoCD installed in `argocd` namespace via Helm
- [ ] ArgoCD server UI accessible (port-forward or ingress)
- [ ] Default credentials changed and documented
- [ ] Repository connection established to `ProjectXHelm` GitHub repo
- [ ] Repository connection established to `microservices-demo` repo (for reference)
- [ ] Verification: `kubectl get pods -n argocd` shows all pods running

**Implementation Steps**:
```bash
# 1. Create namespace
kubectl create namespace argocd

# 2. Install ArgoCD via Helm
helm repo add argocd https://argoproj.github.io/argo-helm
helm install argocd argocd/argo-cd -n argocd \
  --set server.service.type=LoadBalancer \
  --set configs.secret.argocdServerAdminPassword=<change-me>

# 3. Add repository credentials
argocd repo add https://github.com/<your-org>/ProjectXHelm --username <user> --password <token>
```

**Related Issues**:
- Configure RBAC for ArgoCD service accounts
- Document ArgoCD admin access & reset procedures

---

### STORY-1.2: Create ArgoCD Applications for Core Stack
**Type**: Task  
**Story Points**: 8  
**Priority**: P0  

**Description**:
Create ArgoCD `Application` CRDs to deploy the platform infrastructure stack (Istio, KEDA, External Secrets, etc.).

**Acceptance Criteria**:
- [ ] ArgoCD App: `external-secrets-app` → deploy external-secrets operator
- [ ] ArgoCD App: `keda-app` → deploy KEDA operator
- [ ] ArgoCD App: `doppler-operator-app` → deploy Doppler operator (if needed)
- [ ] All core stack resources deployed and healthy
- [ ] Apps are in "Synced" state in ArgoCD UI
- [ ] Verification: All operators running in their respective namespaces

**Implementation Steps**:
Create `argocd-apps/` folder in ProjectXHelm or separate repo with:
```yaml
# argocd-apps/external-secrets-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: external-secrets
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://charts.external-secrets.io
    chart: external-secrets
    targetRevision: 2.4.1
  destination:
    server: https://kubernetes.default.svc
    namespace: external-secrets
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Related Issues**:
- Standardize Application manifests structure
- Add monitoring/alerts for Application sync failures

---

### STORY-1.3: Deploy microservices-demo via ArgoCD (Helm source)
**Type**: Task  
**Story Points**: 13  
**Priority**: P0  

**Description**:
Create ArgoCD Applications to deploy the microservices-demo application using Helm charts from ProjectXHelm as the source.

**Acceptance Criteria**:
- [ ] ArgoCD App created for each microservice (or composite app for all)
- [ ] Helm charts sourced from ProjectXHelm GitHub repo
- [ ] Environment-specific values selected (DIT/UAT/PROD)
- [ ] All 11 microservices deployed and healthy
- [ ] Load generator running and generating traffic
- [ ] Image tags pulled from CI pipeline (GitHub Actions)
- [ ] Verification: `kubectl get pods -n default` shows all services running

**Implementation Steps**:
```yaml
# argocd-apps/microservices-demo-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservices-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<your-org>/ProjectXHelm
    path: ./frontend  # or use Helm plugin for multiple charts
    targetRevision: main
    helm:
      releaseName: microservices-demo
      values: |
        environment: dit
        imageTag: <auto-updated-by-CI>
  destination:
    server: https://kubernetes.default.svc
    namespace: microservices
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

**Related Issues**:
- Integrate CI pipeline to update image tags in ArgoCD
- Create namespace strategy (single vs per-service)

---

## EPIC-2: Istio Service Mesh Integration

### STORY-2.1: Install Istio on GKE Cluster
**Type**: Task  
**Story Points**: 8  
**Priority**: P1  

**Description**:
Install and configure Istio (or Google Anthos Service Mesh) as the service mesh for traffic management, security, and observability.

**Acceptance Criteria**:
- [ ] Istio installed via `istioctl` (1.18+) or ASM
- [ ] Istio deployed in `istio-system` namespace
- [ ] Sidecar injection enabled for default namespace
- [ ] Istio control plane healthy (istiod, ingress gateway pods running)
- [ ] Verification: `kubectl get pods -n istio-system` shows all components

**Implementation Steps**:
```bash
# Option A: Open source Istio
istioctl install --set profile=production -y

# Option B: Google Anthos Service Mesh (recommended for GKE)
gcloud container fleet mesh enable
gcloud container fleet mesh update --management automatic

# Enable sidecar injection
kubectl label namespace default istio-injection=enabled
```

**Related Issues**:
- Choose between OSS Istio vs Anthos Service Mesh
- Plan mTLS enforcement strategy

---

### STORY-2.2: Configure Istio Gateway & VirtualServices for microservices-demo
**Type**: Task  
**Story Points**: 13  
**Priority**: P1  

**Description**:
Configure Istio Gateway and VirtualServices to replace external load balancers and manage traffic routing for all microservices.

**Acceptance Criteria**:
- [ ] Istio Gateway created and listening on port 80/443
- [ ] VirtualService created for frontend service
- [ ] VirtualServices created for backend services (routing from frontend)
- [ ] Traffic flows through Istio ingress gateway
- [ ] mTLS enabled between services (STRICT mode)
- [ ] Istio AuthorizationPolicy enforcing default-deny + allow rules
- [ ] Verification: curl through Istio gateway returns 200

**Implementation Steps**:
```yaml
# istio-manifests/frontend-gateway.yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: microservices-gateway
  namespace: default
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*.example.com"
    - "localhost"
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: frontend
  namespace: default
spec:
  hosts:
  - "*.example.com"
  - "localhost"
  gateways:
  - microservices-gateway
  http:
  - route:
    - destination:
        host: frontend
        port:
          number: 80
```

**Related Issues**:
- Add Istio NetworkPolicy for egress control
- Plan traffic splitting for canary deployments

---

### STORY-2.3: Add Istio Config to ProjectXHelm Charts
**Type**: Task  
**Story Points**: 8  
**Priority**: P1  

**Description**:
Update Helm charts in ProjectXHelm to include Istio resources (VirtualServices, DestinationRules, AuthorizationPolicies) as templated options.

**Acceptance Criteria**:
- [ ] Each service Helm chart includes optional Istio VirtualService template
- [ ] Helm values allow enabling/disabling Istio features per environment
- [ ] DestinationRules for load balancing (round-robin, consistent-hash)
- [ ] AuthorizationPolicy templates for RBAC
- [ ] Charts validated: `helm template <chart> | kubectl apply -f - --dry-run`
- [ ] Documentation updated with Istio config examples

**Implementation Steps**:
Add to `ProjectXHelm/frontend/templates/istio-resources.yaml`:
```yaml
{{- if .Values.istio.enabled }}
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: {{ .Values.frontend.name }}
spec:
  hosts:
  - {{ .Values.frontend.name }}
  http:
  - route:
    - destination:
        host: {{ .Values.frontend.name }}
        port:
          number: 80
{{- end }}
```

Update `ProjectXHelm/*/values-*.yaml`:
```yaml
istio:
  enabled: true
  mtls: STRICT
```

**Related Issues**:
- Test Helm rendering with `helm template`
- Validate Istio resources with `istioctl analyze`

---

## EPIC-3: Observability Stack (Grafana + Loki + OTEL)

### STORY-3.1: Deploy Prometheus & Grafana for Metrics
**Type**: Task  
**Story Points**: 13  
**Priority**: P1  

**Description**:
Deploy Prometheus for metrics collection and Grafana for visualization of application and infrastructure metrics.

**Acceptance Criteria**:
- [ ] Prometheus installed in `monitoring` namespace via Helm
- [ ] Grafana installed in `monitoring` namespace via Helm
- [ ] ServiceMonitor CRDs configured for scraping app metrics
- [ ] Grafana datasource connected to Prometheus
- [ ] Pre-built dashboards imported:
  - Kubernetes cluster monitoring
  - Istio mesh observability
  - Application SLO/SLI tracking
- [ ] Grafana UI accessible and showing live metrics
- [ ] Verification: Prometheus targets scraping successfully

**Implementation Steps**:
```bash
# Add kube-prometheus-stack Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install Prometheus stack
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f prometheus-values.yaml
```

Create ArgoCD App for observability:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: observability-stack
  namespace: argocd
spec:
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: 55.0.0
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Related Issues**:
- Configure Prometheus retention & storage
- Set up alerting rules for critical metrics

---

### STORY-3.2: Deploy Loki for Log Aggregation
**Type**: Task  
**Story Points**: 13  
**Priority**: P2  

**Description**:
Deploy Loki stack (Loki + Promtail + Grafana Loki datasource) to aggregate logs from all pods and services.

**Acceptance Criteria**:
- [ ] Loki installed in `monitoring` namespace via Helm
- [ ] Promtail DaemonSet scraping logs from all pods
- [ ] Grafana datasource connected to Loki
- [ ] LogQL queries working in Grafana
- [ ] Log labels configured for filtering (app, namespace, pod, service)
- [ ] Logs visible for all microservices
- [ ] Verification: Query `{app="frontend"}` returns logs

**Implementation Steps**:
```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  -n monitoring \
  --set promtail.enabled=true \
  --set fluent-bit.enabled=false
```

**Related Issues**:
- Configure Loki retention & storage backend (S3, GCS, local)
- Add log aggregation dashboards in Grafana

---

### STORY-3.3: Deploy OpenTelemetry Collector & Configure App Tracing
**Type**: Task  
**Story Points**: 21  
**Priority**: P1  

**Description**:
Deploy OpenTelemetry Collector to aggregate traces, metrics, and logs from all microservices; configure app services to export telemetry data.

**Acceptance Criteria**:
- [ ] OTEL Collector deployed in `monitoring` namespace
- [ ] OTEL Collector exporters configured for Prometheus, Loki, Jaeger/Tempo
- [ ] Microservices instrumented with OTEL SDKs (already partially done in microservices-demo)
- [ ] Traces visible in Jaeger/Tempo UI
- [ ] Metrics exported to Prometheus with OTEL instrumentation
- [ ] Service-to-service call tracing working
- [ ] Verify: Traces show full request path (frontend → checkout → payment → etc.)

**Implementation Steps**:

1. Deploy OTEL Collector:
```yaml
# opentelemetry-collector-helm values
config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318
  processors:
    batch: {}
  exporters:
    prometheus:
      endpoint: "0.0.0.0:8888"
    otlp:
      endpoint: tempo:4317
  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [batch]
        exporters: [otlp]
      metrics:
        receivers: [otlp]
        exporters: [prometheus]
```

2. Update ProjectXHelm charts to pass OTEL env vars:
```yaml
# ProjectXHelm/*/templates/*.yaml
env:
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: "http://otel-collector:4317"
- name: OTEL_SERVICE_NAME
  value: "{{ .Values.serviceName }}"
```

3. Verify traces:
```bash
kubectl logs -n monitoring -l app=otel-collector -f
# Should see incoming spans
```

**Related Issues**:
- Choose trace backend: Jaeger vs Tempo vs Cloud Trace
- Configure sampling strategy for high-volume traces
- Document OTEL instrumentation patterns

---

### STORY-3.4: Create Observability Dashboards & Alerts
**Type**: Task  
**Story Points**: 13  
**Priority**: P2  

**Description**:
Create Grafana dashboards for application health, SLOs, and infrastructure; configure alerting rules for critical issues.

**Acceptance Criteria**:
- [ ] Dashboard: "Microservices Overview" showing all services status
- [ ] Dashboard: "Istio Service Mesh" showing traffic, latency, error rates
- [ ] Dashboard: "Application Performance" with request rates, latencies, errors
- [ ] Dashboard: "Infrastructure" with node CPU/memory, pod counts
- [ ] Alert Rule: High error rate (>1%) for any service
- [ ] Alert Rule: High latency (p99 > 500ms) for critical paths
- [ ] Alert Rule: Pod restart frequency > 5 in 1 hour
- [ ] Alerts routed to Slack/Email/PagerDuty (configurable)
- [ ] Verification: Test alert firing on mock high latency

**Implementation Steps**:
Use Grafana provisioning to auto-import dashboards:
```yaml
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
dashboardProviders:
  dashboardproviders.yaml:
    apiVersion: 1
    providers:
    - name: 'dashboards'
      orgId: 1
      folder: ''
      type: file
      disableDeletion: false
      editable: true
      options:
        path: /var/lib/grafana/dashboards
```

**Related Issues**:
- Set SLO targets for each service
- Document runbook links in alerts

---

## EPIC-4: CI/CD GitOps Integration

### STORY-4.1: Integrate GitHub Actions CI with ArgoCD Image Updates
**Type**: Task  
**Story Points**: 13  
**Priority**: P1  

**Description**:
Connect GitHub Actions build pipeline to automatically update image tags in ProjectXHelm charts, triggering ArgoCD sync.

**Acceptance Criteria**:
- [ ] GitHub Actions workflow builds Docker images on every commit
- [ ] Images pushed to container registry (GCR/Artifact Registry)
- [ ] Workflow updates image tag in `values-*.yaml` files
- [ ] Git commit created for image tag update
- [ ] ArgoCD detects change and auto-syncs updated manifests
- [ ] New version deployed within 2 minutes of image push
- [ ] Verification: Commit message in ProjectXHelm shows new image tag

**Implementation Steps**:
Update `.github/workflows/ci-main.yaml`:
```yaml
- name: Update Helm values with new image tag
  run: |
    sed -i "s/imageTag:.*/imageTag: ${{ github.sha }}/g" ProjectXHelm/*/values-*.yaml

- name: Commit and push
  run: |
    git add ProjectXHelm/*/values-*.yaml
    git commit -m "ci: update image tags to ${{ github.sha }}"
    git push
```

ArgoCD will detect the change and sync automatically (if `automated.prune: true`).

**Related Issues**:
- Choose image tagging strategy (commit SHA, semantic versioning, date)
- Implement image promotion workflow (DIT → UAT → PROD)

---

### STORY-4.2: Set Up Image Update Automation with ArgoCD Image Updater
**Type**: Task  
**Story Points**: 8  
**Priority**: P1  

**Description**:
Deploy ArgoCD Image Updater to automatically discover and update image tags in Helm values based on container registry scanning.

**Acceptance Criteria**:
- [ ] ArgoCD Image Updater installed in `argocd` namespace
- [ ] Image updater configured to scan GCR/Artifact Registry
- [ ] Helm chart values updated automatically with latest image tags
- [ ] Images filtered by semver policy (e.g., minor version bumps only)
- [ ] Git commits created for automated updates
- [ ] Verification: New image automatically deployed after build

**Implementation Steps**:
```yaml
# argocd-apps/microservices-demo-app.yaml annotations
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: frontend=gcr.io/project/frontend
    argocd-image-updater.argoproj.io/frontend.update-strategy: semver
    argocd-image-updater.argoproj.io/write-back-method: git:secret:argocd/git-creds
```

**Related Issues**:
- Configure registry credentials for Image Updater
- Set retention policies for old images

---

## EPIC-5: Final Integration & Testing

### STORY-5.1: End-to-End Deployment Test
**Type**: Task  
**Story Points**: 13  
**Priority**: P0  

**Description**:
Execute end-to-end test of the entire pipeline: code → build → push → ArgoCD sync → deployed and healthy.

**Acceptance Criteria**:
- [ ] Make a code change in microservices-demo (e.g., update frontend color)
- [ ] GitHub Actions builds and pushes new image
- [ ] Image tag updated in ProjectXHelm
- [ ] ArgoCD detects change within 2 minutes
- [ ] New pod deployed and running
- [ ] Frontend UI shows the code change
- [ ] Metrics/traces flowing to observability stack
- [ ] Logs aggregated in Loki
- [ ] No manual intervention required

**Implementation Steps**:
```bash
# 1. Change source code
cd microservices-demo/src/frontend
echo "# Updated" >> main.py
git add .
git commit -m "test: verify e2e flow"
git push

# 2. Watch GitHub Actions build
# 3. Watch ArgoCD sync
argocd app sync microservices-demo --wait

# 4. Verify deployment
kubectl get pods -n default
kubectl exec -it <frontend-pod> -- curl http://localhost:80

# 5. Check metrics in Grafana
# 6. Check logs in Loki
# 7. Check traces in Tempo/Jaeger
```

**Related Issues**:
- Document troubleshooting steps if E2E fails
- Create test harness for automated E2E validation

---

### STORY-5.2: Performance & Resource Validation
**Type**: Task  
**Story Points**: 8  
**Priority**: P1  

**Description**:
Validate that the microservices-demo deployment fits within cluster resource constraints (2 CPU, 8GB RAM per node) and meets performance baselines.

**Acceptance Criteria**:
- [ ] All pods scheduled (no pending due to resource constraints)
- [ ] Average node CPU utilization < 60%
- [ ] Average node memory utilization < 70%
- [ ] P99 request latency for frontend < 500ms
- [ ] Error rate < 0.5%
- [ ] Load generator successfully drives traffic to all services
- [ ] Istio sidecars overhead measured and acceptable
- [ ] Verification: `kubectl top nodes` and `kubectl top pods`

**Implementation Steps**:
```bash
# Monitor resource usage
kubectl top nodes
kubectl top pods -A

# Check pod resource requests/limits
kubectl describe pod -n default | grep -A 5 "Requests"

# Monitor latencies from Grafana dashboard
# Monitor error rates from metrics
```

**Related Issues**:
- Document resource optimization recommendations
- Plan for horizontal scaling if needed

---

### STORY-5.3: Security Validation & Hardening
**Type**: Task  
**Story Points**: 13  
**Priority**: P1  

**Description**:
Validate and implement security best practices: mTLS, AuthorizationPolicies, RBAC, secret rotation, network policies.

**Acceptance Criteria**:
- [ ] mTLS enforced (STRICT mode) between all services
- [ ] Istio AuthorizationPolicy: default-deny + explicit allow rules
- [ ] Kubernetes RBAC: least-privilege service accounts
- [ ] External Secrets: Doppler token rotated monthly
- [ ] Network Policies: restrict inter-pod communication
- [ ] Container images scanned for vulnerabilities
- [ ] Pod Security Standards enforced (restricted)
- [ ] Verification: `kubectl get authorizationpolicy -A` shows rules

**Implementation Steps**:
```yaml
# Istio default-deny + allow
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: default-deny
  namespace: default
spec:
  {}
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: default
spec:
  rules:
  - from:
    - source:
        principals:
        - cluster.local/ns/default/sa/frontend
    to:
    - operation:
        methods:
        - GET
        - POST
        ports:
        - "8080"
```

**Related Issues**:
- Implement Falco for runtime security monitoring
- Plan secret rotation automation

---

## EPIC-6: Free/Opensource Artifact Repository (OPTIONAL - Final Stage)

### STORY-6.1: Set Up Harbor as Free Artifact Repository
**Type**: Task  
**Story Points**: 13  
**Priority**: P3  

**Description**:
Deploy Harbor as a free, open-source artifact repository to store and scan container images, replacing reliance on public registries.

**Acceptance Criteria**:
- [ ] Harbor deployed on GKE or separate VM
- [ ] Harbor accessible at registry URL (e.g., harbor.example.com)
- [ ] Docker images pushed and stored in Harbor
- [ ] Vulnerability scanning enabled (Trivy)
- [ ] Image signing and verification configured
- [ ] Replication rules set up for backup
- [ ] GitHub Actions configured to push images to Harbor
- [ ] Verification: `docker push harbor.example.com/microservices/frontend`

**Implementation Steps**:
```bash
# Option A: Deploy on separate VM
# Download Harbor installer and run

# Option B: Deploy on Kubernetes
helm repo add harbor https://goharbor.github.io/harbor-helm
helm install harbor harbor/harbor \
  --namespace harbor \
  --create-namespace \
  -f harbor-values.yaml
```

**Related Issues**:
- Plan storage backend (local disk, S3, GCS)
- Configure backup & disaster recovery
- Document Harbor maintenance procedures

---

### STORY-6.2: Integrate Harbor with GitHub Actions & ArgoCD
**Type**: Task  
**Story Points**: 8  
**Priority**: P3  

**Description**:
Integrate Harbor registry with GitHub Actions and ArgoCD to use Harbor as the single source of truth for container images.

**Acceptance Criteria**:
- [ ] GitHub Actions authenticates to Harbor
- [ ] Images built and pushed to Harbor
- [ ] ArgoCD pulls images from Harbor
- [ ] Image pull secrets configured for all pods
- [ ] CI/CD pipeline end-to-end working with Harbor
- [ ] Verification: New build successfully uses Harbor images

**Implementation Steps**:
Update GitHub Actions:
```yaml
- name: Push image to Harbor
  run: |
    docker push harbor.example.com/microservices/frontend:${{ github.sha }}
```

Update ProjectXHelm values:
```yaml
image:
  registry: harbor.example.com
  repository: microservices/frontend
  tag: latest
imagePullSecrets:
- name: harbor-credentials
```

**Related Issues**:
- Document Harbor credential rotation
- Plan image retention policies

---

## Implementation Timeline

### Phase 1: Foundation (Weeks 1-2)
- STORY-1.1: ArgoCD Installation
- STORY-2.1: Istio Installation

### Phase 2: Core Integration (Weeks 3-4)
- STORY-1.2: ArgoCD core stack apps
- STORY-1.3: Deploy microservices-demo via ArgoCD
- STORY-2.2: Istio Gateway & VirtualServices
- STORY-2.3: Add Istio to Helm charts

### Phase 3: Observability (Weeks 5-6)
- STORY-3.1: Prometheus & Grafana
- STORY-3.2: Loki
- STORY-3.3: OTEL Collector

### Phase 4: Integration (Weeks 7-8)
- STORY-4.1: CI/CD GitOps integration
- STORY-4.2: Image Updater
- STORY-5.1: E2E testing
- STORY-5.2: Performance validation
- STORY-5.3: Security hardening

### Phase 5: Optional (Weeks 9-10)
- STORY-6.1: Harbor setup
- STORY-6.2: Harbor integration

---

## Resource Constraints & Considerations

**Cluster Specs**: 2 CPU, 8GB RAM per node

**Expected Resource Usage** (estimate):
- ArgoCD: 500m CPU, 512Mi memory
- Istio control plane: 500m CPU, 1Gi memory
- Istio sidecars (11 services × 2 sidecars): 2.2 cores, 2.2Gi memory
- Kube Prometheus stack: 500m CPU, 1Gi memory
- Loki: 200m CPU, 512Mi memory
- OTEL Collector: 200m CPU, 256Mi memory
- Microservices (11 services): ~2.2 cores, 2.2Gi memory
- **Total**: ~6.6 cores, 7.8Gi memory (tight fit)

**Recommendations**:
- Start with 2-3 nodes minimum
- Use horizontal pod autoscaling for load generator
- Consider vertical pod autoscaling for variable workloads
- Monitor resource usage closely

---

## Success Criteria

- ✅ ArgoCD manages 100% of deployments (declarative GitOps)
- ✅ Istio handles 100% of service-to-service traffic (with mTLS)
- ✅ Observability stack captures all traces, metrics, logs
- ✅ E2E pipeline automated: code → build → deploy < 5 minutes
- ✅ Zero security vulnerabilities at pod runtime (AuthPolicy + NSP)
- ✅ Cluster resource utilization < 75%
- ✅ All services in P99 latency < 500ms

---

## Documentation to Create

1. **ArgoCD User Guide**: How to deploy, sync, rollback applications
2. **Istio Configuration Guide**: Gateway, VirtualService, AuthPolicy examples
3. **Observability Playbook**: How to query metrics, logs, traces for debugging
4. **Runbooks**: Troubleshooting guides for common issues
5. **Architecture Diagram**: End-to-end flow with all components
6. **Troubleshooting Guide**: Common errors and solutions

