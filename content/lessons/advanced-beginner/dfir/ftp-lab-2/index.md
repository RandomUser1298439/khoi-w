---
title: "FTP Lab 2: Investigating an FTP Breach"
weight: 1
---

FTP Lesson 2 – Investigating FTP compromise – March 24^(th), 2026

****Utilize the Forensic Timeline to track your investigation as you answer questions within this document.****

***Student learning objectives:***

1\. Allow students to use previously gained knowledge of access control, common misconfigurations, and FTP network traffic to identify anomalies within Wireshark capture.

2\. Identify potentially compromised FTP users (Wireshark)

3\. Identify data exfiltration to anomalous destination (Wireshark)

4\. Review forensic endpoint artifacts (Files provided)

5\. Learn to ask pertinent questions of a customer environment (Collaborative event)

***Identifying Compromised FTP users***

\- What FTP user appears to be compromised?

\- From what source IP address does the compromise happen from?

\- What is the FTP server IP?

\- What is the Client FTP IP?

***Identifying Staged Data***

\- Can you confirm the data was downloaded?

\- How did you confirm this?

Hint – (Passive vs Active mode FTP, TCP 3 way handshake)

\- Where did the threat actor stage data on the victim device?

Hint – Review XML files

***Identifying Stolen Data***

\- Based on the available logging, which files were stolen?

\- What FTP functions were utilized in order to facilitate the moving of data? (<https://datatracker.ietf.org/doc/html/rfc959>)

***Application Specific Telemetry***

\- Based on the presented XML files, which files look familiar to you?

\- Notate all interesting data provided within files.

\- Which pieces of information overlap with what you have already gathered within your investigation?

***Accessing Threat actor Infrastructure***

\- Hack back. You have my permission

\- What is the base64 encoded hash of the account you used to login to the exfiltration server?

\- What is the username used to login relative to the above?

\- What is the path the data is stored in?

***Questions Regarding Client Environment***

\- List any and all questions here. We will review them at the end of the session.

\- Meet with another member and discuss findings, questions, and overall concerns
