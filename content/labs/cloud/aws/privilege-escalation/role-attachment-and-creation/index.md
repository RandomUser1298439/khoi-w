---
title: "IAM: Role Attachment and Creation"
date: 2026-12-14
weight: 3
summary: "Creating a role, attaching a policy to it, and granting a user the ability to assume it."
---

## Red Team

![Create role: select trusted entity, AWS service EC2](images/select-trusted-entity.webp)

![Add permissions: AdministratorAccess](images/add-permissions.webp)

![Name, review, and create: Test_Pentest_Role](images/name-review-create.webp)

## Blue Team

![AttachRolePolicy request parameters: AdministratorAccess on Test_Pentest_Role](images/cloudtrail-attachrolepolicy-params.webp)

![Event detail: Test_Pentest_Role](images/event-detail.webp)

![AttachRolePolicy AwsApiCall in CloudTrail](images/cloudtrail-attachrolepolicy.webp)

![UpdateAssumeRolePolicy AwsApiCall in CloudTrail](images/cloudtrail-updateassumerolepolicy.webp)

![UpdateAssumeRolePolicy request parameters: trust policy granting Pentest_User](images/trust-policy-params.webp)

## Detection

```
event.action: "CreateRole"
```

![Custom query rule: CreateRole](images/query-createrole.webp)

```
event.action: "UpdateAssumeRolePolicy"
```

![Custom query rule: UpdateAssumeRolePolicy](images/query-updateassumerolepolicy.webp)

```
event.action: "AttachRolePolicy"
```

![Custom query rule: AttachRolePolicy](images/query-attachrolepolicy.webp)

![Alerts: Role Assume Policy Updated, Role Attached to Policy, and Role Created in AWS](images/alerts-list.webp)
