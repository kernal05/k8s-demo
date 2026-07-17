# Kubernetes Local Demo

Hands-on Kubernetes practice: Deployment, Service, ConfigMap, Secrets, liveness/readiness probes, rolling updates, and self-healing.

## What this demonstrates
- Declarative Deployment managing 3 replicas via ReplicaSet
- Self-healing: manually deleted a pod, watched the ReplicaSet controller auto-replace it
- Service (NodePort) exposing pods via label-based routing, not hardcoded IPs
- ConfigMap + Secret injected via envFrom, verified live inside a running container
- Liveness and readiness probes for health checking
- Zero-downtime rolling updates, observed via kubectl rollout status
- Real debugging: recovered from CreateContainerConfigError caused by missing ConfigMap/Secret references, using kubectl describe to diagnose and kubectl rollout restart to force recovery

## How to run
\`\`\`bash
kubectl apply -f configmap.yaml
kubectl create secret generic nginx-secret --from-literal=DB_PASSWORD=<your-value>
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl rollout status deployment nginx-deployment
\`\`\`
