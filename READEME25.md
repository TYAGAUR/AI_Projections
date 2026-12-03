# Day 25: Learn Kubernetes for Your AI App

This guide explains Day 25 of the 45-day AI Platform Engineer plan in simple words. It is made for a 15-year-old learner.

## The big idea

Docker packages and runs one container.

Kubernetes manages many containers across many computers.

It can:

- start multiple copies of an app;
- stop extra copies;
- replace crashed copies;
- direct requests to healthy copies;
- update apps with less downtime;
- increase or decrease the number of copies automatically.

This is called **container orchestration**.

## Docker or Kubernetes?

| Docker | Kubernetes |
|---|---|
| Builds container images | Runs and manages containers |
| Starts individual containers | Runs workloads across a cluster |
| Good for local development | Good for large or changing workloads |
| A container = one running package | A cluster = many computers working together |

A simple interview answer is:

```text
Docker packages an application into containers.
Kubernetes manages containerized applications across a cluster.
```

## Simple example

Imagine 10 users call the AI app.

One FastAPI container may be enough.

Now 10,000 users call it. The app might need:

- three FastAPI containers;
- a load balancer;
- automatic recovery;
- autoscaling;
- safe rolling updates.

Kubernetes helps manage all of these.

## Kubernetes architecture

Kubernetes has two main areas:

1. the Control Plane;
2. Worker Nodes.

```text
Kubernetes cluster
|
|-- Control Plane
|   |-- API Server
|   |-- Scheduler
|   |-- Controller Manager
|   `-- etcd
|
`-- Worker Node
    |-- Kubelet
    |-- Container Runtime
    `-- Pods
```

### Control Plane

The Control Plane is the manager.

| Component | Job |
|---|---|
| API Server | Receives Kubernetes commands |
| Scheduler | Chooses where a new Pod should run |
| Controller Manager | Keeps current state close to the desired state |
| etcd | Stores cluster configuration and state |

### Worker Node

A Worker Node does the actual work.

| Component | Job |
|---|---|
| Kubelet | Makes sure Pods run correctly |
| Container runtime | Runs containers |
| Network components | Connect Pods and Services |
| Pods | Contain application containers |

## Important Kubernetes objects

### 1. Pod

A **Pod** is the smallest deployable unit.

A Pod normally contains:

- one application container;
- or a small group of related containers.

Containers inside a Pod share:

- network settings;
- storage resources;
- a Pod lifecycle.

A Pod can be deleted and replaced. It is not intended to be a permanent server.

### 2. Deployment

A **Deployment** describes the desired application state.

Example:

```text
I want three copies of FastAPI.
```

The Deployment controller tries to keep three copies running.

If a Pod crashes, Kubernetes creates another one.

### 3. Service

A **Service** gives a stable network address for a group of Pods.

Pods receive temporary names and addresses. Users should not connect directly to individual Pod addresses.

The Service:

- receives traffic;
- chooses a healthy Pod;
- distributes requests.

### 4. ConfigMap

A **ConfigMap** stores non-sensitive settings, such as:

- model name;
- embedding model;
- token limits;
- similarity threshold.

### 5. Secret

A **Secret** stores sensitive values, such as:

- OpenAI API keys;
- JWT secrets;
- database passwords.

Base64 encoding is not strong encryption.

Use:

- RBAC permissions;
- encryption at rest;
- managed secret storage;
- external secret integrations.

Never commit real secrets to Git.

### 6. Horizontal Pod Autoscaler

A **Horizontal Pod Autoscaler** changes Pod count based on metrics.

Example:

```text
Minimum Pods: 2
Maximum Pods: 10
CPU target: 70%
```

If CPU use increases, more Pods may start.

CPU is not always the best metric for AI apps. Queue depth, request latency, and concurrent requests may be better.

## AI Platform architecture in Kubernetes

```text
Users
  |
  v
Kubernetes Service
  |
  +-- Pod 1: FastAPI
  +-- Pod 2: FastAPI
  `-- Pod 3: FastAPI
       |
       +-- PostgreSQL
       `-- OpenAI API
```

The recommended learning setup uses:

- three FastAPI replicas;
- one stable Kubernetes Service;
- one shared PostgreSQL database;
- external OpenAI API access.

Do not give every API Pod an independent PostgreSQL database.

Do not assume local ChromaDB storage is shared by every Pod.

Production vector storage should be:

- shared;
- managed;
- persistent;
- configured for the expected workload.

## Step 1: Prepare Kubernetes locally

Docker Desktop can enable Kubernetes on Windows.

Check whether `kubectl` is installed:

```powershell
kubectl version --client
```

Check cluster connection:

```powershell
kubectl cluster-info
```

Check nodes:

```powershell
kubectl get nodes
```

Example:

```text
NAME             STATUS   ROLES
docker-desktop   Ready    control-plane
```

Other tools include:

- Minikube;
- kind;
- managed Kubernetes in the cloud.

If Kubernetes cannot run on the computer, YAML files can still be created and validated.

## Step 2: Create Kubernetes files

Create this folder:

```text
kubernetes/
|-- deployment.yaml
|-- service.yaml
|-- configmap.yaml
`-- secret.yaml
```

You may omit `secret.yaml` and create the Secret securely with `kubectl`.

## Step 3: Deployment YAML

Create `kubernetes/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: ai-platform-gateway

spec:
  replicas: 3

  selector:
    matchLabels:
      app: ai-platform-gateway

  template:
    metadata:
      labels:
        app: ai-platform-gateway

    spec:
      containers:
        - name: ai-platform-api
          image: YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 8000

          envFrom:
            - configMapRef:
                name: ai-platform-config
            - secretRef:
                name: ai-platform-secrets

          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"

          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 20
            periodSeconds: 20
```

Replace `YOUR_DOCKERHUB_USERNAME`.

### Deployment properties

| Property | Meaning |
|---|---|
| `replicas: 3` | Desired Pod count |
| `image` | Container image to run |
| `containerPort` | Port used inside the container |
| `requests` | Resources Kubernetes should reserve |
| `limits` | Maximum resources a container may use |
| `readinessProbe` | Checks if the Pod can receive traffic |
| `livenessProbe` | Checks if Kubernetes should restart the container |

### CPU units

```text
250m = 250 millicores = 0.25 CPU
1000m = 1 CPU
```

Memory units include:

```text
Mi = mebibytes
Gi = gibibytes
```

## Readiness and liveness

### Readiness

Does this Pod know enough to receive traffic?

If readiness fails:

- Kubernetes removes the Pod from the Service;
- traffic goes to other healthy Pods;
- Kubernetes does not necessarily restart the container.

### Liveness

Is the application alive?

If liveness fails:

- Kubernetes restarts the container.

For a real app, create health endpoints that match:

- database availability;
- API startup;
- service dependencies.

A database outage should not make every API container restart forever.

## Step 4: Service YAML

Create `kubernetes/service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: ai-platform-service

spec:
  type: NodePort

  selector:
    app: ai-platform-gateway

  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
      nodePort: 30080
```

Properties:

| Property | Meaning |
|---|---|
| `port: 80` | Stable service port |
| `targetPort: 8000` | FastAPI container port |
| `nodePort: 30080` | Port exposed on the cluster node |

`NodePort` is useful for local learning.

Production applications often use:

- Ingress;
- Gateway API;
- cloud load balancers;
- TLS certificates.

## Step 5: ConfigMap YAML

Create `kubernetes/configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: ai-platform-config

data:
  OPENAI_MODEL: "gpt-5.5"
  OPENAI_EMBEDDING_MODEL: "text-embedding-3-small"
  JWT_ALGORITHM: "HS256"
  ACCESS_TOKEN_EXPIRE_MINUTES: "30"
  RAG_MIN_SIMILARITY: "0.55"
```

Use model names that exist for your API account.

## Step 6: Create a Secret

Do not commit actual credentials.

Create the Secret directly in the cluster:

```powershell
kubectl create secret generic ai-platform-secrets `
  --from-literal=OPENAI_API_KEY='YOUR_OPENAI_API_KEY' `
  --from-literal=JWT_SECRET_KEY='YOUR_LONG_RANDOM_SECRET'
```

Kubernetes Secret values are base64-encoded.

Base64 is not encryption, so production also needs:

- encryption at rest;
- tightly limited RBAC access;
- audit logging;
- secret rotation;
- managed secret storage.

## Step 7: Deploy

Apply the ConfigMap:

```bash
kubectl apply -f kubernetes/configmap.yaml
```

Create the Secret using the secure command above.

Apply the Deployment:

```bash
kubectl apply -f kubernetes/deployment.yaml
```

Apply the Service:

```bash
kubectl apply -f kubernetes/service.yaml
```

## Step 8: Check the deployment

List Pods:

```bash
kubectl get pods
```

Example:

```text
NAME                         READY   STATUS
ai-platform-gateway-xxxxx    1/1     Running
ai-platform-gateway-yyyyy    1/1     Running
ai-platform-gateway-zzzzz    1/1     Running
```

The suffixes are generated by Kubernetes.

List Services:

```bash
kubectl get services
```

List Deployments:

```bash
kubectl get deployments
```

## Step 9: Test Swagger

If NodePort works locally:

```text
http://localhost:30080/docs
```

Otherwise use port forwarding:

```bash
kubectl port-forward service/ai-platform-service 8000:80
```

Open:

```text
http://localhost:8000/docs
```

## Step 10: Scale manually

Increase to five replicas:

```bash
kubectl scale deployment ai-platform-gateway --replicas=5
```

Check Pods:

```bash
kubectl get pods
```

Decrease to two replicas:

```bash
kubectl scale deployment ai-platform-gateway --replicas=2
```

## Step 11: Create a Horizontal Pod Autoscaler

Create `kubernetes/hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: ai-platform-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-platform-gateway

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Apply it:

```bash
kubectl apply -f kubernetes/hpa.yaml
```

Check it:

```bash
kubectl get hpa
```

HPA needs:

- Metrics Server;
- CPU requests in the Pod;
- a working cluster metrics API.

For AI workloads, also consider:

- queue depth;
- concurrent requests;
- response latency;
- GPU use;
- custom metrics.

## Production AI challenges

| Challenge | Possible solution |
|---|---|
| High API traffic | Add API replicas |
| Slow LLM responses | Async processing and timeouts |
| Too many LLM calls | Rate limits and concurrency limits |
| Document ingestion backlog | Use background queue workers |
| Large vector database | Use managed or distributed storage |
| Database bottleneck | Connection pooling and managed PostgreSQL |
| Expensive model usage | Token budgets and monitoring |
| Pod crashes | Health probes and restart policies |

Scaling FastAPI replicas does not increase OpenAI rate limits.

The platform still needs:

- retry policies;
- backpressure;
- concurrency limits;
- token budgets;
- usage monitoring.

## Troubleshooting commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get deployments` | List Deployments |
| `kubectl get services` | List Services |
| `kubectl describe pod NAME` | Inspect one Pod |
| `kubectl logs POD_NAME` | Read container logs |
| `kubectl get nodes` | List cluster nodes |
| `kubectl apply -f FILE` | Apply a YAML file |
| `kubectl delete -f FILE` | Delete Kubernetes resources |
| `kubectl scale deployment NAME --replicas=3` | Change replica count |

Troubleshoot in this order:

1. run `kubectl get pods`;
2. run `kubectl describe pod POD_NAME`;
3. run `kubectl logs POD_NAME`;
4. check Service, ConfigMap, Secret, and image name.

## Kubernetes interview questions

### What is Kubernetes?

Kubernetes orchestrates containerized applications by deploying, scaling, replacing, and managing workloads.

### What is a Pod?

It is the smallest deployable unit in Kubernetes.

### What is a Deployment?

It maintains the desired number of application replicas and manages replacements and updates.

### What is a Service?

It provides a stable network endpoint for several Pods.

### ConfigMap or Secret?

- ConfigMap: non-sensitive settings.
- Secret: sensitive values with extra security controls.

### What is HPA?

HPA changes the number of Pods based on a configured metric.

### What happens if a Pod crashes?

Kubernetes controllers attempt to restore the desired replica count and replace the failed Pod.

### Readiness or liveness?

- readiness: Should this Pod receive traffic?
- liveness: Should Kubernetes restart this container?

### How would you scale RAG?

- scale API Pods separately;
- scale ingestion workers separately;
- use shared PostgreSQL;
- use shared managed vector storage;
- use queues;
- monitor latency and token usage;
- set autoscaling based on workload metrics.

## Day 25 completion checklist

- [ ] Can explain Control Plane and Worker Node roles.
- [ ] Verified `kubectl` installation.
- [ ] Created `kubernetes/deployment.yaml`.
- [ ] Created `kubernetes/service.yaml`.
- [ ] Created `kubernetes/configmap.yaml`.
- [ ] Created an in-cluster Kubernetes Secret.
- [ ] Understand readiness and liveness probes.
- [ ] Created `kubernetes/hpa.yaml`.
- [ ] Deployed locally or validated the YAML.
- [ ] Practiced Kubernetes interview questions.

## Final assessment

Answer these questions:

1. Why use Kubernetes if Docker already exists?
2. What does the Control Plane do?
3. How do Pod and Deployment differ?
4. What does a Service do?
5. How does Kubernetes replace a failed Pod?
6. What is HPA?
7. How would you run three FastAPI replicas?
8. Why not give every API replica an independent PostgreSQL database?
9. How would you scale document ingestion separately?
10. Why could an AI app remain slow after adding Pods?

## What comes next: Day 26

Day 26 will cover advanced Kubernetes concepts:

- Ingress and Gateway API;
- Persistent Volumes and Claims;
- StatefulSets;
- namespaces and RBAC;
- resource management;
- a more complete AI Platform architecture.
