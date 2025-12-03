# Deep Dive into Kubernetes ReplicaSets

## Overview
ReplicaSets ensure a specified number of pod replicas are running at any given time. They are strictly used by Deployments under the hood to handle rescheduling if a pod fails. A selector matches pods to the set, making labels crucial for identification.

## Key CLI Commands
- `kubectl get rs`
  - Lists the active ReplicaSets.
- `kubectl describe rs <name>`
  - Shows details including the selector matching logic.
- *Note:* These are rarely managed directly; prefer using Deployments.
