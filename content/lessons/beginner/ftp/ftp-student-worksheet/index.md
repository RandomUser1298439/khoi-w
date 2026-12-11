---
title: "FTP: Student Worksheet"
weight: 2
---

FTP March 17^(th) 2026 Worksheet

1.  Recognize and recall FTP ports, and their differences (review active and passive)

- What is FTP

- What does FTP stand for

- What ports does FTP run on?

- What is Active mode FTP

- What is passive mode FTP

2.  Utilizing FTP

- Anonymous – no password required

- Finance_Bob – bob – Analyst 1 role

- Finance_Admin – admin – Finance Admin – IT Personnel

- Maintenance_Jill – Fall2025 – No Finance association

- What files or directories did the accounts have access to, and what were the differences?

- What files did the accounts have access to?

3.  Understanding FTP network communications

- Did you see a TCP 3 way handshake?

- How do you know if a user logs in?

- Can you identify a username and password?

- What commands are used to access directories and files?

- In passive mode, how does the client identify which port to talk to in order to obtain data from the server?

4.  Least Privilege. Access Controls, and Password Policy

- Based on the user accounts that could login, did you identify any user accounts of concern?

- Were there any accounts where you felt like you had too much access?

- What access did those accounts have?

5.  Recommendations to Customer

- What recommendations do you have based on the settings you see enabled?

---
tcp.port == 21

ip.src == 192.168.2.168

ip.dst == 192.168.2.188

---
FileZilla Client - https://drive.google.com/drive/u/0/folders/1Ib7IxB0ieO7I5ABSLFRWYQ8uCLuM-3Wt

- Hit yes on everything and install

- To connect to the FTP server, explicitly use the following instructions

File \> Site Manager \> New Site \> Enter Creds, IP, and make Encryption FTP insecure

---