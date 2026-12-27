# Windows Jump

## Overview

Windows Jump is a TryHackMe privilege escalation challenge focused on moving from a low-privileged Guest account to SYSTEM on a Windows machine.

The challenge involves identifying misconfigurations, exploring user accounts, and exploiting weaknesses in the system to progressively obtain higher privileges.

## Learning Objectives

- Understand Windows privilege escalation techniques.
- Enumerate local users, groups, and permissions.
- Identify security misconfigurations.
- Perform lateral movement between Windows accounts.
- Escalate privileges from Guest to SYSTEM.

## Challenge Objectives

The required privilege escalation path is:

```text
guest
  |
  v
thmuser
  |
  v
notadmin
  |
  v
svcadmin
  |
  v
SYSTEM
```

## Tasks and Answers

### Task 1 — Challenge

The challenge requires retrieving four flags throughout the privilege escalation process.

| Flag | Objective | Status |
|---|---|---|
| `flag1.txt` | Retrieve the first flag. | Pending |
| `flag2.txt` | Retrieve the second flag. | Pending |
| `flag3.txt` | Retrieve the third flag. | Pending |
| `flag4.txt` | Retrieve the final flag. | Pending |

*Flags intentionally omitted.*

## Methodology

The investigation follows a progressive privilege escalation approach:

1. Enumerate the Windows machine from the Guest account.
2. Identify accessible files, directories, and user information.
3. Investigate credentials and possible ways to access `thmuser`.
4. Continue enumeration and privilege escalation as `notadmin`.
5. Investigate service accounts and misconfigurations to access `svcadmin`.
6. Identify the final privilege escalation path to SYSTEM.
7. Retrieve the four flags.

## Useful Windows Commands

```cmd
:: Identify the current user
whoami

:: Display user information
whoami /all

:: List local users
net user

:: List local groups
net localgroup

:: Display current user's groups
whoami /groups

:: Display current user's privileges
whoami /priv

:: List running processes
tasklist

:: List Windows services
sc query

:: Inspect a specific service
sc qc SERVICE_NAME

:: Search for files
dir /s /b C:\flag*.txt

:: Display network configuration
ipconfig /all
```

## Key Concepts

| Concept | Description |
|---|---|
| Guest Account | A low-privileged Windows account with limited access. |
| Local Users | Accounts configured on the Windows machine. |
| Access Control | Permissions controlling access to files, directories, and resources. |
| Service Misconfiguration | Insecure service settings that may allow privilege escalation. |
| Credential Harvesting | Discovering credentials exposed in files or system configurations. |
| Lateral Movement | Moving between user accounts using available access. |
| SYSTEM | A highly privileged Windows security account. |

## Disclaimer

This write-up documents an educational TryHackMe challenge. All techniques should only be used in authorized lab environments or systems for which permission has been granted.

## Room Link

[Windows Jump — TryHackMe](https://tryhackme.com/room/windowsjump)
