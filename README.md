# ☸️ Kubernetes – Complete DevOps Guide

![Kubernetes](https://img.shields.io/badge/Kubernetes-Container%20Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![DevOps](https://img.shields.io/badge/Domain-DevOps-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A beginner-friendly, hands-on guide to **Kubernetes (K8s)** covering architecture, core concepts, YAML configurations, deployments, networking, storage, essential commands, and practical projects.

---

## 📌 Table of Contents

1. [Introduction](#-introduction)
2. [Why Kubernetes?](#-why-kubernetes)
3. [Kubernetes Architecture](#-kubernetes-architecture)
4. [Core Components](#-core-components)
5. [Kubernetes Objects](#-kubernetes-objects)
6. [Pods](#-pods)
7. [ReplicaSets](#-replicasets)
8. [Deployments](#-deployments)
9. [Services](#-services)
10. [Namespaces](#-namespaces)
11. [ConfigMaps and Secrets](#-configmaps-and-secrets)
12. [Storage in Kubernetes](#-storage-in-kubernetes)
13. [Kubernetes Networking](#-kubernetes-networking)
14. [Installation and Setup](#-installation-and-setup)
15. [Essential kubectl Commands](#-essential-kubectl-commands)
16. [Hands-on Practical Examples](#-hands-on-practical-examples)
17. [Troubleshooting](#-troubleshooting)
18. [Important Kubernetes Concepts](#-important-kubernetes-concepts)
19. [Learning Roadmap](#-learning-roadmap)
20. [Resources](#-resources)

---

## 🚀 Introduction

**Kubernetes (K8s)** is an open-source container orchestration platform used to automate the deployment, scaling, management, and networking of containerized applications.

It was originally developed by Google and is now maintained by the Cloud Native Computing Foundation (CNCF).

Kubernetes helps manage applications running inside containers across multiple machines.

### What does Kubernetes do?

- Automates application deployment.
- Scales applications according to demand.
- Performs automatic recovery when containers fail.
- Manages container networking.
- Supports rolling updates and rollbacks.
- Manages application configuration and secrets.

## 🤔 Why Kubernetes?

Imagine running an application with 100 containers across multiple servers.

Managing these containers manually becomes difficult.

Kubernetes solves this problem through automation.

| Without Kubernetes | With Kubernetes |
|---|---|
| Manual container management | Automated orchestration |
| Manual scaling | Automatic scaling |
| Manual recovery | Self-healing |
| Complex deployments | Rolling deployments |
| Manual networking | Service discovery |
| Difficult resource management | Resource scheduling |

## 🏗️ Kubernetes Architecture

Kubernetes architecture consists of two major parts:

1. Control Plane
2. Worker Nodes

### Architecture Overview

```text
                 KUBERNETES CLUSTER
                         |
              +---------------------+
              |    CONTROL PLANE    |
              |---------------------|
              | API Server          |
              | Scheduler           |
              | Controller Manager  |
              | etcd                |
              +---------------------+
                         |
              +---------------------+
              |    WORKER NODES     |
              |---------------------|
              | Kubelet             |
              | Kube-proxy          |
              | Container Runtime   |
              |                     |
              |    +-----------+    |
              |    |   Pod     |    |
              |    | Container |    |
              |    +-----------+    |
              +---------------------+
```

### 1. Control Plane

The Control Plane manages the entire Kubernetes cluster.

Its major components are:

| Component | Responsibility |
|---|---|
| API Server | Entry point for Kubernetes API requests |
| Scheduler | Assigns Pods to suitable nodes |
| Controller Manager | Maintains the desired cluster state |
| etcd | Stores cluster configuration and state |

### 2. Worker Nodes

Worker Nodes execute containerized applications.

| Component | Responsibility |
|---|---|
| Kubelet | Ensures Pods run as expected |
| Kube-proxy | Implements Service networking rules |
| Container Runtime | Runs containers, such as containerd or CRI-O |

## ⚙️ Core Components

### API Server

The API Server is the communication interface of Kubernetes.

All requests from kubectl and other Kubernetes components interact with the cluster through the API.

### Scheduler

The Scheduler decides which Worker Node should run a newly created Pod.

It considers resource availability, scheduling constraints, and other policies.

### Controller Manager

It runs controllers that continuously monitor the cluster and work to maintain the desired state.

### etcd

etcd is a distributed key-value store used to persist Kubernetes cluster data.

### Kubelet

Kubelet runs on every Worker Node and communicates with the Control Plane to ensure assigned Pods are running.

### Kube-proxy

Kube-proxy implements Service networking rules on nodes. Some cluster networking implementations replace this functionality.

## 📦 Kubernetes Objects

Kubernetes objects represent the desired state of your application.

Important objects include:

- Pods
- ReplicaSets
- Deployments
- Services
- Namespaces
- ConfigMaps
- Secrets
- PersistentVolumes
- PersistentVolumeClaims
- Jobs and CronJobs

## 🐳 Pods

A Pod is the smallest deployable unit in Kubernetes.

A Pod can contain one or more containers that share networking and storage resources.

### Pod YAML Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Create a Pod:

```bash
kubectl apply -f pod.yaml
```

Check Pods:

```bash
kubectl get pods
```

Delete a Pod:

```bash
kubectl delete pod nginx-pod
```

## 🔁 ReplicaSets

A ReplicaSet maintains a specified number of identical Pod replicas.

If a Pod fails, the ReplicaSet creates another Pod to maintain the desired count.

Example:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f replicaset.yaml
```

Check:

```bash
kubectl get replicasets
```

## 🚀 Deployments

A Deployment manages ReplicaSets and provides declarative application updates.

Features:

- Rolling updates
- Rollbacks
- Scaling
- Desired state management

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Create Deployment:

```bash
kubectl apply -f deployment.yaml
```

Check Deployment:

```bash
kubectl get deployments
```

Scale Deployment:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

Update Image:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```

Rollback:

```bash
kubectl rollout undo deployment/nginx-deployment
```

## 🌐 Services

A Service provides a stable network endpoint to access a group of Pods.

Types of Services:

| Service | Description |
|---|---|
| ClusterIP | Exposes application inside the cluster |
| NodePort | Exposes application through a port on each node |
| LoadBalancer | Exposes application through an external load balancer |
| ExternalName | Maps a Service to an external DNS name |

### ClusterIP Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

### NodePort Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

## 📂 Namespaces

Namespaces provide logical separation of resources inside a Kubernetes cluster.

Common namespaces:

- default
- kube-system
- kube-public
- kube-node-lease

Create Namespace:

```bash
kubectl create namespace dev
```

List Namespaces:

```bash
kubectl get namespaces
```

Deploy inside a Namespace:

```bash
kubectl apply -f deployment.yaml -n dev
```

## 🔐 ConfigMaps and Secrets

### ConfigMaps

ConfigMaps store non-sensitive configuration data separately from container images.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_PORT: "8080"
```

### Secrets

Secrets store sensitive configuration data such as passwords and tokens.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  username: admin
  password: change-me
```

**Important:** Kubernetes Secrets are base64-encoded by default, not automatically encrypted. Configure encryption at rest and appropriate access controls for production.

## 💾 Storage in Kubernetes

Kubernetes supports persistent storage for applications.

Important concepts:

| Component | Description |
|---|---|
| Volume | Storage accessible to containers |
| PersistentVolume (PV) | Cluster storage resource |
| PersistentVolumeClaim (PVC) | Request for storage |
| StorageClass | Defines dynamic storage provisioning |

### PersistentVolumeClaim Example

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f pvc.yaml
```

Check:

```bash
kubectl get pv,pvc
```

## 🔗 Kubernetes Networking

Kubernetes networking enables communication between:

1. Containers inside a Pod.
2. Different Pods.
3. Pods and Services.
4. Applications outside the cluster.

Important networking concepts:

- Pod IP
- Service IP
- Cluster DNS
- CNI (Container Network Interface)
- Ingress
- Network Policies

### Ingress

Ingress manages external HTTP and HTTPS access to Services using an Ingress Controller.

It supports host-based and path-based routing.

## 🛠️ Installation and Setup

You can create a local Kubernetes learning environment using Minikube.

### Prerequisites

- Linux, Windows, or macOS
- kubectl
- Docker or another supported Minikube driver
- Minikube

### Install kubectl

Follow the official installation instructions:

https://kubernetes.io/docs/tasks/tools/

### Install Minikube

Official documentation:

https://minikube.sigs.k8s.io/docs/start/

### Start Cluster

```bash
minikube start
```

Check Cluster:

```bash
kubectl cluster-info
```

Check Nodes:

```bash
kubectl get nodes
```

Open Dashboard:

```bash
minikube dashboard
```

## 💻 Essential kubectl Commands

### Cluster Information

```bash
kubectl cluster-info
kubectl get nodes
kubectl version
kubectl get componentstatuses
```

### Pod Commands

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl delete pod <pod-name>
kubectl exec -it <pod-name> -- sh
```

### Deployment Commands

```bash
kubectl get deployments
kubectl describe deployment <deployment-name>
kubectl create deployment nginx --image=nginx
kubectl scale deployment nginx --replicas=3
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
```

### Service Commands

```bash
kubectl get services
kubectl describe service <service-name>
kubectl expose deployment nginx --port=80 --type=NodePort
```

### YAML Commands

```bash
kubectl apply -f file.yaml
kubectl delete -f file.yaml
kubectl get all
kubectl get pods -o yaml
kubectl explain pod
```

## 🧪 Hands-on Practical Examples

### Project 1: Deploy Nginx

Step 1: Create Deployment.

```bash
kubectl create deployment nginx --image=nginx
```

Step 2: Check Deployment.

```bash
kubectl get deployments
```

Step 3: Check Pods.

```bash
kubectl get pods
```

Step 4: Expose Deployment.

```bash
kubectl expose deployment nginx --type=NodePort --port=80
```

Step 5: Access Application.

```bash
minikube service nginx --url
```

### Project 2: Scale Application

```bash
kubectl scale deployment nginx --replicas=5
```

Verify:

```bash
kubectl get pods
```

### Project 3: Perform Rolling Update

```bash
kubectl set image deployment/nginx nginx=nginx:1.28
```

Check rollout:

```bash
kubectl rollout status deployment/nginx
```

Rollback:

```bash
kubectl rollout undo deployment/nginx
```

### Project 4: Create a Namespace

```bash
kubectl create namespace development
kubectl get namespaces
```

Deploy an application:

```bash
kubectl create deployment nginx --image=nginx -n development
```

Verify:

```bash
kubectl get pods -n development
```

## 🐛 Troubleshooting

| Problem | Possible Solution |
|---|---|
| ImagePullBackOff | Check image name, tag, registry access and credentials |
| CrashLoopBackOff | Inspect container logs and application configuration |
| Pending Pod | Check node resources, scheduling constraints and PVCs |
| ContainerCreating | Inspect Pod events, storage and networking |
| Service not accessible | Verify selectors, endpoints and ports |
| Node NotReady | Inspect kubelet, node conditions and networking |

### Useful Debugging Commands

```bash
kubectl describe pod <pod-name>
```

```bash
kubectl logs <pod-name>
```

```bash
kubectl logs <pod-name> --previous
```

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

```bash
kubectl describe node <node-name>
```

## 📚 Important Kubernetes Concepts

| Concept | Meaning |
|---|---|
| Container | Application packaged with dependencies |
| Pod | Smallest deployable Kubernetes unit |
| Node | Machine that runs Pods |
| Cluster | Collection of control plane and worker resources |
| Deployment | Manages application rollout and ReplicaSets |
| ReplicaSet | Maintains desired Pod replicas |
| Service | Stable network access to Pods |
| Ingress | HTTP/HTTPS routing into a cluster |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |
| Helm | Kubernetes package manager |
| HPA | Horizontal Pod Autoscaler |
| PV | PersistentVolume |
| PVC | PersistentVolumeClaim |
| CNI | Container Network Interface |

## 🗺️ Kubernetes Learning Roadmap

Follow this order to build practical Kubernetes knowledge.

- [ ] Understand containerization and Docker.
- [ ] Learn Kubernetes architecture.
- [ ] Understand Control Plane and Worker Nodes.
- [ ] Create and manage Pods.
- [ ] Work with ReplicaSets.
- [ ] Deploy applications using Deployments.
- [ ] Configure Services and networking.
- [ ] Understand Namespaces.
- [ ] Learn ConfigMaps and Secrets.
- [ ] Understand Persistent Volumes and Claims.
- [ ] Practice scaling and rolling updates.
- [ ] Learn Ingress and Network Policies.
- [ ] Explore Helm.
- [ ] Learn monitoring and logging.
- [ ] Deploy a complete application on Kubernetes.

## 🔗 Resources

### Official Documentation

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes Tutorials](https://kubernetes.io/docs/tutorials/)
- [kubectl Reference](https://kubernetes.io/docs/reference/kubectl/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)

### Useful Tools

- [Minikube](https://minikube.sigs.k8s.io/)
- [Helm](https://helm.sh/)
- [Lens](https://k8slens.dev/)
- [Kind](https://kind.sigs.k8s.io/)

---

## 🎯 Conclusion

Kubernetes is an essential technology in modern DevOps and cloud-native infrastructure.

Understanding its architecture, components, networking, storage, deployments, and troubleshooting techniques will help you build, deploy, and manage scalable applications.

**Learn by doing. Build clusters. Break things. Troubleshoot. Repeat.**

---

⭐ If this repository helps you learn Kubernetes, consider giving it a star!

**Author:** Your Name  
**Domain:** DevOps | Cloud Computing | Kubernetes
