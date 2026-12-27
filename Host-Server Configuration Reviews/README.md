# Host-Server Configuration Reviews

> TryHackMe Room — Cybersecurity Learning Path

## Overview

This room introduces host-server configuration reviews and their importance in identifying security weaknesses that may lead to privilege escalation.

It explores security baselines, configuration auditing tools, common misconfiguration categories, and structured enumeration methodologies used during penetration testing engagements.

## Learning Objectives

- Understand what a host-server configuration review is.
- Distinguish between vulnerability-based and configuration-based privilege escalation.
- Understand CIS Benchmarks and DISA STIGs.
- Learn about automated compliance auditing tools.
- Identify common host misconfigurations.
- Apply structured enumeration methodologies.
- Understand how to read and interpret CIS Benchmarks.

## Tasks and Answers

### Task 1 — Introduction

No answer needed.

### Task 2 — What Is a Configuration Review

1. `Nay`

### Task 3 — Security Baselines and Frameworks

1. `CAT I`

### Task 4 — Automated Compliance Tooling

1. `Nessus`

### Task 5 — Categories of Misconfiguration

1. `SUID`

### Task 6 — Structured Enumeration Methodology

1. `Situational Awareness`

### Task 7 — Reading a CIS Benchmark

No answer needed.

### Task 8 — Practical

1. `0644`
2. `3`
3. `/opt/admin-tools/logviewer`
4. `8`
5. `0x0`
6. `8`

### Task 9 — Conclusion

No answer needed.

## Key Concepts and Tools

| Concept / Tool | Description |
|---|---|
| Configuration Review | Assessment of system settings to identify security weaknesses. |
| Privilege Escalation | Moving from a lower-privileged account to a higher-privileged account. |
| CIS Benchmarks | Security configuration recommendations published by the Center for Internet Security. |
| DISA STIGs | Security configuration guidelines developed by the Defense Information Systems Agency. |
| Nessus | Vulnerability assessment and security auditing tool. |
| Lynis | Security auditing tool for Linux and Unix-based systems. |
| OpenSCAP | Framework for automated security compliance assessment. |
| SUID | Linux permission bit that allows a program to execute with the file owner's privileges. |
| File Permissions | Rules that determine who can read, write, or execute files. |
| Scheduled Tasks | Automated tasks that execute at specified times or intervals. |
| Credential Storage | Locations where usernames, passwords, and authentication information are stored. |

## Important Linux Commands

### Check User Identity

```bash
whoami
id
```

### Check File Permissions

```bash
ls -la
stat filename
```

### Find SUID Files

```bash
find / -perm -4000 -type f 2>/dev/null
```

### Check Scheduled Tasks

```bash
crontab -l
ls -la /etc/cron*
```

### Check Running Services

```bash
systemctl list-units --type=service
```

## Disclaimer

This write-up was created for educational purposes as part of the TryHackMe training platform.

All security assessments and enumeration activities should only be performed on systems you own or have explicit authorization to test.

## Room Link

[TryHackMe — Host-Server Configuration Reviews](https://tryhackme.com/)
