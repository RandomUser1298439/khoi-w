---
title: "Scheduled Tasks"
date: 2026-12-11
weight: 1
aliases:
  - /security-operations/investigating-scheduled-tasks/
  - /detection-engineering/detecting-scheduled-tasks/
---

## Detection

### Investigating Scheduled Tasks

In this section we will be discussing detecting scheduled task activity within Windows operating systems.

Scheduled tasks are a common way for threat actors to create persistence within an environment. I have also seen this used to perform lateral movement which we will discuss shortly.

Lets begin with scheduled tasks for persistence. This allows a threat actor to run command automatically with minimal work at the command line.
