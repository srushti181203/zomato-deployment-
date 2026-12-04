# Zomato App Deployment on Kubernetes

Deployed a Node.js Zomato clone application on a self-managed Kubernetes cluster through a full CI/CD pipeline with security scanning and live observability.

---

## Pipeline Stages

| Stage | Tool | What it does |
|---|---|---|
| Build & Push | Docker | Builds image and pushes to registry |
| Code Analysis | SonarQube | Static analysis with quality gate |
| Security Scan | Trivy | Scans Docker image for vulnerabilities |
| Dependency Check | OWASP | Checks for known CVEs in dependencies |
| Deploy | Kubernetes | Applies manifests to the cluster |
| Autoscaling | HPA | Scales pods based on load |
| Monitoring | Prometheus + Grafana | Live metrics and dashboards |

---

## Stage 1 — Docker Deployment

- Dockerfile built for the Node.js React app
- Docker image pushed to container registry
- App deployed as a containerized service on Ubuntu VM

---

## Stage 2 — Kubernetes Deployment

- Jenkins CI pipeline triggered on every commit via webhook
- SonarQube runs static code analysis — pipeline aborts if quality gate fails
- Trivy scans the Docker image for known vulnerabilities before deployment
- OWASP dependency check for CVEs in package dependencies
- Kubernetes `deployment.yaml` applied with rolling update strategy
- Horizontal Pod Autoscaling (HPA) configured for traffic spikes
- Load-balanced `Service` exposes the app externally
- Prometheus scrapes cluster and app metrics
- Grafana dashboards for live monitoring and alerting

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Jenkins | CI/CD pipeline automation |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| SonarQube | Static code analysis + quality gate |
| Trivy | Container image vulnerability scanning |
| OWASP | Dependency security audit |
| Prometheus | Metrics collection |
| Grafana | Monitoring and dashboards |
| Node.js + React | Application runtime |

---

## Project Structure

```
├── Kubernetes/
│   ├── deployment.yaml       # K8s deployment with HPA
│   ├── node-service.yaml     # NodePort service
│   └── service.yaml          # Load balancer service
├── src/                      # React app source code
├── public/                   # Static assets
├── Dockerfile                # Container build config
├── jenkinsfile               # Jenkins CI/CD pipeline definition
└── package.json              # Node.js dependencies
```

---

## Key Highlights

- **Security-first pipeline** — Trivy and OWASP checks run before any deployment proceeds
- **Quality gate** — SonarQube aborts the pipeline automatically if code quality fails
- **Zero-downtime deployments** — Kubernetes rolling update strategy
- **Auto-healing** — Kubernetes restarts failed pods automatically
- **Full observability** — Prometheus + Grafana give live visibility into the cluster
