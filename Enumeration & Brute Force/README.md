# Enumeration & Brute Force

## Overview

**Enumeration & Brute Force** is a TryHackMe room focused on identifying weaknesses in web application authentication mechanisms.

The room covers username enumeration, verbose error messages, predictable password reset tokens, HTTP Basic Authentication, and OSINT techniques.

## Learning Objectives

- Understand authentication enumeration.
- Identify valid usernames through verbose error messages.
- Automate username enumeration.
- Exploit predictable password reset tokens.
- Perform brute-force attacks against HTTP Basic Authentication.
- Understand OSINT techniques using Wayback Machine and Google Dorks.

## Tasks and Answers

### Task 1 — Introduction

```text
No answer needed
```

### Task 2 — Authentication Enumeration

**What type of error messages can unintentionally provide attackers with confirmation of valid usernames?**

```text
Verbose Errors
```

### Task 3 — Enumerating Users via Verbose Errors

**What is the valid email address from the list?**

```text
canderson@gmail.com
```

### Task 4 — Exploiting Vulnerable Password Reset Logic

**What is the flag?**

```text
THM{50_pr3d1ct4BL333!!}
```

### Task 5 — Exploiting HTTP Basic Authentication

**1. What is the flag?**

```text
THM{b4$$1C_AuTTHHH}
```

**2. Try using Hydra instead of Burp to brute force the password.**

Example command:

```bash
hydra -l admin -P /usr/share/wordlists/SecLists/Passwords/Common-Credentials/500-worst-passwords.txt enum.thm http-get /labs/basic_auth/
```

### Task 6 — OSINT

Click **"Click me to proceed to the next task."**

No textual answer required.

### Task 7 — Conclusion

```text
I can now attack authentication forms!
```

## Methodology and Tools

| Tool | Purpose |
|---|---|
| Burp Suite | Intercept and modify HTTP requests |
| Burp Intruder | Automate authentication testing |
| Hydra | Brute-force HTTP Basic Authentication |
| Crunch | Generate numeric password-reset token lists |
| Python Requests | Automate username enumeration |
| Wayback Machine | Discover historical website URLs |
| waybackurls | Retrieve archived URLs |
| Google Dorks | Search for exposed information |

## Key Concepts

### Username Enumeration

Identifying valid usernames or email addresses by observing differences in application responses.

### Verbose Errors

Detailed error messages can disclose whether an account exists, helping attackers narrow down their targets.

### Predictable Reset Tokens

Password reset tokens generated with weak randomness or a limited range can be vulnerable to brute-force attacks.

### HTTP Basic Authentication

Credentials are transmitted using Base64 encoding in the HTTP Authorization header. Base64 is encoding, not encryption.

### OSINT

Open Source Intelligence techniques can reveal historical URLs, exposed files, and publicly accessible information.

## Security Recommendations

- Use generic authentication error messages.
- Implement strong, cryptographically secure password reset tokens.
- Apply rate limiting and account lockout protections.
- Enforce HTTPS.
- Use strong authentication mechanisms and monitor suspicious login attempts.
- Avoid exposing sensitive information through public archives.

## Disclaimer

This writeup is for educational purposes and documents a controlled TryHackMe lab environment. Only perform these techniques against systems for which you have explicit authorization.

## Room Link

https://tryhackme.com/room/enumerationbruteforce
