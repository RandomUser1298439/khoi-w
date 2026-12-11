---
title: "Docker: Standing up Docker on RHEL"
weight: 1
summary: "Install Docker Engine on RHEL from Docker's repository and run a first container."
format: "Setup"
---

## Install Docker

```text
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

## Start it and test

```text
sudo systemctl enable --now docker
sudo docker run hello-world
```
