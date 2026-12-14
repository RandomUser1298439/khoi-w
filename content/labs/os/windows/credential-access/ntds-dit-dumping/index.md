---
title: "NTDS.dit Dumping"
date: 2026-12-13
weight: 3
aliases:
  - /security-operations/ntds-dit-dumping-investigation/
  - /detection-engineering/ntds-dit-dumping-detection/
---

By dumping the NTDS.dit file, you gain access to all active directory information, and that includes passwords. The most straightforward method to get a large amount of AD information and credentials.

## Red Team

![ntdsutil IFM creating a full copy of ntds.dit](images/ntdsutil-ifm.webp)

![dumped ntds.dit and registry files in C:\temp\ntds_dump](images/ntds-dump-files.webp)

## Blue Team

![Sysmon process creation for ntdsutil.exe ifm create full](images/kibana-ntdsutil-process.webp)

## Detection

### Detection Engineering

![custom query rule for ntdsutil.exe create](images/custom-query-rule.webp)

![schedule rule](images/schedule-rule.webp)
