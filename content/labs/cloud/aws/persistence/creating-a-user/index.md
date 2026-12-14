---
title: "IAM: Creating a User"
date: 2026-12-13
weight: 1
aliases:
  - /labs/cloud/aws/identity/creating-a-user/
summary: "Basic user creation via GUI and the corresponding CloudTrail telemetry."
---

## Red Team

![Specify user details: Pentest_User](images/console-user-name.webp)

![Review and create: no permissions or tags attached](images/console-review-and-create.webp)

## Blue Team

![CreateUser AwsApiCall in CloudTrail, user.target.name Pentest_User](images/kibana-cloudtrail-createuser.webp)

## Detection

```
event.action: "CreateUser" and event.dataset : "aws.cloudtrail"
```

![Custom query rule](images/custom-query-rule.webp)

Although a basic user creation is nothing to be alerted on, surrounding evidence such as roles or permissions added to the user account, or a heuristic detection of recently created user accounts and anomalous activity would drive this detection to a higher fidelity and true positive ratio.
