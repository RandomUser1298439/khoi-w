---
title: "SSH: Lab 01"
weight: 2
summary: "SSH into a Windows server, do real admin work over the connection, then check what Wireshark can and can't see."
format: "Student lab"
---

> **Learning objectives**
>
> - Review SSH syntax in order to successfully connect to endpoints
> - Utilize SSH in standard Admin activities to remotely administer endpoints
> - Troubleshoot SSH implementation

## 1. SSH into the NLC-SERVER device

> **Lab account:** NLC_User / Password1

- What is SSH?
- What port does SSH run on?
- What is the command used to SSH into the server?
- What roadblocks do you run into? (Hint: What is a service, and how do you check for services on a Windows device?)

## 2. Administer NLC-SERVER over SSH

On device NLC-SERVER, perform the following actions and document the commands necessary to complete them:

- Create a new user account
- Add the new user account to the local administrators group
- Download the credentials file located in `C:\Credentials.txt`

```text
scp NLC_User@192.168.2.220:\C:\Credentials.txt .
```

> **Lab account:** NLC_Admin / test

## 3. Look at it in Wireshark

Using Wireshark, perform the steps above and note whether you can identify the actions above by utilizing a packet capture via Wireshark:

- User login activity
- User creation activity
- File download activity
