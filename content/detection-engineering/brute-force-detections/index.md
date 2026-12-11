---
title: "Brute Force Detections"
weight: 2
tactic: "Credential Access"
pair: "/security-operations/brute-force-investigation/"
---

## Brute Force Detection

In this section, I will be covering the creation of a brute force alert, and the considerations taken into account.

In order to begin creating this brute force detection, we should review the scope, and intent for the alert to get an understanding of what exactly we are creating this for.  Often times this can be a very standard alert among various organizations, but we need to understand the goals of the alert. Based on the reason for its existence, we may tailor this alert. We may be trying to identify the following:

- Large amounts of failed logins from one user from one source

- Large amount of failed logins followed by a successful login

- Large volume of logins from various users

- Anomalous login traffic from a specific subnet

- Externally facing failed authentication attempts  

Based on the criteria, our detection logic will change. In this instance, we will be creating alerts for all of the above starting with a high volume of failed logins for one user from a specific source within Elastic.

![initial easy brute force](images/initial-easy-brute-force.webp)

Within this rule, I have the set the parameter to identify the windows event code 4625. Below this, I have included a threshold of 100 instances of failed logins based on the source IP.

![run frequency](images/run-frequency.webp)

We will create another detection that does something very similar, but will only trigger if the user involved with the brute force logs in successfully after x amount of failed logins.

## Large amount of failed logins followed by a successful login

In this instance, we are looking to identify the same failed logins, but also capture a successful login from the source shortly after.

![brute force to successful login](images/brute-force-to-successful-login.webp)

Based on this detection logic, we are looking for even codes 4624 (successful login), and event code 4625 (failed login) where there are more than 10 failed logins, and a successful login within a 5 minute interval.  Using crackmapexec, I performed a small brute force attack, against a domain joined workstation. Using a custom password list, hundreds of login requests were sent to the workstation. After about 300 attempts, the adversary was able to authenticate to the Administrator account.

![cme](images/cme.webp)

![crackmapexec brute force success](images/crackmapexec-brute-force-success.webp)

Upon crackmapexec execution, the alert we had designed fires within Kibana.

![alert fire](images/alert-fire.webp)

## Large volume of logins from various users

In this case, we will be looking for password spraying across multiple user accounts. This is to detect an adversary trying for valid account access through low hanging fruit such as weak passwords, and common account naming conventions. Blow is the logic for the detection.

![password spray](images/password-spray.webp)

Within the alert logic, we are looking in all logs, for an event code of 4625. Using this data, we are creating a variable called “failures” which counts the amount of failed 4625s. We are also counting the number of usernames, and failures by the user.name field. We are looking to identify the number of failures and usernames based on the username itself.  Lastly, we select the variables we defined earlier in order to identify how many of each should be seen prior to alerting. In this instance, we have 20 or more failed logins, with 5 or more unique usernames detected within 5 minutes.  Below is the command used to trigger the alert, and the effects of it.

![cme 1](images/cme-1.webp)

![password spray alert](images/password-spray-alert.webp)

## Anomalous login traffic from a specific subnet

In this section, we will apply the brute force detection seen previously to sensitive areas of our environment. In my experience, the general brute force detection is often weak, not well tuned, and without direction. This alert is included within various environments because it would be odd not to have it, but rarely are they effective.  In this case, we will look into applying the brute force alert logic to specific systems or subnets. In most cases, we may care more about brute force attempts against certain systems such as domain controllers, or file servers.  Another general use case for these rules are for brute force activity against specific subnets or parts of the network. For example, if we created a brute force detection for activity targeted at the finance department, this information may have more value / be of higher fidelity depending on how often systems should be authenticating to this portion of the network at all.  Lastly, due to the immense amount of VPN compromises seen, we could create a brute force alert where the source IP points back to the VPN subnet or local firewall interface. We will be creating this alert as I have the infrastructure for it, and it will be very similar to the other scenarios above.  To begin with, the code used to detect auth failures of more than 10 within a 1 minute span from the VPN subnet of 192.168.7.0/24 is as follows.

![vpn brute force](images/vpn-brute-force.webp)

Relative to a detection such as this, I do want to first and foremost say an alert like this where authentications are comingh in from outside the network can be extremely noisy if the detection is too broad. In this instance we are only looking for failed auths of 10 or more in a minute where the logins are originating from the internet (VPN solution).  It is very common for scanners to crawl the internet looking for internet facing authentication mechanisms to see if they can get lucky with low hanging fruit.  Although the detection is doing what it is supposed to do, this alert could have an extremely high false positive rate if not modified to identify successful logins shortly after as seen in previous alerts for this section.

![fw bf proof](images/fw-bf-proof.webp)

Note the internal VPN ip address of the calling workstation at 192.168.7.2. This device was assigned an IP address from the VPN DHCP IP address pool. If this was a brute force from the internet, and the firewall was using LDAP to authenticate login requests, we would likely see failed logins from 192.168.7.1 with various usernames.
