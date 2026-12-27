# Linux Privilege Escalation: Basics

## Overview

This TryHackMe room introduces fundamental Linux privilege escalation techniques. It focuses on exploiting common system misconfigurations to escalate privileges from a low-privileged user to root.

The room covers six major privilege escalation vectors through practical exercises in separate target machines.

## Learning Objectives

- Understand Linux privilege escalation fundamentals.
- Identify and exploit insecure sudo permissions.
- Exploit SUID binaries.
- Understand PATH hijacking.
- Abuse Linux capabilities.
- Exploit misconfigured cron jobs.
- Understand NFS misconfigurations.

## Tasks and Answers

### Task 1 — Introduction

- `Ready to escalate privileges!`

### Task 2 — Privilege Escalation: Sudo

1. `/usr/bin/nano`
2. `THM{SUDO-pwned-priv-esc}`

### Task 3 — Privilege Escalation: SUID

1. `/usr/bin/vim.basic`
2. `THM{root-by-SUID-vulns}`

### Task 4 — Privilege Escalation: PATH

1. `/opt/path/mywhoami`
2. `whoami`
3. `THM{PATH-and-SUID-leadtoroot}`

### Task 5 — Privilege Escalation: Capabilities

1. `6`
2. `/usr/bin/python3.12`
3. `THM{caps_getting_r00T}`

### Task 6 — Privilege Escalation: Cron Jobs

1. `/etc/cron.d/cleanup`
2. `THM{g0t-r00t-from-cr0n}`

### Task 7 — Privilege Escalation: NFS

1. `/opt/nfs`
2. `THM{exports-r00T-nfs}`

### Task 8 — Conclusion

- `No answer needed`

## Key Concepts and Commands

### 1. Sudo Permissions

Check which commands the current user can execute with elevated privileges.

```bash
sudo -l
```

### 2. SUID Binaries

Find files with the SUID permission bit enabled.

```bash
find / -perm -4000 -type f 2>/dev/null
```

### 3. PATH Hijacking

Inspect the current PATH environment variable.

```bash
echo $PATH
```

PATH hijacking can occur when a privileged program executes commands without specifying their absolute paths and an attacker can influence command resolution.

### 4. Linux Capabilities

List capabilities assigned to executables.

```bash
getcap -r / 2>/dev/null
```

Capabilities provide specific privileges without granting full root access.

### 5. Cron Jobs

Inspect scheduled tasks and cron configuration.

```bash
cat /etc/crontab
ls -la /etc/cron.d/
```

Writable scripts executed by privileged cron jobs can create privilege escalation opportunities.

### 6. NFS

Inspect NFS exports.

```bash
cat /etc/exports
showmount -e TARGET_IP
```

Misconfigured NFS exports, especially those using insecure options, can expose privileged access.

## Important Takeaways

- Misconfigured sudo permissions can allow privilege escalation.
- SUID binaries execute with the privileges of their file owner.
- PATH hijacking abuses insecure command resolution.
- Linux capabilities can grant powerful privileges to specific executables.
- Writable cron scripts can be abused when executed by root.
- NFS misconfigurations can expose sensitive files and privileged access.

## Disclaimer

This write-up is for educational purposes only. All techniques should be performed exclusively in authorized lab environments or systems for which explicit permission has been granted.

## Room Link

[TryHackMe — Linux Privilege Escalation: Basics](https://tryhackme.com/room/linprivbasics)
