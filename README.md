# Task 5 - Kubernetes with Minikube

## Objective

Deploy and manage an application in Kubernetes using Minikube.

## Tools Used

* Docker Desktop
* Minikube
* kubectl

## Steps Performed

1. Started Minikube cluster.
2. Created deployment.yaml for Nginx.
3. Applied deployment using kubectl.
4. Verified running pods.
5. Created service.yaml.
6. Exposed application using NodePort service.
7. Scaled deployment from 1 to 3 replicas.
8. Verified deployment and services.

## Commands Used

* minikube start --driver=docker
* kubectl apply -f deployment.yaml
* kubectl apply -f service.yaml
* kubectl get pods
* kubectl get services
* kubectl scale deployment nginx-deployment --replicas=3

## Result

Successfully deployed and managed an Nginx application on a local Kubernetes cluster using Minikube.
