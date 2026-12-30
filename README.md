# Spice Shop GitOps

GitOps delivery and observability for [The Spice Counter](https://github.com/kevindsil/spice-shop), a microservices shop. A learning project that runs on a local `kind` cluster; it has not been deployed to EKS.

```mermaid
flowchart LR
  A[spice-shop: push code] --> B[CI: test, scan, publish images]
  B --> C[PR here with new image tags]
  C -->|merge| D[Argo CD]
  D --> E[Kubernetes]
  E --> F[Prometheus]
  F --> G[Grafana and alert]
```

## What is here

| Path | Purpose |
|---|---|
| `chart/` | Helm chart: services, data stores, network policies, dashboard, alert |
| `argocd/` | Argo CD applications for the shop, monitoring, Kyverno and policies |
| `policies/` | Kyverno rules |
| `.github/workflows/` | `helm lint` and Checkov on the rendered manifests |

## Run it

Needs Docker, `kind`, `kubectl` and, for linting, `helm`.

```bash
kind create cluster --name spice

# passwords are created by hand and never committed
kubectl create secret generic db --from-literal=password=<choose-one>
kubectl create namespace monitoring
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-user=admin --from-literal=admin-password=<choose-one>

kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.6/manifests/install.yaml

kubectl apply -f argocd/spice-shop.yaml -f argocd/monitoring.yaml -f argocd/kyverno.yaml
# once the Kyverno pods are running
kubectl apply -f argocd/policies-app.yaml
```

If the shop syncs before the monitoring definitions exist, click **Sync** again in Argo CD.

| UI | Command |
|---|---|
| Shop, http://localhost:8080 | `kubectl port-forward svc/web 8080:8080` |
| Argo CD, https://localhost:8081 | `kubectl port-forward svc/argocd-server -n argocd 8081:443` |
| Grafana, http://localhost:3000 | `kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80` |

## Delivery

Application CI opens a pull request here with images tagged by commit. Merging it deploys. CI never touches the cluster. To roll back, revert the pull request.

## Observability

- Dashboard: request rate, 5xx errors, 95th percentile latency and pod restarts.
- Alert `CheckoutErrors`: fires when new server errors appear on checkout.
- The alert shows in Prometheus and Grafana. No notifications are sent anywhere.

## Security

- Checkov runs on every pull request; skips carry a written reason.
- Network policies limit which pods may call each service and data store.
- Kyverno refuses pods in `default` without a memory limit or with privilege escalation allowed, and shop pods not set to run as non-root.

## Demo: break and roll back

1. A pull request pointed `orders` at a wrong MongoDB address.
2. Checkout failed and carts were restored. The pod stayed healthy, so only metrics showed the problem.
3. `CheckoutErrors` fired.
4. Reverting the pull request restored checkout.

## What I learned

The first alert rule used `rate()` and stayed silent. The failing pod's error counter first appeared already above zero, so there was no increase to measure. The rule now compares the count with five minutes earlier and treats a missing series as zero. It is still a simple rule: a pod restart resets counters and can hide or delay an alert.

## Known limits

- Local data stores keep nothing when their pods restart.
- The shop has no login or payments.
