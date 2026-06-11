# Kubernetes Notes

## What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform used to automate:

* Deployment
* Scaling
* Load Balancing
* Management of containerized applications

Kubernetes helps manage containers across multiple machines and environments.

---

# Why Kubernetes?

## Main Responsibilities

### 1. Automatic Deployment & Recovery

If a container or pod crashes:

* Kubernetes automatically detects the failure.
* It creates a replacement pod.
* Maintains the desired state of the application.

### 2. Scaling & Load Balancing

Kubernetes can:

* Increase the number of application instances during high traffic.
* Decrease instances during low traffic.
* Distribute traffic across running pods.

### 3. Management

Provides centralized management for:

* Containers
* Networking
* Storage
* Deployments
* Updates

---

# Platform Independence

One Kubernetes configuration can work across multiple platforms:

* AWS
* Microsoft Azure
* Google Cloud
* On-Premises Servers
* Local Development Environment

Example:

```text
Kubernetes Configuration File
            │
            ▼
      Kubernetes API
            │
 ┌──────────┼──────────┐
 ▼          ▼          ▼

AWS       Azure      Local
```

Only platform-specific configurations may vary.

---

# Kubernetes vs Docker Compose

Docker Compose:

* Runs containers on a single machine.
* Suitable for development.

Kubernetes:

* Runs containers across multiple machines.
* Suitable for production deployments.

Think of Kubernetes as:

```text
Docker Compose for Multiple Machines
```

---

# Kubernetes Architecture

A Kubernetes Cluster consists of:

```text
                Cluster

        ┌──────────────────┐
        │   Master Node    │
        └────────┬─────────┘
                 │
      ┌──────────┼──────────┐
      ▼          ▼          ▼

 Worker 1    Worker 2    Worker 3
```

The Master Node controls and manages Worker Nodes.

Together they form a Kubernetes Cluster.

---

# Important Concept

Kubernetes is NOT a cloud infrastructure creation tool.

Kubernetes manages containers after infrastructure exists.

## What You Need to Set Up

Before Kubernetes can run:

* Machines (Nodes)
* Networking
* Storage
* API Servers
* Kubernetes Components

must be created.

## What Kubernetes Does

Once infrastructure exists:

* Deploys containers
* Monitors containers
* Scales applications
* Restarts failed containers
* Handles networking

---

# Creating Infrastructure

Cloud providers offer managed Kubernetes services.

Examples:

* Amazon EKS (Elastic Kubernetes Service)
* Azure Kubernetes Service (AKS)
* Google Kubernetes Engine (GKE)
* Kubermatic

These services create and manage the Kubernetes infrastructure for you.

---

# Nodes

## Worker Nodes

Worker Nodes run application workloads.

Example:

```text
Worker Node ≈ EC2 Machine
```

A worker node contains:

* Pods
* Containers
* Networking components

---

## Components of a Worker Node

### 1. Pods

Smallest deployable unit in Kubernetes.

A pod can contain:

* One container
* Multiple containers

Think of a pod as a wrapper around containers.

```text
Pod
 ├── Container A
 └── Container B
```

---

### 2. Container Runtime

Responsible for creating containers.

Examples:

* Docker
* Containerd
* CRI-O

---

### 3. Kubelet

Agent running on every worker node.

Responsibilities:

* Communicates with the Master Node.
* Starts containers.
* Monitors pod health.
* Reports status.

---

### 4. Kube-Proxy

Handles networking.

Responsibilities:

* Pod communication
* Service communication
* Traffic routing

---

# Master Node Components

## 1. API Server

Entry point to the Kubernetes cluster.

All requests go through the API Server.

Handles communications with the workers node

Example:

```text
kubectl → API Server
```

---

## 2. Scheduler

Responsible for deciding:

* Which worker node should run a new pod.

Example:

```text
New Pod Created
        │
        ▼
    Scheduler
        │
        ▼
 Selected Worker Node
```

---

## 3. Controller Manager

Monitors cluster state.

Responsibilities:

* Ensures correct number of pods exist.
* Recreates failed pods.
* Monitors worker nodes.

---

## 4. Cloud Controller Manager

Integrates Kubernetes with cloud services.

Examples:

* AWS Load Balancers
* Azure Networking
* Cloud Storage

---

# Pods

A Pod is the smallest deployable unit in Kubernetes.

Characteristics:

* Contains one or more containers.
* Shared networking.
* Shared storage.
* Shared IP address.

Example:

```text
Pod
 ├── React Container
 └── Nginx Container
```

---

# Services

Pods are temporary.

If a pod is recreated:

* Its IP address changes.

To solve this problem Kubernetes provides Services.

## Service

A Service provides:

* Stable IP Address
* Stable DNS Name
* Load Balancing

Example:

```text
Client
   │
   ▼
 Service
   │
 ┌─┴─┐
 ▼   ▼

Pod1 Pod2
```

Services are independent of Pods and Containers.

---

# kubectl

kubectl is the command-line tool used to communicate with Kubernetes.

Example:

```bash
kubectl get pods
kubectl get services
kubectl apply -f deployment.yaml
```

---

## Simple Analogy

```text
kubectl = President

Master Node = General

Worker Nodes = Soldiers
```

Flow:

```text
kubectl
    │
    ▼
Master Node
    │
    ▼
Worker Nodes
```

---

# Minikube

Minikube allows Kubernetes to run locally.

Features:

* Single-node Kubernetes cluster
* Runs inside a Virtual Machine
* Useful for learning and development

Example:

```text
Laptop
  │
  ▼
Minikube VM
  │
  ▼
Kubernetes Cluster
```

---

# Kubernetes Objects

Everything in Kubernetes is represented as an Object.

Examples:

* Pods
* Deployments
* Services
* ConfigMaps
* Secrets

---

# Deployments(Controls muntiple pods)

Deployments are the most common way to manage Pods.

Instead of directly managing Pods, we manage Deployments.

we directly donot controls Pods , insted you can use deployment object to set up the desired end state

---

## Responsibilities of a Deployment

### 1. Manage Pods

Defines:

* Which pods to run
* Which containers to run
* Desired number of replicas

Example:

```yaml
replicas: 3
```

Creates:

```text
Pod1
Pod2
Pod3
```

---

### 2. Scaling

Increase or decrease replicas.

Example:

```yaml
replicas: 5
```

Kubernetes automatically creates:

```text
Pod1
Pod2
Pod3
Pod4
Pod5
```

---

### 3. Rolling Updates

Deployments support:

* Application updates
* Zero-downtime deployments

---

### 4. Rollbacks

If a deployment fails:

```bash
kubectl rollout undo deployment/my-app
```

Kubernetes restores the previous version.

---

### 5. Pause & Resume

Deployments can be:

* Paused
* Resumed
* Deleted

---

# Desired State Concept

In Kubernetes, you describe the desired state.

Example:

```yaml
replicas: 3
```

Kubernetes continuously works to maintain:

```text
Desired Pods = 3
Actual Pods  = 3
```

If one pod crashes:

```text
Desired Pods = 3
Actual Pods  = 2
```

Kubernetes automatically creates a new pod.

Result:

```text
Desired Pods = 3
Actual Pods  = 3
```

---

# Key Takeaways

* Kubernetes is an open-source container orchestration platform.
* Kubernetes manages containers across multiple machines.
* Pods are the smallest deployable unit.
* Worker Nodes run Pods.
* Master Nodes manage the cluster.
* Services provide stable networking for Pods.
* Deployments manage Pods and maintain the desired state.
* kubectl is used to communicate with Kubernetes.
* Minikube allows local Kubernetes development.
* Kubernetes manages infrastructure resources but does not create cloud infrastructure by itself.
