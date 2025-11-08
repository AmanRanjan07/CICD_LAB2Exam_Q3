Kubernetes Deployment (short)

What this provides
- Kubernetes manifests for backend (`k8s/backend-deployment.yaml`), frontend (`k8s/frontend-deployment.yaml`) and an optional MySQL (simple) `k8s/mysql-deployment.yaml`.
- An Ansible playbook `ansible/playbook.yml` that applies the manifests using `kubectl` and waits for rollouts.

Assumptions & notes
- Backend image: `aman33544/backendlab2:latest` (Spring Boot, listens on 8080).
- Frontend image: `aman33544/exlab2:latest` (assumed to serve on container port 5173 for Vite; change targetPort in `k8s/frontend-deployment.yaml` if your image uses another port).
- The Spring Boot app needs a MySQL database. For quick testing the optional `k8s/mysql-deployment.yaml` deploys MySQL with an in-cluster Secret (placeholder values). For production, use a managed database or a proper PVC.

Quick-run (PowerShell)
1. Ensure `kubectl` can access your cluster (set `KUBECONFIG` environment variable if needed).

Run Ansible playbook (requires Ansible available on the control host):

```powershell
ansible-playbook .\ansible\playbook.yml
```

Or run `kubectl` directly:

```powershell
kubectl apply -f .\k8s
kubectl get pods -A
kubectl get svc
```

Verify
- Frontend Service `blood-frontend` is `LoadBalancer` type — get its external IP and open in browser.
- Backend is accessible inside cluster at `blood-backend:8080`.

Next steps
- Replace the placeholder Secret values in `k8s/mysql-deployment.yaml` with secure base64-encoded credentials or point the backend at an external DB.
- If your Docker Hub images expose different ports, tell me and I'll update the manifests. If you'd like I can also generate a CI workflow for automated build/push/deploy.

GitHub Actions (CI/CD)

I added a GitHub Actions workflow at `.github/workflows/ci-cd.yml` that builds and pushes the two images and then deploys the `k8s` manifests. Before using it, add these repository secrets:

- `DOCKERHUB_USERNAME` — your Docker Hub username (e.g. `aman33544`).
- `DOCKERHUB_TOKEN` — a Docker Hub access token (recommended) or password.
- `KUBECONFIG` — base64-encoded kubeconfig file contents (so the action can write it to $HOME/.kube/config). Example to create the secret locally:

```powershell
$k = Get-Content $env:USERPROFILE\\.kube\\config -Raw
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($k)) | clip
# Then paste into GitHub secret KUBECONFIG
```

The workflow will create a `dockerhub-creds` imagePull secret in the cluster so the deployments can pull the pushed images. If you prefer images to remain public, this is not required.
