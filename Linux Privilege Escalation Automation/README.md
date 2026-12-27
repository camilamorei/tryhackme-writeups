# Linux Privilege Escalation: Automation

## Overview

This room explores automated Linux privilege escalation enumeration, public exploits, and unprivileged process monitoring using tools such as LinPEAS and pspy.

## Learning Objectives

- Use automated tools to enumerate Linux privilege escalation vectors.
- Understand how public exploits can be used to escalate privileges.
- Monitor processes without root privileges using pspy.
- Identify and exploit misconfigurations in Linux systems.

## Tasks and Answers

### Task 1 — Introduction

No answer needed.

### Task 2 — Automated Enumeration Tools

**Q1. What CVE is listed as the first Possible Exploit the target is vulnerable to?**

```text
CVE-2025-32463
```

### Task 3 — Privilege Escalation: Public Exploits

**Q1. What is the content of `/root/flag.txt`?**

```text
THM{splo1ts-r-public}
```

### Task 4 — pspy: Unprivileged Process Monitoring

**Q1. What is the full path of the script vulnerable to privilege escalation?**

```text
/var/local/syslog-backup.sh
```

**Q2. What is the flag in `/root/flag.txt`?**

```text
THM{getting-root-with-pspy}
```

### Task 5 — Challenge

**Q1. What are the contents of `/home/frank/flag.txt`?**

```text
THM{Frank_Pwned_Privesc}
```

**Q2. What are the contents of `/root/flag.txt`?**

```text
THM{Priv_Ch@l_D0ne}
```

### Task 6 — Conclusion

No answer needed.

## Key Concepts and Tools

| Tool / Concept | Purpose |
|---|---|
| LinPEAS | Automates Linux privilege escalation enumeration. |
| pspy | Monitors processes without requiring root privileges. |
| Public Exploits | Exploits publicly documented vulnerabilities. |
| SUID / Permissions | Common Linux privilege escalation vectors. |
| Cron Jobs | Scheduled tasks that may introduce privilege escalation opportunities. |

## Useful Commands

```bash
# Download and execute LinPEAS
./linpeas.sh

# Monitor processes using pspy
./pspy64

# Search for SUID files
find / -perm -4000 -type f 2>/dev/null

# Check scheduled cron jobs
cat /etc/crontab
ls -la /etc/cron.d/

# Check current user and groups
id
```

## Disclaimer

This write-up is for educational purposes and documents exercises performed in the TryHackMe lab environment. Use these techniques only on systems for which you have explicit authorization.

## Room Link

[Linux Privilege Escalation: Automation — TryHackMe](https://tryhackme.com/room/linprivescautomation)
