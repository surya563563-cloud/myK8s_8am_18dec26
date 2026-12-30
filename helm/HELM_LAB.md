# Helm Lab: deploy `myjavaapp` with Helm

Use the chart in `helm/myjavaapp` to deploy the online-booking Java app as one
Helm release. In this lab, you will render and install the chart, upgrade it,
roll it back, and uninstall it. You do not need to apply `mydeploy.yml` or
`mySVCdeploy.yml` for the Helm deployment.

Run the commands in this guide from the repository root in PowerShell.

## Prerequisites

- A running Kubernetes cluster (for example, minikube, kind, or EKS).
- `kubectl` configured for the cluster; `kubectl get nodes` succeeds.
- Helm 3 or later; `helm version` succeeds.

If Helm is not installed and you use Windows Package Manager, install it with:

```powershell
winget install --id Helm.Helm -e --scope user
```

Open a new terminal if needed, then verify the tools and cluster:

```powershell
helm version
kubectl config current-context
kubectl get nodes -o wide
```

## Chart layout and settings

```text
helm/
├── HELM_LAB.md
└── myjavaapp/
    ├── Chart.yaml
    ├── .helmignore
    ├── values.yaml
    ├── values-dev.yaml
    ├── values-prod.yaml
    └── templates/
        ├── _helpers.tpl
        ├── deployment.yaml
        ├── service.yaml
        └── NOTES.txt
```

The chart templates a Deployment and Service from shared defaults and
environment-specific values:

| File | Settings |
| --- | --- |
| `values.yaml` | 2 replicas, image `maha4iac/myonlinebooking:2`, container and service port 8080, NodePort 30002 |
| `values-dev.yaml` | NodePort 30002; inherits the default image and replica count (2) |
| `values-prod.yaml` | 3 replicas, private ECR image `790281820597.dkr.ecr.us-east-2.amazonaws.com/myjavaapp:1`, pull secret `ecr-secret`, LoadBalancer Service |

The original `mydeploy.yml` uses the ECR image ending in `myjavaapp:2`; the
chart's development defaults use the Docker Hub image above, and its
production values use the ECR image ending in `myjavaapp:1`. Confirm the
repository and tag you intend to deploy exist, and update the corresponding
values file if they differ.

The chart does not hard-code a namespace. Pass one with `--namespace` (`-n`).
For a release named `booking-dev`, Helm names the resources
`booking-dev-myjavaapp`.

## 1. Lint and render the chart

Lint the chart:

```powershell
helm lint .\myjavaapp
```

Render the development configuration locally without installing it:

```powershell
helm template booking-dev .\myjavaapp --namespace dev -f \myjavaapp\values-dev.yaml
```

The rendered Deployment should have 2 replicas and use
`maha4iac/myonlinebooking:2`. The Service should be type `NodePort`, listen on
port 8080, and use nodePort 30002.

Render the production configuration too:

```powershell
helm template booking-prod .\myjavaapp --namespace production -f \myjavaapp\values-prod.yaml
```

It should have 3 replicas, the configured ECR image and pull secret, and a
`LoadBalancer` Service without a fixed nodePort.

## 2. Install the development release

Install the chart in its own namespace. `--wait` waits for its resources to
become ready; `--timeout` sets the maximum wait:

```powershell
helm install booking-dev .\myjavaapp -f \myjavaapp\values-dev.yaml --namespace dev --create-namespace --wait --timeout 5m
```

Check the Helm release and Kubernetes resources:

```powershell
helm list --namespace dev
helm status booking-dev --namespace dev
kubectl get deployment,service,pods --namespace dev -o wide
kubectl get pods --namespace dev -l release=booking-dev
```

The NodePort is 30002. To access it, use a reachable node address:

```text
http://<node-ip>:30002
```

Find node addresses with `kubectl get nodes -o wide`. For minikube, you can
ask it to open the service URL:

```powershell
minikube service booking-dev-myjavaapp --namespace dev --url
```

If the node's NodePort is not reachable, run this in a separate terminal and
leave it running:

```powershell
kubectl port-forward service/booking-dev-myjavaapp 18080:8080 --namespace dev
```

Then access `http://localhost:18080`.

## 3. Upgrade the release

Increase the development release to 3 replicas. Pass the values file again so
the development image and Service settings remain in effect:

```powershell
helm upgrade booking-dev .\myjavaapp -f \myjavaapp\values-dev.yaml --set replicaCount=3 --namespace dev --wait --timeout 5m
kubectl rollout status deployment/booking-dev-myjavaapp --namespace dev --timeout=5m
kubectl get deployment booking-dev-myjavaapp --namespace dev
```

Helm combines chart defaults, the values file, and then `--set`; therefore
`--set replicaCount=3` overrides the default value.

## 4. Inspect history and roll back

Review the release history, then roll back to the original install (revision
1):

```powershell
helm history booking-dev --namespace dev
helm rollback booking-dev 1 --namespace dev --wait --timeout 5m
helm history booking-dev --namespace dev
kubectl rollout status deployment/booking-dev-myjavaapp --namespace dev --timeout=5m
kubectl get deployment booking-dev-myjavaapp --namespace dev
```

A rollback creates a new revision; it does not erase the upgrade or earlier
history.

## 5. Uninstall the development release

Remove the release and the Kubernetes resources managed by it:

```powershell
helm uninstall booking-dev --namespace dev
kubectl get deployment,service,pods --namespace dev
```

The `dev` namespace remains after uninstalling the release.

## Optional: install the production release from ECR

Production uses a private ECR image, so verify the configured image exists and
create `ecr-secret` in the `production` namespace before installing. This
PowerShell example requires AWS CLI credentials with permission to retrieve
an ECR login token. The token expires after 12 hours; refresh the secret when
needed.

```powershell
kubectl create namespace production --dry-run=client -o yaml | kubectl apply -f -
$ecrPassword = aws ecr get-login-password --region us-east-2
kubectl create secret docker-registry ecr-secret `
  --namespace production `
  --docker-server=790281820597.dkr.ecr.us-east-2.amazonaws.com `
  --docker-username=AWS `
  --docker-password=$ecrPassword `
  --dry-run=client -o yaml | kubectl apply -f -
Remove-Variable ecrPassword
```

Install production:

```powershell
helm install booking-prod .\helm\myjavaapp -f .\helm\myjavaapp\values-prod.yaml --namespace production --create-namespace --wait --timeout 10m
```

Check the release and wait for the AWS load balancer address to appear:

```powershell
helm status booking-prod --namespace production
kubectl get deployment,service,pods --namespace production -o wide
kubectl get service booking-prod-myjavaapp --namespace production --watch
```

LoadBalancer provisioning can take several minutes and depends on the cluster's
AWS load-balancer integration and network configuration. Uninstall production
when it is no longer needed:

```powershell
helm uninstall booking-prod --namespace production
```

## Troubleshooting

| Symptom | Check / fix |
| --- | --- |
| NodePort 30002 is already allocated | Run `kubectl get services --all-namespaces`; set `service.nodePort` in the selected values file to an unused port in the cluster's NodePort range, then upgrade the release. |
| Helm says the release name is already in use | Check `helm list --all-namespaces`; use `helm upgrade` for an existing release or uninstall it if it is no longer needed. |
| Production pods show `ImagePullBackOff` | Run `kubectl describe pod` and check the ECR image reference and tag, and that `ecr-secret` exists and is valid in the same namespace. |
| Pods remain `Pending` | Check `kubectl get nodes`, `kubectl describe pod`, and namespace events for scheduling or capacity issues. |
| Service has no endpoints | Compare Service selectors and pod labels with `kubectl get service booking-dev-myjavaapp --namespace dev -o yaml` and `kubectl get pods --namespace dev --show-labels`; inspect endpoints with `kubectl get endpoints booking-dev-myjavaapp --namespace dev`. |
| Namespace does not exist | Add `--create-namespace` to the install command or create the namespace first. |
