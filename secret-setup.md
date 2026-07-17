## Secret setup (not committed with real values)

This Deployment references a Secret `nginx-secret` created imperatively (not from a YAML file, to avoid committing sensitive values):

\`\`\`bash
kubectl create secret generic nginx-secret --from-literal=DB_PASSWORD=<your-value>
\`\`\`

Secrets in Kubernetes are base64-encoded, not encrypted by default — real production setups should pair this with RBAC and/or an external secret manager (e.g. AWS Secrets Manager, Vault).
