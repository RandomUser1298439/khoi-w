---
title: "Docker: Enumerating from Within a Container"
weight: 2
summary: "Once you're inside a container: confirm it's a container, then find host mounts and capabilities."
format: "Walkthrough"
---

## Create the docker container and exec into it

![screenshot](images/image1.png)

## Validate you are in a Docker container

```text
/.dockerenv
```

## Find mounted paths from the host

```text
grep DOCKER-HOSTNAME /proc/self/mountinfo
```

## Find permissions

```text
grep Cap /proc/self/status
```

## Find mounted information

```text
cat /proc/self/mounts
```

Finds what host paths are mounted to the container.

```text
cat /proc/self/mountinfo
```

Finds the major and minor version of the mounted paths.
