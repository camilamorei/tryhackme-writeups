# AD: BadSuccessor

## Overview

This repository documents my study of the **AD: BadSuccessor** room on [TryHackMe](https://tryhackme.com/).

The room explores the BadSuccessor privilege escalation vulnerability in Microsoft Active Directory, which abuses Delegated Managed Service Accounts (dMSA) to obtain elevated privileges within a domain.

The vulnerability was discovered by Yuval Gordon from Akamai and is associated with **CVE-2025-53779**.

## Learning Objectives

- Understand Active Directory and its authentication mechanisms.
- Learn about Managed Service Accounts (MSA) and Delegated Managed Service Accounts (dMSA).
- Understand the BadSuccessor privilege escalation technique.
- Perform Active Directory reconnaissance.
- Explore exploitation techniques using Windows and Linux.
- Learn about mitigation strategies.

## Topics Covered

### 1. Active Directory

Active Directory is Microsoft's directory service used to manage users, computers, authentication, permissions, and resources in a Windows domain.

### 2. Managed Service Accounts

**MSA (Managed Service Account)** is an account designed to provide automated password management for services.

**dMSA (Delegated Managed Service Account)** is a newer type of managed service account introduced in Windows Server 2025. It supports service account migration and delegation mechanisms.

### 3. BadSuccessor

BadSuccessor is a privilege escalation technique that abuses dMSA migration mechanisms.

Under vulnerable conditions, an attacker with sufficient permissions to control a dMSA object can manipulate its relationship with another account and potentially inherit that account's privileges.

### 4. Reconnaissance

The reconnaissance phase involves identifying:

- Domain users and groups.
- Organizational Units (OUs).
- dMSA objects.
- Delegated permissions.
- Potential privilege escalation paths.

### 5. Exploitation

The room demonstrates exploitation in two environments:

- Windows
- Linux

### 6. Mitigation

Mitigation involves applying Microsoft's security updates, reviewing delegated permissions, restricting control over dMSA objects, and monitoring suspicious account migration activity.

## Tools and Technologies

- Active Directory
- Windows Server 2025
- PowerShell
- Linux
- Impacket
- bloodyAD
- Kerberos

## Key Concepts

| Concept | Description |
|---|---|
| AD | Active Directory |
| MSA | Managed Service Account |
| dMSA | Delegated Managed Service Account |
| OU | Organizational Unit |
| ACL | Access Control List |
| KDC | Key Distribution Center |
| TGT | Ticket Granting Ticket |
| TGS | Ticket Granting Service |
| PAC | Privilege Attribute Certificate |

## References

- [TryHackMe – AD: BadSuccessor](https://tryhackme.com/)
- [Akamai – BadSuccessor: Abusing dMSA to Escalate Privileges in Active Directory](https://www.akamai.com/blog/security-research/abusing-dmsa-for-privilege-escalation-in-active-directory)
- [Microsoft Security Response Center](https://msrc.microsoft.com/)
- [CVE-2025-53779](https://nvd.nist.gov/vuln/detail/CVE-2025-53779)

## Disclaimer

This repository is intended for educational purposes and authorized cybersecurity labs only.

All practical exercises were performed in a controlled environment provided by TryHackMe.

---

**Platform:** TryHackMe  
**Room:** AD: BadSuccessor  
**Category:** Active Directory / Privilege Escalation  
**Focus:** Windows Domain Security
