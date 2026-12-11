---
title: "Docker: Enumerating from Within a Container"
weight: 2
---

**Create the docker container and exec into it**

![screenshot](images/image1.png)

**Validate you are in a Docker container**

/.dockerenv

**Find mounted paths from the host**

grep DOCKER-HOSTNAME /proc/self/mountinfo

**Find Permissions**

grep Cap /proc/self/status

**Find Mounted information**

Cat /proc/self/mounts

- Finds what host paths are mounted to the container

Cat /proc/self/mountinfo

- Finds the major and minor version of the mounted paths
