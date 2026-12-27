# Jump

## Overview

Jump is a TryHackMe Linux privilege escalation challenge focused on exploiting trust relationships and misconfigurations in an internal automation pipeline.

The objective is to move laterally between multiple Linux users, starting from anonymous access and eventually obtaining root privileges.

## Learning Objectives

- Understand Linux privilege escalation techniques.
- Identify misconfigured automation pipelines.
- Exploit trust boundaries between local users.
- Perform lateral movement between Linux accounts.
- Escalate privileges from an unprivileged user to root.

## Challenge Objectives

The required privilege escalation path is:

```text
Anonymous Access
      |
      v
  recon_user
      |
      v
   dev_user
      |
      v
 monitor_user
      |
      v
   ops_user
      |
      v
     root
```

## Tasks and Answers

### Task 1 — Challenge

The challenge requires finding a flag in each user's home directory.

| User | Objective | Status |
|---|---|---|
| `recon_user` | Find the flag in the home directory. | Pending |
| `dev_user` | Find the flag in the home directory. | Pending |
| `monitor_user` | Find the flag in the home directory. | Pending |
| `ops_user` | Find the flag in the home directory. | Pending |
| `root` | Find the flag in the root home directory. | Pending |

*Flags intentionally omitted.*

## Methodology

The investigation follows a progressive privilege escalation approach:

1. Enumerate the initial system and identify accessible resources.
2. Investigate scripts, backups, monitoring jobs, and automation tasks.
3. Identify insecure permissions and trust relationships.
4. Analyze how one user's files or processes may affect another user.
5. Move laterally through the required accounts.
6. Investigate root-level automation and privilege escalation opportunities.

## Useful Linux Commands

```bash
# Identify the current user
whoami
id

# List users
cat /etc/passwd

# Inspect home directories
ls -la /home/

# Find files with unusual permissions
find / -type f -perm -4000 2>/dev/null

# Inspect cron jobs
cat /etc/crontab
ls -la /etc/cron.d/

# Find writable files and directories
find / -writable -type f 2>/dev/null

# Inspect running processes
ps aux

# Inspect scheduled tasks and scripts
find / -type f \( -name "*.sh" -o -name "*.py" \) 2>/dev/null
```

## Key Concepts

| Concept | Description |
|---|---|
| Enumeration | Collecting information about users, files, permissions, and processes. |
| Lateral Movement | Moving between accounts or systems using available access. |
| Trust Boundaries | Security boundaries between users and system components. |
| File Permissions | Linux access controls that determine who can read, write, or execute files. |
| Cron Jobs | Scheduled tasks that may introduce privilege escalation opportunities. |
| Privilege Escalation | Obtaining permissions beyond those initially assigned to a user. |

## Disclaimer

This write-up documents an educational TryHackMe challenge. All techniques should only be used in authorized lab environments or systems for which permission has been granted.

## Room Link

[Jump — TryHackMe](https://tryhackme.com/room/jump)
