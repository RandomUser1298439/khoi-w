---
title: "FTP: Student Worksheet"
weight: 2
summary: "Log in as four users with different access, watch the traffic in Wireshark, and decide which accounts have too much access."
format: "Student worksheet"
---

## Setup

Install the [FileZilla Client](https://filezilla-project.org/download.php?type=client). Hit yes on everything and install.

To connect to the FTP server, explicitly use the following instructions:

```text
File > Site Manager > New Site > Enter Creds, IP, and make Encryption FTP insecure
```

> **Lab accounts**
>
> | Username | Password | Role |
> |---|---|---|
> | Anonymous | no password required | |
> | Finance_Bob | bob | Analyst 1 role |
> | Finance_Admin | admin | Finance Admin, IT Personnel |
> | Maintenance_Jill | Fall2025 | No Finance association |

Wireshark display filters for the capture:

```text
tcp.port == 21
ip.src == 192.168.2.168
ip.dst == 192.168.2.188
```

## 1. FTP ports and modes

Recognize and recall FTP ports, and their differences (review active and passive).

- What is FTP?
- What does FTP stand for?
- What ports does FTP run on?
- What is Active mode FTP?
- What is passive mode FTP?

## 2. Utilizing FTP

- What files or directories did the accounts have access to, and what were the differences?
- What files did the accounts have access to?

## 3. Understanding FTP network communications

- Did you see a TCP 3 way handshake?
- How do you know if a user logs in?
- Can you identify a username and password?
- What commands are used to access directories and files?
- In passive mode, how does the client identify which port to talk to in order to obtain data from the server?

## 4. Least privilege, access controls, and password policy

- Based on the user accounts that could login, did you identify any user accounts of concern?
- Were there any accounts where you felt like you had too much access?
- What access did those accounts have?

## 5. Recommendations to customer

- What recommendations do you have based on the settings you see enabled?
