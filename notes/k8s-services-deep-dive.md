# Deep Dive into Kubernetes Services

## Overview
Services distinguish between ClusterIP, NodePort, and LoadBalancer.
- **ClusterIP**: Internal only.
- **NodePort**: Exposes the service on a static port on each node.
- **LoadBalancer**: Uses the cloud provider's load balancer.
Headless services are used for discovery, and Endpoint Slices track the actual Pod IPs.

## Key CLI Commands
- `kubectl get svc`
  - Shows service types and their Cluster IPs.
- `kubectl port-forward svc/myservice 8080:80`
  - Maps your local port 8080 to port 80 on the cluster service.
- `kubectl describe svc <name>`
  - Shows the endpoints mapping to the actual pods.
