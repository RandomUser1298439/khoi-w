---
title: "Linux Enumeration"
weight: 1
summary: "What an attacker (or a responder) checks first on a Linux box: process and OS details from /proc, the network, and who you are."
format: "Walkthrough"
---

## System enumeration with /proc

### Process command lines

```text
cat /proc/PID/cmdline
```

Identify command line used to start a service.

![cat /proc/PID/cmdline shows the full command line a process was started with](images/image10.png)

### OS version

```text
cat /proc/version
```

Enumerate the OS.

![cat /proc/version shows the kernel build and compiler](images/image3.png)

### Shell history

![history shows the enumeration commands run in this session](images/image9.png)

## Network enumeration

```text
ifconfig
ip a
route
ip route
```

![ifconfig lists the interfaces and their addresses](images/image4.png)

![ip a shows the same interfaces with link state](images/image6.png)

![route prints the routing table](images/image7.png)

![ip route shows the default gateway and local subnet](images/image2.png)

## User enumeration

```text
whoami
id
groups
sudo -l
cat /etc/passwd
```

![whoami, id, groups and sudo -l show the current user, its groups and sudo rights](images/image8.png)

![cat /etc/passwd lists the local accounts](images/image1.png)
