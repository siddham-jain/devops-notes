# Deep Dive into Kubernetes Deployments

## Overview
Deployments manage ReplicaSets and Pods, providing declarative updates. They support rolling updates and easy rollbacks, ensuring the desired state is maintained by scaling replicas up or down. They are typically used for stateless applications and are defined in YAML.

## Key CLI Commands
- `kubectl create deployment nginx --image=nginx`
  - Creates a new deployment named `nginx`.
- `kubectl scale deployment nginx --replicas=5`
  - Scales the deployment to 5 replicas.
- `kubectl rollout history deployment nginx`
  - Allows you to view the history of past rollouts and versions.
