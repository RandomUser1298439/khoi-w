---
title: "Scanning Detection"
weight: 1
tactic: "Reconnaissance"
pair: "/security-operations/scanning-investigation/"
---

## Scanning Detections

In this section, I will be covering the creation and mindset behind internal and external scanning.

## EXTERNAL SCANNING

In this section we will be covering the implications of external scanning. External scanning in this sense is the scanning of infrastructure from outside of the organization. The IP address will not be an RFC 1918 address.  Based on how my lab is setup, I will not have an IP address that is external, but the concept will remain the same.  Prior to getting into the lesson, I would like to take a brief moment and explain why there is even a difference between detections created for external scanning. This is due to the fact that anybody can talk to the devices we are creating detections for. In this case, traffic such as port scanning, version scanning, directory busting, SQL injections, etc can be performed by anybody who has an internet connection.  Due to this fact, we cannot give the detection itself loose detection logic. We are also seeking to identify odd activity such as SQL injections, but also looking for the success factors along with it. Due to the scope of scanning and reconnaissance techniques, I will be creating a few simple examples, and then further building out additional web application based detections in an advanced deep dive in another section.

## External Scanning Proof of Concept

To begin , lets start with generic scanning of a web server. In this instance, we will be using NMAP to do a brief scan, and then discussing detection methods, and comparing against internal scanning activity.  In our first example, I wanted to perform a basic NMAP scan against port 80 so that we may compare the internal and external scenarios in tandem.

![nmap basic](images/nmap-basic.webp)

Here the detection itself is looking for any instance of the http request denotes that the calling user agent (think of this like a web browser) had the string of nmap. The rule I'm pulling from is actually a Suricata rule from a server I have setup to detect network anomalies. In this instance, Suricata detects that within the HTTP get request, NMAP was identified as the user agent

![nmap alert](images/nmap-alert.webp)

![nmap more info](images/nmap-more-info.webp)

In this screenshot, we can observe the source IP of my scanning device at 192.168.2.136 sending scanning traffic to the web server at 192.168.2.211. Also within this set of data, we can identify the reason for the alert triggering “Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)”.  There is quite a bit of work to be done within the detection engineering space to keep the alerts we make as useful as possible (keep the message as clear as possible), and create detections as accurate as possible (activity should be specific).  Given the context that this alert is “externally” originating, and only being used to detect the existence of the NMAP user agent within web scanning, lets speak about the detection itself and its usefulness.  Based on the context, this detection isn’t exactly specific enough to be useful in an external sense. If this same scan originated from an internal IP address going towards a web server, and the environment can confirm they don’t use NMAP to any degree, this would be a much higher fidelity detection. Why is this the case though?  Externally this is just scanning activity. Although this is true positive for web scanning, this is an internet facing device. Any device on the internet can produce these results. Within the screenshot provided above, we can also see that the GET request for the web server at 192.168.2.211/HNAP1 also received a 404 error code. Meaning it couldn’t find what it was looking for. If we were to create a higher fidelity alert, we may keep the current alert, but add parameters stating that the data must also have an HTTP response code within the 20\* range (event code 200 - 209). Refer to “https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status” for additional information on HTTP response codes.        For an absolute candid opinion, I generally do not care that externally facing device is getting scanned. Whether this scan be from Nessus, Nikto, or NMAP. This is just something that is going to happen on the day to day. Now, depending on what you’re looking for within your external scanning detections, you may actually be very concerned with the results. For example, if this section had been about Local File Inclusion (LFI), regardless of the user agent, if you had seen a GET request to a web facing server, and the parameters looking very close to a legitimate LFI attempt, and the request was successful, this would be very alarming. Again, this is for the future, in a very thorough and likely much longer write up, but here is a quick screenshot.                                 Internally, this would be cause for alarm as previously mentioned. If the current environment is to never use NMAP, and all of a sudden NMAP traffic is picked up on the network, this could indicate a compromised device, and an adversary scanning for additional victims. The fidelity of this alert increase greatly.

![updated rule](images/updated-rule.webp)

![etcpasswd](images/etcpasswd.webp)

![success lfi](images/success-lfi.webp)

![notrealdirectory](images/notrealdirectory.webp)
