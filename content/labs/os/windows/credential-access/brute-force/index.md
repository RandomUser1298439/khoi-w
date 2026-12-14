---
title: "Brute Force"
date: 2026-12-11
weight: 1
aliases:
  - /security-operations/brute-force-investigation/
  - /detection-engineering/brute-force-detections/
---

## Investigation

In this section, I will be covering the general workflow for brute force investigations.  
  
In this exercise we will be investigating a classic case of brute force activity. Typically in cases like these, there are a few things we need to be concerned of in the beginning, but before that, what is a brute force?  
  
There are a quite a few types, but I wanted to go over Dictionary Attacks, Credential Stuffing, and Credential Spraying.  
  
A dictionary attack is a method of brute forcing where a adversary may opt to target a specific user (this could be an admin account or any account with high levels of access), or this can be directed towards multiple random users known as password spraying. The intent here would be to utilize well known and used passwords such as “Password1” in attempt to authenticate to an account without additional footwork from the adversary.  
  
  
  
  
  
  
  
  
Credential Stuffing takes a list of known usernames and passwords from lists such as previously compromised credentials, or a data breach from an organization. This attack relies on the user reliance of reusing passwords across various platforms in hopes of authenticating to a platform where the user has duplicate credentials.  
  
Credential Spraying takes a large amount of usernames and attempts to authenticate to those accounts with a very common password such as “Fall2025”.  
  
  
  
  
  
  
  
  
  
If you have any web facing authentication portals such as VPNs, web portals, or possible RDP exposed to the internet, you are bound to see authentication requests to those interfaces. This is very likely due to the constant scanning of the internet by individuals looking for easy initial access into any environment. Unless you are a billion dollar corporation or government entity, its very unlikely that cyber attacks such as brute force activity are actively specifically targeting you as an individual as opposed to the technology itself being targeted.  
  
As a brief example, I will show an example of what login attempt to a web server hosted using IIS would look like  
  
  
  
  
Another example of brute force activity can also be seen within a Windows environment as seen below showing failed authentications.  
  
  
  
  
  
  
  
  
  
  
When investigating any types of brute force activity, we need to understand the following

- What is the source of the brute force attack

- What purpose does the source IP address provide?

- Are there multiple sources for the brute force attack?

- What part of your network do these originate from

- What account(s) are associated with this activity?

- Were there any successful logins and from which workstations did they originate?

We will be on immediate hunt to answer the questions above. In order to facilitate understanding of these questions, I went ahead and created a few scenarios with different originating points to illustrate why the questions above are so important.  Getting into the scenario, we will be responding to a brute force alert, and attempt to answer as many questions above as we can.  The alert as fired is below:

![minirock](images/minirock.webp)

![many user common pass](images/many-user-common-pass.webp)

![dictionary attack](images/dictionary-attack.webp)

![many user auth](images/many-user-auth.webp)

![sdasdasdsd](images/sdasdasdsd.webp)

![windows brute](images/windows-brute.webp)

![internal brute force login alert](images/internal-brute-force-login-alert.webp)

In this instance, we are aware the alert has triggered, and have a relative timestamp to being our investigation. Given the timestamp of the activity, lets create a time filter around the timeframe of data we have.

![data](images/data.webp)

In order to properly do an investigation based off of this alert, we need to identify the pertinent information found on Windows operating systems.  In this instance, we will focus on the Windows Event ID of 4625. This is the mechanism in which the alert itself was generated upon.  Within the Windows 4625 Event ID, we can identify a couple key points of information such as the usernames attempting to authenticate, and the IP address associated with this. This information has been provided within the screenshot above.  We can see the source IP address is 192.168.2.136, and the usernames are those such as user2, test, guest, and service. Based on the usernames themselves, these appear to be generically named users. If the users themselves were more specific, this would indicate the adversary has a more targeted set of information against the organization. Give the default / common nature of the usernames, we can assume this is a general username list.  Next, lets identify the source of this authentication request. How would you identify what a device is given you only have access to the data within a SIEM?  A few things we would do here is to identify how common the activity is, and if we have any prior activity within the past 7 days. This will allow us to create a baseline of recent activity so that we may gain additional context to this device.

![ip activity](images/ip-activity.webp)

In this instance, we do not see a high level of commonality between the activity received within the alert, and the data we have in our system relative to the last 7 days. Given this data point, and the types of usernames being attempted, we may assume this is an unexpected set of activity for this environment.  We now need to take additional steps to identifying what this particular IP address is, and if anybody knows of this. Some of the options we have are as follows:

- Reach out to network administrators to identify available information about the specific IP address, or subnet (192.168.2.0/24) in an attempt to see if the device can be identified via network diagram or tribal knowledge.

- Perform a brief host scan against the IP address using open source tools such as nmap.

- Utilize ARP entries from workstations or network appliances to identify a MAC address related to the IP address of 192.168.2.136.

- Review past tickets if any for the IP address.

- Review any type of EDR solution or network device management solution to see if the device sitting at 192.168.2.136 is known.

Once the device is identified, the team needs to identify root point of cause for the brute force activity in order to effectively move to scope and remediate the issue.

## Detection

### Brute Force Detection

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

### Large amount of failed logins followed by a successful login

In this instance, we are looking to identify the same failed logins, but also capture a successful login from the source shortly after.

![brute force to successful login](images/brute-force-to-successful-login.webp)

Based on this detection logic, we are looking for even codes 4624 (successful login), and event code 4625 (failed login) where there are more than 10 failed logins, and a successful login within a 5 minute interval.  Using crackmapexec, I performed a small brute force attack, against a domain joined workstation. Using a custom password list, hundreds of login requests were sent to the workstation. After about 300 attempts, the adversary was able to authenticate to the Administrator account.

![cme](images/cme.webp)

![crackmapexec brute force success](images/crackmapexec-brute-force-success.webp)

Upon crackmapexec execution, the alert we had designed fires within Kibana.

![alert fire](images/alert-fire.webp)

### Large volume of logins from various users

In this case, we will be looking for password spraying across multiple user accounts. This is to detect an adversary trying for valid account access through low hanging fruit such as weak passwords, and common account naming conventions. Blow is the logic for the detection.

![password spray](images/password-spray.webp)

Within the alert logic, we are looking in all logs, for an event code of 4625. Using this data, we are creating a variable called “failures” which counts the amount of failed 4625s. We are also counting the number of usernames, and failures by the user.name field. We are looking to identify the number of failures and usernames based on the username itself.  Lastly, we select the variables we defined earlier in order to identify how many of each should be seen prior to alerting. In this instance, we have 20 or more failed logins, with 5 or more unique usernames detected within 5 minutes.  Below is the command used to trigger the alert, and the effects of it.

![cme 1](images/cme-1.webp)

![password spray alert](images/password-spray-alert.webp)

### Anomalous login traffic from a specific subnet

In this section, we will apply the brute force detection seen previously to sensitive areas of our environment. In my experience, the general brute force detection is often weak, not well tuned, and without direction. This alert is included within various environments because it would be odd not to have it, but rarely are they effective.  In this case, we will look into applying the brute force alert logic to specific systems or subnets. In most cases, we may care more about brute force attempts against certain systems such as domain controllers, or file servers.  Another general use case for these rules are for brute force activity against specific subnets or parts of the network. For example, if we created a brute force detection for activity targeted at the finance department, this information may have more value / be of higher fidelity depending on how often systems should be authenticating to this portion of the network at all.  Lastly, due to the immense amount of VPN compromises seen, we could create a brute force alert where the source IP points back to the VPN subnet or local firewall interface. We will be creating this alert as I have the infrastructure for it, and it will be very similar to the other scenarios above.  To begin with, the code used to detect auth failures of more than 10 within a 1 minute span from the VPN subnet of 192.168.7.0/24 is as follows.

![vpn brute force](images/vpn-brute-force.webp)

Relative to a detection such as this, I do want to first and foremost say an alert like this where authentications are comingh in from outside the network can be extremely noisy if the detection is too broad. In this instance we are only looking for failed auths of 10 or more in a minute where the logins are originating from the internet (VPN solution).  It is very common for scanners to crawl the internet looking for internet facing authentication mechanisms to see if they can get lucky with low hanging fruit.  Although the detection is doing what it is supposed to do, this alert could have an extremely high false positive rate if not modified to identify successful logins shortly after as seen in previous alerts for this section.

![fw bf proof](images/fw-bf-proof.webp)

Note the internal VPN ip address of the calling workstation at 192.168.7.2. This device was assigned an IP address from the VPN DHCP IP address pool. If this was a brute force from the internet, and the firewall was using LDAP to authenticate login requests, we would likely see failed logins from 192.168.7.1 with various usernames.
