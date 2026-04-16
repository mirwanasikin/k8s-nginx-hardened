# k8s-nginx-hardened

Deploying nginx on Kubernetes (k3s) with proper security context, resource management, and rolling update strategy — not just "pod Running" and call it a day.

## Overview

This is a hands-on Kubernetes deployment for nginx using k3s on a homelab. The focus isn't just getting the pod up, but building a production-minded deployment: hardened security context, graceful shutdown, health probes, and resource limits.

## Architecture

```
┌─────────────────────────────────────────┐
│              Namespace: nginx-web        │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │         Deployment: nginx        │   │
│  │         replicas: 3              │   │
│  │                                  │   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐    │   │
│  │  │ Pod  │ │ Pod  │ │ Pod  │    │   │
│  │  │nginx │ │nginx │ │nginx │    │   │
│  │  └──────┘ └──────┘ └──────┘    │   │
│  └──────────────────────────────────┘   │
│                   │                     │
│  ┌────────────────▼─────────────────┐   │
│  │     Service: nginx-service       │   │
│  │     type: NodePort               │   │
│  │     port: 80 → NodePort          │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

## Highlights

**Security Context**

- `runAsNonRoot: true` + `runAsUser: 1000` — nginx does not run as root
- `readOnlyRootFilesystem: true` — container filesystem is read-only
- `allowPrivilegeEscalation: false` — no privilege escalation allowed
- `emptyDir` volumes for `/var/cache/nginx` and `/var/run` — workaround so nginx can still write temp files despite the read-only filesystem

**Rolling Update**

- `maxSurge: 1` — allows 1 extra pod during updates
- `maxUnavailable: 0` — zero downtime, old pods only terminate after new ones are ready

**Graceful Shutdown**

- `preStop: sleep 5` — gives the load balancer time to stop routing traffic before the container exits
- `terminationGracePeriodSeconds: 30` — Kubernetes waits 30 seconds before force killing

**Health Probes**

- `readinessProbe` — new pods don't receive traffic until nginx is actually ready
- `livenessProbe` — pods are automatically restarted if nginx hangs

**Resource Management**

- Explicit CPU and memory requests and limits on all containers

## Project Structure

```
.
├── README.md
└── manifests/
    ├── namespace.yaml
    ├── deployment.yaml
    └── service.yaml
```

## Usage

```bash
# Apply namespace first, then the rest
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml

# or all at once (Kubernetes is smart enough to process namespace first)
kubectl apply -f manifests/

# Verify
kubectl get pods -n nginx-web
kubectl get svc -n nginx-web
```

## Environment

Tested on:

- **k3s** v1.x (single-node homelab)
- **Node OS**: NixOS
- **Image**: `nginx:alpine`

## Lessons Learned

A few things I ran into while building this:

1. **`containers` is not optional** — this field is required under `spec`, and its value is a list (use `-`). Miss this and Kubernetes throws an unmarshal error immediately.

2. **`readOnlyRootFilesystem: true` needs a workaround** — nginx needs to write to `/var/cache/nginx` and `/var/run` at startup. The fix is mounting `emptyDir` volumes to those paths, not disabling the security context.

3. **Health probe paths must actually exist** — `/healthz` doesn't exist in default nginx. Use `/` or create a custom endpoint if you need a dedicated health path.

4. **Apply order matters** — namespace must exist before any resources are applied, otherwise Kubernetes errors out because the namespace isn't found.
