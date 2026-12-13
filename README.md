# Go Web Application — DevOpsified

A Go-based web application containerized with Docker and deployed to Azure Kubernetes Service (AKS). This project demonstrates an end-to-end DevOps workflow using GitHub Actions for CI and image publishing, Helm for Kubernetes packaging, and Argo CD for GitOps-based continuous delivery.

**Workflow:** Git push → build and test → code-quality checks → Docker image push → Helm image-tag update → Argo CD sync → AKS deployment.

## Technology stack

| Area | Technology |
|---|---|
| Application | Go, net/http, HTML/CSS |
| Containerization | Docker, Distroless runtime image |
| Registry | Docker Hub |
| CI | GitHub Actions |
| Code quality | golangci-lint |
| Container orchestration | Kubernetes, Azure Kubernetes Service (AKS) |
| Packaging | Helm |
| GitOps / CD | Argo CD |
| Ingress | NGINX Ingress Controller |

## Architecture

```text
Developer
   | git push
   v
GitHub repository (main)
   |
   +------------- GitHub Actions ------------------+
   | Build + Go tests                               |
   | Code-quality analysis                          |
   | Build and push Docker image to Docker Hub      |
   | Update image tag in Helm values.yaml           |
   +-----------------------------------------------+
                           |
                           v
                  Helm chart in GitHub
                           |
                           v
                      Argo CD
                  (automated GitOps sync)
                           |
                           v
                  Azure Kubernetes Service
                           |
                    NGINX Ingress
                           |
                  Kubernetes Service
                           |
                  Go application Pod
                       port 8080
```

GitHub Actions builds and publishes the image and commits the new image tag to the Helm values file. Argo CD monitors the Git repository and reconciles the chart resources in AKS. The pipeline does not directly deploy with kubectl.

## Application routes

The Go web server listens on port **8080**.

| Route | Page |
|---|---|
| `/home` | Home |
| `/courses` | Courses |
| `/about` | About the author |
| `/contact` | Contact |

Use one of these registered routes when testing; the root path `/` is not configured as an application page.

## Run locally

Prerequisites: Go and Git.

```bash
git clone https://github.com/reddynaveen0106/go-web-app.git
cd go-web-app
go run main.go
```

Open http://localhost:8080/courses.

Run tests:

```bash
go test ./...
```

## Build and run with Docker

```bash
docker build -t go-web-app:v1 .
docker run -d --name go-web-app -p 8080:8080 go-web-app:v1
```

Open http://localhost:8080/courses. View logs with:

```bash
docker logs go-web-app
```

The Dockerfile uses a Go build stage and a Distroless runtime image. The CI workflow publishes images to [Docker Hub](https://hub.docker.com/r/naveenreddy05/go-web-app), using the GitHub Actions run ID as the image tag.

## Kubernetes deployment

The standalone Kubernetes manifests are in `k8s/manifests/`:

- `deployments.yaml` — application Deployment.
- `service.yaml` — internal ClusterIP Service.
- `ingress.yaml` — HTTP routing through NGINX Ingress.

The container listens on port **8080**. The Service exposes port **80** and forwards traffic to target port **8080**.

Apply the manifests to the currently selected kubectl context:

```bash
kubectl apply -f k8s/manifests/
kubectl get pods,deployments,services,ingress -n default
```

The manifests provide a direct Kubernetes deployment option. The GitOps deployment in this project uses the Helm chart. Avoid managing the same application resources simultaneously through a manual Helm release and Argo CD.

## Helm

Chart location: `helm/go-web-app-chart/`

Validate and render the chart:

```bash
helm lint helm/go-web-app-chart
helm template go-web-app helm/go-web-app-chart
```

For a manual install or upgrade when Argo CD is not managing the application:

```bash
helm upgrade --install go-web-app ./helm/go-web-app-chart --namespace default
```

## CI/CD — GitHub Actions

Workflow: `.github/workflows/cicd.yaml`

The workflow runs on pushes to `main` (subject to the workflow's configured path filters). It contains these jobs:

1. **build** — checks out the repository, sets up Go, builds the application, and runs `go test ./...`.
2. **code-quality** — runs golangci-lint.
3. **push** — builds the Docker image and pushes it to Docker Hub using the GitHub Actions run ID as the image tag.
4. **update-newtag-in-helm-chart** — updates `helm/go-web-app-chart/values.yaml` with the new image tag and commits the change.

### Required GitHub Actions secrets

Configure these under **Repository → Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token with push permission |
| `TOKEN` | GitHub token used by the workflow to commit the updated Helm values file |

Never commit tokens, passwords, kubeconfig files, service-principal credentials, or other secrets.

## GitOps — Argo CD

Argo CD is configured with the following source and destination:

- **Repository:** https://github.com/reddynaveen0106/go-web-app.git
- **Branch:** `main`
- **Chart path:** `helm/go-web-app-chart`
- **Values file:** `values.yaml`
- **Destination namespace:** `default`
- **Destination cluster:** the in-cluster Kubernetes API

Automated synchronization is enabled. When GitHub Actions updates the Helm chart image tag, Argo CD detects the new revision and reconciles the resources in AKS.

Useful checks:

```bash
kubectl get applications -n argocd
kubectl get pods,deployments,services,ingress -n default
kubectl get svc -n ingress-nginx
```

## Accessing the deployed application

The application was tested through the local ingress hostname:

**http://go-web-app.local/about**

For this local lab hostname to work, the client machine's hosts file must map `go-web-app.local` to the current public IP of the NGINX Ingress LoadBalancer. Replace the example IP below with the actual address:

```text
<NGINX-INGRESS-LOADBALANCER-IP> go-web-app.local
```

On Windows, edit `C:\\Windows\\System32\\drivers\\etc\\hosts` as Administrator. Check the current LoadBalancer address with:

```bash
kubectl get svc -n ingress-nginx
```

This is a local hosts-file mapping, not a publicly resolvable DNS name. The Argo CD dashboard is a separate service and should be protected with appropriate access controls; do not expose administrative credentials.

## Screenshots

Screenshots are stored in `screenshots/` and show the successful end-to-end result.

### Argo CD — Healthy and Synced

Argo CD application tree showing the application as Healthy and Synced, with its Kubernetes resources.

![Argo CD Healthy and Synced](screenshots/01-argocd-healthy-synced.png)

### Docker Hub — Published image tags

Docker Hub repository showing image tags published by the CI workflow.

![Docker Hub image tags](screenshots/02-dockerhub-image-tags.png)

### Application — About page

The Go web application opened through the local ingress hostname.

![Application About page](screenshots/03-application-about.png)

### Azure AKS — Running Pod

The application Pod in AKS, with its container in the Running state.

![AKS running application Pod](screenshots/04-aks-running-pod.png)

### GitHub Actions — Successful pipeline

Successful workflow run showing the build, code-quality, Docker push, and Helm chart update jobs.

![GitHub Actions successful pipeline](screenshots/05-github-actions-success.png)

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── cicd.yaml
├── helm/
│   └── go-web-app-chart/
│       ├── templates/
│       ├── Chart.yaml
│       └── values.yaml
├── k8s/
│   └── manifests/
│       ├── deployments.yaml
│       ├── service.yaml
│       └── ingress.yaml
├── screenshots/
├── static/
├── Dockerfile
├── go.mod
├── main.go
├── main_test.go
└── README.md
```

## What this project demonstrates

- Building and packaging a Go application with a multi-stage Dockerfile and Distroless runtime.
- Automating build, test, code-quality, and image-publishing stages with GitHub Actions.
- Managing Kubernetes application configuration with Helm.
- Implementing GitOps-style continuous delivery using Argo CD.
- Deploying and validating an application on Azure Kubernetes Service.
- Troubleshooting image tags, namespaces, ingress routing, and Git synchronization.

## License

See [LICENSE](LICENSE).
