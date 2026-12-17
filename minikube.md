# Guide for learning with Minikube

NB: Your Docker Desktop must be running

# 1
Clean up the broken Minikube state (from your previous error) by running this in PowerShell

minikube delete --all --purge

# 2

Start Minikube using the cached v0.0.51 image:

### To download and start new image
minikube start 

### To use Existing image
minikube start --driver=docker --base-image="gcr.io/k8s-minikube/kicbase:v0.0.51"


# 3

Verify your cluster is ready

kubectl get nodes
kubectl get namespaces

