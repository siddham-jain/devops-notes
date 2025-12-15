# Understanding HPA

## Overview
The Horizontal Pod Autoscaler (HPA) automatically scales the number of pods based on CPU or memory usage, or custom metrics. It is distinct from vertical scaling (which adds resources to nodes). A metrics server must be running for it to function. HPA makes your application responsive to traffic spikes.

## Key CLI Commands
- `kubectl get hpa`
  - Checks the current status of the HPA.
- `kubectl autoscale deployment web --cpu-percent=50 --min=1 --max=10`
  - Creates an HPA for the `web` deployment, maintaining 50% CPU usage with 1-10 replicas.
- `kubectl top pods`
  - requires Metrics Server; shows current resource usage of pods.
