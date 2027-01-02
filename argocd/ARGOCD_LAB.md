# Argo CD Lab: deploy `myjavaapp` with GitOps

Argo CD watches this GitHub repository and deploys the Helm chart from
`helm/myjavaapp`. Make application changes in Git rather than running
`helm install` from your workstation.

## Prerequisites

- A Kubernetes cluster and a working `kubectl` context.
- Helm CLI (optional; useful for checking whether an older Helm release is
  still managing the app).
- Argo CD installed in the cluster.
- Network access from Argo CD to this GitHub repository. If the repository is
  private, configure repository credentials in Argo CD before continuing.

Run commands from the repository root in PowerShell unless noted otherwise:

```powershell
kubectl config current-context
kubectl get nodes
```

## 1. Install Argo CD (if it is not already installed)

```powershell
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd --watch
```

Wait for the Argo CD pods to start, then press Ctrl+C. The server provides the
UI/API, the repo server clones Git and renders the Helm chart, and the
application controller compares the live cluster with Git and syncs changes.

If the `argocd` namespace already exists, do not recreate it; continue with
the existing installation.

## 2. Open the UI and get the initial password

Port 8080 may already be in use on your computer. This guide uses local port
18080 for the Argo CD UI:

```powershell
kubectl port-forward svc/argocd-server -n argocd 18080:443
```

Keep that terminal open. In another PowerShell terminal, retrieve and decode
the initial admin password:

```powershell
$encodedPassword = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encodedPassword))
```

Sign in at <https://localhost:18080> as `admin`. Your browser may show a
certificate warning because the local port-forward uses Argo CD's HTTPS
endpoint.

To use the Argo CD CLI, install it separately and log in with:

```powershell
argocd login localhost:18080 --username admin --insecure
```

## 3. Check the Applications

The manifests in `argocd/` point to this repository's `main` branch and the
`helm/myjavaapp` chart:

- `application-dev.yaml` deploys `values-dev.yaml` to `dev`, with automated
  sync, pruning, and self-healing.
- `application-prod.yaml` deploys `values-prod.yaml` to `production` and
  requires a manual sync.

The development Application has a finalizer, so deleting it also removes its
managed resources. The production Application does not have a finalizer;
production resources must be removed explicitly during cleanup.

## 4. Hand development over to Argo CD

Do not manage the same application with both a Helm release and Argo CD.
Check for an existing Helm release first:

```powershell
helm list --all-namespaces
```

If `booking-dev` is listed in namespace `dev` and you intend to hand it over,
remove only that release before applying the Argo CD Application:

```powershell
helm uninstall booking-dev --namespace dev
```

Apply the development Application:

```powershell
kubectl apply -f .\argocd\application-dev.yaml
kubectl get applications -n argocd
kubectl get deployment,service,pods -n dev
```

The Application should become `Synced` and `Healthy`. It deploys two replicas
by default and exposes `booking-dev-myjavaapp` on NodePort 30002. Argo CD
renders Helm templates; it does not create a Helm release with `helm install`.

To open the app through a local tunnel, use a different local port from the
Argo CD UI:

```powershell
kubectl port-forward service/booking-dev-myjavaapp -n dev 18081:8080
```

Open <http://localhost:18081/mahaLogin/>. If the app's context path differs,
use the path configured by the application.

## 5. Deploy changes through Git

Edit `helm/myjavaapp/values-dev.yaml` (for example, change `replicaCount`),
then commit and push the change to `main`:

```powershell
git add .\helm\myjavaapp\values-dev.yaml
git commit -m "dev: update application values"
git push
```

Argo CD periodically checks Git. To request an immediate refresh, use the UI
or the CLI:

```powershell
argocd app get booking-dev --refresh
argocd app wait booking-dev
kubectl get pods -n dev
```

With automated sync and self-healing enabled, Argo CD applies Git changes and
reverts manual changes to managed resources. To roll back a Git change, use
`git revert`, then push the revert:

```powershell
git revert HEAD
git push
```

## 6. Optional: deploy production with manual sync

Production uses the private ECR image
`790281820597.dkr.ecr.us-east-2.amazonaws.com/myjavaapp:2` and requires an
`ecr-secret` in the `production` namespace. ECR login tokens expire, so
refresh the secret when necessary. This PowerShell example requires AWS CLI
credentials with permission to retrieve an ECR login token:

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

If a Helm release named `booking-prod` is already managing this application,
inspect it and remove that release before handing production to Argo CD. Do
not run Helm and Argo CD against the same resources at the same time.

Apply the production Application:

```powershell
kubectl apply -f .\argocd\application-prod.yaml
kubectl get application booking-prod -n argocd
```

Production is not automatically synced. Review the change, then sync it in
the Argo CD UI or run:

```powershell
argocd app sync booking-prod
argocd app wait booking-prod
kubectl get deployment,service,pods -n production
kubectl get service booking-prod-myjavaapp -n production
```

The LoadBalancer Service listens on port 8080. On AWS, wait for its external
address and use the app's configured context path. LoadBalancer provisioning
requires the cluster's cloud integration and can take several minutes.

## 7. Cleanup

Deleting the development Application cascades to the resources it manages.
The production Application has no finalizer, so delete its managed
Deployment and Service explicitly first; deleting the Service also releases
its cloud load balancer:

```powershell
kubectl delete -f .\argocd\application-dev.yaml
kubectl delete deployment,service booking-prod-myjavaapp -n production
kubectl delete -f .\argocd\application-prod.yaml
kubectl delete namespace dev production
```

Only remove Argo CD itself if this is a dedicated lab cluster and no other
applications depend on it:

```powershell
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl delete namespace argocd
```

## Troubleshooting

| Problem | Check / fix |
| --- | --- |
| Port-forward cannot bind local port 8080 | Use `18080:443` for the Argo CD UI. Use another unused local port if 18080 is also occupied. |
| Argo CD cannot find the repository | Verify the repository URL and branch; configure repository credentials if it is private. |
| `values-dev.yaml` or `values-prod.yaml` is not found | The Application source path must be `helm/myjavaapp`; the values filename is relative to that chart path. |
| Pods show `ImagePullBackOff` | Check the image tag and, for production, confirm `ecr-secret` exists in `production` and its ECR token is current. |
| A change pushed to Git has not appeared | Refresh the Application in the UI or run `argocd app get booking-dev --refresh`. |
| Application is stuck deleting | Check remaining resources and events in the destination namespace before changing finalizers. |
| Port-forward stops | Keep its terminal open; restart the command if the terminal closes or the target pod restarts. |

## Optional exercise

Create `helm/myjavaapp/values-test.yaml` with one replica and NodePort 30003,
then create `argocd/application-test.yaml` targeting namespace `test`. Push
both files to Git and apply the Application. NodePorts are cluster-wide, so
choose a port that is not already allocated.
