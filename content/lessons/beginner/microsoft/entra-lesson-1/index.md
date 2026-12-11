---
title: "Entra Lesson 1: Student Lab"
weight: 3
summary: "Create users and groups in Microsoft Entra, learn how sign-in and MFA work, build a Conditional Access Policy, and read the sign-in logs when it blocks you."
format: "Student lab"
---

> **Students will be able to**
>
> 1. Become familiar with Microsoft Entra and its use cases / Present options and functions of the platform
> 2. Provisioning Users and Assigning groups
> 3. Understand how users authenticate to Microsoft Entra, and showcase common configurations seen in corporate environments.
> 4. Understanding why Conditional Access Policies are needed in corporate environments, and how to understand where they are needed.
> 5. Pull logs and understand authentication failures and success

![Learning objectives for the Entra lab](images/image2.png)

## 1. Microsoft Entra and its use cases

Become familiar with Microsoft Entra and its use cases / Present options and functions of the platform.

### 1.1 Entra ID blades and concepts

Explain Entra ID blades and concepts to clarify what will be used within the day to day:

- Mention the most common applets within the program
- Understanding licensing

Users, Groups, Conditional Access in Microsoft Entra.

## 2. Provisioning users and assigning groups

Finance, Marketing (make groups prior).

### 2.1 Create users in specific groups

```text
entra.microsoft.com > Left hand column "Entra ID" dropdown (normally open by default) > Users > New User > Create new user
```

- Generate a principal (the actual username)
- Display name (name that shows up in email, etc)
- Assignments > Add to group > Select Finance

### 2.2 Validate proper group assignment

Use applets to check if the user account was assigned correctly:

```text
entra.microsoft.com > Left hand column "Entra ID" dropdown (normally open by default) > Groups > Select Finance > Validate your user is in there
```

## 3. How users authenticate

Understand how users authenticate to Microsoft Entra, and showcase common configurations seen in corporate environments.

### 3.1 How does authentication work?

A simple authentication flow:

1. You enter your username
   - *Example: student@contoso.com*
2. Entra ID identifies which organization you belong to, *i.e.* everything after the @ symbol.
3. You enter your password
4. Entra ID checks your credentials
5. Entra ID determines whether the username and password are valid.
6. If they're wrong, authentication fails.
7. Additional security may be required
   - Entra ID might require MFA.
   - Example: password + Microsoft Authenticator approval.
8. Authentication succeeds
9. Entra ID now knows, with the *required level of confidence*, who you are or who you are saying you are.

### 3.2 What is required?

At minimum, all that is needed for a user to authenticate will be:

- Username
- Password

But what is standard in corporate environments will be additional parameters to satisfy you are who you say you are like:

- Multi-Factor Authentication
  - Mobile App (Microsoft Authentication App, Google Authenticator App)
  - Yubikey token (hardware token)
- Devices being enrolled into a MDM Program
- Having specific certificates installed on your device
- Connected to a VPN (Virtual Private Network) i.e. Trusted Network

![What is required to sign in: basic authentication vs corporate environments](images/image5.png)

### 3.3 General best practices

Password length, groups, permissions, roles, MFA setup.

- Password length
  - can vary from environment to environment due to audit reasons
  - Some common cases are
    - 12-16 characters
    - Combination of upper and lower case characters
    - Combination of numbers and symbols
    - Use of pass phrases instead of the same password with different numbers/symbols
- Groups/Permissions/Roles
  - Approach the framework of least privileged
  - Only give access to groups when they are needed and regularly audit groups to ensure permissions are not the wild west.
- MFA
  - PRT (Primary Refresh Token)
  - not using sms for 2 factor (easily able to do phreaking. **Phreaking** is the practice of exploring, experimenting with, or illegally manipulating public telephone networks and telecommunication systems)

![Microsoft Entra ID general security best practices](images/image8.png)

## 4. Conditional Access Policies

Understanding why Conditional Access Policies are needed in corporate environments, and how to understand where they are needed.

- 4.1 What is conditional access policy and why do we use it?
- 4.2 Why is it important, why does it matter
- 4.3 How is it implemented (trusted networks, MDM managed/unmanaged, User groups, geo-location)

Conditional Access Policy (CAP) is implemented within the Conditional Access applet within [Entra ID](https://entra.microsoft.com/#view/Microsoft_AAD_ConditionalAccess/ConditionalAccessBlade/~/Overview/menuId//fromNav/Identity).

Within this section, we can see the various options we have to restrict user authentication. In this case, we are stating that if Microsoft has deemed a user account or login to be of high risk, then the user will be forced to perform MFA.

> **Do not edit or delete Finance-CAP or Marketing-CAP.**
>
> Create your own Conditional Access Policy to get a feel for some of the options.

![User risk condition set to High](images/image3.png)

![Grant access with Require multifactor authentication](images/image1.png)

## 5. Fail cases and pulling logs

Now that you have successfully logged into a user account within the Finance group, attempt logging into an account that resides within the Marketing group.

- If the login fails, why did the login fail?

In order to find logs pertinent to your investigation, navigate to the [users](https://entra.microsoft.com/#view/Microsoft_AAD_UsersAndTenants/UserManagementMenuBlade/~/AllUsers/menuId/) tab and select Sign-In logs for the Marketing user you had created.
