---
title: "Brute Force Investigation"
weight: 2
tactic: "Credential Access"
pair: "/detection-engineering/brute-force-detections/"
---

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
