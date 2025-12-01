# Deep Dive into Kubernetes Pods

## Overview
Pods are the smallest deployable units in Kubernetes. While usually containing one container per pod, they can have sidecars. Containers in a pod share the same network namespace and storage, and are always co-located. Pods are ephemeral in nature; do not count on them persisting indefinitely.

## Key CLI Commands
- `kubectl get pods -o wide`
  - Lists pods with additional details like IPs and Node assignment.
- `kubectl describe pod <my-pod>`
  - Provides detailed events and configuration for a specific pod.
- `kubectl delete pod <my-pod>`
  - Forces a shutdown and removal of the pod.
