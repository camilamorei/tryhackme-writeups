# Net Sec Challenge — TryHackMe

## Overview

**Platform:** TryHackMe
**Room:** Net Sec Challenge
**Path:** Jr Pentester Challenges
**Category:** Network Security
**Estimated Time:** 60 minutes

Net Sec Challenge is a practical assessment designed to test the skills acquired throughout the Network Security module.

The challenge focuses on network scanning, service enumeration, banner grabbing, FTP authentication, and identifying exposed information using Nmap, Telnet, and Hydra.

## Learning Objectives

- Perform comprehensive TCP port scanning.
- Identify running services and their versions.
- Understand banner grabbing.
- Enumerate HTTP, SSH, and FTP services.
- Identify exposed information in service banners.
- Perform FTP brute-force authentication testing.
- Retrieve information from FTP accounts.
- Use Nmap scan techniques to identify network behavior.

## Tasks and Answers

### Task 1 — Introduction

**Question:** Launch the AttackBox and the target VM.

```text id="b4v2q1"
No answer needed
```

### Task 2 — Challenge Questions

**Question 1:** What is the highest port number being open less than 10,000?

```text id="f8y3k2"
8081
```

**Question 2:** There is an open port outside the common 1000 ports; it is above 10,000. What is it?

```text id="m5x9c7"
10121
```

**Question 3:** How many TCP ports are open?

```text id="q2w6e4"
7
```

**Question 4:** What is the flag hidden in the HTTP server header?

```text id="r7t3y8"
THM{MySpecialServer007}
```

**Question 5:** What is the flag hidden in the SSH server header?

```text id="u9i4o5"
THM{946219583339}
```

**Question 6:** What is the version of the FTP server?

```text id="a1s6d3"
vsftpd 3.0.5
```

**Question 7:** What is the flag hidden in one of the FTP server accounts?

```text id="g4h8j2"
THM{QUINN_IS_BACK007}
```

**Question 8:** What is the flag hidden in the web challenge?

```text id="k5l2z9"
THM{NMAP_CHAMPION001}
```

### Task 3 — Summary

```text id="c8v3b1"
No answer needed
```

## Enumeration and Commands

### 1. Full TCP Port Scan

To identify all open TCP ports:

```bash id="p3n7m2"
nmap -p- TARGET_IP
```

### 2. Service and Version Detection

After identifying the open ports, enumerate their services:

```bash id="x6c4v8"
nmap -sV -sC -p- TARGET_IP
```

### 3. HTTP Banner Grabbing

Connect to the HTTP service using Telnet:

```bash id="z2a9s5"
telnet TARGET_IP 80
```

Then send an HTTP request:

```http
GET / HTTP/1.1
Host: TARGET_IP

```

Inspect the response headers for exposed information.

### 4. SSH Banner Grabbing

Connect to the SSH service:

```bash id="d7f1g4"
telnet TARGET_IP 22
```

Inspect the server banner for additional information.

### 5. FTP Enumeration

Identify the FTP server version:

```bash id="h3j8k6"
nmap -sV -p 10121 TARGET_IP
```

### 6. FTP Brute Force

Hydra can be used to test FTP credentials:

```bash id="n5m2q9"
hydra -L users.txt -P passwords.txt ftp://TARGET_IP:10121
```

After discovering valid credentials, connect to the FTP service:

```bash id="w4e7r1"
ftp TARGET_IP 10121
```

Enumerate accessible files and directories to locate the flag.

### 7. Nmap Challenge

The web challenge is hosted on port 8081.

Access it through:

```text id="v8b3c2"
http://TARGET_IP:8081
```

The challenge involves understanding Nmap scan techniques, including Null Scans:

```bash id="j6k9l4"
nmap -sN TARGET_IP
```

## Answers Summary

| # | Answer |
|---|---|
| 1 | `8081` |
| 2 | `10121` |
| 3 | `7` |
| 4 | `THM{MySpecialServer007}` |
| 5 | `THM{946219583339}` |
| 6 | `vsftpd 3.0.5` |
| 7 | `THM{QUINN_IS_BACK007}` |
| 8 | `THM{NMAP_CHAMPION001}` |

## Key Concepts and Tools

| Tool / Concept | Purpose |
|---|---|
| Nmap | Network discovery and port scanning |
| TCP | Reliable transport protocol |
| Service Enumeration | Identifying running services |
| Banner Grabbing | Extracting information from service responses |
| Telnet | Manual connection to network services |
| Hydra | Automated authentication testing |
| FTP | File transfer and account enumeration |
| Null Scan | TCP scanning technique using packets without flags |

## Security Lessons

- Avoid exposing unnecessary services to external networks.
- Keep service software updated.
- Do not expose sensitive information through service banners.
- Disable anonymous or unnecessary FTP access.
- Use strong passwords and account lockout policies.
- Monitor authentication attempts.
- Restrict access to administrative services.

## Disclaimer

This write-up is intended for educational purposes and documents the concepts and answers covered in the TryHackMe room.

All scanning and testing activities should only be performed against systems for which explicit authorization has been granted.

## Room Link

https://tryhackme.com/room/netsecchallenge
