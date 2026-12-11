---
title: "SSH: Pre-Reading"
weight: 1
summary: "SSH explained with analogies before the lab: the secure tunnel, the locked front door on port 22, and why Wireshark can't see inside."
format: "Pre-reading"
---

## 1. The core concept: what is SSH?

> **Learning objective:** Review SSH syntax and understand base concepts for interview readiness.

Think of the internet as a public park. Normally, if you shout a message (like a password) to a friend, everyone can hear you. SSH is like a Secure Tunnel built through that park. You can walk through it, and no one on the outside can see or hear what you are doing.

## 2. Connectivity: ports and services

> **Learning objective:** Troubleshoot SSH implementation and identify roadblocks.

Imagine the server is a building. Port 22 is the specific Front Door for SSH. Even if the building is "on" (powered up), you can't get in if the door is locked from the inside. Turning on the "Service" is like the janitor walking over and unlocking Door 22 for you.

## 3. Administrative realities and failures

> **Learning objective:** Utilize SSH for admin activities and understand permissions.

This is a "Safety Guardrail." Just because you are inside the building doesn't mean you have the keys to the filing cabinet.

## 4. Moving files: the SCP tool

> **Learning objective:** Become familiar with tools that use SSH, like SCP.

SCP (Secure Copy) is like a delivery truck. It doesn't build its own road; it just drives on the "SSH Highway" we already built. Because it uses SSH, the delivery is automatically encrypted.

## 5. Verification: the Wireshark "X-Ray"

> **Learning objective:** Use Wireshark to identify activity and confirm encryption.

Compare this to your previous FTP lab. FTP was like a glass pipe. You could see the passwords inside. SSH is like a lead pipe. Wireshark can see the pipe, but it can't see through it to see your user creation or file activity.
