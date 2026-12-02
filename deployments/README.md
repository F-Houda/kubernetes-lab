# kubernetes-lab

Hands-on Kubernetes experiments while learning, run on a local Rancher Desktop cluster.

## Files

| File | What it is |
|---|---|
| `nginx.yaml` | A single Pod running nginx |
| `busybox.yaml` | A Pod running busybox with `sleep 3600`, so it stays alive for `kubectl exec` practice |
| `deploy.yaml` | A Deployment with 4 httpd replicas and the `RollingUpdate` strategy |
| `deploy-recreate.yaml` | The same Deployment with the `Recreate` strategy, for comparing update behavior |
| `frontend.yaml` | A Deployment `frontend` (4 httpd replicas) plus a `ClusterIP` Service, reachable only inside the cluster |
| `loadbalancer.yaml` | A `LoadBalancer` Service on port 9001 that exposes the `frontend` pods outside the cluster |

## Usage

```
kubectl apply -f <file>.yaml
kubectl get pods
kubectl delete -f <file>.yaml
```

`deploy.yaml` and `deploy-recreate.yaml` create a Deployment with the same name, so apply only one of them at a time.

`loadbalancer.yaml` selects the pods created by `frontend.yaml` (label `app: frontend`), so apply `frontend.yaml` first.
