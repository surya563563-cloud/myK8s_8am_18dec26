# Helm Lab: deploy `myjavaapp` with a Helm chart

**Goal:** deploy the online-booking Java app with one Helm release instead of
applying `mydeploy.yml` and `mySVCdeploy.yml` separately. Then upgrade the
release, roll it back, and remove it.

Run the commands in this guide from the repository root in PowerShell unless a
step says otherwise.

## Prerequisites

- A running Kubernetes cluster (for example, minikube, kind, or EKS).
- `kubectl` configured for the cluster; `kubectl get nodes` succeeds.
- Helm 3 or later.

## Step 1 - Install and check Helm

Install Helm using the package manager for your operating system:

| Operating system | Command |
| --- | --- |
| Windows with Chocolatey (Administrator PowerShell) | `choco install kubernetes-helm --yes` |
| Windows without administrator rights | `winget install --id Helm.Helm -e --scope user` |
| macOS with Homebrew | `brew install helm` |
| Linux / EC2 | `curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \| bash` |

Open a new terminal if needed, then confirm Helm and your Kubernetes context:

```powershell
helm version
kubectl config current-context
kubectl get nodes -o wide
```

Helm uses the same kubeconfig as `kubectl`; it does not need to be installed
inside the cluster.

## Step 2 - Inspect the chart

The chart is already in this repository:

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

View its defaults and Deployment template:

```powershell
Get-Content .\helm\myjavaapp\values.yaml
Get-Content .\helm\myjavaapp\templates\deployment.yaml
```

The templates use values and release information in place of fixed YAML:

| Original manifest setting | Chart setting |
| --- | --- |
| `replicas: 2` | `.Values.replicaCount` |
| Fixed image | `.Values.image.repository` and `.Values.image.tag` |
| Fixed resource name | Release name plus chart name, for example `booking-dev-myjavaapp` |
| `namespace: production` | Namespace passed to Helm with `--namespace` / `-n` |

The current settings are:

| Values file | Effective settings |
| --- | --- |
| `values.yaml` | 2 replicas; public image `maha4iac/myonlinebooking:2`; container/service port 8080; NodePort 30002 |
| `values-dev.yaml` | 2 replicas and NodePort 30002; inherits the default public image |
| `values-prod.yaml` | 3 replicas; private image `790281820597.dkr.ecr.us-east-2.amazonaws.com/myjavaapp:1`; pull secret `ecr-secret`; LoadBalancer Service |

Note: the comment in `values-dev.yaml` says “1 pod,” but its actual
`replicaCount` is 2. The original `mydeploy.yml` refers to the ECR image
`790281820597.dkr.ecr.us-east-2.amazonaws.com/myjavaapp:2`, while the chart's
development defaults use Docker Hub and the production values currently use
the ECR `:1` tag. Verify the image repository and tag you intend to run.

The chart does not hard-code a namespace. Helm creates names such as
`booking-dev-myjavaapp` from the release name `booking-dev` and chart name
`myjavaapp`.

## Step 3 - Lint and render before installing

Lint the chart:

```powershell
helm lint .\helm\myjavaapp
```

Render the development values locally. This prints Kubernetes YAML but does
not install anything:

```powershell
helm template booking-dev .\helm\myjavaapp --namespace dev -f .\helm\myjavaapp\values-dev.yaml
```

Check for a Deployment with 2 replicas and image
`maha4iac/myonlinebooking:2`, plus a NodePort Service on port 8080 with
`nodePort: 30002`.

Render production the same way:

```powershell
helm template booking-prod .\helm\myjavaapp --namespace production -f .\helm\myjavaapp\values-prod.yaml
```

It should have 3 replicas, the configured ECR image and `ecr-secret` pull
secret, and a LoadBalancer Service with no fixed nodePort. Both environments
use the same templates.

## Step 4 - Install the development release

Install the dev values in a separate namespace:

```powershell
helm install booking-dev .\helm\myjavaapp -f .\helm\myjavaapp\values-dev.yaml --namespace dev --create-namespace --wait --timeout 5m
```

`--wait` waits for the resources to become ready. Check the release and its
resources:

```powershell
helm list --namespace dev
helm status booking-dev --namespace dev
kubectl get deployment,service,pods --namespace dev -o wide
kubectl get pods --namespace dev -l release=booking-dev
```

The release should have 2 replicas. Its Service is named
`booking-dev-myjavaapp`, listens on port 8080, and uses NodePort 30002. To
access it through a reachable node, use:

```text
http://<node-ip>:30002/
```

Find node addresses with `kubectl get nodes -o wide`. If the app is served
under a context path such as `/mahaLogin/`, append that path to the URL. For
minikube, ask it for a service URL:

```powershell
minikube service booking-dev-myjavaapp --namespace dev --url
```

If the NodePort is not reachable, run this in a separate terminal and leave
it running:

```powershell
kubectl port-forward service/booking-dev-myjavaapp 18080:8080 --namespace dev
```

Then open `http://localhost:18080/` (or the app's context path, if required).

To try a different service type instead, pass an override at install time.
For example, `--set service.type=LoadBalancer` changes the Service type; this
requires a cluster that can provision a load balancer:

```powershell
helm install booking-dev .\helm\myjavaapp -f .\helm\myjavaapp\values-dev.yaml --set service.type=LoadBalancer --namespace dev --create-namespace --wait --timeout 5m
```

Use either the standard NodePort install or this override, not both.

## Step 5 - Upgrade to revision 2

Scale the dev release to 3 replicas without changing a values file:

```powershell
helm upgrade booking-dev .\helm\myjavaapp -f .\helm\myjavaapp\values-dev.yaml --set replicaCount=3 --namespace dev --wait --timeout 5m
kubectl rollout status deployment/booking-dev-myjavaapp --namespace dev --timeout=5m
kubectl get deployment booking-dev-myjavaapp --namespace dev
```

Helm combines chart defaults, the values file, then `--set`; the last value
wins. Pass `values-dev.yaml` on each upgrade to retain the dev image and
Service settings.

## Step 6 - Inspect history and roll back

Inspect revisions, then roll back to revision 1 (the original 2-replica
install):

```powershell
helm history booking-dev --namespace dev
helm rollback booking-dev 1 --namespace dev --wait --timeout 5m
helm history booking-dev --namespace dev
kubectl rollout status deployment/booking-dev-myjavaapp --namespace dev --timeout=5m
kubectl get deployment booking-dev-myjavaapp --namespace dev
```

The rollback restores the original replica count. It creates a new revision
rather than deleting the upgrade from history.

## Step 7 - Uninstall

Remove the release and its managed resources:

```powershell
helm uninstall booking-dev --namespace dev
kubectl get deployment,service,pods --namespace dev
```

The Deployment, pods, and Service are removed. The `dev` namespace remains.

## Step 8 (optional) - Install production from ECR

Production uses a private ECR image. Verify the image configured in
`values-prod.yaml` exists, then create or refresh `ecr-secret` in the
`production` namespace. This PowerShell example requires AWS CLI credentials
with permission to retrieve an ECR login token. The token expires after 12
hours.

```powershell
kubectl create namespace production --dry-run=client -o yaml | kubectl apply -f -
$ecrPassword = aws ecr get-login-password --region us-east-2
if ($LASTEXITCODE -ne 0) { throw "Could not retrieve the ECR login token." }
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

Check the release and wait for the load balancer address:

```powershell
helm status booking-prod --namespace production
kubectl get deployment,service,pods --namespace production -o wide
kubectl get service booking-prod-myjavaapp --namespace production --watch
```

LoadBalancer provisioning may take several minutes and requires the cluster's
AWS load-balancer integration and network configuration. To upgrade production,
pass its values file again:

```powershell
helm upgrade booking-prod .\helm\myjavaapp -f .\helm\myjavaapp\values-prod.yaml --namespace production --atomic --wait --timeout 10m
```

`--atomic` rolls back a failed upgrade. Remove the release when it is no
longer needed:

```powershell
helm uninstall booking-prod --namespace production
```

### Inspecting the production release

```powershell
helm status booking-prod --namespace production
helm get values booking-prod --namespace production
helm get manifest booking-prod --namespace production
```

### Optional: package and push the chart to ECR OCI

This is separate from pushing the application image. Create an ECR repository
named `myjavaapp` first, and use an AWS identity permitted to push to it:

```powershell
helm package .\helm\myjavaapp
aws ecr get-login-password --region us-east-2 | helm registry login --username AWS --password-stdin 790281820597.dkr.ecr.us-east-2.amazonaws.com
helm push .\myjavaapp-0.1.0.tgz oci://790281820597.dkr.ecr.us-east-2.amazonaws.com
```

## Troubleshooting

| Problem | Check / fix |
| --- | --- |
| NodePort 30002 is already allocated | Run `kubectl get services --all-namespaces`; select an unused port in the cluster's NodePort range and set `service.nodePort` in the values file. |
| Helm says the release name is already in use | Check `helm list --all-namespaces`; use `helm upgrade` for an existing release or uninstall it if it is no longer needed. |
| Production pods show `ImagePullBackOff` | Check `kubectl describe pod`, confirm the ECR image and tag exist, and verify `ecr-secret` is valid in the same namespace. Refresh it if the token expired. |
| Pods remain `Pending` | Check `kubectl get nodes`, `kubectl describe pod`, and namespace events for scheduling or capacity issues. |
| Service has no endpoints | Compare its selector and pod labels with `kubectl get service booking-dev-myjavaapp --namespace dev -o yaml` and `kubectl get pods --namespace dev --show-labels`; inspect with `kubectl get endpoints booking-dev-myjavaapp --namespace dev`. |
| Namespace does not exist | Add `--create-namespace` to `helm install` or create the namespace first. |

## Homework

1. Create `helm/myjavaapp/values-test.yaml` with 2 replicas and NodePort
   30003:

   ```yaml
   replicaCount: 2

   service:
     type: NodePort
     nodePort: 30003
   ```

2. While `booking-dev` is running, install a second release in namespace
   `test`:

   ```powershell
   helm install booking-test .\helm\myjavaapp -f .\helm\myjavaapp\values-test.yaml --namespace test --create-namespace --wait --timeout 5m
   ```

3. Run `helm list --all-namespaces` and compare the two releases. Their
   Kubernetes names are separated by release and namespace; their NodePorts
   must also differ because NodePorts are cluster-wide.

Remove the exercise release when finished:

```powershell
helm uninstall booking-test --namespace test
```
