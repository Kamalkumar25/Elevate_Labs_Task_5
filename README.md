# Task 5 – Build a Kubernetes Cluster with Minikube

## Objective
Deploy and manage an NGINX application on a local Kubernetes cluster using Minikube.

## Steps Performed
1. Installed kubectl & Minikube.
2. Started cluster with Docker driver (`minikube start --driver=docker`).
3. Created and applied `deployment.yaml` (2 replicas of nginx).
4. Exposed with `service.yaml` (NodePort 30007).
5. Accessed app via `minikube service myapp-service`.
6. Scaled to 4 replicas and verified pods.
7. Viewed pod details & logs.
8. Collected screenshots for submission.
**commands used on**
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get svc
kubectl scale deployment myapp-deployment --replicas=4

## Tools
- Minikube  
- Docker Desktop  
- kubectl  
- YAML

## Author
S Kamal Krishna Kumar
