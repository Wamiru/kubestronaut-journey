# 01 — Pods

The Pod is the smallest deployable unit in Kubernetes: a wrapper around one or
more containers that share a network (one Pod IP, localhost between containers)
and can share storage.

## Manifests
- `nginx-pod.yaml` — declarative equivalent of an imperative `kubectl run`
- `my-first-pod.yaml` — nginx Pod with a label and container port
- `web-httpd.yaml` — Apache (httpd) Pod (exercise)

## Commands practiced
```bash
kubectl run nginx-pod --image=nginx        # imperative create
kubectl apply -f my-first-pod.yaml         # declarative create
kubectl get pods -o wide                    # list + Pod IP + node
kubectl describe pod <name>                 # details + Events (top debugging tool)
kubectl logs <name>                         # container logs
kubectl exec -it <name> -- /bin/bash        # shell into the container
kubectl port-forward pod/<name> 8080:80     # reach it locally
kubectl delete pod <name>                   # remove it
```

## Key lessons
- **Bare Pods don't self-heal** — delete one and nothing recreates it. (That's why Deployments exist.)
- **RFC 1123 naming**: names/container names must be lowercase alphanumeric + hyphens. "Apache" fails; "apache" works.
- **Imperative vs declarative**: `kubectl run` is fast; YAML + `apply` is the real/exam way.
- Turn imperative into YAML instantly:
  `kubectl run nginx-pod --image=nginx --dry-run=client -o yaml > nginx-pod.yaml`

## Quiz score: __ / 5
