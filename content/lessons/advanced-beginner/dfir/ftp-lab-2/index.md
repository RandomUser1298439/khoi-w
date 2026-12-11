---
title: "FTP Lab 2: Investigating an FTP Compromise"
weight: 1
summary: "A packet capture and FileZilla config files from a compromised client. Find the compromised user, the staged data, what was stolen, and where it went."
format: "Investigation lab"
---

> **Student learning objectives**
>
> 1. Allow students to use previously gained knowledge of access control, common misconfigurations, and FTP network traffic to identify anomalies within Wireshark capture.
> 2. Identify potentially compromised FTP users (Wireshark)
> 3. Identify data exfiltration to anomalous destination (Wireshark)
> 4. Review forensic endpoint artifacts (Files provided)
> 5. Learn to ask pertinent questions of a customer environment (Collaborative event)

> **Forensic timeline**
>
> Utilize the Forensic Timeline to track your investigation as you answer questions within this document. The template is at the bottom of this page.

> **Lab hints**
>
> PCAP with anomalous activity has been provided.
>
> FileZilla config files / additional telemetry provided from the following:
>
> ```text
> C:\Users\test\AppData\Roaming\FileZilla
> ```

## Identifying compromised FTP users

- What FTP user appears to be compromised?
- From what source IP address does the compromise happen from?
- What is the FTP server IP?
- What is the Client FTP IP?

## Identifying staged data

- Can you confirm the data was downloaded?
- How did you confirm this?
  - Hint: Passive vs Active mode FTP, TCP 3 way handshake
- Where did the threat actor stage data on the victim device?
  - Hint: Review XML files

## Identifying stolen data

- Based on the available logging, which files were stolen?
- What FTP functions were utilized in order to facilitate the moving of data? ([RFC 959](https://datatracker.ietf.org/doc/html/rfc959))

## Application specific telemetry

- Based on the presented XML files, which files look familiar to you?
- Notate all interesting data provided within files.
- Which pieces of information overlap with what you have already gathered within your investigation?

## Accessing threat actor infrastructure

- Hack back. You have my permission
- What is the base64 encoded hash of the account you used to login to the exfiltration server?
- What is the username used to login relative to the above?
- What is the path the data is stored in?

## Questions regarding client environment

- List any and all questions here. We will review them at the end of the session.
- Meet with another member and discuss findings, questions, and overall concerns

## Forensic timeline template

**Forensic Timeline**

| Timestamp | User | Device | Details | Additional Details | Log Source |
|---|---|---|---|---|---|
| | | | | | |

**Assets**

| Device Name | IP Address | OS |
|---|---|---|
| | | |

**IOCs**

| IOC | User | Device | Hash | Context |
|---|---|---|---|---|
| | | | | |
