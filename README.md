# khoi-w

Source for my writeups site: protocol baselines, labs (attack, investigation and detection), and lessons.

Live at https://randomuser1298439.github.io/khoi-w/

## Adding a baseline page

Baseline protocol pages live in `content/baseline/<protocol>/index.md` with an `images/` folder, and use `port: "22/tcp"` in the header.

## Adding a lab

Every lab is one page per technique, nested as platform, then ATT&CK tactic, under `content/labs/` (for example `os/windows/credential-access/` or `cloud/aws/persistence/`). Drop a folder in the right place and the Labs pages, counts, the home page's "Labs by tactic" table and the "Latest labs" list update on their own:

```
content/labs/cloud/aws/persistence/creating-access-keys/
├── index.md
└── images/
    └── console.webp
```

```
---
title: "IAM: Creating Access Keys"
date: 2026-12-14
weight: 2
summary: "One line on what the lab shows."
---

## Red Team
## Blue Team
## Detection
```

Commit to `main` and the site rebuilds and redeploys on its own in about a minute.

- `date` drives the home page's "Latest labs" list (newest first).
- `weight` sets the order inside its folder.
- A new folder level needs an `_index.md` with a `title` and `weight`. Tactic folders use ATT&CK order as their weight (Reconnaissance 1, Initial Access 3, Execution 4, Persistence 5, Privilege Escalation 6, Stealth 7, Defense Impairment 8, Credential Access 9, Discovery 10, Lateral Movement 11, Collection 12, Command and Control 13, Exfiltration 14, Impact 15) so they sort in attack order.
- A lab that runs through several tactics (a full compromise and its investigation) goes in that platform's `full-labs/` folder (weight 16) instead of a single tactic, for example `cloud/aws/full-labs/aws-comp-1/`.
