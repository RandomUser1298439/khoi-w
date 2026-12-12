---
title: "Overpass the Hash Detection"
weight: 5
tactic: "Lateral Movement"
pair: "/security-operations/overpass-the-hash-investigation/"
---

Decided on making the detection based off different source IPs for TGS 4769s where the user is the same.

- More heuristic than pinpoint detection

TGS requested from different source IP addresses by the same user

- Implies valid TGT
- Same user at various hosts which is likely uncommon
- Could be noisey for service or admin accounts where they may logon to various devices at one time
- Doesn't necessarily say this is overpass the hash, the initial krb auth doesn't seem to mention how pre-auth was satisfied.

## Detection Engineering

![threshold rule on 4769 grouped by user.name](images/threshold-rule.webp)

![schedule rule](images/schedule-rule.webp)

Generally I would want something like this to run every hour, but for the sake of the alert firing, im going to settle for 5 minutes.

![alerts fired](images/alerts-fired.webp)

![TGS requests for khoi from multiple source IPs](images/tgs-multiple-source-ips.webp)
