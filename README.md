# Zomato App Deployment on Kubernetes

Deployed a Node.js Zomato clone application on a self-managed Kubernetes cluster through a full CI/CD pipeline with security scanning and live observability.

---

## Pipeline Overview

Two-stage deployment pipeline built with Jenkins, Docker, Kubernetes, SonarQube, Trivy, Prometheus, and Grafana.

---

## Stage 1 — Docker Deployment

- Dockerfile built for the Node.js app
- Docker image pushed to registry
- App deployed as a containerized service

---

## Stage 2 — Kubernetes Deployment

- Jenkins CI pipeline triggered on every commit
- SonarQube static code analysis with quality gate
- Trivy vulnerability scan on the Docker image
- OWASP dependency check for known CVEs
- Kubernetes manifests applied for deployment
- Horizontal Pod Autoscaling (HPA) configured
- Load-balanced Services for traffic distribution
- Prometheus scrapes metrics from the cluster
- Grafana dashboards for live monitoring

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Jenkins | CI/CD pipeline |
| Docker | Containerization |
| Kubernetes | Orchestration |
| SonarQube | Static code analysis |
| Trivy | Container vulnerability scanning |
| OWASP | Dependency security check |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |

---

## Project Structure

```
├── Kubernetes/
│   ├── deployment.yaml
│   ├── node-service.yaml
│   └── service.yaml
├── src/                  # React app source
├── public/               # Static assets
├── Dockerfile            # Container build config
├── jenkinsfile           # Jenkins CI/CD pipeline
└── package.json
```
