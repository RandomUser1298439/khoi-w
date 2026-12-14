# khoi-w

Source for my writeups site: protocol baselines, investigations, and detections.

Live at https://randomuser1298439.github.io/khoi-w/

## Adding a writeup

Each writeup is a folder with an `index.md` and an `images/` folder:

```
content/detection-engineering/my-new-detection/
├── index.md
└── images/
    └── alert-fired.png
```

`index.md` starts with a short header, then the writeup in Markdown:

```
---
title: "My New Detection"
weight: 5
tactic: "Lateral Movement"
pair: "/security-operations/my-new-investigation/"
---

Body text here.

![alert fired](images/alert-fired.png)
```

- `weight` sets the order in its section (lower comes first).
- `tactic` and `pair` are only for investigation and detection writeups. `pair` links the two writeups for the same activity, and the home page matrix is built from the investigations that have one.
- Baseline protocol pages use `port: "22/tcp"` instead.

Commit to `main` and the site rebuilds and redeploys on its own in about a minute.

## Adding a lab

Labs are small, one-technique writeups nested by platform under `content/labs/`. Drop a folder in the right place and the Labs pages, counts and the home page's "Latest labs" list update on their own:

```
content/labs/cloud/aws/identity/creating-access-keys/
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

- `date` drives the home page's "Latest labs" list (newest first).
- `weight` sets the order inside its folder.
- A new folder level (for example `content/labs/windows/kerberos/`) needs an `_index.md` with just a `title` and `weight`.
