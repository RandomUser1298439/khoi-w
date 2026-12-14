---
title: "IAM: Creating Access Keys"
date: 2026-12-14
weight: 2
---

## Red Team

![Access keys on Pentest_User: Create access key](images/access-keys-list.webp)

![Retrieve access keys: the secret access key is shown only once](images/retrieve-access-keys.webp)

## Blue Team

![CreateAccessKey AwsApiCall in CloudTrail, Pentest_User](images/cloudtrail-createaccesskey.webp)

## Detection

```
event.action : "CreateAccessKey"
```

![Custom query rule](images/custom-query-rule.webp)

![Alerts: AWS Access Keys Created](images/alerts-access-keys-created.webp)
