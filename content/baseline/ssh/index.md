---
title: "SSH"
weight: 4
port: "22/tcp"
---

## Basics of SSH

In this section, I will be covering the general use for SSH and how the technology functions.

SSH is frequently used for remote administration of a system over a cryptographically secure connection. This allows administrators to make changes on geographically remote systems without having to be at the keyboard.

In order to facilitate this connection, we will download OpenSSH as an “optional feature” on Windows 10

![download optional fdeature](images/download-optional-fdeature.webp)

Once the feature is installed, validate the open sshd service is in a running state.

```text
PS C:\Users\administrator> get-service -name sshd
Status   Name               DisplayName
------   ----               -----------
Stopped  sshd               OpenSSH SSH Server

PS C:\Users\administrator> start-service -name sshd
Status   Name               DisplayName
------   ----               -----------
Running  sshd               OpenSSH SSH Server
```

Once the program is installed, you will then be able to attempt an SSH connection. Please keep in mind that firewall rules may be blocking any types of SSH connections depending on your environment.

Below is an example command, and sequence of SSH utilization:

![kali ssh](images/kali-ssh.webp)

![success ssh](images/success-ssh.webp)

We are now connected to the target machine and can interact with the device as if we were on the command line.

Now that we are connected, lets take a look on the backend to see how this connection takes place

![ssh auth and setup](images/ssh-auth-and-setup.webp)

Based on the packet capture, we do see the client and server validate versions in packets 177 and 178. Next we see the key exchange process in packet 181, 183, 184, 185 resulting in new keys being created per 186. Lastly, I had sent my password in packet 909, which does show as encrypted.

Notice at the time of entering the password, the traffic is labeled as encrypted. SSH is working as expected.

In order to bypass the authentication process, the user has the option of adding a public key of the client machine to the “authorized_keys” file of the target machine in order to bypass any future authentication prompts. This will allow the target machine to trust the incoming connection granting access.
