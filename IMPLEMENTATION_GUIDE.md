# Implementation Guide: microservices-demo + ProjectXHelm + ArgoCD

## Part 1: Understanding microservices-demo Repository

### Repository Structure
```
microservices-demo/
├── src/                           # Source code for all services
│   ├── frontend/                  # Python-based web UI
│   ├── cartservice/               # Go service
│   ├── productcatalogservice/     # Go service
│   ├── checkoutservice/           # Go service
│   ├── paymentservice/            # Node.js service
│   ├── shippingservice/           # Java service
│   ├── emailservice/              # Python service
│   ├── currencyservice/           # Node.js service
│   ├── recommendationservice/     # Python service
│   ├── adservice/                 # Java service
│   └── loadgenerator/             # Python load testing tool
│
├── kubernetes-manifests/          # Base K8s manifests (source of truth for app configs)
│   ├── *.yaml                     # One file per service (deployment, service, config)
│   └── kustomization.yaml         # Kustomize base configuration
│
├── kustomize/                     # Kustomize overlays for different setups
│   ├── base/                      # References kubernetes-manifests
│   ├── components/
│   │   └── service-mesh-istio/    # Istio Gateway + VirtualServices
│   └── overlays/
│       ├── dev/                   # Development environment customization
│       ├── production/            # Production environment customization
│
├── helm-chart/                    # Helm chart for microservices-demo
│   ├── Chart.yaml
│   ├── templates/
│   │   ├── _helpers.tpl
│   │   ├── frontend-deployment.yaml
│   │   ├── cartservice-deployment.yaml
│   │   └── ... (one template per service)
│   └── values.yaml                # Default values
│
├── istio-manifests/               # Istio-specific resources
│   ├── allow-egress-googleapis.yaml   # Egress policy for Google APIs
│   ├── frontend-gateway.yaml      # Istio Gateway definition
│   └── frontend.yaml              # Istio VirtualService
│
├── protos/                        # gRPC proto definitions (for microservice contracts)
├── terraform/                     # Infrastructure as Code for GCP
└── docs/
    ├── development-guide.md       # How to build/run services locally
    ├── adding-new-microservice.md # Pattern for adding new services
    └── deployment-guide.md        # How to deploy to Kubernetes
```

### Key Concepts

#### 1. **What Each Service Does**
- **frontend**: Web UI (Python + Flask), port 8080
- **cartservice**: Shopping cart logic (Go + gRPC), port 7070
- **productcatalogservice**: Product data (Go), port 3550
- **checkoutservice**: Order checkout (Go), port 5050
- **paymentservice**: Payment processing (Node.js), port 5000
- **shippingservice**: Shipping calculations (Java), port 50051
- **emailservice**: Transactional emails (Python), port 8080
- **currencyservice**: Currency conversion (Node.js), port 7000
- **recommendationservice**: ML-based recommendations (Python), port 8080
- **adservice**: Ad serving (Java), port 9555
- **loadgenerator**: Traffic generation for testing

#### 2. **Service Communication**
- Frontend → all backends via gRPC
- Services communicate via gRPC (not HTTP) for internal calls
- Each service has its own port and namespace
- Redis is used for cart service state

#### 3. **Environment Variables for Observability**
Each service supports these OTEL env vars (already in some services):
```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_SERVICE_NAME=frontend
OTEL_SDK_DISABLED=false
OTEL_TRACES_EXPORTER=otlp
```

---

## Part 2: ProjectXHelm Repository Structure & Changes Required

### Current Structure
```
ProjectXHelm/
├── frontend/
│   ├── Chart.yaml
│   ├── templates/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── configmap.yaml
│   ├── values.yaml                    # Default values
│   ├── values-dit.yaml                # DIT environment
│   ├── values-uat.yaml                # UAT environment
│   └── values-prod.yaml               # PROD environment
│
├── cartservice/
├── productcatalogservice/
├── checkoutservice/
├── paymentservice/
├── shippingservice/
├── emailservice/
├── currencyservice/
├── recommendationservice/
├── adservice/
├── loadgenerator/
│
└── common_helm/                       # Shared templates/values
    ├── Chart.yaml
    ├── templates/
    └── values.yaml
```

### Changes Required for Each Service Helm Chart

#### 1. **Add Istio Configuration Template**
Create `ProjectXHelm/<service>/templates/istio.yaml`:
```yaml
{{- if .Values.istio.enabled }}
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: {{ .Chart.Name }}
  namespace: {{ .Release.Namespace }}
spec:
  hosts:
  - {{ .Chart.Name }}
  http:
  - route:
    - destination:
        host: {{ .Chart.Name }}
        port:
          number: {{ .Values.service.port }}
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: {{ .Chart.Name }}
spec:
  host: {{ .Chart.Name }}
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 100
    tls:
      mode: ISTIO_MUTUAL
{{- end }}
```

#### 2. **Add OTEL Configuration**
Update `ProjectXHelm/<service>/templates/deployment.yaml`:
```yaml
env:
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: {{ .Values.otel.endpoint | quote }}
- name: OTEL_SERVICE_NAME
  value: {{ .Chart.Name }}
- name: OTEL_TRACES_EXPORTER
  value: "otlp"
- name: OTEL_METRICS_EXPORTER
  value: "none"  # Optional, if using Prometheus only
```

Update values files:
```yaml
# ProjectXHelm/<service>/values.yaml
otel:
  enabled: true
  endpoint: "http://otel-collector:4317"

istio:
  enabled: true
  mtls: STRICT

image:
  repository: gcr.io/project-id/microservices-demo/<service>
  tag: latest  # Will be auto-updated by CI or Image Updater
  pullPolicy: IfNotPresent

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 200m
    memory: 256Mi
```

#### 3. **Add Prometheus ServiceMonitor (Optional)**
Create `ProjectXHelm/common_helm/templates/servicemonitor.yaml`:
```yaml
{{- if .Values.prometheus.enabled }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ .Chart.Name }}
spec:
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  endpoints:
  - port: metrics
    interval: 30s
{{- end }}
```

#### 4. **Add AuthorizationPolicy (Istio RBAC)**
Create `ProjectXHelm/common_helm/templates/authorizationpolicy.yaml`:
```yaml
{{- if .Values.istio.authPolicy.enabled }}
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: {{ .Chart.Name }}
spec:
  rules:
  {{- range .Values.istio.authPolicy.allowedSources }}
  - from:
    - source:
        principals:
        - {{ . | quote }}
    to:
    - operation:
        methods:
        - "*"
        ports:
        - "{{ .Values.service.port }}"
  {{- end }}
{{- end }}
```

#### 5. **Add Network Policy**
Create `ProjectXHelm/common_helm/templates/networkpolicy.yaml`:
```yaml
{{- if .Values.networkPolicy.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Chart.Name }}
spec:
  podSelector:
    matchLabels:
      app: {{ .Chart.Name }}
  policyTypes:
  - Ingress
  ingress:
  {{- range .Values.networkPolicy.allowedFromPods }}
  - from:
    - podSelector:
        matchLabels:
          {{ . }}
  {{- end }}
{{- end }}
```

#### 6. **Add PodDisruptionBudget**
Create `ProjectXHelm/common_helm/templates/poddisruptionbudget.yaml`:
```yaml
{{- if .Values.podDisruptionBudget.enabled }}
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Chart.Name }}
spec:
  minAvailable: {{ .Values.podDisruptionBudget.minAvailable }}
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
{{- end }}
```

---

## Part 3: ArgoCD Application Configuration

### Create ArgoCD Directory Structure
Add to ProjectXHelm:
```
ProjectXHelm/
└── argocd/
    ├── applications/
    │   ├── core-stack-apps.yaml        # ArgoCD, Istio, KEDA, ESO
    │   ├── observability-apps.yaml     # Prometheus, Grafana, Loki, OTEL
    │   └── microservices-app.yaml      # microservices-demo deployment
    ├── appproject.yaml                 # ArgoCD AppProject for RBAC
    └── README.md
```

### Example: microservices-app.yaml
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservices-demo
  namespace: argocd
spec:
  project: microservices-demo

  # Source: ProjectXHelm repo
  source:
    repoURL: https://github.com/<your-org>/ProjectXHelm
    targetRevision: main
    path: ./  # Deploy all services from ProjectXHelm root
    plugin:
      name: helm
      env:
      - name: HELM_RELEASE_NAME
        value: microservices-demo
      - name: VALUES_FILES
        value: "frontend/values-dit.yaml,cartservice/values-dit.yaml"

  # Destination cluster
  destination:
    server: https://kubernetes.default.svc
    namespace: microservices

  # Sync policy (auto-sync on repo change)
  syncPolicy:
    automated:
      prune: true          # Delete resources not in Git
      selfHeal: true       # Auto-sync when cluster drifts
    syncOptions:
    - CreateNamespace=true
    - PruneLast=true       # Delete resources after deploying new ones

  # Notifications
  info:
  - name: 'Documentation'
    value: 'https://github.com/<your-org>/microservices-demo/docs'
  - name: 'Support'
    value: 'slack:#microservices'
```

---

## Part 4: How to Deploy & Use

### Step 1: Clone Repositories
```bash
git clone https://github.com/<your-org>/microservices-demo.git
git clone https://github.com/<your-org>/ProjectXHelm.git
git clone https://github.com/<your-org>/gh-runner-keda.git  # Already done
```

### Step 2: Install ArgoCD
```bash
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm install argocd argo/argo-cd -n argocd \
  --set server.service.type=LoadBalancer \
  --set configs.secret.argocdServerAdminPassword='<your-secure-password>'

# Wait for ArgoCD to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s
```

### Step 3: Add Repository to ArgoCD
```bash
# Forward to ArgoCD API
kubectl port-forward svc/argocd-server -n argocd 8080:443 &

# Login via CLI
argocd login localhost:8080 --insecure --username admin --password <your-password>

# Add ProjectXHelm repo
argocd repo add https://github.com/<your-org>/ProjectXHelm \
  --username <github-user> \
  --password <github-pat>
```

### Step 4: Create Application
```bash
kubectl apply -f ProjectXHelm/argocd/applications/microservices-app.yaml
```

### Step 5: Monitor Deployment
```bash
# Watch ArgoCD UI
argocd app list
argocd app get microservices-demo
argocd app wait microservices-demo

# Or watch kubectl
kubectl get pods -n microservices -w
```

---

## Part 5: Typical Development Workflow

### Scenario: Update Frontend Image

1. **Make code change** in microservices-demo:
```bash
cd microservices-demo
vim src/frontend/app.py  # Make your change
git add -A
git commit -m "feat: add new feature"
git push origin main
```

2. **GitHub Actions Builds & Pushes** (automatic):
```
GitHub Actions:
  - Build frontend image
  - Tag as gcr.io/project/frontend:abc123def456
  - Push to GCR
  - Update ProjectXHelm/frontend/values-dit.yaml:
    image.tag = abc123def456
  - Commit & push to ProjectXHelm
```

3. **ArgoCD Detects Change & Syncs** (automatic):
```bash
# ArgoCD sees ProjectXHelm changed
# Pulls new values
# Detects image tag update
# Creates new frontend pod with new image

# Verify:
kubectl get pods -n microservices -l app=frontend
kubectl logs -n microservices -l app=frontend --tail=20
```

4. **Observability Shows the Deployment**:
- Grafana dashboard shows pod restart
- New traces appear in Tempo/Jaeger
- Logs in Loki show new container startup
- Metrics show request processing

---

## Part 6: Checklist for ProjectXHelm Updates

Before deploying via ArgoCD, ensure ProjectXHelm has:

- [ ] Each service has `Chart.yaml` with version pinned
- [ ] Each service has `values-*.yaml` for DIT/UAT/PROD
- [ ] Each service templates include:
  - [ ] `deployment.yaml` with resource requests/limits
  - [ ] `service.yaml` with correct ports
  - [ ] `configmap.yaml` for configuration
  - [ ] `istio.yaml` with VirtualService and DestinationRule
  - [ ] OTEL environment variables in deployment
- [ ] Common helm has reusable templates for:
  - [ ] AuthorizationPolicy
  - [ ] NetworkPolicy
  - [ ] PodDisruptionBudget
  - [ ] ServiceMonitor (optional)
- [ ] Image repository and tags are configurable
- [ ] ArgoCD applications are defined in `argocd/applications/`
- [ ] README documents deployment per environment

---

## Part 7: Troubleshooting

### Pod not starting
```bash
# Check pod status
kubectl describe pod -n microservices <pod-name>

# Check logs
kubectl logs -n microservices <pod-name>

# Check events
kubectl get events -n microservices
```

### ArgoCD not syncing
```bash
# Check application status
argocd app get microservices-demo --refresh

# View sync errors
argocd app logs microservices-demo

# Force sync
argocd app sync microservices-demo --force
```

### OTEL traces not appearing
```bash
# Check OTEL Collector logs
kubectl logs -n monitoring -l app=otel-collector

# Verify endpoint is accessible
kubectl exec -it <service-pod> -- curl http://otel-collector:4317

# Check env vars in pod
kubectl exec -it <service-pod> -- env | grep OTEL
```

---

## Next Steps

1. **Review the JIRA_STORIES.md** for detailed epic/story breakdown
2. **Update ProjectXHelm** per Part 2 checklist
3. **Install ArgoCD** per Part 4
4. **Create Helm charts** for observability tools
5. **Deploy via ArgoCD** per Part 4
6. **Test E2E flow** per STORY-5.1

