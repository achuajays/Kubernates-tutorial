# Kubernetes Commands Documentation & FastAPI Deployment Guide

## Table of Contents
1. [Kubernetes Basics](#kubernetes-basics)
2. [Essential kubectl Commands](#essential-kubectl-commands)
3. [FastAPI Docker Image Deployment Example](#fastapi-docker-image-deployment-example)
4. [Troubleshooting](#troubleshooting)

---

## Kubernetes Basics

### Prerequisites
- kubectl installed
- Access to a Kubernetes cluster (Minikube, Docker Desktop, or cloud provider)
- Docker image available (e.g., `nuvaeadarshajay/fastapi-app`)

### Verify Installation
```bash
# Check kubectl version
kubectl version --client

# Check cluster connection
kubectl cluster-info

# View available contexts
kubectl config get-contexts

# Switch context
kubectl config use-context <context-name>
```

---

## Essential kubectl Commands

### 1. Cluster Information
```bash
# Get cluster info
kubectl cluster-info

# View nodes
kubectl get nodes
kubectl get nodes -o wide

# Describe a node
kubectl describe node <node-name>

# View cluster events
kubectl get events --all-namespaces
```

### 2. Namespace Operations
```bash
# List namespaces
kubectl get namespaces
kubectl get ns

# Create namespace
kubectl create namespace <namespace-name>

# Delete namespace
kubectl delete namespace <namespace-name>

# Set default namespace
kubectl config set-context --current --namespace=<namespace-name>
```

### 3. Pod Operations
```bash
# List all pods
kubectl get pods
kubectl get pods --all-namespaces
kubectl get pods -o wide

# Get pod details
kubectl describe pod <pod-name>

# Get pod logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs
kubectl logs <pod-name> -c <container-name>  # Specific container

# Execute command in pod
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec <pod-name> -- ls /app

# Delete pod
kubectl delete pod <pod-name>

# Port forward to pod
kubectl port-forward <pod-name> 8080:80
```

### 4. Deployment Operations
```bash
# List deployments
kubectl get deployments
kubectl get deploy

# Create deployment
kubectl create deployment <name> --image=<image-name>

# Scale deployment
kubectl scale deployment <deployment-name> --replicas=3

# Update deployment image
kubectl set image deployment/<deployment-name> <container-name>=<new-image>

# Rollout status
kubectl rollout status deployment/<deployment-name>

# Rollback deployment
kubectl rollout undo deployment/<deployment-name>

# View rollout history
kubectl rollout history deployment/<deployment-name>

# Delete deployment
kubectl delete deployment <deployment-name>
```

### 5. Service Operations
```bash
# List services
kubectl get services
kubectl get svc

# Describe service
kubectl describe service <service-name>

# Expose deployment as service
kubectl expose deployment <deployment-name> --port=80 --target-port=8080

# Delete service
kubectl delete service <service-name>
```

### 6. ConfigMap & Secret Operations
```bash
# ConfigMaps
kubectl get configmaps
kubectl create configmap <name> --from-literal=key=value
kubectl create configmap <name> --from-file=<path-to-file>
kubectl describe configmap <name>
kubectl delete configmap <name>

# Secrets
kubectl get secrets
kubectl create secret generic <name> --from-literal=key=value
kubectl describe secret <name>
kubectl delete secret <name>
```

### 7. Resource Management
```bash
# View resource usage
kubectl top nodes
kubectl top pods

# Get all resources
kubectl get all
kubectl get all --all-namespaces

# Apply configuration
kubectl apply -f <filename.yaml>

# Delete resources from file
kubectl delete -f <filename.yaml>

# Dry run
kubectl apply -f <filename.yaml> --dry-run=client
```

### 8. Troubleshooting Commands
```bash
# Describe resource for debugging
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>

# Get events
kubectl get events --sort-by='.lastTimestamp'

# Get pod logs
kubectl logs <pod-name> --previous  # Previous container logs

# Check resource YAML
kubectl get pod <pod-name> -o yaml
kubectl get deployment <deployment-name> -o yaml

# Edit resource
kubectl edit deployment <deployment-name>
```

---

## FastAPI Docker Image Deployment Example

### Complete deployment of `nuvaeadarshajay/fastapi-app`

### Step 1: Create Deployment YAML

Create `fastapi-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-app
  labels:
    app: fastapi
spec:
  replicas: 3
  selector:
    matchLabels:
      app: fastapi
  template:
    metadata:
      labels:
        app: fastapi
    spec:
      containers:
      - name: fastapi-container
        image: nuvaeadarshajay/fastapi-app:latest
        ports:
        - containerPort: 8000
        env:
        - name: PORT
          value: "8000"
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Step 2: Create Service YAML

Create `fastapi-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapi-service
  labels:
    app: fastapi
spec:
  type: LoadBalancer  # Use NodePort for local, LoadBalancer for cloud
  selector:
    app: fastapi
  ports:
  - port: 80
    targetPort: 8000
    protocol: TCP
    name: http
```

### Step 3: Create Ingress (Optional)

Create `fastapi-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fastapi-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: fastapi.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fastapi-service
            port:
              number: 80
```

### Step 4: ConfigMap for Environment Variables

Create `fastapi-configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fastapi-config
data:
  APP_NAME: "FastAPI Application"
  ENVIRONMENT: "production"
  LOG_LEVEL: "info"
```

### Step 5: Secret for Sensitive Data

Create `fastapi-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: fastapi-secret
type: Opaque
data:
  # Base64 encoded values
  DATABASE_URL: cG9zdGdyZXNxbDovL3VzZXI6cGFzc0BkYi9kYm5hbWU=
  API_KEY: bXlfc2VjcmV0X2FwaV9rZXk=
```

### Step 6: Complete Deployment with All Resources

Create `fastapi-complete.yaml`:

```yaml
---
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: fastapi-config
  namespace: default
data:
  APP_NAME: "FastAPI Application"
  ENVIRONMENT: "production"
  LOG_LEVEL: "info"

---
# Secret
apiVersion: v1
kind: Secret
metadata:
  name: fastapi-secret
  namespace: default
type: Opaque
data:
  DATABASE_URL: cG9zdGdyZXNxbDovL3VzZXI6cGFzc0BkYi9kYm5hbWU=
  API_KEY: bXlfc2VjcmV0X2FwaV9rZXk=

---
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-app
  namespace: default
  labels:
    app: fastapi
    version: v1
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: fastapi
  template:
    metadata:
      labels:
        app: fastapi
        version: v1
    spec:
      containers:
      - name: fastapi
        image: nuvaeadarshajay/fastapi-app:latest
        imagePullPolicy: Always
        ports:
        - containerPort: 8000
          name: http
        envFrom:
        - configMapRef:
            name: fastapi-config
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: fastapi-secret
              key: DATABASE_URL
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: fastapi-secret
              key: API_KEY
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3

---
# Service
apiVersion: v1
kind: Service
metadata:
  name: fastapi-service
  namespace: default
  labels:
    app: fastapi
spec:
  type: LoadBalancer
  selector:
    app: fastapi
  ports:
  - port: 80
    targetPort: 8000
    protocol: TCP
    name: http

---
# HorizontalPodAutoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fastapi-hpa
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fastapi-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Step 7: Deployment Commands

```bash
# 1. Deploy all resources
kubectl apply -f fastapi-complete.yaml

# 2. Check deployment status
kubectl get deployments
kubectl rollout status deployment/fastapi-app

# 3. Check pods
kubectl get pods -l app=fastapi
kubectl describe pod <pod-name>

# 4. Check service
kubectl get service fastapi-service
kubectl describe service fastapi-service

# 5. Check logs
kubectl logs -l app=fastapi --tail=50
kubectl logs -f deployment/fastapi-app

# 6. Port forward for local testing
kubectl port-forward service/fastapi-service 8080:80

# 7. Scale deployment
kubectl scale deployment fastapi-app --replicas=5

# 8. Update image
kubectl set image deployment/fastapi-app fastapi=nuvaeadarshajay/fastapi-app:v2

# 9. Check HPA status
kubectl get hpa
kubectl describe hpa fastapi-hpa

# 10. Access the application
# If using LoadBalancer (cloud)
kubectl get service fastapi-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

# If using NodePort (local)
kubectl get service fastapi-service -o jsonpath='{.spec.ports[0].nodePort}'
```

### Step 8: Monitoring and Debugging

```bash
# Get pod details
kubectl describe pod <pod-name>

# Get container logs
kubectl logs <pod-name> -c fastapi

# Execute commands in pod
kubectl exec -it <pod-name> -- /bin/bash

# Check resource usage
kubectl top pods
kubectl top nodes

# Get events
kubectl get events --sort-by='.lastTimestamp'

# Check deployment history
kubectl rollout history deployment/fastapi-app

# Rollback if needed
kubectl rollout undo deployment/fastapi-app
```

### Step 9: Cleanup

```bash
# Delete all resources
kubectl delete -f fastapi-complete.yaml

# Or delete individually
kubectl delete deployment fastapi-app
kubectl delete service fastapi-service
kubectl delete configmap fastapi-config
kubectl delete secret fastapi-secret
kubectl delete hpa fastapi-hpa
```

---

## Troubleshooting

### Common Issues and Solutions

#### 1. ImagePullBackOff
```bash
# Check if image exists
docker pull nuvaeadarshajay/fastapi-app

# Check pod events
kubectl describe pod <pod-name>

# Verify image name and tag
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].image}'
```

#### 2. CrashLoopBackOff
```bash
# Check logs
kubectl logs <pod-name> --previous

# Check resource limits
kubectl describe pod <pod-name>

# Verify environment variables
kubectl exec <pod-name> -- env
```

#### 3. Service Not Accessible
```bash
# Check endpoints
kubectl get endpoints fastapi-service

# Check service selector
kubectl get service fastapi-service -o yaml

# Verify pod labels
kubectl get pods --show-labels
```

#### 4. Pod Pending State
```bash
# Check node resources
kubectl describe nodes
kubectl top nodes

# Check pod events
kubectl describe pod <pod-name>

# Check resource requests
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].resources}'
```

---

## Best Practices

1. **Always use resource limits** to prevent pods from consuming too many resources
2. **Implement health checks** (liveness and readiness probes)
3. **Use ConfigMaps and Secrets** for configuration management
4. **Set up HPA** for automatic scaling
5. **Use namespaces** to organize resources
6. **Label resources** consistently for easy management
7. **Version your images** properly (avoid using 'latest' in production)
8. **Monitor logs and metrics** regularly
9. **Implement proper RBAC** for security
10. **Keep your manifests in version control**

---

## Quick Reference

### Essential Commands Cheatsheet
```bash
# Deployment lifecycle
kubectl apply -f manifest.yaml
kubectl get all
kubectl describe deployment <name>
kubectl logs -f deployment/<name>
kubectl scale deployment <name> --replicas=3
kubectl rollout restart deployment/<name>
kubectl delete -f manifest.yaml

# Debugging
kubectl get events --sort-by='.lastTimestamp'
kubectl logs <pod> --previous
kubectl exec -it <pod> -- /bin/bash
kubectl port-forward <pod> 8080:80
```

---

*Documentation created for FastAPI Kubernetes deployment - nuvaeadarshajay/fastapi-app*
