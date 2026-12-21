# Kubernetes Deployment Example

Sample Kubernetes manifests for a containerised web app: Namespace, ConfigMap, Deployment (with probes and resource limits), Service, Ingress and HorizontalPodAutoscaler.

> Portfolio/sample project. Replace the image name and ingress host with your own before applying. No secrets are included — use Kubernetes Secrets / external secret stores for sensitive values.

## Apply
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl -n sample-app get pods,svc,hpa
kubectl -n sample-app rollout status deployment/sample-app
```

## Files
- `k8s/namespace.yaml`
- `k8s/configmap.yaml`
- `k8s/deployment.yaml` — 2 replicas, readiness/liveness probes, resource requests/limits, non-root
- `k8s/service.yaml` — ClusterIP
- `k8s/ingress.yaml` — example host `sample.example.com`
- `k8s/hpa.yaml` — scale 2–5 replicas at 70% CPU

## Skills demonstrated
Kubernetes Deployments, Services, Ingress, ConfigMaps, health probes, resource management, autoscaling.
