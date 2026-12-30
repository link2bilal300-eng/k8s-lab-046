# Kubernetes + GitHub Lab

Name: Bilal Ahmad
Roll Number: 046

## Project Description
This project demonstrates Docker, Kubernetes
and GitHub Actions.

## Run Commands

docker build -t myweb046:1.0 .
kind create cluster --name lab046
kind load docker-image myweb046:1.0 --name lab046
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward service/web046 8083:80

## Scaling

kubectl scale deployment web046 --replicas=4

## Cloud Deployment

GitHub stores the source code.
GitHub Actions builds the Docker image.
A container registry stores the image.
Cloud Kubernetes (EKS, AKS or GKE)
runs the application for users.

The registry and cloud cluster require
a cloud account.