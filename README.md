# Go Web Application — DevOpsified

A Go-based web application packaged with Docker and deployed to Azure Kubernetes Service (AKS). This repository demonstrates an end-to-end DevOps workflow using GitHub Actions for CI/image publishing and Argo CD with Helm for GitOps-based Kubernetes synchronization.

> **Project outcome:** source code → automated build and tests → code-quality checks → Docker image publishing → Helm chart update → Argo CD synchronization to AKS.

## Project overview

The application is written in Go and uses the standard `net/http` package to serve static pages. The DevOps implementation adds containerization, Kubernetes deployment resources, a Helm chart, an automated CI workflow, and Argo CD.

### Technology stack

| Area | Tools |
|---|---|
| Application | Go, `net/http`, HTML/CSS |
| Containerization | Docker, Distroless runtime image |
| Container registry | Docker Hub |
| CI | GitHub Actions |
| Code quality | golangci-lint |
| Orchestration | Kubernetes on Azure Kubernetes Service (AKS) |
| Packaging | Helm |
| GitOps / CD | Argo CD |
| Ingress | NGINX Ingress Controller |

## Architecture

```text
Developer
   |
   | git push
   v
GitHub repository (main)
   |
   +---------------- GitHub Actions ----------------+
   |                                                 |
   |  Build + Go tests                               |
   |  Code-quality analysis (golangci-lint)          |
   |  Build Docker image                              |
   |  Push image to Docker Hub                        |
   |  Update image tag in Helm values                 |
   +-------------------------------------------------+
                           |
                           v
                 Helm chart in GitHub
                           |
                           v
                    Argo CD (GitOps)
                           |
                           | automated sync
                           v
                 Azure Kubernetes Service
                           |
                    NGINX Ingress
                           |
                     Kubernetes Service
                           |
                     Go application Pod
                           |
                    Container port 8080
```

GitHub Actions builds and publishes the image and updates the Helm chart tag. Argo CD watches the repository and synchronizes the Kubernetes resources from the chart. The workflow does not directly run `kubectl` against AKS.

## Application routes

The Go server listens on port **8080** and serves these routes:

| Route | Page |
|---|---|
| `/home` | Home |
| `/courses` | Courses |
| `/about` | About the author |
| `/contact` | Contact |

The application does not register a handler for `/`; use one of the routes above when testing.

## Run locally

### Prerequisites

- Go installed
- Git

Clone the repository and run the application:

```bash
git clone https://github.com/reddynaveen0106/go-web-app.git
cd go-web-app
go run main.go
```

Open:

- http://localhost:8080/home
- http://localhost:8080/courses
- http://localhost:8080/about
- http://localhost:8080/contact

Run the Go tests:

```bash
go test ./...
```

## Build and run with Docker

Build the image:

```bash
docker build -t go-web-app:v1 .
```

Run the container:

```bash
docker run -d --name go-web-app -p 8080:8080 go-web-app:v1
```

Open http://localhost:8080/courses.

To view container logs:

```bash
docker logs go-web-app
```

The Dockerfile uses a Go build stage and a Distroless runtime image. The image published by the CI workflow is:

`naveenreddy05/go-web-app:<github-run-id>`

Docker Hub repository: https://hub.docker.com/r/naveenreddy05/go-web-app

## Kubernetes deployment

Kubernetes manifests are in `k8s/manifests/`:

- `deployments.yaml` — creates the Go application Deployment.
- `service.yaml` — exposes the Pods internally through a ClusterIP Service.
- `ingress.yaml` — defines HTTP routing through the NGINX Ingress Controller.

The application container listens on port **8080**. The Kubernetes Service exposes port **80** and forwards traffic to target port **8080**.

To apply the standalone manifests to the current kubectl context:

```bash
kubectl apply -f k8s/manifests/
```

Check the resources:

```bash
kubectl get pods,deployments,services,ingress -n default
```

> The manifests are provided as a direct Kubernetes deployment option. The GitOps deployment described below uses the Helm chart.

## Helm

The Helm chart is located at:

`helm/go-web-app-chart/`

Useful validation and rendering commands:

```bash
helm lint helm/go-web-app-chart
helm template go-web-app helm/go-web-app-chart
```

Install or upgrade the release manually (if you are not using Argo CD to manage it):

```bash
helm upgrade --install go-web-app ./helm/go-web-app-chart \
  --namespace default
```

Avoid managing the same application resources simultaneously with a manual Helm release and Argo CD. Choose one controller of ownership; this project uses Argo CD for GitOps synchronization.

## CI/CD with GitHub Actions

Workflow file: `.github/workflows/cicd.yaml`

The workflow is triggered by pushes to the `main` branch, with configured path exclusions. It contains these jobs:

1. **build** — checks out the repository, sets up Go, builds the application, and runs `go test ./...`.
2. **code-quality** — runs golangci-lint.
3. **push** — authenticates to Docker Hub, builds the Docker image, and publishes it using the GitHub Actions run ID as the image tag.
4. **update-newtag-in-helm-chart** — updates the image tag in `helm/go-web-app-chart/values.yaml` and commits that change to the repository.

### GitHub Actions secrets

Configure the following repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token with image push permission |
| `TOKEN` | GitHub token used by the workflow to commit the updated Helm values file |

Never put tokens, passwords, kubeconfigs, or cloud credentials in the repository or README.

## GitOps deployment with Argo CD

Argo CD is configured to watch this repository and use:

- **Repository:** `https://github.com/reddynaveen0106/go-web-app.git`
- **Branch:** `main`
- **Chart path:** `helm/go-web-app-chart`
- **Values file:** `values.yaml`
- **Destination namespace:** `default`
- **Destination cluster:** the in-cluster Kubernetes API used by Argo CD

Automated synchronization is enabled. When the Helm chart changes in Git, Argo CD detects the new revision and reconciles the application resources in AKS.

Useful checks:

```bash
kubectl get applications -n argocd
kubectl get pods,deployments,services,ingress -n default
kubectl get svc -n ingress-nginx
```

## Access the deployed application

The application was tested through the NGINX Ingress Controller using:

`http://go-web-app.local/about`

The local hostname must resolve to the current public IP address of the NGINX Ingress LoadBalancer. For a local lab, add an entry to the client machine's hosts file (replace the example IP with the current LoadBalancer IP):

```text
<NGINX-INGRESS-LOADBALANCER-IP> go-web-app.local
```

On Windows, the hosts file is:

`C:\Windows\System32\drivers\etc\hosts`

The public IP can change if the LoadBalancer is recreated. Check it with:

```bash
kubectl get svc -n ingress-nginx
```

This hostname is a local/lab mapping, not a publicly resolvable DNS name. The Argo CD dashboard is a separate service from the Go application; secure its public access and administrative credentials.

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
├── static/
├── Dockerfile
├── go.mod
├── main.go
├── main_test.go
└── README.md
```

## Screenshots to add

For a strong project portfolio, save screenshots in a folder such as `docs/images/` and embed them here. Prioritize these:

| Suggested filename | Screenshot to capture | What it demonstrates |
|---|---|---|
| `application-about.png` | The running application at `/about` or `/courses` | The deployed application is accessible |
| `github-actions-success.png` | Successful Actions run showing all jobs green | Build, quality, image publishing, and Helm tag update |
| `dockerhub-image.png` | Docker Hub repository showing a recently published image tag | Automated container publishing |
| `aks-workloads.png` | Terminal output for Pods, Deployment, Service, and Ingress | Kubernetes resources running in AKS |
| `argocd-healthy-synced.png` | Argo CD application tree showing Healthy and Synced | GitOps reconciliation and application health |
| `ingress-service-ip.png` | NGINX Ingress LoadBalancer Service showing its external IP | External entry point into the cluster |
| `helm-chart-files.png` | GitHub view of the Helm chart directory and values file | Kubernetes packaging and image tag configuration |

**Screenshot tips**
- Capture the successful state, not failed or intermediate troubleshooting screens.
- Keep terminal output readable and crop out unrelated desktop/browser tabs.
- Do not include passwords, access tokens, kubeconfig contents, subscription secrets, or other credentials.
- If an IP address or email is visible, decide whether you want it public before committing the image.
- Add screenshots only after saving the actual image files in `docs/images/`; use matching relative Markdown paths such as `![Argo CD application](docs/images/argocd-healthy-synced.png)`.

## Lessons learned

This project provided hands-on practice with container image builds, Kubernetes workload and networking resources, Helm chart configuration, CI workflow troubleshooting, Git synchronization, and Argo CD reconciliation. It also highlighted the importance of consistent image tags, correct namespace configuration, secure CI secrets, and clear ownership of Kubernetes resources.

## License

See the [LICENSE](LICENSE) file.
