# Kubernetes monitoring lab

GitHub Codespaces · K3d · Helm · Prometheus · Grafana



## 1. Architecture

![Kubernetes Monitoring Lab Architecture](diagrams/architecture.svg)

Prometheus pulls metrics from the exporters. Grafana queries Prometheus.

| Component | Observed version or configuration |
| --- | --- |
| K3d | v5.9.0 |
| K3s | v1.34.1+k3s1 |
| Nodes | 1 server, 0 agents |
| Prometheus chart | 31.0.1 |
| Prometheus application | v3.16.0 |
| Grafana | 1 replica; chart version not recorded |
| Test application | nginx:alpine |

## 2. Create the cluster

Prerequisites: GitHub Codespace with Docker, kubectl and Helm.

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version
k3d cluster create sre-lab \
  --image rancher/k3s:v1.34.1-k3s1 \
  --servers 1 --agents 0 --wait --timeout 180s
kubectl get nodes --request-timeout=15s
kubectl get pods -A
```

Wait until the system deployments are ready and the installation jobs are complete.

Observed node: `k3d-sre-lab-server-0`, status `Ready`.

## 3. Install Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm upgrade --install prometheus prometheus-community/prometheus \
  --version 31.0.1 -n monitoring -f prometheus-values.yaml
kubectl wait --for=condition=Ready pod --all -n monitoring --timeout=180s
```

Configuration: [prometheus-values.yaml](prometheus-values.yaml).

`kube-state-metrics.enabled: true` enables the collection of Kubernetes object states. Node Exporter supplies node resource metrics.

## 4. Install Grafana

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm upgrade --install grafana grafana/grafana \
  -n monitoring -f grafana-values.yaml
helm list -n monitoring
kubectl get pods,svc -n monitoring
```

Configuration: [grafana-values.yaml](grafana-values.yaml). The file provisions the Prometheus data source.

Observed monitoring pod status:

| Pod prefix | Ready | Status | Restarts |
| --- | --- | --- | ---: |
| grafana | 1/1 | Running | 0 |
| prometheus-server | 2/2 | Running | 0 |
| prometheus-kube-state-metrics | 1/1 | Running | 0 |
| prometheus-prometheus-node-exporter | 1/1 | Running | 0 |

Get the password and start port forwarding:

```bash
kubectl get secret grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode; echo
kubectl port-forward svc/grafana -n monitoring 3000:80
```

In Codespaces, open **Ports > 3000 > Open in Browser**. Keep the port private. Sign in as `admin`. Do not commit the password.

## 5. Test replica scaling

In a second terminal:

```bash
kubectl create namespace demo
kubectl create deployment nginx --image=nginx:alpine --replicas=1 -n demo
kubectl get pods -n demo
```

In Grafana, open **Explore > Prometheus**. Select Code mode. Run:

```promql
kube_deployment_spec_replicas{namespace="demo",deployment="nginx"}
```

Wait until the graph shows 1. Then scale the deployment:

```bash
kubectl scale deployment nginx --replicas=5 -n demo
kubectl rollout status deployment/nginx -n demo
kubectl get deployments,pods -n demo
```

Run the first query again. Then run:

```promql
kube_deployment_status_replicas_available{namespace="demo",deployment="nginx"}
```

Select a time range that includes the scaling event.

![Replica Scaling Flow](diagrams/scaling-flow.svg)

## 6. Results and evidence

| Measurement | Before | After |
| --- | ---: | ---: |
| Desired replicas | 1 | 5 |
| Available replicas | 1 | 5 |
| Running NGINX pods | 1 | 5 |

Final terminal output (deployment row):

```text
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx   5/5     5            5           9m23s
```

All five NGINX pods were Running with zero restarts at the final check.

### Before scaling (baseline)

Metric: `kube_deployment_spec_replicas`. Baseline before scaling, showing 1 desired replica.

![Grafana desired replicas before scaling](screenshots/bfore-scaling.png)

### Desired replicas (after scaling)

Metric: `kube_deployment_spec_replicas`. The graph shows the increase from 1 to 5 at approximately 11:36 (Grafana display time).

![Grafana desired replicas](screenshots/01-desired-replicas.png)

### Available replicas (after scaling)

Metric: `kube_deployment_status_replicas_available`. The graph shows the increase from 1 to 5.

![Grafana available replicas](screenshots/02-available-replicas.webp)

## 7. Troubleshooting

The initial K3s version (`v1.35.5-k3s1`) entered a restart loop. The restart count reached 9. The cloud controller manager could not read the `extension-apiserver-authentication` ConfigMap in `kube-system`.

```bash
docker inspect k3d-sre-lab-server-0 \
  --format 'Status={{.State.Status}} Restarts={{.RestartCount}}'
docker logs --tail 80 k3d-sre-lab-server-0
```

Recovery used in this lab: delete the empty failed cluster with `k3d cluster delete sre-lab`, then create it with the image in section 2. The new node became Ready and the initial restart count was 0. The underlying cause of the permission failure was not established.

## 8. Scope and limitations

- Manual scaling only. No HPA test.
- Persistent storage is disabled. Pod deletion can cause loss of metrics or dashboards.
- Alertmanager and Pushgateway are disabled to reduce resource use.
- Only the three supplied Grafana screenshots are included. Other results come from terminal output.
- Helm values files reproduce the lab instructions; the live release values were not exported for comparison.
- The Prometheus chart version is pinned to the observed version. The Grafana chart and NGINX image are not pinned to exact versions.

## 9. Optional cleanup

Run only when the lab and evidence collection are complete. This deletes the cluster and its workloads.

```bash
k3d cluster delete sre-lab
```
