# Spice Shop GitOps — Kubernetes Delivery, Policy & Observability

GitOps control repository managing Helm deployments, Argo CD synchronization, automated image-tag PRs, Prometheus/Grafana monitoring, network policies, and Kyverno admission controls for The Spice Counter.

## Repository Layout

- `chart/` — Helm chart (`Chart.yaml`, `values.yaml`, `files/`, `templates/`), supporting local stores and EKS RDS/External Secrets mode.
- `argocd/` — Argo CD `Application` manifests (`spice-shop`, `monitoring`, `external-secrets`, `policies`, `kyverno`).
- `policies/` — Kyverno validating policies (`require-memory-limit`, `no-privilege-escalation`, `shop-apps-non-root`).
- `.github/workflows/` — Manifest validation and Checkov checks.

> _Architecture diagram placeholder: add diagram once generated._

## Key Engineering Highlights

- **Closed-Loop GitOps:** `spice-shop` CI publishes images to GHCR and opens a PR in this repo with commit-SHA tags; Argo CD reconciles changes from `main`.
- **Monitoring & Alerting:** `kube-prometheus-stack` scrapes `/metrics` via `PodMonitor`, feeding a Spice Shop Grafana dashboard and a `CheckoutErrors` alert rule.
- **Failure & Rollback Drill:** Verified checkout failures caused by an invalid MongoDB host, alert firing in Prometheus/Grafana, compensating cart restoration, and Git revert recovery.
- **Defense in Depth:** Hardened pod specs, Kubernetes `NetworkPolicy` segmentation, Checkov CI checks, and Kyverno admission enforcement (tested locally on `kind`).

## EKS Validation Notes

- Validated on an ephemeral `ap-southeast-2` EKS cluster provisioned via `spice-shop-infra`, using RDS PostgreSQL, External Secrets Manager sync, and a `db-migrate` job; accessed via `port-forward` (no load balancer) and torn down after capture.
- Kyverno admission enforcement was exercised on the local `kind` cluster.

## Screenshots

- _Add screenshot: Argo CD application tree (`Synced` / `Healthy`)._
- _Add screenshot: Grafana dashboard & firing `CheckoutErrors` alert._
- _Add screenshot: Kyverno admission webhook refusal (`kubectl run bad`)._
- _Add screenshot: EKS nodes/pods & successful order check._