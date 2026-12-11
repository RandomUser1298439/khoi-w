---
title: "FTP: Introduction to FTP"
weight: 1
summary: "A 1.5 hour session: how FTP works, what it looks like in Wireshark, and how a badly scoped FTP server breaks least privilege."
format: "Lesson plan"
---

> **Students will be able to**
>
> 1. Recognize and recall FTP ports, and their differences (review active and passive)
> 2. Gain familiarity with utilizing and accessing FTP servers via FTP client
> 3. Be able to recognize FTP traffic in packet captures
> 4. Identify flaws in current server configuration
> 5. Apply standard cybersecurity approaches of least privilege, and access management based on flawed FTP server configuration
> 6. Produce active recommendations for customer based on current FTP findings

## Introduce the lab (30 mins)

How this will help the students:

- Interview prep (helpdesk, cyber)
- General IT understanding (useful for understanding what you're protecting and why its important)
- Explain lab in steps
  - Give 3 initial users for authentication (anonymous, user, admin) with varying permissions
  - Provide 4th user with relatively low level sound perms but an overly permissive set of abilities to read and write (khoi), finance user

Allow students to play around with the technology as it is setup for them to get a feel for it as a user.

## Introduction (5 mins)

- How many of us know what FTP is and what its used for?
- What are some examples where you had used FTP?

Briefly describe FTP, its ports, common uses, and particular interesting information the reader may find interesting (5 mins).

## Apply cybersecurity concepts

### Network traffic review (15 mins)

- Have students review standard FTP connections utilizing Wireshark
- Have them identify commands sent to FTP servers and what they do

### Least privilege and access control (15 mins)

- Review user access to the servers and apply principles of least privilege and access control to the systems. Do all the users really need scope of access as present?
- Do all the users need to access FTP?

## Recommendations and questions to instructor (20 mins)

- What would they give to a client which has this setup?
- What severity would they place?
- How would they present this information?
