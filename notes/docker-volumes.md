# Docker Volumes

## Overview
Data in containers is ephemeral; if a container dies, the data is lost. Volumes are the solution to this problem. They persist data outside the container lifecycle and can be attached to store database files or logs. They are managed by Docker, making them easier to backup and share among containers.

## Key CLI Commands
- `docker volume create my_vol`
  - Creates a new managed volume.
- `docker run -v my_vol:/app/data ...`
  - Mounts the volume `my_vol` to the `/app/data` directory inside the container.
- `docker volume prune`
  - Cleans up all unused volumes to free up space.
