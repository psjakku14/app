# Python Web App with Docker & Kubernetes

A simple Python HTTP server deployed to Kubernetes with Jenkins CI/CD pipeline.

## Project Structure
- `app.py` - Python web application
- `Dockerfile` - Docker image configuration
- `deployment.yaml` - Kubernetes Deployment
- `service.yaml` - Kubernetes Service
- `Jenkinsfile` - Jenkins Pipeline

## Build
```bash
docker build -t my-python-app:1.0 .
```

## Deploy
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## Test
```bash
curl http://localhost:8081/
curl http://localhost:8081/health
```

## Endpoints
- `/` - Main endpoint (returns JSON)
- `/health` - Health check endpoint

## CI/CD
Push code to main branch, Jenkins automatically builds and deploys!
