---
title: "Scanning"
date: 2026-12-11
weight: 1
aliases:
  - /security-operations/scanning-investigation/
  - /detection-engineering/scanning-detection/
---

## Internal and External Scanning Alerts

In this section, I will be covering the general use for SMBv1 and how the technology functions.

To begin this section, lets start with a scanning alert and talk about the what the alert means for us. Often times when working in Security Operations or Incident Response, we may be tasked with investigating alerts in which we are not 100% sure of the detection logic. In this section, we will cover investigating scanning alerts and how you may choose to approach this given your visibility.  To begin with, what is scanning? Scanning can be seen in various scenarios like vulnerability scanning, where a team is trying to identify where their systems are weak. Port scanning to understand what services are being offered on critical infrastructure. IP scanning to map out a network for a network diagram. These are all examples of intended use cases of scanning. On the flip side, adversaries can also utilize these techniques to better understand where a particular network can be exploited.  Let’s dive into an alert generated in my lab, and talk about different ways we can approach this type of alert.

## External Scanning Alert

![newalert](images/newalert.webp)

So now that we have this “external” scanning alert, lets ask ourselves the following:

- What do I do now?

- What is the importance of this alert?

- How can I confirm this is a true positive?

- Do I have to care about this alert?

As you are reading this, you may consider why I even asked these questions. I mean it’s an alert right? It must be worth looking into, it must be important.  Unfortunately nothing could be farther from the truth. As you progress through your career, you will begin to notice there are strong, high fidelity alerts. Alerts that will cause you to sit up in your chair and stop browsing reddit. There are also alerts which have little to no value, and can be described as low fidelity. Many analysts call these alerts “trash”, ever so lovingly.  We will investigate our first trash alert, and speak about the things we would look at to review such an alert.  Why is this alert trash? This alert is trash because the logic of this alert is set to fire whenever an externally facing web server is sent traffic over HTTP, and the user agent contains “Nmap”. There are no other qualifiers for this alert to be generated aside from those two facts. This is a problem because web servers are in nature internet facing. It is designed to be talked to over port 80 and 443. There are any number of devices sitting on the internet constantly scanning for low hanging fruit to exploit and Nmap just happens to be a wonderful free tool anybody can download and use to accomplish that goal. If a device has scanned your device with NMAP 300 times, this alert is designed to pop 300 times quickly showing the analyst the lack of fidelity and value.  To begin with, due to the nature of the scanning alert we will have device A scanning device B. We just need to identify which device is labeled as the culprit here.  Even if we do not know the nature of how the alert is written (which will be the case most times you see an alert for the first time), based on the name of the alert, lets look for any user agents that would have Nmap within the name. You may also be wondering how we would even know of such a field. This is also tribal knowledge that somebody training you would tell you, or something you have labbed out. You can also refer to your SIEMs documentation for different types of available fields.

![capture](images/capture.webp)

In this instance we were able to identify a field named user_agent.original which indicates to us what type of user agent the user has used to talk to our web server over port 80.  Do not focus on remembering the name of the field or the syntax of the query. Each SIEM will have its own way it wants to do the thing, and no interview during my experience has ever asked for specific command line syntax for SIEM queries. It has always been important to talk about what you would look for (the user agent in this case), and why you would do that (the alert fired and I needed a place to start).  In the screenshot above we can see that the Nmap scripting engine within the user agent field, and the source is 192.168.2.136. Keep in mind this is supposed to emulating external traffic, so feel free to make up anything that you would like.

![ip to and from](images/ip-to-and-from.webp)

The next step on our investigation is more closely investigating the activity between the scanning device and web server which explains the filters above. We want all traffic originating from the scanning device, and all traffic where the destination is our web server.  So now that we have identified the trash, what can we gather from it? Please see the blow screenshots.

![http response codes](images/http-response-codes.webp)

![post get](images/post-get.webp)

![port](images/port.webp)

I added these particular screenshots because these are the first things I always look for in terms of investigating HTTP traffic. The two data points of the HTTP response codes, and the request methods, and any other ports targeted on the web server will allow me to quickly identify the most pertinent information to my investigation.  The first two will help me identify if any of the web scanning had more intrusive successful attempts, or if this was all general scanning. For what its worth, even if the response code is an HTTP 40\*, this is still useful information to a threat actor as it is telling them what is or is not available.  Using this, lets look at HTTP 200 response codes that tell the us if a request to the web server was successful. Within the screenshot, this tell us that the scanner was able to successfully request and load the web page of http://192.168.2.211/ which is the root directory.

![success scanning](images/success-scanning.webp)

![root directory](images/root-directory.webp)

![root page web server](images/root-page-web-server.webp)

Screenshots included so that we can see what exactly the scanner saw then it created the GET requests in this group of screenshots.  Based on the successful web scanning attempts within our logs, I am not too concerned with the web scanner being able to reach this page. Keep in mind this is also an external web server so even normal users would be able to generate this traffic, without the Nmap user agent.  At this point in our investigation, we have identified the following:

- The source of the scanning

- Likely the reason the alert fired

- Source IP originates externally

- Successful requests (HTTP response codes 20\*)

Based on this information already, I would proceed to close this alert out. There is also a very strong chance that myself, and other analysts working within the same environment would close this alert out prior to any investigation if we have seen the alert fire too often, or recognize the source IP.  In future lessons, I will be going over more in depth web scanning, but likely framing it more specifically to the types of attacks that are being scanned for due to how much work it takes to create the environments, get screenshots, and elaborate on my mindset and findings.

## Detection

### Scanning Detections

In this section, I will be covering the creation and mindset behind internal and external scanning.

### EXTERNAL SCANNING

In this section we will be covering the implications of external scanning. External scanning in this sense is the scanning of infrastructure from outside of the organization. The IP address will not be an RFC 1918 address.  Based on how my lab is setup, I will not have an IP address that is external, but the concept will remain the same.  Prior to getting into the lesson, I would like to take a brief moment and explain why there is even a difference between detections created for external scanning. This is due to the fact that anybody can talk to the devices we are creating detections for. In this case, traffic such as port scanning, version scanning, directory busting, SQL injections, etc can be performed by anybody who has an internet connection.  Due to this fact, we cannot give the detection itself loose detection logic. We are also seeking to identify odd activity such as SQL injections, but also looking for the success factors along with it. Due to the scope of scanning and reconnaissance techniques, I will be creating a few simple examples, and then further building out additional web application based detections in an advanced deep dive in another section.

### External Scanning Proof of Concept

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
