---
title: "Telnet"
weight: 6
port: "23/tcp"
---

## Understanding Telnet

In this section, I will be covering the general use for Telnet and how the technology functions.

Telnet is very similar to SSH, but leaves out the encryption of communication.  In this instance, we still do observe a tcp 3 way handshake. After the 3 way handshake, we can see the cleartext username and password transmitted over the wire, as well as the command transmitted shortly after authentication.

![cleartext](images/cleartext.webp)
