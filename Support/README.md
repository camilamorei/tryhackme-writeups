# Support

## Overview

Support is a TryHackMe Premium room focused on web application penetration testing, privilege escalation, and Remote Code Execution (RCE).

The objective is to identify vulnerabilities in the Support Operations Platform, gain administrative access, and execute commands on the target server.

## Objectives

- Enumerate the web application.
- Identify weaknesses in authentication and input validation.
- Gain access to the admin account.
- Exploit command injection to achieve Remote Code Execution.
- Access the target user's files.

## Concepts Covered

- Web application penetration testing
- Authentication weaknesses
- Input validation
- Command injection
- Remote Code Execution (RCE)
- Linux command execution
- Privilege escalation

## Methodology

### 1. Environment Setup

Start the AttackBox or connect through the TryHackMe VPN. Start the target machine and identify its IP address.

### 2. Web Application Enumeration

Inspect the application and identify its available features, endpoints, parameters, and authentication mechanisms.

### 3. Administrative Access

Investigate the application's authentication and access control mechanisms to obtain administrative access.

### 4. Remote Code Execution

Analyze the system operations functionality and investigate whether user-controlled input is passed to operating system commands without proper validation.

Command injection may allow additional commands to execute on the server.

### 5. File Access

After obtaining command execution on the target, investigate the filesystem and locate:

`/home/ubuntu/user.txt`

## Key Takeaways

- User-controlled input must never be passed directly to system commands.
- Authentication and authorization should be properly enforced.
- Applications should use safe APIs instead of constructing shell commands.
- Input validation and least-privilege execution help reduce the impact of command injection.
- Remote Code Execution can expose sensitive files and compromise a server.

## Tools

- Burp Suite
- Linux terminal
- Web browser
- TryHackMe AttackBox

## References

- [TryHackMe: Support](https://tryhackme.com/room/support)
