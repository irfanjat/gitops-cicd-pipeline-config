# gitops-cicd-pipeline-config

> Kubernetes manifests and the ArgoCD `Application` for [gitops-cicd-pipeline](https://github.com/irfanjat/gitops-cicd-pipeline). This repository is the source of truth for the `myapp` cluster state.

## Overview

The CI pipeline in the application repository does not deploy with `kubectl`. It updates the image tag in `k8s/deployment.yaml` here, then ArgoCD reconciles the cluster to match this repository. Replica counts, resource limits, probes and service settings are also managed from this repository.

`github-actions[bot]` normally writes the image tag; other manifest changes can be made by hand and will be picked up by ArgoCD.

## Architecture

```mermaid
flowchart LR
    App[gitops-cicd-pipeline<br/>application repo] -->|CI builds image| GHCR[(GHCR<br/>ghcr.io/irfanjat/myapp)]
    App -->|update-config job commits SHA| Deploy[k8s/deployment.yaml]
    Deploy --> Git[(this repository)]
    Git -->|watch / sync| Argo[ArgoCD Application<br/>myapp]
    Argo --> K8s[Kubernetes<br/>namespace: myapp]
    GHCR -->|image pull| K8s
    Svc[k8s/service.yaml<br/>ClusterIP :80] --> K8s
```

## Repository Structure

```text
gitops-cicd-pipeline-config/
├── argocd-app.yaml        # ArgoCD Application: this repo + k8s/ -> namespace myapp
└── k8s/
    ├── namespace.yaml     # namespace: myapp
    ├── deployment.yaml    # 2 replicas, probes, resource requests/limits
    └── service.yaml       # ClusterIP, port 80 -> containerPort 5000
```

## Manifests

| File | Contents |
|------|----------|
| `argocd-app.yaml` | ArgoCD Application pointing at this repository's `k8s/` directory, destination namespace `myapp`, automated sync with `prune` and `selfHeal`, `CreateNamespace=true` |
| `k8s/namespace.yaml` | Namespace `myapp` |
| `k8s/deployment.yaml` | Deployment `myapp`, 2 replicas, image `ghcr.io/irfanjat/myapp:<sha>`, container port 5000, CPU/memory requests and limits, readiness and liveness probes on `/health` |
| `k8s/service.yaml` | Service `myapp-service`, `ClusterIP`, port 80 to target port 5000 |

## Deployment Flow

1. A commit lands in `gitops-cicd-pipeline` on `main`.
2. CI tests, builds `ghcr.io/irfanjat/myapp:<full-sha>`, and pushes it.
3. The `update-config` job rewrites the image line here and pushes a bot commit.
4. ArgoCD notices the new commit and applies the manifests.
5. Kubernetes rolls out the new pods after the readiness probe passes.

Manual configuration changes follow the same path: commit and push, then let ArgoCD sync.

```bash
# Example: scale to three replicas
$EDITOR k8s/deployment.yaml   # replicas: 2 -> 3
git add k8s/deployment.yaml
git commit -m "chore: scale myapp to 3 replicas"
git push origin main
```

Rollback is a Git revert:

```bash
git log --oneline
git revert <commit-sha>
git push origin main
```

## Prerequisites

- A Kubernetes cluster reachable through `kubectl`
- ArgoCD installed in the cluster
- The container image must be pullable by the cluster (GHCR package visibility/permissions)
- No credentials are stored in this repository; the application repository holds `CONFIG_REPO_PAT` as a GitHub Actions secret

## Verification

```bash
# Parse/validate manifests locally
kubectl apply --dry-run=client -f k8s/

# Apply the ArgoCD Application, or let an existing ArgoCD instance manage it
kubectl apply -f argocd-app.yaml

# Check reconciliation
kubectl get application -n argocd myapp
kubectl get deploy,pods,svc -n myapp
```

If ArgoCD is installed with the CLI available:

```bash
argocd app get myapp
argocd app sync myapp
```

## Current Configuration

| Property | Value |
|----------|-------|
| Application / namespace | `myapp` / `myapp` |
| Replicas | 2 |
| Image | `ghcr.io/irfanjat/myapp`, tag updated to the CI commit SHA |
| Service | `myapp-service`, ClusterIP, 80 -> 5000 |
| Sync policy | automated, `prune: true`, `selfHeal: true`, `CreateNamespace=true` |

## Limitations

- This repository does not install ArgoCD or create the cluster.
- The initial `deployment.yaml` image tag is a previously published SHA; if that image is not available, push to the application repository so CI publishes a fresh tag.
- The ArgoCD sync interval is controlled by the ArgoCD installation, not by this repository.
- No Kustomize or Helm layer is used; manifests are plain YAML.

## Related Repository

| Repo | Purpose |
|------|---------|
| [gitops-cicd-pipeline](https://github.com/irfanjat/gitops-cicd-pipeline) | Application source, Dockerfile, tests, GitHub Actions CI |
| **gitops-cicd-pipeline-config** (this repo) | Kubernetes manifests and ArgoCD Application |

## Author

Irfan Ali — [github.com/irfanjat](https://github.com/irfanjat)
