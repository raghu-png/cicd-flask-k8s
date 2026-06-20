# CI/CD Pipeline for Containerized Application

**Tech Stack:** Jenkins | Docker | Kubernetes | AWS EC2 | Git/GitHub

---

## Project Overview

This project demonstrates a fully automated CI/CD pipeline that builds, tests, and deploys a containerized Flask web application to a Kubernetes cluster on every code commit — with zero manual intervention.

---

## Architecture

```
Developer pushes code
        │
        ▼
   GitHub (Webhook)
        │
        ▼
   Jenkins Pipeline
   ┌────────────────────────────────┐
   │  Stage 1: Checkout             │
   │  Stage 2: Build Docker Image   │
   │  Stage 3: Test (health check)  │
   │  Stage 4: Push to DockerHub    │
   │  Stage 5: Deploy to K8s        │
   └────────────────────────────────┘
        │
        ▼
   Kubernetes Cluster (on AWS EC2)
   ┌──────────────────────────────┐
   │  2x Flask App Pods           │
   │  NodePort Service (port 80)  │
   └──────────────────────────────┘
```

---

## Repository Structure

```
├── app/
│   ├── app.py               # Flask application
│   └── requirements.txt     # Python dependencies
├── k8s/
│   ├── deployment.yaml      # Kubernetes Deployment (2 replicas)
│   └── service.yaml         # Kubernetes NodePort Service
├── Dockerfile               # Container build instructions
├── Jenkinsfile              # CI/CD pipeline definition
└── README.md
```

---

## Pipeline Stages

| Stage | Description |
|-------|-------------|
| **Checkout** | Pulls latest code from GitHub |
| **Build** | Builds Docker image tagged with Jenkins `BUILD_NUMBER` |
| **Test** | Runs container and hits `/health` endpoint to verify |
| **Push** | Pushes image to DockerHub (`raghu6764/cicd-flask-app`) |
| **Deploy** | Applies Kubernetes manifests; waits for rollout |

---

## Prerequisites

- Jenkins server with Docker and kubectl installed
- DockerHub account — add credentials in Jenkins as `dockerhub-creds`
- Kubernetes cluster running on AWS EC2 (kubeadm setup)
- GitHub webhook pointing to `http://<jenkins-ip>:8080/github-webhook/`

---

## How to Run Locally

```bash
# Clone the repo
git clone https://github.com/raghu6764/cicd-flask-k8s.git
cd cicd-flask-k8s

# Build and run Docker container
docker build -t cicd-flask-app .
docker run -p 5000:5000 cicd-flask-app

# App will be live at http://localhost:5000
```

---

## Key Concepts Demonstrated

- **Automated builds** triggered by GitHub webhooks on every commit
- **Docker containerization** with layer caching for fast builds
- **Kubernetes orchestration** with self-healing (liveness/readiness probes)
- **Rolling deployments** with `kubectl rollout status` verification
- **Resource limits** set on pods to prevent cluster overload
