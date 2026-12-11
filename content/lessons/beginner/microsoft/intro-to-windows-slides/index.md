---
title: "Intro to Windows: Slides"
weight: 4
---

## Slide 1

01 // SECTION

Intro to Windows

Navigate Windows like a defender: identify the system, inspect accounts, processes, and services, and read the logs that prove what happened.

Northeast Lakeview College / 2026 / Fall

## Slide 2

LAB 01 // OVERVIEW

What we're covering today

Northeast Lakeview College / 2026 / Fall

Your toolkit

Command Prompt, PowerShell, and Event Viewer.

Identify the system

Find the machine name, your user, and network settings.

Accounts and groups

See who exists on a machine and who holds admin rights.

Logs as evidence

Use Event ID 4624 to see who logged on and how.

Processes & services

Tell short-lived programs apart from background services.

Local vs. domain

Compare a machine-only account with a domain account.

## Slide 3

LAB 01 // TOOLKIT

Three tools do most of today's work

Northeast Lakeview College / 2026 / Fall

Command Prompt

The classic Windows shell. Short commands like hostname and ipconfig answer quick questions about the system.

PowerShell

A newer shell that works with structured objects instead of plain text. Most admin and security scripting happens here.

Event Viewer

The built-in log reader. Windows records logons, service changes, and errors here, each tagged with an Event ID.

Open any of them by typing its name into the Windows search bar.

## Slide 4

LAB 01 // IDENTIFY

Three commands tell you where you are

Northeast Lakeview College / 2026 / Fall

hostname: the computer's name on the network.

whoami: the account you're running as, shown as DOMAIN\user or COMPUTER\user.

ipconfig: your IP address, subnet mask, gateway, and DNS. Add /all for full detail.

Investigators run these first so every finding is tied to a host and a user.

C:\> hostname

EC2AMAZ-LAB01

C:\> whoami

ec2amaz-lab01\administrator

C:\> ipconfig

IPv4 Address  : 10.0.1.25

Default Gateway: 10.0.1.1

Example output; your values will differ.

## Slide 5

LAB 01 // FILES

Files: > overwrites, >> appends

Northeast Lakeview College / 2026 / Fall

C:\> cd /d "%USERPROFILE%"

> mkdir TestFolder

> cd TestFolder

> echo Hello World > TestFile.txt

> echo Second line >> TestFile.txt

> type TestFile.txt

Hello World

Second line

cd moves between folders and mkdir creates one.

echo writes text. With > it creates the file or replaces everything in it.

With >> it adds a line to the end and keeps what's there.

type prints a file and dir lists a folder, so you can check your work.

## Slide 6

LAB 01 // ACCOUNTS

Groups decide who holds admin rights

Northeast Lakeview College / 2026 / Fall

Users are individual accounts. Groups bundle permissions so access is granted once per group.

Anyone in the local Administrators group can change anything on that machine.

Attackers add accounts to this group to keep access, so defenders check it early.

C:\> net user

C:\> net localgroup

C:\> net localgroup Administrators

Domain-joined machines only:

C:\> net group "Domain Admins" /domain

## Slide 7

LAB 01 // EVIDENCE

Event ID 4624 records every logon

Northeast Lakeview College / 2026 / Fall

Windows writes an event to the Security log each time an account logs on successfully. Four fields tell most of the story:

You're connecting over Remote Desktop today. Look for your own logon with type 10.

## Slide 8

LAB 01 // PROCESSES

Every service runs as a process

Northeast Lakeview College / 2026 / Fall

Process

A running program with its own process ID (PID). It starts when you or another program launch it and ends when it closes.

Example: notepad.exe

Service

A background program registered under HKLM\SYSTEM\CurrentControlSet\Services. It starts on its own, often at boot, under a set account.

Example: Microsoft Defender

In the lab: find Notepad's PID in Task Manager, then confirm it matches the PID from tasklist.

## Slide 9

LAB 01 // AUTHENTICATION

Domain accounts work across machines

Northeast Lakeview College / 2026 / Fall

Local account

Administrator

Exists only on this one machine. It can't sign in to any other computer.

Domain account

NLC.local\user1

Lives on the domain controller. One username and password work on any domain machine you're allowed to use.

One stolen domain password can open many machines, which is why attackers target them.

## Slide 10

Let's get hands-on

Connect to your lab VM over Remote Desktop and open Command Prompt.

Northeast Lakeview College / 2026 / Fall
