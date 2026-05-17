# ProjectXHelm Updates Checklist

## Overview
This document outlines all changes needed to transform ProjectXHelm into a production-ready, ArgoCD-compatible Helm repository with full observability support.

---

## Phase 1: Foundation (Week 1)

### Directory Structure Setup
- [ ] Create `argocd/` directory at ProjectXHelm root
- [ ] Create `argocd/applications/` directory
- [ ] Create `argocd/appproject.yaml`
- [ ] Create `argocd/README.md`
- [ ] Create `observability/` directory for monitoring tools
- [ ] Create `docs/` directory for implementation guides

### Core Helm Chart Updates
For **each service** in ProjectXHelm (frontend, cartservice, etc.):

#### deployment.yaml Enhancements
- [ ] Add OTEL environment variables:
  ```yaml
  env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: {{ .Values.otel.endpoint | quote }}
  - name: OTEL_SERVICE_NAME
    value: {{ .Chart.Name }}
  - name: OTEL_TRACES_EXPORTER
    value: "otlp"
  ```
- [ ] Add resource requests/limits (template them):
  ```yaml
  resources:
    requests:
      cpu: {{ .Values.resources.requests.cpu }}
      memory: {{ .Values.resources.requests.memory }}
    limits:
      cpu: {{ .Values.resources.limits.cpu }}
      memory: {{ .Values.resources.limits.memory }}
  ```
- [ ] Add liveness/readiness probes
- [ ] Add pod labels for Prometheus scraping (optional):
  ```yaml
  labels:
    app: {{ .Chart.Name }}
    version: {{ .Chart.AppVersion }}
  ```

#### service.yaml Enhancements
- [ ] Ensure correct port configuration
- [ ] Add service labels for monitoring
- [ ] Document port purposes (main, metrics, debug, etc.)

#### values.yaml Template
- [ ] Create standardized `values.yaml` template structure:
  ```yaml
  # Image configuration
  image:
    registry: gcr.io
    repository: project/service-name
    tag: latest
    pullPolicy: IfNotPresent

  # Service configuration
  service:
    type: ClusterIP
    port: 8080
    annotations: {}

  # Resource constraints
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi

  # Replicas
  replicaCount: 2

  # Istio configuration
  istio:
    enabled: true
    mtls: STRICT
    authPolicy:
      enabled: true
      allowedSources: []  # Will be populated per-service

  # Network policies
  networkPolicy:
    enabled: true
    allowedFromPods: []

  # Pod disruption budgets
  podDisruptionBudget:
    enabled: true
    minAvailable: 1

  # OTEL configuration
  otel:
    enabled: true
    endpoint: "http://otel-collector:4317"
    samplingRate: 0.1

  # Health checks
  livenessProbe:
    enabled: true
    initialDelaySeconds: 10
    periodSeconds: 10

  readinessProbe:
    enabled: true
    initialDelaySeconds: 5
    periodSeconds: 5

  # Environment variables (app-specific)
  env: []

  # ConfigMap data
  configMap:
    data: {}
  ```

#### Environment-Specific Values Files
For each service, create 3 files:

- [ ] **values-dit.yaml** (Development):
  ```yaml
  replicaCount: 1
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi
  otel:
    samplingRate: 1.0  # Trace everything in dev
  ```

- [ ] **values-uat.yaml** (User Acceptance Testing):
  ```yaml
  replicaCount: 2
  resources:
    requests:
      cpu: 150m
      memory: 256Mi
    limits:
      cpu: 300m
      memory: 512Mi
  otel:
    samplingRate: 0.5  # 50% sampling in UAT
  ```

- [ ] **values-prod.yaml** (Production):
  ```yaml
  replicaCount: 3
  resources:
    requests:
      cpu: 200m
      memory: 512Mi
    limits:
      cpu: 500m
      memory: 1Gi
  otel:
    samplingRate: 0.1  # 10% sampling in prod
  podDisruptionBudget:
    minAvailable: 2  # Always keep 2 running
  ```

---

## Phase 2: Istio Integration (Week 2)

### For Each Service Helm Chart

#### Create templates/istio.yaml
```yaml
{{- if .Values.istio.enabled }}
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
  labels:
    app: {{ .Chart.Name }}
spec:
  hosts:
  - {{ .Chart.Name }}
  - {{ .Chart.Name }}.{{ .Release.Namespace }}
  - {{ .Chart.Name }}.{{ .Release.Namespace }}.svc.cluster.local
  http:
  - route:
    - destination:
        host: {{ .Chart.Name }}.{{ .Release.Namespace }}.svc.cluster.local
        port:
          number: {{ .Values.service.port }}
    timeout: 10s
    retries:
      attempts: 3
      perTryTimeout: 2s
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
  labels:
    app: {{ .Chart.Name }}
spec:
  host: {{ .Chart.Name }}.{{ .Release.Namespace }}.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    loadBalancer:
      simple: ROUND_ROBIN
    tls:
      mode: ISTIO_MUTUAL
  subsets:
  - name: v1
    labels:
      version: v1
{{- end }}
```

- [ ] For each service, customize the `authPolicy.allowedSources` in values-*.yaml based on which services call it

#### Create templates/authorizationpolicy.yaml
```yaml
{{- if and .Values.istio.enabled .Values.istio.authPolicy.enabled }}
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
spec:
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  action: ALLOW
  rules:
  {{- if .Values.istio.authPolicy.allowedSources }}
  {{- range .Values.istio.authPolicy.allowedSources }}
  - from:
    - source:
        principals:
        - cluster.local/ns/{{ $.Release.Namespace }}/sa/{{ . }}
    to:
    - operation:
        methods:
        - "*"
        ports:
        - "{{ $.Values.service.port }}"
  {{- end }}
  {{- else }}
  # No specific sources; allow all (be explicit in values if restrictive)
  - {}
  {{- end }}
{{- end }}
```

#### Create templates/networkpolicy.yaml
```yaml
{{- if .Values.networkPolicy.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
spec:
  podSelector:
    matchLabels:
      app: {{ .Chart.Name }}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # Allow from Istio ingress gateway
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          istio: ingressgateway
  # Allow from other allowed pods
  {{- range .Values.networkPolicy.allowedFromPods }}
  - from:
    - podSelector:
        matchLabels:
          {{- toYaml . | nindent 10 }}
  {{- end }}
  egress:
  # Allow to DNS
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
  # Allow to OTEL collector
  - to:
    - namespaceSelector:
        matchLabels:
          name: monitoring
      podSelector:
        matchLabels:
          app: otel-collector
    ports:
    - protocol: TCP
      port: 4317
  # Allow to other services
  - to:
    - namespaceSelector:
        matchLabels:
          name: {{ .Release.Namespace }}
{{- end }}
```

- [ ] Update values-*.yaml with `networkPolicy.allowedFromPods` for each service

---

## Phase 3: Shared Templates (Week 2)

### Create common_helm/templates/

#### servicemonitor.yaml
```yaml
{{- if .Values.prometheus.enabled }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
  labels:
    app: {{ .Chart.Name }}
    prometheus: kube-prometheus
spec:
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  endpoints:
  - port: metrics
    interval: {{ .Values.prometheus.scrapeInterval | default "30s" }}
    path: {{ .Values.prometheus.scrapePath | default "/metrics" }}
{{- end }}
```

#### poddisruptionbudget.yaml
```yaml
{{- if .Values.podDisruptionBudget.enabled }}
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
spec:
  minAvailable: {{ .Values.podDisruptionBudget.minAvailable }}
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
{{- end }}
```

#### configmap.yaml
```yaml
{{- if .Values.configMap.enabled }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Chart.Name }}-config
  namespace: {{ .Release.Namespace }}
data:
{{ toYaml .Values.configMap.data | indent 2 }}
{{- end }}
```

---

## Phase 4: ArgoCD Applications (Week 2)

### Create argocd/applications/microservices-app.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservices-demo
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io
spec:
  project: default

  source:
    repoURL: https://github.com/<your-org>/ProjectXHelm
    targetRevision: main
    path: ./

  destination:
    server: https://kubernetes.default.svc
    namespace: microservices

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
    - PruneLast=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

### Create argocd/applications/core-stack-apps.yaml

```yaml
---
# External Secrets Operator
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
    targetRevision: 0.9.9
  destination:
    server: https://kubernetes.default.svc
    namespace: external-secrets
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true

---
# KEDA
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: keda
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://kedacore.github.io/charts
    chart: keda
    targetRevision: 2.13.0
  destination:
    server: https://kubernetes.default.svc
    namespace: keda
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true

---
# Istio (optional if using OSS Istio)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: istio-base
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://istio-release.storage.googleapis.com/charts
    chart: base
    targetRevision: 1.18.0
  destination:
    server: https://kubernetes.default.svc
    namespace: istio-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

### Create argocd/applications/observability-apps.yaml

```yaml
---
# Prometheus Stack
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: kube-prometheus-stack
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: 55.0.0
    helm:
      values: |
        prometheus:
          retention: 7d
          storageSpec:
            resources:
              requests:
                storage: 10Gi
        grafana:
          adminPassword: <change-me>
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true

---
# Loki Stack
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: loki-stack
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://grafana.github.io/helm-charts
    chart: loki-stack
    targetRevision: 2.9.3
    helm:
      values: |
        loki:
          persistence:
            enabled: true
            size: 10Gi
        promtail:
          enabled: true
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true

---
# OTEL Collector
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: opentelemetry-collector
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://open-telemetry.github.io/opentelemetry-helm-charts
    chart: opentelemetry-collector
    targetRevision: 0.70.0
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

---

## Phase 5: Documentation (Week 2)

- [ ] Create `docs/HELM_STRUCTURE.md` explaining directory layout
- [ ] Create `docs/SERVICE_TEMPLATE.md` with template explanations
- [ ] Create `docs/VALUES_REFERENCE.md` documenting all values
- [ ] Create `docs/ARGOCD_SETUP.md` with ArgoCD installation steps
- [ ] Create `docs/ISTIO_CONFIGURATION.md` with Istio-specific guidance
- [ ] Create `docs/OBSERVABILITY.md` explaining monitoring setup
- [ ] Update root `README.md` with new structure

### README.md Update Template
```markdown
# ProjectXHelm - Microservices Deployment Charts

## Structure

- `/<service>/` - Individual Helm charts for each microservice
  - `values.yaml` - Default values
  - `values-dit.yaml` - Development environment
  - `values-uat.yaml` - UAT environment
  - `values-prod.yaml` - Production environment

- `common_helm/` - Shared Helm templates

- `argocd/applications/` - ArgoCD Application manifests
  - `microservices-app.yaml` - Deploy all services
  - `core-stack-apps.yaml` - Infrastructure (ESO, KEDA, Istio)
  - `observability-apps.yaml` - Monitoring (Prometheus, Loki, OTEL)

## Deployment via ArgoCD

```bash
kubectl apply -f argocd/applications/microservices-app.yaml
```

## Local Testing

```bash
helm template frontend -f frontend/values-dit.yaml
helm lint frontend
helm install test-frontend frontend -f frontend/values-dit.yaml --dry-run
```

## Adding a New Service

See [docs/ADDING_SERVICE.md](docs/ADDING_SERVICE.md)

## Updating Service Configuration

Edit the relevant `values-<env>.yaml` file and push to git. ArgoCD will auto-sync.
```

---

## Phase 6: Validation & Testing (Week 3)

### For Each Service
- [ ] Validate Chart.yaml syntax: `helm lint <service>`
- [ ] Render templates for all environments:
  ```bash
  helm template <service> -f <service>/values-dit.yaml
  helm template <service> -f <service>/values-uat.yaml
  helm template <service> -f <service>/values-prod.yaml
  ```
- [ ] Check rendered manifests for syntax errors
- [ ] Verify OTEL env vars present
- [ ] Verify resource requests/limits reasonable
- [ ] Verify Istio resources present (VirtualService, DestinationRule)

### Integration Testing
- [ ] Deploy single service via helm to test cluster
  ```bash
  helm install frontend <service> -f <service>/values-dit.yaml -n test
  kubectl get pods -n test
  ```
- [ ] Verify pod starts
- [ ] Verify sidecar injection (Istio)
- [ ] Verify env vars set: `kubectl exec <pod> -- env | grep OTEL`
- [ ] Uninstall: `helm uninstall frontend -n test`

### ArgoCD Integration
- [ ] Install ArgoCD
- [ ] Add ProjectXHelm repo to ArgoCD
- [ ] Create Application from `argocd/applications/microservices-app.yaml`
- [ ] Watch sync process
- [ ] Verify all services deployed
- [ ] Verify ArgoCD shows "Synced" status

---

## Phase 7: CI/CD Integration (Week 3)

### GitHub Actions Workflow (.github/workflows/update-helm.yaml)

```yaml
name: Update Helm Values on Image Build

on:
  workflow_run:
    workflows: ["Build and Push Docker Image"]
    types: [completed]
    branches: [main]

jobs:
  update-helm:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    steps:
    - name: Checkout ProjectXHelm
      uses: actions/checkout@v3
      with:
        repository: ${{ github.repository_owner }}/ProjectXHelm
        token: ${{ secrets.GITHUB_TOKEN }}

    - name: Update image tag in values
      run: |
        IMAGE_TAG=${{ github.event.workflow_run.head_sha }}
        SERVICE_NAME=${{ needs.detect-service.outputs.service }}
        
        sed -i "s/tag: .*/tag: $IMAGE_TAG/" \
          ${{ SERVICE_NAME }}/values-dit.yaml
        
        git add .
        git config user.name "GitHub Actions"
        git config user.email "actions@github.com"
        git commit -m "ci: update $SERVICE_NAME image to $IMAGE_TAG"
        git push
```

- [ ] Configure CI/CD to update image tags
- [ ] Setup GitHub Actions secret: GITHUB_TOKEN
- [ ] Test workflow: make code change → verify image tag update in ProjectXHelm

---

## Quick Validation Checklist

Run this before committing changes:

```bash
#!/bin/bash

SERVICES=(frontend cartservice productcatalogservice checkoutservice \
          paymentservice shippingservice emailservice currencyservice \
          recommendationservice adservice loadgenerator)

for service in "${SERVICES[@]}"; do
  echo "Checking $service..."
  
  # Lint
  helm lint $service || exit 1
  
  # Template
  helm template $service -f $service/values-dit.yaml > /tmp/dit.yaml
  helm template $service -f $service/values-uat.yaml > /tmp/uat.yaml
  helm template $service -f $service/values-prod.yaml > /tmp/prod.yaml
  
  # Validate Istio resources
  grep "kind: VirtualService" /tmp/dit.yaml > /dev/null || echo "⚠️  No VirtualService in $service"
  grep "OTEL_EXPORTER_OTLP_ENDPOINT" /tmp/dit.yaml > /dev/null || echo "⚠️  No OTEL endpoint in $service"
  
  echo "✅ $service passed validation"
done

echo "✅ All services validated successfully"
```

- [ ] Create validation script in `scripts/validate-charts.sh`
- [ ] Run before every commit
- [ ] Add as pre-commit hook (optional)

---

## Final Checklist Before Going Live

- [ ] All 11 services have Helm charts with values-*.yaml
- [ ] All deployment templates include OTEL env vars
- [ ] All services include Istio templates (VirtualService, DestinationRule)
- [ ] All services include AuthorizationPolicy templates
- [ ] All services include NetworkPolicy templates
- [ ] argocd/applications/ directory created with all app manifests
- [ ] Documentation in docs/ directory complete
- [ ] CI/CD workflow updates ProjectXHelm image tags
- [ ] All templates pass validation (`helm lint`, `helm template`)
- [ ] ArgoCD can successfully deploy microservices-app.yaml
- [ ] All 11 services start and pass readiness checks
- [ ] Istio sidecars injected in all pods
- [ ] Observability stack (Prometheus, Loki, OTEL) collecting data
- [ ] Grafana dashboards showing metrics
- [ ] Loki showing logs from all services
- [ ] Traces visible in Jaeger/Tempo

---

## Estimated Timeline

- Phase 1 (Foundation): 3-4 days
- Phase 2 (Istio): 2-3 days
- Phase 3 (Shared templates): 1 day
- Phase 4 (ArgoCD): 1 day
- Phase 5 (Documentation): 1-2 days
- Phase 6 (Validation): 2 days
- Phase 7 (CI/CD): 1 day
- **Total: 11-15 days** (~2.5 weeks)

