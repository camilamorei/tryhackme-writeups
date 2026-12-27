# Dead Drop — TryHackMe

## Overview

**Room:** Dead Drop
**Platform:** TryHackMe
**Path:** Jr Pentester Challenges
**Category:** Active Directory / Network Pentesting
**Difficulty:** Not specified
**Estimated Time:** 90 minutes

Dead Drop is a penetration testing challenge focused on compromising an exposed web application, pivoting into an internal corporate network, and exploiting Active Directory permissions to compromise a Domain Controller.

The objective is to follow a chain of vulnerabilities and misconfigurations, starting from the DMZ and eventually obtaining Domain Administrator access.

## Learning Objectives

- Enumerate exposed web services.
- Identify and exploit SQL Injection vulnerabilities.
- Exploit Remote Code Execution in a web application.
- Recover credentials and access a server through SSH.
- Analyze mobile application files for exposed credentials.
- Pivot into an internal network.
- Enumerate Active Directory.
- Identify and abuse insecure AD permissions.
- Escalate privileges to Domain Administrator.

## Tasks and Answers

### Task 1 — Introduction

**Question:** I have successfully started the network instance.

```text
No answer needed
```

### Task 2 — Dead Drop

**Question 1:** What password grants you SSH access to the web server?

```text
dropsofjupiter
```

**Question 2:** What credentials does the company's internal mobile application contain?

```text
j.harris:DropsOfJupiter2026!
```

**Question 3:** What Active Directory permission does your domain account hold that can be abused for privilege escalation?

```text
AddMember
```

**Question 4:** What is the name of the group you target to escalate to Domain Admin?

```text
ITSupport-Admins
```

**Question 5:** What is the flag on the Domain Controller?

```text
THM{d34d_dr0p_d0m41n_pwn3d}
```

## Network Information

| Machine | IP Address | Role |
|---|---|---|
| DeadDrop-WEB | `192.168.11.200` | DMZ Web Server |
| DEADDROP-DC | `192.168.11.100` | Domain Controller |
| DEADDROP-WRK | `192.168.11.51` | Windows Workstation |

**Internal Network:** `192.168.11.0/24`

## Exploitation Chain

### 1. Web Application Enumeration

The initial attack surface is the externally accessible file-sharing application.

The enumeration process identifies weaknesses in the authentication and application functionality.

### 2. SQL Injection

A SQL Injection vulnerability allows authentication controls to be bypassed and provides an initial foothold into the application.

### 3. Remote Code Execution

The application's file preview functionality exposes a Remote Code Execution vulnerability through its handling of uploaded files.

This allows further access to the web server.

### 4. SSH Access

Credentials are recovered from a backup file, allowing SSH access to the web server.

### 5. Credential Discovery

Analysis of the company's internal mobile application reveals credentials that can be used to access the corporate environment.

### 6. Network Pivoting

The compromised DMZ server provides a route into the internal network.

The internal machines must be enumerated through the compromised host because the corporate LAN is not directly accessible.

### 7. Active Directory Enumeration

Active Directory enumeration reveals an account with the `AddMember` permission.

This permission can be abused to modify group membership.

### 8. Privilege Escalation

By adding the compromised account to the `ITSupport-Admins` group, the attacker can escalate privileges and obtain Domain Administrator access.

### 9. Domain Controller Compromise

After obtaining the necessary privileges, the final objective is to access the Administrator's desktop on the Domain Controller and retrieve the flag.

## Key Concepts and Tools

- **SQL Injection:** Manipulating database queries through user-controlled input.
- **Remote Code Execution (RCE):** Executing commands on a remote server.
- **SSH:** Secure remote access to Linux systems.
- **Network Pivoting:** Using a compromised machine to reach otherwise inaccessible network segments.
- **Active Directory:** Microsoft's centralized identity and access management service.
- **AddMember:** An Active Directory permission that allows adding members to a group.
- **Privilege Escalation:** Obtaining permissions beyond the initial account's privileges.
- **Domain Controller:** A server responsible for authenticating and managing domain resources.

## Disclaimer

This write-up is intended for educational purposes and documents the techniques and answers covered in the TryHackMe room.

All exploitation and penetration testing activities should only be performed in authorized environments.

## Room Link

https://tryhackme.com/room/dead-drop
