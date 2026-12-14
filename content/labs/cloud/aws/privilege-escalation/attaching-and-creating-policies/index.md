---
title: "IAM: Attaching and Creating Policies"
date: 2026-12-14
weight: 2
aliases:
  - /labs/cloud/aws/privilege-escalation/attaching-policies/
summary: "Giving a set of permissions to our pentest user."
---

## Red Team

![Policies: Create policy](images/console-policies-create.webp)

![Specify permissions: select a service](images/console-specify-permissions.webp)

![RDS: All RDS actions (rds:*)](images/console-rds-all-actions.webp)

![Resources: All](images/console-resources-all.webp)

![Review and create: Test_Malicious_Policy](images/console-review-and-create.webp)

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

Although a general policy attached is not useful information, policies attached to an account with other heuristic indicators would be a higher fidelity route. In this case we will opt for the basic addition.

```
event.action: "CreatePolicy"
```

![Custom query rule: CreatePolicy](images/custom-query-rule-createpolicy.webp)

![About rule: Policy Created in AWS](images/about-rule-createpolicy.webp)

![Alerts: Policy Created in AWS and Policy attached to AWS User](images/alerts-both-rules.webp)
