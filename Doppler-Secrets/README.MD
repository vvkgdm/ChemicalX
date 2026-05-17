# External Secrets with Doppler Integration

This directory contains configuration for managing secrets securely in Kubernetes using the **External Secrets Operator (ESO)** integrated with **Doppler** as the secret backend.

## Overview

### Why External Secrets?

Traditional Kubernetes secrets stored in `etcd` are:
- ❌ Base64 encoded (not encrypted by default)
- ❌ Difficult to rotate without redeploying
- ❌ Visible in Git if committed
- ❌ Hard to audit and manage across clusters

**External Secrets Operator** solves this by:
- ✅ **Centralizing secrets** in external stores (Doppler, Vault, AWS Secrets Manager, etc.)
- ✅ **Automatic synchronization** — pulls secrets from the backend and creates Kubernetes secrets
- ✅ **Rotation support** — updates secrets without restarting pods
- ✅ **Audit trail** — all access logged in the secret backend
- ✅ **No secrets in Git** — only references to external stores
- ✅ **Multi-cluster ready** — same secret backend for multiple Kubernetes clusters

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Doppler Dashboard                      │
│         (Central secret management UI/API)              │
│              Contains: GITHUB_PAT, etc.                 │
└────────────────────────▲────────────────────────────────┘
                         │
         ┌───────────────┴───────────────┐
         │  doppler-token-secret         │
         │  (K8s Secret with API token)  │
         │                               │
         └───────────────┬───────────────┘
                         │
     ┌───────────────────▼─────────────────────┐
     │     External Secrets Operator (ESO)     │
     │     (Runs in keda namespace)            │
     │  - Reads Doppler credentials            │
     │  - Polls Doppler API every 1 minute    │
     │  - Syncs secrets to K8s                 │
     └───────────────────┬─────────────────────┘
                         │
     ┌───────────────────▼─────────────────────┐
     │         SecretStore (Doppler)           │
     │  doppler-secret-store (in gh-runner)   │
     │  - Defines Doppler as provider          │
     │  - References Doppler credentials       │
     └───────────────────┬─────────────────────┘
                         │
     ┌───────────────────▼─────────────────────┐
     │         ExternalSecret (Mapping)        │
     │    github-pat-secret (in gh-runner)    │
     │  - Maps Doppler key → K8s secret        │
     │  - GITHUB_PAT → github-auth             │
     │  - Refresh interval: 1 minute          │
     └───────────────────┬─────────────────────┘
                         │
     ┌───────────────────▼─────────────────────┐
     │      Synced K8s Secret                  │
     │         github-auth                     │
     │    - Key: personalAccessToken           │
     │    - Value: (from Doppler)              │
     │    - Auto-updated every 1 min           │
     └───────────────────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                 │
   ┌────▼──────────┐           ┌─────────▼────┐
   │  Runner Pod   │           │  KEDA Scaler │
   │  (gh-runner)  │           │  (ScaledObj) │
   │ Uses: github- │           │ Uses: github-│
   │ auth secret   │           │ auth-trigger │
   │ to register   │           │ (from same   │
   │ with GitHub   │           │  secret)     │
   └───────────────┘           └──────────────┘
```

---

## Files in This Directory

### 1. `external-secret-store.yaml`
Defines the **SecretStore** resource that tells External Secrets where to find secrets.

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: doppler-secret-store
  namespace: gh-runner
spec:
  provider:
    doppler:
      auth:
        secretRef:
          dopplerToken:
            name: doppler-token-secret      # Kubernetes secret containing Doppler API token
            key: serviceToken
```

**What it does:**
- Points to Doppler as the secret provider
- References a Kubernetes secret (`doppler-token-secret`) that contains Doppler API credentials
- Scoped to `gh-runner` namespace (can be reused for all secrets in that namespace)

### 2. `external-secret-refrence.yaml`
Defines the **ExternalSecret** resource that maps specific secrets from Doppler to Kubernetes.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: github-pat-secret
  namespace: gh-runner
spec:
  refreshInterval: 1m                 # Poll Doppler every 1 minute
  secretStoreRef:
    name: doppler-secret-store        # Use the SecretStore defined above
    kind: SecretStore
  target:
    name: github-auth                 # Name of K8s secret to create/update
  data:
    - secretKey: personalAccessToken  # Key in the K8s secret
      remoteRef:
        key: GITHUB_PAT                # Key name in Doppler
```

**What it does:**
- Fetches `GITHUB_PAT` from Doppler
- Creates (or updates) a Kubernetes secret named `github-auth`
- Stores it under the key `personalAccessToken`
- Automatically refreshes every 1 minute

---

## Installation & Setup

### Prerequisites
- Kubernetes cluster (GKE, EKS, etc.)
- `kubectl` CLI
- Doppler account and project
- Doppler Service Token (with read-only access)

### Step 1: Install External Secrets Operator

```bash
# Add ESO Helm repository
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# Create namespace for ESO
kubectl create namespace external-secrets

# Install ESO
helm install external-secrets \
  external-secrets/external-secrets \
  -n external-secrets \
  --set installCRDs=true
```

**Verify installation:**
```bash
kubectl get pods -n external-secrets
kubectl get crds | grep external-secrets
```

### Step 2: Create Doppler API Token

1. Go to [Doppler Dashboard](https://dashboard.doppler.com)
2. Select your project
3. Go to **Access Control → Service Tokens**
4. Create a new service token with **read-only** permissions
5. Copy the token

### Step 3: Store Doppler Token in Kubernetes

```bash
kubectl create secret generic doppler-token-secret \
  --from-literal=serviceToken=<YOUR_DOPPLER_SERVICE_TOKEN> \
  -n gh-runner
```

**Verify:**
```bash
kubectl get secret doppler-token-secret -n gh-runner
```

### Step 4: Create SecretStore

Apply the `external-secret-store.yaml`:

```bash
kubectl apply -f external-secret-store.yaml
```

**Verify:**
```bash
kubectl get secretstore -n gh-runner
kubectl describe secretstore doppler-secret-store -n gh-runner
```

### Step 5: Create ExternalSecret

Apply the `external-secret-refrence.yaml`:

```bash
kubectl apply -f external-secret-refrence.yaml
```

**Verify:**
```bash
kubectl get externalsecrets -n gh-runner
kubectl describe externalsecret github-pat-secret -n gh-runner
```

### Step 6: Verify Synced Secret

```bash
# Check if K8s secret was created and synced
kubectl get secret github-auth -n gh-runner
kubectl get secret github-auth -n gh-runner -o yaml

# Expected output:
# data:
#   personalAccessToken: <base64-encoded-github-pat>
```

---

## How It's Used in This Project

### GitHub Runner + KEDA Setup

The external secret is used by the GitHub runner pods to authenticate with GitHub:

**Flow:**
1. **GitHub Runner Pod** needs a GitHub Personal Access Token (PAT) to register
2. **ExternalSecret** automatically syncs `GITHUB_PAT` from Doppler → `github-auth` K8s secret
3. **Runner Deployment** mounts the `github-auth` secret and passes it to the pod via `ACCESS_TOKEN` env var
4. **Runner** uses the token to:
   - Register with GitHub
   - Listen for workflow jobs
   - Scale up/down based on job queue (KEDA)

**Deployment Configuration** (from `gh-runner-chart/values.yaml`):
```yaml
deployment:
  env:
    accessToken:
      secretName: github-auth           # Name of synced K8s secret
      secretKey: personalAccessToken    # Key synced from Doppler
```

**In the pod template** (from `gh-runner-chart/templates/runnerDeployment.yaml`):
```yaml
env:
  - name: ACCESS_TOKEN
    valueFrom:
      secretKeyRef:
        name: {{ .Values.deployment.env.accessToken.secretName }}  # github-auth
        key: {{ .Values.deployment.env.accessToken.secretKey }}    # personalAccessToken
```

### Benefits for This Setup

| Benefit | Impact |
|---------|--------|
| **No hardcoded secrets in Git** | Safe to commit chart to GitHub |
| **Automatic token rotation** | Update Doppler token, ESO syncs automatically within 1 minute |
| **Audit trail** | All token access logged in Doppler |
| **Multi-environment** | Same chart can use different tokens for DIT/UAT/PROD via different Doppler projects |
| **KEDA integration** | Runners scale based on queue, all authenticated automatically |
| **No pod restarts needed** | Token refresh happens at the secret level |

---

## Troubleshooting

### Secret not syncing

```bash
# Check ExternalSecret status
kubectl describe externalsecret github-pat-secret -n gh-runner

# Check ESO logs
kubectl logs -n external-secrets -l app.kubernetes.io/name=external-secrets -f

# Common issues:
# 1. Doppler token invalid or expired
# 2. Doppler project doesn't have GITHUB_PAT key
# 3. ESO can't connect to Doppler (network/firewall)
# 4. ServiceAccount permissions issue
```

### Runner not using the secret

```bash
# Check if pod can read the secret
kubectl exec -n gh-runner <pod-name> -- env | grep ACCESS_TOKEN

# Check secret contents
kubectl get secret github-auth -n gh-runner -o yaml

# Verify key name matches deployment config
kubectl get values -n gh-runner | grep accessToken
```

### Refresh not working

```bash
# Check last sync time
kubectl get externalsecret github-pat-secret -n gh-runner
kubectl describe externalsecret github-pat-secret -n gh-runner | grep "Last Sync"

# Force manual refresh (for testing)
kubectl annotate externalsecret github-pat-secret \
  -n gh-runner \
  force-sync="$(date +%s)" --overwrite
```

---

## Best Practices

1. **Use read-only tokens** for service-to-service authentication
2. **Rotate Doppler tokens regularly** (ESO will pick up new ones automatically)
3. **Set appropriate refresh intervals** — balance between security and API calls
4. **Use separate projects** in Doppler for each environment (DIT/UAT/PROD)
5. **Monitor ESO logs** for sync failures or connectivity issues
6. **Test secret rotation** before going to production
7. **Document secret dependencies** (which apps need which Doppler keys)

---

## References

- [External Secrets Operator Docs](https://external-secrets.io/)
- [External Secrets + Doppler Guide](https://external-secrets.io/latest/provider/doppler/)
- [Doppler Documentation](https://docs.doppler.com/)
- [GitHub Runner Authentication](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners)
- [KEDA GitHub Runner Scaler](https://keda.sh/docs/latest/scalers/github-runner/)

---

## Summary

**External Secrets + Doppler** provides a secure, scalable, and maintainable way to manage secrets in Kubernetes without storing them in Git or relying on manual secret rotation. In this project, it enables GitHub runner pods to authenticate securely and scale dynamically with KEDA.
