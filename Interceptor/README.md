# Interceptor

## Overview

**Interceptor** is a TryHackMe room focused on web application security and HTTP traffic manipulation using an interception proxy such as Burp Suite.

The challenge involves analyzing requests between the browser and the server, bypassing an authentication control, and exploiting the application to retrieve a file from the target machine.

## Learning Objectives

- Intercept and analyze HTTP requests using Burp Suite.
- Understand how client-side parameters can affect server-side validation.
- Identify authentication and verification flaws.
- Modify HTTP requests to bypass application controls.
- Retrieve files from a compromised web server.

## Tasks and Answers

### Task 1 — Challenge

**1. What is the flag value after logging in as admin?**

```text
THM{ADMIN_ACCESS_USING_BURP}
```

**2. What is the value of `/var/www/user.txt`?**

```text
THM{SYSTEM_PWNED_SUCCESSFULLY}
```

## Methodology

1. Start the AttackBox and the target machine.
2. Configure Burp Suite as the browser's interception proxy.
3. Browse the MediaHub application and inspect the authentication requests.
4. Analyze the OTP verification process and identify parameters trusted by the application.
5. Modify the relevant HTTP request to bypass the verification control.
6. Log in as the administrator and retrieve the first flag.
7. Continue analyzing the application's functionality and requests to access the target file.
8. Retrieve the contents of `/var/www/user.txt`.

## Key Concepts and Tools

- **Burp Suite:** Intercepting and modifying HTTP requests.
- **HTTP Request Manipulation:** Changing parameters before requests reach the server.
- **Authentication Bypass:** Exploiting weaknesses in authentication logic.
- **Client-Side Trust:** Understanding why security decisions must be enforced server-side.
- **File Retrieval:** Accessing files exposed through vulnerable application functionality.

## Disclaimer

This writeup is for educational purposes and documents a controlled TryHackMe lab environment. Do not attempt these techniques against systems without explicit authorization.

## Room Link

https://tryhackme.com/room/interceptor
