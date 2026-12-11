---
title: "Active Directory Lesson 1: Slides"
weight: 2
---

## Slide 1

AD 01 // FUNDAMENTALS

Active Directory

Build a domain, create users and groups, join a workstation, and test who can access a shared resource.

Northeast Lakeview College / 2026 / Fall

## Slide 2

AD 01 // OVERVIEW

What we are covering today

Northeast Lakeview College / 2026 / Fall

Active Directory

Understand the domain, forest, and domain controller.

Users and OUs

Create identities and organize them for administration.

Groups and access

Use security groups for resource and remote access.

Account security

Choose consistent names and grant least privilege.

Authentication

Compare NTLM and Kerberos, then attack weak identities.

## Slide 3

AD 01 // CONCEPTS

What is Active Directory?

Northeast Lakeview College / 2026 / Fall

Directory and identity

AD DS stores users, computers, and groups. Domain controllers provide directory and authentication services. DNS helps clients find them.

A domain groups identities and resources.

Administration and access

A forest contains one or more domains. Administrators use OUs for delegation and Group Policy, and security groups to assign access.

The forest is the main AD security boundary.

Authentication verifies identity. Authorization decides what that identity can do.

## Slide 4

AD 01 // ACCESS

Users, groups, and permissions

Northeast Lakeview College / 2026 / Fall

A user account identifies a person or workload.

A security group collects identities for access assignment.

An ACL lists the access rules for a resource.

An OU organizes administration and policy.

Example access chain

alex.rivera

GG_Training_Students

DL_TrainingShare_Read

Read permission on TrainingShare

OU placement alone does not grant file access.

## Slide 5

AD 01 // ACCOUNT SECURITY

Naming and least privilege

Northeast Lakeview College / 2026 / Fall

Account names

Use one rule, such as alex.rivera. Document duplicate names and name changes. Use a separate admin identity.

Secure accounts

Use unique passwords and managed service accounts where supported. Disable leavers and review stale accounts.

Permission groups

Assign access through groups. Delegate specific OU tasks instead of granting Domain Admins membership.

Use MFA where the sign-in path supports it. Test permitted and denied actions.

## Slide 6

AD 01 // LAB SETUP

The domain and workstation lab

Northeast Lakeview College / 2026 / Fall

DC01 runs Windows Server with AD DS and DNS.

CLIENT01 uses Windows Pro or Enterprise with domain join support.

Use an isolated network and stable DC addressing.

Keep clocks synchronized and record lab values.

Example lab values

Domain: ad.example.test

DC01 / DNS: 192.168.50.10

Server admin / Password1

Client admin / Password123!?

Use the actual network values assigned by your instructor.

## Slide 7

AD 01 // LAB TASKS

Build the domain and the lab

Northeast Lakeview College / 2026 / Fall

Lab sequence

1. Install AD DS

2. Promote to new forest

3. Create OU, users, groups

4. Join the workstation

5. Allow RDP by group

6. Plant attack surface

Promote the server to the first DC. Record the DSRM recovery password.

Create Alex and Jordan; add one to a group.

Disable Kerberos pre-auth on the second user.

Point the client DNS at the DC, then domain-join and reboot.

## Slide 8

AD 01 // REMOTE ACCESS

Allowing RDP by group

Northeast Lakeview College / 2026 / Fall

Domain join authenticates a user to the PC. It does not grant RDP.

RDP is authorized per machine, from the endpoint's own local Remote Desktop Users group.

Add one of your domain groups to that local group; its members can then connect.

Scope access by group, not account by account.

Grant access on the endpoint

GUI path

Remote Desktop Settings >

Select users that can access >

Add > your domain group

PowerShell

Add-LocalGroupMember `

-Group "Remote Desktop Users" `

-Member TEST\RDP_Users

## Slide 9

AD 01 // CHECKPOINTS

Evidence that the lab works

Northeast Lakeview College / 2026 / Fall

Sign in as each domain user and confirm the identity.

Confirm CLIENT01 exists as a computer object in AD.

Alex can read the training file. Jordan initially receives Access denied.

Identity

whoami

Group membership

whoami /groups

DC discovery

nltest /dsgetdc:ad.example.test

## Slide 10

AD 01 // NAMING REFERENCE

A consistent account naming rule

Northeast Lakeview College / 2026 / Fall

These are example conventions. Document your organization’s rule, duplicate-name handling, and account lifecycle.

Keep daily and privileged accounts separate. A naming prefix alone does not protect an account.

## Slide 11

AD 01 // ATTACK SURFACE

Weak identities in the lab

Northeast Lakeview College / 2026 / Fall

AS-REP roasting

Kerberos pre-auth disabled

One account has pre-auth turned off.

The KDC returns an AS-REP to anyone.

Part of it is encrypted with the password.

Crack it offline. No credentials needed.

Kerberoasting

Service account with an SPN

A user account carries an SPN.

Any domain user can request its ticket.

The ticket is encrypted with the password.

A weak service password cracks fast.

Planted on purpose. Defenders hunt 4768 (pre-auth 0) and 4769 (RC4) events.

## Slide 12

Attack lessons for defenders

Protect federation keys and privileged accounts. Correlate federation and cloud logs. Password resets alone may not stop token forgery. Recovery can require rotating signing keys and rebuilding trust.

Northeast Lakeview College / 2026 / Fall
