# Active Directory Basics

## Overview

This TryHackMe room introduces Microsoft Active Directory (AD), covering its architecture, authentication methods, domains, forests, trusts, Group Policies, and domain administration.

The challenge involves configuring an Active Directory environment, creating a child domain, joining computers, managing users, and investigating forest trust relationships.

## Learning Objectives

- Understand Windows domains and Active Directory.
- Learn the main components of an AD environment.
- Understand Kerberos and NTLM authentication.
- Explore trees, forests, and domain trusts.
- Create and manage a child domain.
- Manage users and computers in Active Directory.
- Understand and configure Group Policies.
- Investigate foreign forest trusts.

## Tasks and Answers

### Task 1 — Introduction

```text
No answer needed
```

### Task 2 — Windows Domains

**Q1. What is the centralized repository for credentials and account information in a Windows domain?**

```text
Active Directory
```

**Q2. What server provides Active Directory Domain Services?**

```text
Domain Controller
```

### Task 3 — Active Directory

**Q1. Which group has administrative privileges over the domain?**

```text
Domain Admins
```

**Q2. What is the name of the computer account?**

```text
TOM-PC$
```

**Q3. What are the logical containers used to organize objects in Active Directory?**

```text
Organizational Units (OUs)
```

### Task 4 — Authentication Methods

**Q1. What does a client receive after successful Kerberos authentication?**

```text
Ticket Granting Ticket (TGT)
```

**Q2. Is NTLM a ticket-based authentication protocol?**

```text
nay
```

### Task 5 — Trees, Forests and Trusts

**Q1. What is a collection of domains sharing a contiguous namespace called?**

```text
Tree
```

### Task 6 — Creating a New Domain

Child domain creation and domain controller configuration are required.

**Flag 1:**

```text
THM{caf78a39-1e8b-4ec2-8eaf-e38a42590d1b}
```

### Task 7 — Managing Users in AD

**Q1. What is the fourth department in the People OU?**

```text
Marketing
```

**Q2. How many bankers service private clients?**

```text
11
```

### Task 8 — Domain-Joining a Computer

**Flag 2:**

```text
THM{941c5c55-f17a-422f-b7c3-7bb2386f187e}
```

### Task 9 — Managing Computers in AD

**Q1. How many computers ended up in the Workstations OU?**

```text
3
```

### Task 10 — Group Policies

**Q1. What network share is used to distribute Group Policy files?**

```text
SYSVOL
```

**Flag 3:**

```text
THM{2d8fa7ec-c925-425d-bbd3-ba02f03219f5}
```

### Task 11 — Foreign Forest Trust

**Flag 4:**

```text
THM{3ad3060c-429e-42e0-98ca-318b3227c742}
```

**Flag 5:**

```text
THM{2d159874-69b3-4778-b9f9-13b047fa83a2}
```

### Task 12 — Conclusion

```text
No answer needed
```

## Key Concepts

| Concept | Description |
|---|---|
| Active Directory | Microsoft's directory service for managing users, computers, and resources. |
| Domain Controller | Server responsible for authenticating users and managing domain services. |
| Organizational Units | Containers used to organize AD objects. |
| Kerberos | Ticket-based network authentication protocol. |
| NTLM | Windows challenge-response authentication protocol. |
| Domain Tree | Collection of domains sharing a contiguous namespace. |
| Forest | Collection of one or more AD domain trees. |
| Trust Relationship | Allows authentication and resource access across domains or forests. |
| SYSVOL | Shared directory used to distribute Group Policy files and scripts. |
| Group Policy | Centralized configuration and management of Windows environments. |

## Useful Commands

```powershell
# Display domain information
Get-ADDomain

# List domain controllers
Get-ADDomainController -Filter *

# List domain users
Get-ADUser -Filter *

# List domain computers
Get-ADComputer -Filter *

# List organizational units
Get-ADOrganizationalUnit -Filter *

# List domain groups
Get-ADGroup -Filter *

# Display current domain information
systeminfo

# Display current user and domain
whoami
whoami /all

# Display Group Policy information
gpresult /r

# Force Group Policy update
gpupdate /force

# List network shares
net share
```

## Disclaimer

This write-up is for educational purposes and documents exercises performed in the TryHackMe lab environment. Use these techniques only on systems for which you have explicit authorization.

Some flags and configuration results may be specific to the active lab instance. Always verify them against your own environment.

## Room Link

[Active Directory Basics — TryHackMe](https://tryhackme.com/room/winadbasics)
