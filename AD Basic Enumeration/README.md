# AD: Basic Enumeration

## Overview

This TryHackMe room introduces the fundamentals of Active Directory enumeration in a Windows enterprise environment.

The exercises focus on network mapping, SMB enumeration, domain information gathering, password policies, and password spraying to obtain initial domain credentials.

## Learning Objectives

- Map an Active Directory network.
- Enumerate SMB services and shares.
- Gather information about the domain and its users.
- Identify password policies and account lockout settings.
- Perform password spraying to obtain valid credentials.
- Understand common Active Directory enumeration techniques.

## Tasks and Answers

### Task 1 — Introduction

**Answer:**
- No answer needed.

### Task 2 — Mapping Out the Network

1. Domain name:
   `tryhackme.loc`

2. Domain Controller operating system:
   `Windows Server 2019 Datacenter`

### Task 3 — Network Enumeration With SMB

1. Flag:
   `THM{88_SMB_88}`

### Task 4 — Domain Enumeration

1. Group membership of `rduke`:
   `Domain Users`

2. Full name of `rduke`:
   `Raoul Duke`

3. Username associated with RID `1634`:
   `katie.thomas`

### Task 5 — Password Spraying

1. Minimum password length:
   `7`

2. Account lockout duration:
   `2 minutes`

3. Valid credentials:
   `rduke:Password1!`

### Task 6 — Conclusion

**Answer:**
- No answer needed.

## Key Concepts

- **Network Enumeration:** Discovering hosts, services, and network information.
- **SMB Enumeration:** Identifying shared resources and information exposed through SMB.
- **Domain Enumeration:** Gathering information about Active Directory users, groups, computers, and policies.
- **RID:** Relative Identifier, a value used to identify security principals within a domain.
- **Password Policy:** Rules that define password requirements and account lockout behavior.
- **Password Spraying:** Testing a small number of passwords against multiple accounts to identify valid credentials.

## Common Tools

- Nmap
- enum4linux-ng
- smbclient
- rpcclient
- Kerbrute
- CrackMapExec / NetExec

## Security Recommendations

- Restrict anonymous SMB access.
- Review exposed SMB shares and permissions.
- Enforce strong password policies.
- Monitor failed authentication attempts.
- Implement account lockout policies carefully.
- Disable unnecessary services and protocols.
- Audit Active Directory accounts and group memberships.

## Disclaimer

This write-up is for educational purposes and documents techniques practiced in the TryHackMe lab environment. Perform enumeration and security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — AD: Basic Enumeration](https://tryhackme.com/room/adb basicenumeration)
