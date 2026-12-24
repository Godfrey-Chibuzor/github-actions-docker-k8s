# GitHub Actions + Docker + Kubernetes

This project demonstrates a simple CI/CD pipeline using:

- GitHub Actions
- Docker
- Kubernetes
- Minikube
- Flask
- A self-hosted GitHub Actions runner

## Project Goal

The goal is to build a Flask application, package it into a Docker image, deploy it to Kubernetes running on Minikube, and eventually automate the process using GitHub Actions.

## Architecture


GitHub
   |
   v
GitHub Actions
   |
   v
Self-hosted Runner
   |
   +---- Docker
   |
   +---- kubectl
   |
   v
Minikube
   |
   +---- Pod 1
   |
   +---- Pod 2
   |
   v
Kubernetes Service
   |
   v
Flask Application


## Project Structure


github-actions-docker-k8s/
├── README.md
├── app.py
├── requirements.txt
├── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
└── .github/
    └── workflows/
        └── ci-cd.yml


## Project Status

Currently building the project step by step:

- [ ] Create Flask application
- [ ] Dockerize application
- [ ] Run application with Docker
- [ ] Deploy application to Minikube
- [ ] Create Kubernetes Service
- [ ] Create GitHub Actions workflow
- [ ] Use self-hosted runner
- [ ] Automate Docker build
- [ ] Automate Kubernetes deployment
- [ ] Add health checks
- [ ] Add rolling updates
