# WordPress on Kubernetes

This repository contains ready-to-use Kubernetes manifests for deploying **WordPress** with a **MariaDB** database and persistent volumes.  
Tested on **Minikube**, but works on any standard Kubernetes cluster.

## Files
- **namespace.yaml** – Creates the dedicated `wordpress` namespace.
- **secret.yaml** – Stores database credentials as Kubernetes secrets.
- **mariadb.yaml** – Deployment, PVC, and Service for MariaDB.
- **wordpress.yaml** – Deployment, PVC, and NodePort Service for WordPress.

## Quick Deployment
```bash
kubectl apply -f namespace.yaml
kubectl apply -f secret.yaml
kubectl apply -f mariadb.yaml
kubectl apply -f wordpress.yaml
