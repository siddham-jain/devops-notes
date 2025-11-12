# Docker Images

## Overview
Images are read-only templates used to create containers. They are built from a base layer using a Dockerfile and stored in registries like Docker Hub. Their layered architecture allows for efficient storage, where each command in the Dockerfile adds a new layer.

## Key CLI Commands
- `docker images`
  - Lists frameworks and images you have stored locally.
- `docker pull <image>`
  - Downloads an image (e.g., `ubuntu`) from a registry like Docker Hub.
- `docker rmi <image_id>`
  - Deletes an image to clean up disk space.
