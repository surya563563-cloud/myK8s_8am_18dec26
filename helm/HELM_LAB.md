# Helm Lab - turn the myjavaapp YAML into a Helm chart

**Goal:** deploy the online-booking Java app with one Helm chart instead of
applying `mydeploy.yml` and `mySVCdeploy.yml` separately, then upgrade it, roll
it back, and remove it.

**Prerequisites:** a running Kubernetes cluster (minikube, kind, or EKS),
`kubectl` configured for that cluster, and `kubectl get nodes` working. Run
commands from the repository root unless a step says otherwise.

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

`deployment.yaml` and `service.yaml` are Helm templates based on
`mydeploy.yml` and `mySVCdeploy.yml`. The values files provide different
settings to the same templates:

- `values.yaml`: shared defaults.
- `values-dev.yaml`: one replica, public image `maha4iac/myonlinebooking:2`,
  and NodePort `30002`.
- `values-prod.yaml`: three replicas, private ECR image and `ecr-secret` pull
  secret, and a `LoadBalancer` Service.
- `NOTES.txt`: prints release-specific access and verification instructions.

The production values assume the ECR image is
`992558785875.dkr.ecr.us-east-2.amazonaws.com/myonlinebooking:2`. Confirm that
repository and tag exist in your account; change `image.repository` in
`values-prod.yaml` if the ECR repository name differs.

## 1. Install Helm

### Windows with Chocolatey

Open **PowerShell as Administrator**. Chocolatey must already be installed.
Verify it, then install Helm:

```powershell
choco --version
choco install kubernetes-helm --yes
```

To upgrade an existing Chocolatey installation:

```powershell
choco upgrade kubernetes-helm --yes
```

Open a new terminal (or run `refreshenv` if available), then verify Helm:

```powershell
helm version
```

If you do not have administrator rights and `winget` is available:

```powershell
winget install --id Helm.Helm -e --scope user
```

### macOS and Linux

macOS with Homebrew:

```sh
brew install helm
```

Linux / EC2, using Helm's install script:

```sh
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify the installation:

```sh
helm version
```

Helm 3 and Helm 4 use the local kubeconfig to communicate with Kubernetes;
Helm itself does not need to be installed inside the cluster.

## 2. Inspect the chart

In PowerShell:

```powershell
Get-Content .\helm\myjavaapp\values.yaml
Get-Content .\helm\myjavaapp\templates\deployment.yaml
```

For example, the original manifest settings map to the chart as follows:

| Original manifest | Helm template/value |
| --- | --- |
| `replicas: 2` | `replicas: {{ .Values.replicaCount }}` |
| Fixed image reference | `{{ .Values.image.repository }}:{{ .Values.image.tag }}` |
| `name: myjavaapp-deploy` | `{{ include "myjavaapp.fullname" . }}` |
| `namespace: production` | Namespace passed with `--namespace` / `-n` |

The chart is already created. To scaffold a new chart in a different
directory, use `helm create myjavaapp`, then replace its sample templates and
values with the application configuration. Do not run `helm create` over this
existing chart.

## 3. Lint and preview before installing

Lint the chart:

```powershell
helm lint .\helm\myjavaapp
```

Expect `1 chart(s) linted, 0 chart(s) failed` (Helm may also show non-fatal
recommendations).

Render development manifests without installing them:

```powershell
helm template booking-dev .\helm\myjavaapp --namespace dev -f .\helm\myjavaapp\values-dev.yaml
```

Check for a Deployment with one replica and image
`maha4iac/myonlinebooking:2`, and a NodePort Service with `nodePort: 30002`.

Preview production too:

```powershell
helm template booking-prod .\helm\myjavaapp --namespace production -f .\helm\myjavaapp\values-prod.yaml
```

It should render three replicas, the configured ECR image,
`imagePullSecrets: ecr-secret`, and a `LoadBalancer` Service with no fixed
`nodePort`. Both environments use the same templates.

## 4. Install the development release

Check the current cluster context and nodes before installing:

```powershell
kubectl config current-context
kubectl get nodes -o wide
```

Install the release. `--wait` waits for the Deployment to become ready and
reports a timeout if the pods cannot start:

```powershell
helm install booking-dev .\helm\myjavaapp -f .\helm\myjavaapp\values-dev.yaml --namespace dev --create-namespace --wait --timeout 5m
```

Helm prints the message in `NOTES.txt`. Check the release and resources:

```powershell
helm list --namespace dev
helm status booking-dev --namespace dev
kubectl get deployment,service,pods --namespace dev -o wide
kubectl get pods --namespace dev -l app.kubernetes.io/instance=booking-dev
```

The Service is named `booking-dev-myjavaapp`; it listens on port 8080 and
NodePort 30002. If the node is reachable, open
`http://<node-ip>:30002/mahaLogin/`. Find node addresses with
`kubectl get nodes -o wide`. On minikube:

```powershell
minikube service booking-dev-myjavaapp --namespace dev --url
```

On EKS with private nodes, or when the NodePort is not reachable, use
port-forwarding in a separate terminal and leave it running:

```powershell
kubectl port-forward service/booking-dev-myjavaapp 18080:8080 --namespace dev
```

Then open `http://localhost:18080/mahaLogin/`.

## 5. Upgrade to revision 2

Scale to three replicas without editing a values file:

```powershell
helm upgrade booking-dev .\helm\myjavaapp -f .\helm\myjavaapp\values-dev.yaml --set replicaCount=3 --namespace dev --wait --timeout 5m
kubectl rollout status deployment/booking-dev-myjavaapp --namespace dev --timeout=5m
kubectl get pods --namespace dev -l app.kubernetes.io/instance=booking-dev
```

Helm applies values in this order: chart defaults, values files, then `--set`.
Therefore, `--set replicaCount=3` overrides `replicaCount: 1` in the dev file.
Pass the environment values file on every upgrade to retain its image and
Service settings.

## 6. Inspect history and roll back

Inspect release revisions and roll back to the initial one-replica revision:

```powershell
helm history booking-dev --namespace dev
helm rollback booking-dev 1 --namespace dev --wait --timeout 5m
helm history booking-dev --namespace dev
kubectl rollout status deployment/booking-dev-myjavaapp --namespace dev --timeout=5m
kubectl get deployment booking-dev-myjavaapp --namespace dev
```

A rollback creates a new revision; it does not erase history. After the
upgrade and rollback above, history contains revision 1, revision 2, and a
new rollback revision.

## 7. Uninstall the development release

Remove the Helm release and its managed resources:

```powershell
helm uninstall booking-dev --namespace dev
kubectl get deployment,service,pods --namespace dev
```

The `dev` namespace remains; uninstalling a release does not remove its
namespace.

## 8. Optional: install production from ECR

The production image is private. Before installing, make sure the image
exists and create or refresh `ecr-secret` in the `production` namespace. This
PowerShell example requires AWS CLI credentials with permission to retrieve an
ECR login token. ECR login tokens expire after 12 hours; refresh the secret
when needed.

```powershell
kubectl create namespace production --dry-run=client -o yaml | kubectl apply -f -
$ecrPassword = aws ecr get-login-password --region us-east-2
kubectl create secret docker-registry ecr-secret `
  --namespace production `
  --docker-server=992558785875.dkr.ecr.us-east-2.amazonaws.com `
  --docker-username=AWS `
  --docker-password=$ecrPassword `
  --dry-run=client -o yaml | kubectl apply -f -
Remove-Variable ecrPassword
```

Install or upgrade production:

```powershell
helm upgrade --install booking-prod .\helm\myjavaapp -f .\helm\myjavaapp\values-prod.yaml --namespace production --create-namespace
```

The Service type is `LoadBalancer`. On EKS, provisioning an address may take
several minutes and requires the cluster's AWS load-balancer integration and
network configuration.

```powershell
helm status booking-prod --namespace production
kubectl get deployment,service,pods --namespace production -o wide
kubectl get service booking-prod-myjavaapp --namespace production --watch
```

Inspect values and the rendered release manifest:

```powershell
helm get values booking-prod --namespace production
helm get manifest booking-prod --namespace production
```

Upgrade production with the same values file. `--atomic` rolls back a failed
upgrade; `--wait` waits for resources to become ready:

```powershell
helm upgrade booking-prod .\helm\myjavaapp -f .\helm\myjavaapp\values-prod.yaml --namespace production --atomic --wait --timeout 10m
```

Uninstall production when it is no longer needed:

```powershell
helm uninstall booking-prod --namespace production
```

## Troubleshooting

| Symptom | Check / fix |
| --- | --- |
| NodePort `30002` is already allocated | Run `kubectl get services --all-namespaces`; change `service.nodePort` in `values-dev.yaml` to an unused port in the cluster's NodePort range, then upgrade. |
| `cannot re-use a name that is still in use` | The release exists already. Use `helm upgrade` / `helm upgrade --install`, or uninstall it if it is no longer needed. |
| Production pods show `ImagePullBackOff` | Run `kubectl describe pod`; confirm the ECR image exists and `ecr-secret` is valid in the same namespace. Refresh the secret if its token expired. |
| Pods remain `Pending` | Check `kubectl get nodes`, `kubectl describe pod`, and namespace events for scheduling or capacity issues. |
| Service has no endpoints | Compare Service selectors and pod labels with `kubectl get service booking-dev-myjavaapp --namespace dev -o yaml` and `kubectl get pods --namespace dev --show-labels`; inspect with `kubectl get endpoints booking-dev-myjavaapp --namespace dev`. |
| Namespace does not exist | Add `--create-namespace` to the install command or create the namespace first. |

## Optional exercise

Create `helm/myjavaapp/values-test.yaml`:

```yaml
replicaCount: 2

service:
  type: NodePort
  nodePort: 30003
```

While `booking-dev` is running, install a second release in a separate
namespace:

```powershell
helm install booking-test .\helm\myjavaapp -f .\helm\myjavaapp\values-test.yaml --namespace test --create-namespace --wait --timeout 5m
helm list --all-namespaces
```

The releases are isolated by namespace and use different NodePorts (`30002`
and `30003`). Remove the exercise release when finished:

```powershell
helm uninstall booking-test --namespace test
```

## Optional: package and push the chart to ECR OCI

This is separate from pushing the application image. An ECR repository named
`myjavaapp` must exist, and the AWS identity must have permission to push.

```powershell
helm package .\helm\myjavaapp
aws ecr get-login-password --region us-east-2 | helm registry login --username AWS --password-stdin 992558785875.dkr.ecr.us-east-2.amazonaws.com
helm push .\myjavaapp-0.1.0.tgz oci://992558785875.dkr.ecr.us-east-2.amazonaws.com
```
