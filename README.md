# redis-assignment-gitops

GitOps configuration repository driving **ArgoCD** deployments for the [`redis-assignment`](https://github.com/MohamedAbidMiah/redis-assignment) FastAPI + Redis platform on AWS EKS.

## Structure

- `argocd/root.yaml` — App-of-Apps root ArgoCD `Application` with automated prune & self-heal
- `argocd/applications/` — Environment-specific ArgoCD child applications (`dev.yaml`)
- `helm/redis-app/` — Helm chart templates and defaults
- `environments/dev/values.yaml` — Development overrides (updated automatically by Jenkins CI)
- `environments/prod/values.yaml` — Production overrides
- `mesh-demo/` — Istio canary/stable traffic-splitting & `PeerAuthentication` (mTLS) manifests

## Placeholder Values

Committed manifests use AWS documentation placeholder account ID `123456789012` and RFC 5737 documentation CIDR `203.0.113.10/32`. Replace these with your own ECR registry ID and allowed CIDR before syncing to a live cluster.