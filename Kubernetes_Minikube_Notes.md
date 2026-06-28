# Kubernetes + Minikube Notes

# 1. Start Minikube

```bash
minikube status
minikube start --driver=docker
```

> Minikube creates a local Kubernetes cluster using Docker.

---

# 2. Create a Deployment (Imperative Approach)

Before creating a deployment:

1. Build Docker image
2. Push image to Docker Hub

```bash
kubectl create deployment first-app --image=<docker_hub_image>
```

Check deployment and pods:

```bash
kubectl get deployments
kubectl get pods
```

Open Kubernetes Dashboard:

```bash
minikube dashboard
```

---

# 3. Kubernetes Architecture (Behind the Scenes)

```text
kubectl create deployment
            |
            v
      Control Plane
            |
     Scheduler decides
     best worker node
            |
            v
       Worker Node
            |
         Kubelet
            |
            v
           Pod
            |
       Container(s)
```

### Components

#### Control Plane
- Manages the cluster.
- Scheduler selects the best worker node for new pods.

#### Worker Node
- Runs application workloads.
- Kubelet manages pods and containers.

#### Pod
- Smallest deployable unit in Kubernetes.
- Contains one or more containers.

---

# 4. Services

Pods receive internal IPs that can change whenever a pod is recreated.

Without services:

- Pods are difficult to access.
- Pod IPs keep changing.
- External access is impossible.

Services provide:

- Stable IP and DNS name.
- Communication between applications.
- Optional external access.

---

# 5. Create a Service

Expose a deployment:

```bash
kubectl expose deployment first-app --type=LoadBalancer --port=8080
```

### Service Types

#### ClusterIP (Default)

```bash
--type=ClusterIP
```

- Accessible only inside the cluster.

#### NodePort

```bash
--type=NodePort
```

- Accessible from outside using Worker Node IP + Port.

#### LoadBalancer

```bash
--type=LoadBalancer
```

- Uses cloud/provider load balancer.
- Distributes incoming traffic across pods.
- Supported by cloud platforms and Minikube.

---

Check services:

```bash
kubectl get services
```

Example:

```text
NAME         TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)
first-app    LoadBalancer   10.96.107.17   <pending>     8080:30231/TCP
kubernetes   ClusterIP      10.96.0.1      <none>        443/TCP
```

### Why is EXTERNAL-IP Pending?

In Minikube:

- Cluster runs locally.
- No real cloud load balancer exists.

Access service using:

```bash
minikube service first-app
```

---

# 6. Scaling Deployments

Scale up:

```bash
kubectl scale deployment/first-app --replicas=3
```

Creates 3 pods and traffic is distributed among them.

Scale down:

```bash
kubectl scale deployment/first-app --replicas=1
```

---

# 7. Updating Deployments

### Step 1

Update application code.

### Step 2

Build new Docker image.

### Step 3

Push image with a new tag.

Example:

```bash
docker push rishu89656/kub-first-app:2
```

### Step 4

Update deployment image:

```bash
kubectl set image deployment/first-app \
kub-first-app=rishu89656/kub-first-app:2
```

Where:

- `kub-first-app` = container name
- `rishu89656/kub-first-app:2` = new image

> Always change the image tag, otherwise Kubernetes may not redeploy.

---

Check rollout status:

```bash
kubectl rollout status deployment/first-app
```

### Rolling Update Behavior

Kubernetes:

1. Starts new pods first.
2. Verifies they are healthy.
3. Removes old pods.

No downtime during update.

---

# 8. Rollback Deployments

Undo latest deployment:

```bash
kubectl rollout undo deployment/first-app
```

---

View rollout history:

```bash
kubectl rollout history deployment/first-app
```

View specific revision:

```bash
kubectl rollout history deployment/first-app --revision=3
```

Rollback to a specific revision:

```bash
kubectl rollout undo deployment/first-app --to-revision=1
```

---

# Imperative Approach Summary

Similar to:

```bash
docker run ...
```

Commands directly create and manage resources.

---

# 9. Declarative Approach

Similar to:

```yaml
docker-compose.yml
```

Resources are defined in YAML files.

---

# Deployment YAML


```yaml
apiVersion: apps/v1                         # API version for Deployment resource
kind: Deployment                            # Creates a Deployment object

metadata:
  name: second-app-deployment               # Name of the Deployment

spec:                                       # Desired state of the Deployment
  replicas: 1                               # Number of Pod replicas to run

  selector:                                 # Tells Deployment which Pods it manages
    matchLabels:                            # Pods with these labels are managed
      app: second-app
      tier: backend

  template:                                 # Blueprint for creating Pods
    metadata:
      labels:                               # Labels assigned to newly created Pods
        app: second-app
        tier: backend

    spec:                                   # Pod specification
      containers:                           # List of containers inside the Pod
        - name: second-node                 # Name of the container
          image: rishu89656/kub-first-app   # Docker image used to create the container
          livenessProbe:                    # define how kubernetes will know that the container is up and running (optional)
            httpGet:
             path: /
             port: 8080
             probeSeconds: 5
             initialDelaySeconds:5
```

# Deployment YAML For Copy

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: second-app-deployment

spec:
  replicas: 1

  selector:
    matchLabels:
      app: second-app
      tier: backend

  template:
    metadata:
      labels:
        app: second-app
        tier: backend

    spec:
      containers:
        - name: second-node
          image: rishu89656/kub-first-app
```

Apply deployment:

```bash
kubectl apply -f deployment.yaml
```

---

# Service YAML

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend

spec:
  selector:
    app: second-app

  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080

  type: LoadBalancer
```

Apply service:

```bash
kubectl apply -f service.yaml
```

Check services:

```bash
kubectl get services
```

Expose service in Minikube:

```bash
minikube service backend
```

---

# Useful Commands Summary

```bash
# Cluster
minikube status
minikube start --driver=docker
minikube dashboard

# Deployments
kubectl create deployment --image=<image>
kubectl get deployments
kubectl get pods

# Services
kubectl expose deployment first-app --type=LoadBalancer --port=8080
kubectl get services
minikube service first-app

# Scaling
kubectl scale deployment/first-app --replicas=3
kubectl scale deployment/first-app --replicas=1

# Updates
kubectl set image deployment/first-app <container>=<image:tag>
kubectl rollout status deployment/first-app

# Rollback
kubectl rollout undo deployment/first-app
kubectl rollout history deployment/first-app
kubectl rollout undo deployment/first-app --to-revision=1

# Declarative
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```
# Kubernetes Notes

## 1. Delete Resources Using YAML Files

Delete resources defined in a single YAML file:

```bash
kubectl delete -f deployment.yaml
```

Delete multiple YAML files:

```bash
kubectl delete -f deployment.yaml -f service.yaml
```

or

```bash
kubectl delete -f=deployment.yaml,service.yaml
```

> **Note:** `-f` stands for **file**.

---

## 2. Delete Resources Using Labels

Instead of specifying file names, you can delete resources based on labels.

Example:

```bash
kubectl delete -l group=example
```

This deletes **all resources** having the label:

```yaml
group: example
```

### Add Labels in Metadata

```yaml
metadata:
  name: second-app
  labels:
    group: example
```

Then delete using:

```bash
kubectl delete -l group=example
```

---

## 3. Delete Specific Resource Types Using Labels (Recommended)

For safety, specify the resource types instead of deleting every resource with a label.

```bash
kubectl delete deployments,services -l group=example
```

This deletes only:

* Deployments
* Services

that have the label `group=example`.

---

# More on Selectors

Selectors can use **matchExpressions** for more advanced filtering.

Example:

```yaml
selector:
  matchExpressions:
    - key: app
      operator: In
      values:
        - second-app
        - first-app
```

### Common Operators

* `In`
* `NotIn`
* `Exists`
* `DoesNotExist`

Example:

```yaml
operator: In
```

means:

> Select Pods whose `app` label is either `second-app` or `first-app`.

---

# Multiple Resources in One YAML File

You can keep multiple Kubernetes resources in a single YAML file.

Example:

```yaml
# Service
apiVersion: v1
kind: Service
...

---

# Deployment
apiVersion: apps/v1
kind: Deployment
...
```

The `---` separator tells Kubernetes that a new resource definition starts.

### Recommended Order

Although Kubernetes can create them in any order, it is a good practice to write:

1. Service
2. Deployment

This ensures the Service is created before the Pods start.

---

# imagePullPolicy

By default, Kubernetes may reuse an existing local image.

To always pull the latest image from the registry, use:

```yaml
spec:
  containers:
    - name: second-node
      image: rishu89656/kub-first-app
      imagePullPolicy: Always
```

### Common Values

| Value          | Description                                                                         |
| -------------- | ----------------------------------------------------------------------------------- |
| `Always`       | Always pull the latest image from the registry.                                     |
| `IfNotPresent` | Pull only if the image is not available locally. *(Default for most tagged images)* |
| `Never`        | Never pull the image; it must already exist on the node.                            |

### When to use `Always`

Use `imagePullPolicy: Always` when:

* You push a new image with the **same tag** (e.g., `latest`).
* You want Kubernetes to always download the newest image before starting the container.
