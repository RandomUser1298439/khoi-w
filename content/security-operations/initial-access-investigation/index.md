---
title: "Initial Access Investigation"
weight: 3
tactic: "Initial Access"
pair: "/detection-engineering/initial-access-detection-malvertising/"
---

## Initial Access Malvertising

In this section, I will be covering Malvertising as the source of initial access onto a device / network. Malvertising is the practice of creating legitimate looking advertisements that originate within your web browser upon things such as google searches.  In this investigation, we are going to discern how exactly a powershell script called “freemoney.ps1” had gotten to a users computer. We will begin from the execution of freemoney.ps1, and work our way back. We will also consider any other options and considerations for lateral movement. Although this lab is not geared towards a full domain compromise, we will talk through this a little bit.

To begin with, we can see the execution of freemoney.ps1 relative to our sysmon traffic we are ingesting from workstations within the environment.  Within the powershell logs, we can see the execution of the powershell command responsible for the script download.

![powershell activity](images/powershell-activity.webp)

![connection to php](images/connection-to-php.webp)
