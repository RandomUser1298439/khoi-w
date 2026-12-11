---
title: "Docker: Standing up Docker on RHEL"
weight: 1
---

sudo dnf install -y dnf-plugins-core

sudo dnf config-manager --add-repo [*https://download.docker.com/linux/rhel/docker-ce.repo*](https://download.docker.com/linux/rhel/docker-ce.repo)

[*  
*](https://download.docker.com/linux/rhel/docker-ce.repo) sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

sudo systemctl enable --now docker

sudo docker run hello-world
