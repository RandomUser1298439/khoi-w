---
title: "Active Directory Lesson 1: Fundamentals"
weight: 1
---

| **Machine** | **Username**  | **Password**  |
|-------------|---------------|---------------|
| Client      | Administrator | P@ssword123!? |
| Server      | Administrator | Password1     |

## **Stand up the Domain**

1.  Assign the server the Active Directory Domain Services role

    1.  Server Manager \> Add Roles and Features ![screenshot](images/image5.png)

    2.  Role-based or feature-based installation \> Next

    3.  Select a server from the server pool \> Next

    4.  Select Active Directory Domain Services \> Next

![screenshot](images/image2.png)

5.  Next

6.  Next

7.  Install

![screenshot](images/image4.png)

2.  Once the server has the role, promote the domain controller to primary domain controller

    1.  Flag with yellow triangle \> Promote this server to a domain controller

![screenshot](images/image3.png)

3.  Add a new forest \> yourdomain.local \> enter DSRM password (not important for this lab) \> Next through the remaining pages \> Install (the server reboots automatically)

## **2. Create new groups and users**

1.  Windows Search \> Active Directory Users and Computers

2.  Create new Organizational Unit

    1.  Right click your domain

    2.  New

    3.  Organizational Unit

3.  Create new Groups

    1.  Right Click new OU \> 2 new groups

4.  Create new Users

    1.  Right click new OU \> 2 new users

    2.  Add one user to one of the groups you created above

    3.  On the other account turn off kerberos pre authentication

    4.  Right click user \> Properties \> Account \> Scroll down to bottom \> check “do not require Kerberos preauthentication”

    5.  Apply and OK

## **3. Join the workstation to the domain**

1.  Identify server IP address

2.  Set server IP address as DNS server in IPv4 settings

    1.  Control Panel \> Network and Internet \> Network and Sharing Center \> Change Adapter Settings \> Right click ethernet0 \> Internet Protocol Version 4 \> properties \> use the following DNS Server Address

3.  Access work or School Account \> Join this device to local Active Directory

4.  Input Administrator user account

5.  Input Administrator password

6.  Reboot device

## **4. Allowing RDP**

1.  On the device you would like to connect to, login as Domain Admin

2.  Windows search bar \> Remote Desktop Settings

3.  User accounts \> Select users that can remotely access this PC

4.  Press Add

5.  Enter the object names to select

6.  Select one of your groups you created

## **5. Utilize new credentials** 

1.  Login to newly domain joined workstation using new domain credentials you created

## **6. Setting up the Attack Surface - Service Accounts**

Create your service account within powershell!!

1.  Click on the Windows icon on the bottom left of the screen

> ![screenshot](images/image1.png)

2.  Type in powershell then right click and “Run as Admin”

> ![screenshot](images/image6.png)

3.  Copy and paste the below information into your notepad - Don’t edit here please

New-ADUser -Name "svc_sql" \`

-SamAccountName "svc_sql" \`

-UserPrincipalName "svc_sql@test.local" \`

-AccountPassword (ConvertTo-SecureString "Summer2024!" -AsPlainText -Force) \`

-Enabled \$true \`

-PasswordNeverExpires \$true \`

-Path "OU=placencio,DC=test,DC=local"

Add-ADGroupMember -Identity "YOUR_GROUP_HERE" -Members svc-sql

Reference part 2.3.a

setspn -S MSSQLSvc/sql01.test.local:1433 svc_sql

NOTE:

If at anytime you need to restart the building of the svc account you can run the cmd below in powershell

Remove-ADUser -Identity "the-svc-account-you-made"
