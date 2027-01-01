# Spice Shop GitOps — Kubernetes Delivery, Policy & Observability

GitOps control repository managing Helm deployments, Argo CD synchronization, automated image-tag PRs, Prometheus/Grafana monitoring, network policies, and Kyverno admission controls for The Spice Counter.

## Repository Layout

- `chart/` — Helm chart (`Chart.yaml`, `values.yaml`, `files/`, `templates/`), supporting local stores and EKS RDS/External Secrets mode.
- `argocd/` — Argo CD `Application` manifests (`spice-shop`, `monitoring`, `external-secrets`, `policies`, `kyverno`).
- `policies/` — Kyverno validating policies (`require-memory-limit`, `no-privilege-escalation`, `shop-apps-non-root`).
- `.github/workflows/` — Manifest validation and Checkov checks.

```mermaid
flowchart TB
  GHCR["GHCR Images<br/>(SHA Tags)"] -->|"Automated PR"| Git["spice-shop-gitops<br/>(main)"]
  Git --> Argo["Argo CD<br/>(Helm Sync)"]
  SM["AWS Secrets Manager"] -->|"External Secrets Sync"| Apps

  subgraph K8sCluster["Kubernetes (kind / Ephemeral EKS)"]
    Guard["Kyverno Admission +<br/>NetworkPolicy"]
    Apps["Spice Shop Pods<br/>(/healthz, /metrics)"]
    Prom["Prometheus<br/>(PodMonitor)"]
    Graf["Grafana +<br/>CheckoutErrors Alert"]

    Argo --> Guard --> Apps
    Apps --> Prom --> Graf
  end
```

## Key Engineering Highlights

- **Closed-Loop GitOps:** `spice-shop` CI publishes images to GHCR and opens a PR in this repo with commit-SHA tags; Argo CD reconciles changes from `main`.
- **Monitoring & Alerting:** `kube-prometheus-stack` scrapes `/metrics` via `PodMonitor`, feeding a Spice Shop Grafana dashboard and a `CheckoutErrors` alert rule.
- **Failure & Rollback Drill:** Verified checkout failures caused by an invalid MongoDB host, alert firing in Prometheus/Grafana, compensating cart restoration, and Git revert recovery.
- **Defense in Depth:** Hardened pod specs, Kubernetes `NetworkPolicy` segmentation, Checkov CI checks, and Kyverno admission enforcement (tested locally on `kind`).

## EKS Validation Notes

- Validated on an ephemeral `ap-southeast-2` EKS cluster provisioned via `spice-shop-infra`, using RDS PostgreSQL, External Secrets Manager sync, and a `db-migrate` job; accessed via `port-forward` (no load balancer) and torn down after capture.
- Kyverno admission enforcement was exercised on the local `kind` cluster.

## Screenshots
<img width="1208" height="874" alt="Pasted image (3)" src="https://github.com/user-attachments/assets/a73586e8-6401-45d3-9804-33ea43f0f483" />

<img width="1419" height="762" alt="Pasted image (4)" src="https://github.com/user-attachments/assets/425862f7-f485-4b5f-9029-25123bee7e71" />

<img width="1881" height="596" alt="Pasted image (5)" src="https://github.com/user-attachments/assets/565918b9-53df-429e-9679-8728d3276fb2" />

<img width="1557" height="816" alt="Pasted image (8)" src="https://github.com/user-attachments/assets/9233ec84-fd8b-4757-9874-f16bd7120369" />

<img width="1556" height="660" alt="Untitled Design" src="https://github.com/user-attachments/assets/0559ee84-bea1-42c7-882c-726f17b39cfd" />

