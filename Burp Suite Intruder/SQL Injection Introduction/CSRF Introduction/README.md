# CSRF Introduction

## Overview

This room explores Cross-Site Request Forgery (CSRF), a web application vulnerability that allows attackers to trick authenticated users into performing unwanted actions. It demonstrates how browsers automatically include session cookies with requests and how attackers can abuse this behaviour when applications lack proper CSRF protection.

## Topics Covered

- Understanding Cross-Site Request Forgery
- Why CSRF attacks work
- Browser trust and session cookies
- Identifying CSRF vulnerabilities
- Exploitation using HTML forms
- Exploitation through weak CSRF tokens
- CSRF token analysis
- Security best practices

## CSRF Fundamentals

### What is CSRF?

CSRF is an attack that tricks an authenticated user's browser into sending an unauthorised state-changing request to a web application.

### Why CSRF Works

Browsers automatically attach cookies to requests sent to their corresponding domains. If an application does not properly validate requests, an attacker may exploit the victim's authenticated session.

### Common Attack Requirements

- An authenticated victim
- A vulnerable state-changing endpoint
- Missing or improperly validated CSRF protections
- A way to make the victim's browser submit the malicious request

## Exploitation Techniques

### HTML Form Exploitation

HTML forms can be used to automatically submit requests that modify account information, such as email addresses.

### Weak CSRF Tokens

Poorly implemented CSRF tokens may be predictable or improperly validated, allowing attackers to bypass the intended protection.

Common weaknesses include:

- Predictable tokens
- Reusable tokens
- Missing server-side validation
- Improper token generation

## Remediation and Prevention

- Implement unpredictable CSRF tokens.
- Validate tokens on the server side.
- Use the SameSite cookie attribute.
- Validate request origins when appropriate.
- Require re-authentication for sensitive actions.
- Avoid relying exclusively on HTTP request methods for CSRF protection.

## Skills Developed

- Web application security testing
- CSRF vulnerability identification
- HTTP request analysis
- HTML form exploitation
- CSRF token analysis
- Web security remediation

## Tools

- Burp Suite
- Web browser
- TryHackMe AttackBox
- HTML

## Platform

[TryHackMe - CSRF Introduction](https://tryhackme.com/room/csrfinjection)
