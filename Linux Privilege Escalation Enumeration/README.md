# Linux Privilege Escalation: Enumeration

> TryHackMe Room — Linux Privilege Escalation

## Overview

This room introduces the enumeration process used during Linux privilege escalation assessments.

It focuses on gathering information about a target system, including operating system details, users, groups, network configuration, permissions, and files that may reveal potential privilege escalation vectors.

Enumeration is an essential step in penetration testing because understanding the target environment helps identify security weaknesses and possible paths to higher privileges.

## Learning Objectives

- Understand the importance of enumeration in Linux privilege escalation.
- Identify operating system information.
- Enumerate users, groups, and permissions.
- Discover network interfaces and listening ports.
- Find hidden files and sensitive information.
- Identify potential privilege escalation vectors through manual enumeration.

## Tasks and Answers

### Task 1 — Introduction

No answer needed.

### Task 2 — What Is Enumeration?

No answer needed.

### Task 3 — OS Enumeration

1. `linux-enumeration`
2. `6.8.0-1017-aws`
3. `Ubuntu 24.04.1 LTS`
4. `/root/backup.sh`
5. `4.0.1really4.0.1-0ubuntu0.24.04.3`

### Task 4 — User Enumeration

1. `C.UTF-8`
2. `THM{history-is-not-safe}`
3. `/usr/bin/nmap`
4. `list`

### Task 5 — Network Enumeration

1. `ens5`
2. `53`

### Task 6 — File Enumeration

1. `THM{not-so-hidden}`
2. `THM{found-the-flag}`

### Task 7 — Conclusion

No answer needed.

## Key Concepts and Tools

| Concept / Tool | Description |
|---|---|
| Enumeration | Gathering information about a target system to identify potential weaknesses. |
| Privilege Escalation | Gaining higher permissions than initially granted. |
| Kernel | Core component of the operating system responsible for managing system resources. |
| Hostname | Name assigned to identify a computer on a network. |
| Users and Groups | Linux account structures used to manage access and permissions. |
| sudo | Utility that allows authorized users to execute commands with elevated privileges. |
| AppArmor | Linux security module that restricts application capabilities. |
| Network Enumeration | Identifying interfaces, addresses, services, and listening ports. |
| Hidden Files | Files whose names begin with a dot (`.`) in Linux. |
| Bash History | Stores previously executed shell commands. |

## Important Linux Enumeration Commands

### OS Information

```bash
uname -a
cat /etc/os-release
hostname
```

### User Enumeration

```bash
whoami
id
cat /etc/passwd
cat /etc/group
sudo -l
```

### Environment Variables

```bash
env
echo $LANG
```

### Network Enumeration

```bash
ip a
ip route
ss -tulnp
```

### File Enumeration

```bash
ls -la
find / -type f -name ".*" 2>/dev/null
find / -iname "*tryhackme*" 2>/dev/null
```

### Check Command History

```bash
history
cat ~/.bash_history
```

## Practical Importance in Cybersecurity

Enumeration helps penetration testers understand the target environment before attempting privilege escalation.

Information such as outdated kernels, excessive permissions, exposed credentials, insecure scheduled tasks, and misconfigured services can reveal opportunities for further investigation.

A systematic enumeration process reduces guesswork and makes security assessments more effective.

## Disclaimer

This write-up was created for educational purposes as part of the TryHackMe training platform.

All enumeration and security testing activities should only be performed on systems you own or have explicit authorization to assess.

## Room Link

[TryHackMe — Linux Privilege Escalation: Enumeration](https://tryhackme.com/room/linprivesc)
