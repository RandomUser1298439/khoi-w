---
title: "SSH: Server Build Lab"
weight: 3
summary: "Build the SSH server yourself on Windows Server, restrict who can log in with sshd_config, then use your access to set up persistence."
format: "Build lab"
---

> **Objectives**
>
> 1. Utilize VMware to create default Windows Server Image
> 2. Create a working SSH server utilizing the additional features tool within Windows OS
> 3. Understand Windows services in relation to SSH
> 4. Create users with unique access requirements and permissions
> 5. Modify sshd_config file to allow certain users to login
> 6. Validate changes worked
> 7. Utilize newly found SSH access to create a new user and add them to existing SSH group for persistent access

## Build the server

- What was the username and password of the user you initially created within the new system?
- Is client or server SSH functions currently installed by default?
- How does SSH run on a windows device?

## Users and access

- Create 2 users with unique usernames. Can you SSH to the server with those usernames from a client device?
- What can you do with those users? Are there any restrictions?

## Restrict logins with sshd_config

- How would you configure the sshd_config file to only allow a specific set of users to SSH to the server?
- Validate your changes work after implementation.

## Persistence

- Utilize your knowledge of windows CLI to create a new user from the client device for persistent access.
- Validate this works.
