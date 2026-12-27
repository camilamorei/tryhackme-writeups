# Windows Privilege Escalation

## Overview

This TryHackMe room explores fundamental Windows privilege escalation techniques. It covers credential harvesting, service misconfigurations, dangerous privileges, and vulnerable software.

## Learning Objectives

- Understand Windows privilege escalation fundamentals.
- Identify exposed credentials and passwords.
- Exploit service misconfigurations.
- Abuse dangerous Windows privileges.
- Identify and exploit vulnerable software.

## Tasks and Answers

### Task 1 — Introduction

No answer needed.

### Task 2 — Windows Privilege Escalation

**Q1. Users that can change system configurations are part of which group?**

```text
Administrators
```

**Q2. The SYSTEM account has more privileges than the Administrator user (aye/nay)?**

```text
aye
```

### Task 3 — Harvesting Passwords from Usual Spots

**Q1. What is the password for julia.jones?**

```text
ZuperCkretPa5z
```

**Q2. What is the password of the db_admin user?**

```text
098n0x35skjD3
```

**Q3. Retrieve the flag from mike.katz's desktop.**

```text
THM{WHAT_IS_MY_PASSWORD}
```

**Q4. What is the password for thom.smith?**

```text
CoolPass2021
```

### Task 4 — Other Quick Wins

**Q1. What is the taskusr1 flag?**

```text
THM{TASK_COMPLETED}
```

### Task 5 — Abusing Service Misconfigurations

**Q1. Get the flag on svcusr1's desktop.**

```text
THM{AT_YOUR_SERVICE}
```

**Q2. Get the flag on svcusr2's desktop.**

```text
THM{QUOTES_EVERYWHERE}
```

**Q3. Get the flag on the Administrator's desktop.**

```text
THM{INSECURE_SVC_CONFIG}
```

### Task 6 — Abusing Dangerous Privileges

**Q1. Get the flag on the Administrator's desktop.**

```text
THM{SEFLAGPRIVILEGE}
```

### Task 7 — Abusing Vulnerable Software

**Q1. Get the flag on the Administrator's desktop.**

```text
THM{EZ_DLL_PROXY_4ME}
```

### Task 8 — Tools of the Trade

No answer recorded.

### Task 9 — Conclusion

No answer needed.

## Key Concepts and Tools

| Concept / Tool | Purpose |
|---|---|
| PowerShell History | May contain previously entered credentials. |
| `cmdkey` | Lists and manages stored Windows credentials. |
| `runas` | Runs programs under another user's account. |
| IIS `web.config` | Configuration file that may expose database credentials. |
| Windows Services | Misconfigured services can allow privilege escalation. |
| `sc.exe` | Queries and manages Windows services. |
| `icacls` | Displays and modifies file permissions. |
| `whoami /priv` | Lists privileges assigned to the current user. |
| Registry | May contain saved passwords and insecure configurations. |

## Useful Commands

```cmd
:: Display PowerShell command history
type %userprofile%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt

:: List stored credentials
cmdkey /list

:: Run a command as another user
runas /user:DOMAIN\username cmd.exe

:: Display current user and privileges
whoami
whoami /priv
whoami /groups

:: Query Windows services
sc query
sc qc SERVICE_NAME

:: Search IIS configuration for connection strings
findstr /si connectionString C:\inetpub\wwwroot\*.config

:: Inspect file permissions
icacls C:\Path\To\File

:: Search the registry for password entries
reg query HKCU /f password /t REG_SZ /s
```

## Disclaimer

This write-up is for educational purposes and documents exercises from an intentionally vulnerable TryHackMe lab environment. These techniques should only be used on systems for which you have explicit authorization.

## Room Link

[Windows Privilege Escalation — TryHackMe](https://tryhackme.com/room/windowsprivesc20)
