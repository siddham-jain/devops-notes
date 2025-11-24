# Introduction to Orchestration Using Kubernetes

## Overview
Orchestration manages the container lifecycle across multiple hosts. Kubernetes (K8s) is the gold standard, developed by Google. Its structure consists of a Master Node and Worker Nodes. Key components include `etcd` (for state), API Server, Scheduler, Controller Manager, Kubelet, and Proxy. It provides high availability and self-healing.

## Key CLI Commands
- `kubectl cluster-info`
  - Checks the status of the master plane.
- `kubectl get nodes`
  - Shows the list and status of your worker fleet.
- `kubectl config view`
  - Displays the content of your current `kubeconfig` file.
