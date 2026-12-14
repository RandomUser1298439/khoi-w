---
title: "Initial Access: Malvertising"
date: 2026-12-11
weight: 1
aliases:
  - /security-operations/initial-access-investigation/
  - /detection-engineering/initial-access-detection-malvertising/
---

## Initial Access Malvertising

In this section, I will be covering Malvertising as the source of initial access onto a device / network. Malvertising is the practice of creating legitimate looking advertisements that originate within your web browser upon things such as google searches.  In this investigation, we are going to discern how exactly a powershell script called “freemoney.ps1” had gotten to a users computer. We will begin from the execution of freemoney.ps1, and work our way back. We will also consider any other options and considerations for lateral movement. Although this lab is not geared towards a full domain compromise, we will talk through this a little bit.

To begin with, we can see the execution of freemoney.ps1 relative to our sysmon traffic we are ingesting from workstations within the environment.  Within the powershell logs, we can see the execution of the powershell command responsible for the script download.

![powershell activity](images/powershell-activity.webp)

![connection to php](images/connection-to-php.webp)

## Detection

### Investigating Initial Access - Malvertising

In this section, I will be covering Malvertising as the source of initial access onto a device / network, and the different ways we can detect this type of activity.

First of all, what exactly is malvertising? Malvertising is the use of legitimate advertising services in a malicious manner. This allows an adversary to push legitimate looking advertisements to public eyes, while masquerading as a legitimate advertisement. Here are a few examples of [malvertising as seen from Malwarebytes](https://www.malwarebytes.com/blog/threat-intel/2023/05/malvertising-its-a-jungle-out-there%20).  Within the link above, we can see the advertisements masquerading as Amazon. We can also see the google search of the word “Amazon” which is likely a key word targeted by the adversaries using SEM “Search Engine Marketing”. Search Engine Marketing allows for ads to be placed at the top, and side of [search engine results pages](https://www.optimizely.com/optimization-glossary/search-engine-marketing/). Using the query from the web browser, the search engine marketing algorithm can make use of user input to provide ads that are relative to the search. as seen below from the Malwarebytes research.

![malweare bytes figure](images/malweare-bytes-figure.webp)

Within this example, we can see the sponsored ad masquerading as amazon.com, but when clicked it redirects to a page known for tech support scamming. The amazon.com link in this instance is the display link, but undernear there is a redirect to the final url of akochar.site.  In my own experiment, I had created activity as close to this as I could and executed this within a lab environment. This allowed to me to capture different kinds of network traffic, and endpoint indicators. Using this information, I will be going over possible detections I could create, and how exactly I will be setting up alerting parameters.

For this network and scenario, I have created the following network diagram.

To kick this one off, lets take a look at some of the simulated query traffic from the end user around this time to understand what we can see.                Based on the traffic we do see over Zeek, we are able to identify “GET” requests to a raw IP address at “[attacker IP redacted]” which is highly unusual. Although this is rarely the case in this type of activity, it gives us another detection to create. In most cases, this attack uses various domain redirections eventually ending up on the server hosting the malicious payload. This can be seen within the Malwarebytes article.  Data below is not part of a redirect, but more so connection to what what be the final malicious server in the redirection chain.                Using this train of thought, there are two different kinds of detections I would like to create. First, any connections to raw IP addresses instead of domains would stick out like a sore thumb. I would generally be find with having this as a standalone alert as most internet connection starts with DNS. It would be highly unusual for a user to be typing in IP addresses within the search bar.       This logic seeks to determine where the url.domain field has 4 fields separated by “.” and is between 1 and 3 digits. With a brief test of navigating to the web server using IP address resulted in 3 alerts.       Although not a perfect alert, we could add additional properties to the alert itself in order to make it look for http response code 200s, and correlate this activity with anomalous download file types in the original URL. In this case, I may opt to add a filtering where the system is trying to download the .ps1 file.          Based on this logic alone, I am seeing far less false positives from general alerts where the url.domain was an ip address, but the url.original was a valid link.  Additionally, we could also create the detection in which an internal IP address is reaching out to the internet using CIDR notation, and the username contains powershell.

![network diagram](images/network-diagram.webp)

![free money](images/free-money.webp)

![redirect](images/redirect.webp)

![connection to php](images/connection-to-php.webp)

![domain as ip](images/domain-as-ip.webp)

![alert ip domain](images/alert-ip-domain.webp)

![test](images/test.webp)

![updated logic](images/updated-logic.webp)
