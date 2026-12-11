---
title: "FTP"
weight: 7
port: "21/tcp"
---

## Understanding FTP

In this section, I will be covering the general use for FTP and how the technology functions.

In order to initialize FTP communications, FileZilla was downloaded and setup to allow for insecure FTP to be utilized as seen below:

![server1](images/server1.webp)

![client auth](images/client-auth.webp)

![server2](images/server2.webp)

![filezilla server](images/filezilla-server.webp)

Once the server settings are configured, we need to force the client to utilize FTP when connecting to the server.

Now that this is configured, we can identify how FTP functions in order to do things such as authenticate, view directories, and download files.

![initial auth](images/initial-auth.webp)

In this section, we can identify FTP session setup via TCP, the username and password of the authenticating user, and the initial identification of the current directory. This activity was automatic after signing in

After the sign in, I downloaded a file from the FTP server named whoami.txt, and the output below was observerd

![file download](images/file-download.webp)

Within the screenshot we see the following:  Type A - ASCII type transfer

Request: PASV - enter listening mode on defined port

Request: RETR whoami.txt - retrieve the file

Type I - Revert to listening in binary mode - Type Image

MLSD - Machine Listing Directory

If tasked with an investigation of FTP related activity provided the proper visibility and logging is present, this will be a great first step in discerning where to start.  As a brief aside, if you do not have the network data, but are able to locate the FileZilla config files at C:\Users\administrator\AppData\Roaming\FileZilla, you can open the recentservers file and identify servers the client has talked to:  \<Server\>

\<Host\>192.168.2.188\</Host\>

\<Port\>21\</Port\>

\<Protocol\>0\</Protocol\>

\<Type\>0\</Type\>

\<User\>admin\</User\>

\<Logontype\>2\</Logontype\>

\<PasvMode\>MODE_DEFAULT\</PasvMode\>

\<EncodingType\>Auto\</EncodingType\>

\<BypassProxy\>0\</BypassProxy\>  Often times in data exfiltration this file server will have an external IP address, searchable across virus total, cyber threat intelligence, and ASN lookups to determine more information around the IP address in which data was exfiltrated to.
