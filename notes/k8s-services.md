# Understanding Kubernetes Services

## Overview
Services provide stable networking for pods, which have dynamic IPs. They act as a logical abstraction over a set of pods. Access policies are usually defined with selectors, enabling loose coupling between dependent applications. Service discovery is built-in.

## Key CLI Commands
- `kubectl expose deployment nginx --port=80`
  - Creates a service for the nginx deployment.
- `nslookup myservice.default.svc.cluster.local`
  - Works inside pods to resolve the service name.
- **Endpoints**
  - The resource that actively connects the service to the pods.
