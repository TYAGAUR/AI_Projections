# Day 26: Advanced Kubernetes for AI Apps

This guide explains Day 26 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Last lesson, you learned how Kubernetes runs and scales containers.

Today, you will learn how to:

- route web traffic into your cluster;
- keep data when Pods are replaced;
- separate development, test, and production resources;
- limit who can change things;
- give apps the CPU and memory they need.

These are important steps toward running an AI application safely and reliably.

## 1. Ingress: route web traffic

On Day 25, a Kubernetes Service gave your app a way to receive traffic. If you have several apps, you may not want a different public port for each one.

**Ingress** defines rules that route web traffic to Services. For example:

| Web address | Destination |
|---|---|
| `api.example.com/requests` | AI Gateway |
| `api.example.com/documents` | Document API |
| `api.example.com/rag` | RAG API |
| `admin.example.com` | Admin Dashboard |

Create `kubernetes/ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: ai-platform-ingress

spec:
  ingressClassName: nginx
  rules:
    - host: ai-platform.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ai-platform-service
                port:
                  number: 80
```

This rule sends requests for `ai-platform.local` to `ai-platform-service`.

**Important:** An Ingress file alone does not make an address work. Your cluster also needs an Ingress Controller that understands the chosen class, such as NGINX.

### Ingress and Service

| Service | Ingress |
|---|---|
| Gives a stable way to reach Pods | Routes web requests to Services |
| Can be ClusterIP, NodePort, or LoadBalancer | Uses host and path rules |
| Can handle different network traffic types | Mainly handles HTTP and HTTPS |

The **Gateway API** is a newer, more flexible way to manage Kubernetes traffic. It uses resources such as `GatewayClass`, `Gateway`, and `HTTPRoute`.

## 2. Persistent storage: keep data after a Pod goes away

The Day 18–20 project used ChromaDB with a local folder:

```python
chroma_client = chromadb.PersistentClient(
    path="./chroma_db"
)
```

If that folder exists only inside a container, deleting or replacing the Pod may lose the data.

Kubernetes storage has three common terms:

| Term | Simple meaning |
|---|---|
| Persistent Volume (PV) | Storage available to the cluster |
| Persistent Volume Claim (PVC) | A request for storage |
| StorageClass | Rules for creating or choosing storage |

Think of it this way:

- PV = storage space;
- PVC = asking for storage space;
- Pod = app that uses the space.

Create `kubernetes/pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: chroma-storage

spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

This requests 5 GiB of storage. The cluster needs a StorageClass that can create it, or a suitable PV must be made separately.

Mount the storage inside your Deployment's container:

```yaml
volumeMounts:
  - name: chroma-data
    mountPath: /app/chroma_db
```

Add the matching volume under the Pod specification:

```yaml
volumes:
  - name: chroma-data
    persistentVolumeClaim:
      claimName: chroma-storage
```

The volume name in the mount and the volume definition must match.

### Important ChromaDB warning

A single `ReadWriteOnce` claim is not automatically a shared database for three API replicas. It may not attach to every Pod, depending on the storage provider.

Do not let multiple ChromaDB processes write to the same local database files. For production, use a managed/shared vector database or a storage design built for concurrent access.

## 3. Deployment or StatefulSet?

### Deployment

Use a Deployment when app copies can be treated as interchangeable:

- FastAPI servers;
- stateless REST APIs;
- websites;
- workers that do not need a permanent identity.

### StatefulSet

Use a StatefulSet when each app copy needs a stable name or its own persistent storage:

- database clusters;
- distributed databases;
- stateful messaging systems;
- some distributed storage systems.

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod identity | Copies can be replaced freely | Each Pod has a stable identity |
| Pod names | Generated names | Ordered, stable names |
| Storage | Can use PVCs | Often has a PVC for each Pod |
| Common use | Stateless APIs | Stateful systems |

A StatefulSet does **not** make a database highly available by itself. The application and storage still need a design for backups, recovery, and failure.

StatefulSets are usually created with a headless Service. Do not copy an example StatefulSet into production without checking the app's real startup command, service, and storage needs.

## 4. Namespaces: keep environments organized

A **namespace** is like a separate folder for Kubernetes resources. You can use different namespaces for:

- development;
- staging;
- production.

Create `kubernetes/namespaces.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ai-platform-dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: ai-platform-staging
---
apiVersion: v1
kind: Namespace
metadata:
  name: ai-platform-prod
```

Create them:

```bash
kubectl apply -f kubernetes/namespaces.yaml
```

List namespaces:

```bash
kubectl get namespaces
```

Deploy to development:

```bash
kubectl apply -f kubernetes/deployment.yaml -n ai-platform-dev
kubectl get pods -n ai-platform-dev
```

Resources that refer to each other, such as a Deployment, Service, ConfigMap, and Secret, generally need to be in the same namespace.

A namespace is useful organization and an access-control scope. It is **not** a complete security wall by itself. Also consider RBAC, NetworkPolicies, quotas, and cluster controls.

## 5. RBAC: give people only the access they need

**RBAC** means Role-Based Access Control. It controls who can do what in Kubernetes.

Example:

| Team | Possible access |
|---|---|
| AI developers | View Pods and Deployments |
| DevOps engineers | Deploy and update apps |
| Platform administrators | Manage cluster resources |
| Monitoring team | View logs and metrics |

Important RBAC resources:

- **Role:** permissions inside one namespace;
- **RoleBinding:** connects a Role to a user, group, or ServiceAccount;
- **ClusterRole:** permissions that can apply across the cluster;
- **ClusterRoleBinding:** connects a ClusterRole at cluster level.

This example gives a ServiceAccount read-only access to Pods and Deployments in the development namespace. Create `kubernetes/developer-rbac.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ai-developer-readonly
  namespace: ai-platform-dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ai-developer-binding
  namespace: ai-platform-dev
subjects:
  - kind: ServiceAccount
    name: ai-developer
    namespace: ai-platform-dev
roleRef:
  kind: Role
  name: ai-developer-readonly
  apiGroup: rbac.authorization.k8s.io
```

Create the ServiceAccount and apply the rules:

```bash
kubectl create serviceaccount ai-developer -n ai-platform-dev
kubectl apply -f kubernetes/developer-rbac.yaml
```

Check whether it can read Pods:

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:ai-platform-dev:ai-developer \
  -n ai-platform-dev
```

Expected: `yes`

Check whether it can delete Pods:

```bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:ai-platform-dev:ai-developer \
  -n ai-platform-dev
```

Expected: `no`

This is the **principle of least privilege**: give each identity only the permissions it needs.

## 6. CPU and memory requests and limits

Kubernetes uses CPU and memory settings to schedule and control containers.

| Setting | Meaning |
|---|---|
| CPU request | Amount used when Kubernetes chooses a node |
| Memory request | Memory Kubernetes plans for the container |
| CPU limit | Maximum CPU the container can use |
| Memory limit | Memory ceiling; exceeding it can cause termination |

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

This means:

- `250m` = one quarter of a CPU core;
- `1000m` = one CPU core;
- `256Mi` = 256 mebibytes of memory;
- `1Gi` = one gibibyte of memory.

AI applications may use resources while:

- reading large PDF files;
- splitting documents into chunks;
- creating embeddings;
- searching vectors;
- preparing prompts.

These are example values, not guaranteed production settings. Measure with realistic traffic and document sizes.

### What does `OOMKilled` mean?

`OOM` means **Out Of Memory**. If a container uses more memory than its limit, the system may terminate it.

Check Pods:

```bash
kubectl get pods
```

Inspect a Pod:

```bash
kubectl describe pod POD_NAME
```

Look for `Reason: OOMKilled`.

Possible fixes:

- increase the memory limit after measuring;
- process documents in smaller batches;
- avoid loading very large files entirely into memory;
- stream large data;
- control embedding batch sizes;
- slow the queue when workers are overloaded.

## 7. Organize Kubernetes files

Your project might contain:

```text
AIPlatformGateway/
|-- api/
|-- config/
|-- models/
|-- schemas/
|-- services/
|-- tests/
|-- kubernetes/
|   |-- namespaces.yaml
|   |-- deployment.yaml
|   |-- service.yaml
|   |-- configmap.yaml
|   |-- pvc.yaml
|   |-- ingress.yaml
|   |-- hpa.yaml
|   |-- statefulset.yaml
|   `-- developer-rbac.yaml
|-- main.py
|-- requirements.txt
|-- Dockerfile
`-- .gitignore
```

You do not need to apply every file at once. Some examples need extra cluster features:

- PVC needs a storage provisioner or a matching PV;
- HPA needs a metrics API;
- Ingress needs an Ingress Controller;
- StatefulSet needs a real stateful application setup.

Also configure a valid `DATABASE_URL` pointing to an accessible PostgreSQL database. The example ConfigMap and Secret do not set it up.

## 8. Apply files in a sensible order

Create namespaces:

```bash
kubectl apply -f kubernetes/namespaces.yaml
```

Create the ConfigMap in development:

```bash
kubectl apply -f kubernetes/configmap.yaml -n ai-platform-dev
```

Create a Secret in the same namespace:

```bash
kubectl create secret generic ai-platform-secrets \
  -n ai-platform-dev \
  --from-literal=OPENAI_API_KEY='YOUR_OPENAI_API_KEY' \
  --from-literal=JWT_SECRET_KEY='YOUR_LONG_RANDOM_SECRET'
```

Do not save real values in a file that you commit.

Deploy the app and Service:

```bash
kubectl apply -f kubernetes/deployment.yaml -n ai-platform-dev
kubectl apply -f kubernetes/service.yaml -n ai-platform-dev
```

Create RBAC:

```bash
kubectl apply -f kubernetes/developer-rbac.yaml
```

Only apply PVC, HPA, and Ingress files after checking that the required storage, metrics, and ingress components exist.

## 9. Useful Day 26 commands

| Command | What it shows |
|---|---|
| `kubectl get namespaces` | Namespaces |
| `kubectl get pods -n ai-platform-dev` | Pods in development |
| `kubectl get ingress -A` | Ingress resources |
| `kubectl get pvc -A` | Storage requests |
| `kubectl get pv` | Persistent Volumes |
| `kubectl get statefulsets -A` | StatefulSets |
| `kubectl get roles -A` | Roles |
| `kubectl get rolebindings -A` | RoleBindings |
| `kubectl top pods` | Pod resource use, if metrics are installed |

You can delete the development namespace:

```bash
kubectl delete namespace ai-platform-dev
```

**Warning:** This deletes resources in that namespace, including Pods, Deployments, Services, Secrets, and ConfigMaps. Persistent storage deletion depends on the storage provider and its reclaim policy. Check before deleting.

## 10. Interview questions

### What does Ingress do?

Ingress defines rules for sending outside HTTP or HTTPS traffic to Kubernetes Services. An Ingress Controller makes the rules work.

### Ingress or Gateway API?

Both manage traffic into a cluster. Gateway API is more flexible and separates infrastructure setup from application routes.

### What are PV and PVC?

- PV: storage available to the cluster;
- PVC: a workload's request for storage.

### When use a StatefulSet?

When an app needs stable Pod names, ordered behavior, or storage associated with individual Pods.

### What is a namespace?

A way to organize resources and scope many names and access rules inside a cluster.

### What is RBAC?

The system that assigns Kubernetes permissions through Roles and bindings.

### What is the difference between CPU request and CPU limit?

- Request helps Kubernetes schedule the Pod.
- Limit caps the resource use.

### What does `OOMKilled` mean?

The container was terminated because it exceeded its memory limit or the system ran out of memory.

### How would you secure an enterprise AI platform?

Use:

- separate namespaces;
- least-privilege RBAC;
- external secret management;
- NetworkPolicies;
- resource quotas;
- TLS;
- image scanning;
- workload identity;
- audit logging.

## 11. Day 26 checklist

- [ ] Understand Ingress and Gateway API.
- [ ] Created `ingress.yaml` and know that a controller is required.
- [ ] Created a PVC example for storage.
- [ ] Understand Deployment versus StatefulSet.
- [ ] Created development, staging, and production namespaces.
- [ ] Created a developer Role and RoleBinding.
- [ ] Tested permissions with `kubectl auth can-i`.
- [ ] Set CPU and memory requests and limits.
- [ ] Know how to investigate `OOMKilled`.
- [ ] Reviewed the Kubernetes project structure.

## 12. Final assessment

Answer without looking at the guide:

1. What is Ingress for?
2. Why does an Ingress Controller matter?
3. Explain PV, PVC, and StorageClass.
4. Why is local ChromaDB risky with multiple API replicas?
5. How are Deployment and StatefulSet different?
6. What are namespaces for?
7. What do Role and RoleBinding do?
8. How is CPU request different from CPU limit?
9. What does `OOMKilled` tell you?
10. How would you give developers safe access to production Kubernetes?

## What comes next: Day 27

Day 27 covers operating and troubleshooting Kubernetes:

- rolling updates and rollbacks;
- deployment strategies;
- health checks;
- logs and monitoring;
- Prometheus and Grafana basics;
- fixing `CrashLoopBackOff` and `ImagePullBackOff`;
- monitoring API latency, errors, and resource use.

The goal today is to understand how to expose, secure, store, and manage AI application workloads—not to become a cluster administrator in one day.
