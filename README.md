# Kubernetes Local Demo

Hands-on Kubernetes practice: Deployment, Service, ConfigMap, rolling updates, and self-healing — practiced on a live cluster (Killercoda) and version-controlled here.

## What this demonstrates
- Declarative Deployment managing 3 replicas via ReplicaSet
- Self-healing: manually deleted a pod, watched the ReplicaSet controller auto-replace it
- Service (NodePort) exposing pods via label-based routing, not hardcoded IPs
- ConfigMap injected via envFrom, verified live inside a running container
- Zero-downtime rolling update triggered by a config change, observed via kubectl rollout status

## How to run
\`\`\`bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl get pods
kubectl exec -it <pod-name> -- printenv | grep APP_ENV
\`\`\`
