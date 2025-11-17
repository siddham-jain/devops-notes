# Docker Containers

## Overview
Containers are running instances of images. They are lightweight, isolated environments that share the host kernel, unlike VMs that have their own OS. They are portable and consistent. You typically create them with `docker run`, detaching them with `-d` and mapping ports with `-p`.

## Key CLI Commands
- `docker ps`
  - Lists active containers. Add `-a` to see all containers (including stopped ones).
- `docker logs <container_id>`
  - Helps debug startup issues by showing the container's standard output.
- `docker exec -it <container_id> /bin/bash`
  - Opens an interactive shell session inside the running container.
