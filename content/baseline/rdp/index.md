---
title: "RDP"
weight: 5
port: "3389/tcp"
---

## Basics of RDP

In this section, I will be covering the general use for RDP and how the technology functions.

RDP is frequently used for remote administration of a system within a windows envrionment. This allows administrators to make changes on geographically remote systems without having to be at the keyboard.

In order to facilitate this connection, we will utilize the built in RDP function within Windows 10 in order to remote into a domain controller (Windows Server 2022).

For the most part, getting RDP function is pretty straight forward. Ensure the system you are attempting to connect to allows for RDP connections.

![rdp setup](images/rdp-setup.webp)

Type in the DNS hostname or IP address of the system you are trying to connect to

![login](images/login.webp)

Enter username and password

![login again](images/login-again.webp)

Once successful, you may be prompted to connect despite certificate errors. Proceed to click yes and you will have the remote session.

![rdp login](images/rdp-login.webp)

After a successful RDP connection, interestingly enough we see a TLS handshake!

![rdp wireshark](images/rdp-wireshark.webp)

Utilizing this built in connection protocol, threat actors have been known to move laterally within networks utilizing stolen credentials.
