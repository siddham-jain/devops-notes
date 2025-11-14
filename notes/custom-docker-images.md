# Creating Your Own Docker Images

## Overview
Creating custom images starts with a `Dockerfile`. You define the base image, copy files, run commands to install dependencies, expose ports, and use `ENTRYPOINT` or `CMD`. Layers are cached, so order matters. Keep images small by using minimal base images like Alpine.

## Key CLI Commands
- `docker build -t myapp:v1 .`
  - The standard command to build an image from a Dockerfile in the current directory.
- `docker history myapp:v1`
  - Lets you inspect the image layers and their file sizes.
- **.dockerignore**
  - Use a `.dockerignore` file to exclude unnecessary files from the build context, keeping it light.
