# Operation Promotion — TryHackMe

## Overview

**Platform:** TryHackMe
**Room:** Operation Promotion
**Path:** Jr Pentester Challenges
**Difficulty:** Easy
**Operating System:** Linux
**Estimated Time:** 60 minutes

Operation Promotion is a penetration testing challenge involving web application vulnerabilities, credential recovery, SSH access, and Linux privilege escalation.

The objective is to compromise RecruitCorp's public-facing portal, gain access to the underlying Linux machine, and escalate privileges to root.

## Learning Objectives

- Perform network and service enumeration.
- Enumerate SMB and HTTP services.
- Discover hidden web application directories.
- Exploit SQL Injection to bypass authentication.
- Identify IDOR vulnerabilities.
- Exploit OS Command Injection.
- Recover credentials from application configuration files.
- Crack password hashes.
- Obtain SSH access.
- Exploit misconfigured sudo permissions.
- Escalate privileges using GTFOBins.

## Tasks and Answers

### Task 1 — Operation Promotion

**Question 1:** What is the content of user.txt?

```text
THM{bdbee0a91ebcb0b0fafde931223efe09}
```

**Question 2:** What is the content of flag.txt?

```text
THM{d999a1f6319a9c5b48c067dfab314ba2}
```

## Enumeration

### Open Ports

The initial Nmap scan reveals the following services:

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 139 | NetBIOS |
| 445 | SMB |

### Web Enumeration

The web server hosts RecruitCorp's public-facing portal.

The `robots.txt` file reveals a restricted administrative directory:

```text
/admin/
```

Further enumeration identifies an administrative login page and additional application functionality.

## Exploitation Chain

### 1. SQL Injection

The administrative login is vulnerable to SQL Injection, allowing authentication controls to be bypassed.

### 2. IDOR — Insecure Direct Object Reference

The administrative dashboard contains a user lookup functionality.

By modifying the user ID parameter, it is possible to access other users' records and discover information about the `sysmaint` account.

The account notes reveal the location of an internal maintenance endpoint:

```text
/admin/sysmaint-checks/ping.php
```

### 3. OS Command Injection

The maintenance endpoint accepts a host parameter and executes a ping command.

Insufficient input validation allows operating system commands to be injected, resulting in command execution as the `www-data` user.

### 4. Credential Discovery

Enumeration of the web application's configuration files reveals a bcrypt password hash associated with the Linux account `jford`.

The password can be recovered using a targeted wordlist based on information exposed by the website.

**Recovered credentials:**

| Username | Password |
|---|---|
| jford | `spring2026!` |

### 5. SSH Access

The recovered credentials provide SSH access to the target machine:

```bash
ssh jford@TARGET_IP
```

After logging in, the first flag can be retrieved:

```bash
cat user.txt
```

**User flag:**

```text
THM{bdbee0a91ebcb0b0fafde931223efe09}
```

### 6. Linux Privilege Escalation

After obtaining access as `jford`, enumerate sudo permissions:

```bash
sudo -l
```

The output reveals that the user can execute `/usr/bin/find` as root without a password:

```text
(root) NOPASSWD: /usr/bin/find
```

This misconfiguration can be abused to obtain a root shell.

### 7. Root Access

The `find` binary supports command execution through its `-exec` option.

The following command spawns a shell with root privileges:

```bash
sudo find . -exec /bin/sh \; -quit
```

Verify the privileges:

```bash
whoami
```

Expected output:

```text
root
```

Navigate to the root directory and retrieve the final flag:

```bash
cd /root
cat flag.txt
```

**Root flag:**

```text
THM{d999a1f6319a9c5b48c067dfab314ba2}
```

## Attack Path Summary

```text
Nmap Enumeration
       |
       v
SMB and HTTP Enumeration
       |
       v
robots.txt Discovery
       |
       v
Administrative Portal
       |
       v
SQL Injection
       |
       v
Authentication Bypass
       |
       v
IDOR User Enumeration
       |
       v
Command Injection
       |
       v
www-data Shell
       |
       v
Configuration File Enumeration
       |
       v
Bcrypt Hash Recovery
       |
       v
SSH Access as jford
       |
       v
User Flag
       |
       v
sudo -l Enumeration
       |
       v
Misconfigured sudo find
       |
       v
Root Shell
       |
       v
Root Flag
```

## Key Concepts and Tools

| Concept / Tool | Purpose |
|---|---|
| Nmap | Network and service enumeration |
| SMB | Network share enumeration |
| Gobuster | Directory and endpoint discovery |
| SQL Injection | Authentication bypass |
| IDOR | Unauthorized access to other users' records |
| Command Injection | Remote operating system command execution |
| Bcrypt | Password hashing algorithm |
| Hashcat | Password hash recovery |
| Hydra | SSH authentication testing |
| SSH | Remote Linux access |
| sudo | Privilege and permission enumeration |
| GTFOBins | Identifying privilege escalation techniques |

## Security Lessons

- Never trust user-controlled input in SQL queries.
- Enforce proper authorization checks on object references.
- Avoid passing unsanitized input to operating system commands.
- Protect configuration files and password hashes.
- Use strong, unique passwords.
- Apply the principle of least privilege to sudo permissions.
- Regularly audit exposed services and administrative endpoints.

## Disclaimer

This write-up is intended for educational purposes and documents the techniques covered in the TryHackMe room.

All testing and exploitation activities should only be performed in authorized environments.

## Room Link

https://tryhackme.com/room/operationpromotion
