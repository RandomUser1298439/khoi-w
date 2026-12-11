---
title: "SMB"
weight: 2
port: "445/tcp"
---

## Basics of SMB

In this section, I will be covering the general information about SMB and how the technology functions.

- Port

- Use Case

- Server Setup

- Proof of Concept

Early iterations of SMB ran on port 139 over NetBIOS. Current versions of SMB run over port 445 using SMB. This allows devices to share resources such as files, folders, and printers.

This can be achieved with two peer devices which have resources shared, and have port 445 open.

Below is an example of a folder which is currently being allowed access via a shared folder. By right clicking the folder of interest, selecting properties, and then navigating to the “Sharing” tab, you can choose to share a resource to particular users and groups.

![permissions for file sharing](images/permissions-for-file-sharing.webp)

After you are ready to connect to the SMB share, you are normally prompted for a user name and password as SMB will validate the account access to the share prior to allowing access.

![creds](images/creds.webp)

Once authenticated, you will see the following in the screenshot below

![smb entire intial auth](images/smb-entire-intial-auth.webp)

Identified within the SMB network traffic are

- TCP 3 way handshake

- Protocol Negotiation

- Session setup (authentication)

- Connection to the share (tree connect)

- Ioctl request for srvsvc file handle

- Talk to srvsvc named pipe for SMB remote procedure call

Lastly, the request for the file can be seen

![smb view file](images/smb-view-file.webp)
