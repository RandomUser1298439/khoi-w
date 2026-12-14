---
title: "IAM: Attaching Policies"
date: 2026-12-14
weight: 2
summary: "Giving a set of permissions to our pentest user."
---

## Red Team

![Policy attached to entity Pentest_User: AdministratorAccess](images/console-policy-attached.webp)

![Attach as a permissions policy: IAM users](images/console-attach-permissions-policy.webp)

## Blue Team

![AttachUserPolicy AwsApiCall in CloudTrail, Pentest_User](images/kibana-cloudtrail-attachuserpolicy.webp)

Attached to Administrator Access policy

## Detection

```
event.action: "AttachUserPolicy"
```

![Custom query rule](images/custom-query-rule.webp)

![Schedule rule: runs every 5 minutes](images/schedule-rule.webp)

![Alert: Policy attached to AWS User](images/alert-policy-attached.webp)

Although a general policy attached is not useful information, policies attached to an account with other heuristic indicators would be a higher fidelity route. In this case we will opt for the basic addition.
