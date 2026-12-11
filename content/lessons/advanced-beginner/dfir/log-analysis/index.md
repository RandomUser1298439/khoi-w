---
title: "Log Analysis: Brute Force and PsExec"
weight: 2
summary: "Work two scenarios from Windows event logs, a brute force and an Impacket PsExec intrusion, then hand in a one page report with a forensic timeline."
format: "Investigation lab"
---

> **Introduction to Log Analysis and Detection Engineering**
>
> In this lesson, students will become familiar with general log analysis, and perform real world investigations.
>
> Please utilize google or AI applications to identify your answers where necessary. Include official links from Microsoft Learn.

## Scenario 1: Brute force investigations

1. Where do authentication logs for Windows 10/11 exist?
2. What other logs can be found within this path?
3. What event code is for a successful login?
4. What event code is for a failed login?
5. What account is being brute forced?
6. Was the brute force successful?
7. What are some common things you are looking out for in regards to a brute for attack
8. How would you create a detection for this activity?

## Scenario 2: PsExec investigations

1. What is Impacket?
2. How is Impacket leveraged by threat actors?
3. What are some IOCs associated with Impacket?
4. What account is associated with the activity?
5. What commands did the threat actor run?

## Technical report

You will submit a brief technical write up ideally one page max doesnt have to be insanely verbose, but captures important events. You will also submit a forensic timeline which proves you work and corresponds with your report.

**Items to include**

- Pertinent event codes, paths, and telemetry for your investigation
- Summary of attack timelines for Scenario 1 and 2
- Explanation of attack vectors and what they mean in the context of the provided logs

## Forensic timeline

Track your findings in a google sheet with timestamps, pertinent usernames, devices, and actions from the threat actor you find pertinent to your report and investigation.

**Example entry**

| Timestamp | User | Device | Event | Context | Data Source |
|---|---|---|---|---|---|
| 2026-03-08 21:57:27 | Khoi | DESKTOP-0RCMBV3 | Initiating changes for package Microsoft-Windows-Media-Features-en-US. Current state is Superseded. Target state is Absent. Client id: CbsTask. | software updated | Setup Event Log |
