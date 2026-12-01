# Intro to SSRF

## Overview

This room explores Server-Side Request Forgery (SSRF), a vulnerability that allows attackers to manipulate server-side requests to access internal resources, services, and sensitive information.

The exercises cover SSRF identification, exploitation techniques, common defenses, and methods to bypass them.

## Topics Covered

- Server-Side Request Forgery fundamentals
- Regular SSRF and Blind SSRF
- Internal network reconnaissance
- Accessing internal services
- Cloud metadata endpoints
- SSRF through URL parameters
- Deny lists and allow lists
- Open redirect vulnerabilities
- URL parsing and validation weaknesses
- SSRF filter bypass techniques

## Practical Exercises

- Identifying potentially vulnerable URL parameters
- Exploiting SSRF in a web application
- Accessing internal resources
- Bypassing deny list restrictions
- Using alternative IP representations
- Exploiting allow list validation weaknesses
- Chaining open redirects with SSRF
- Accessing the `/private` directory

## SSRF Defense Bypasses

| Technique | Description |
|---|---|
| Alternative IP representations | Using decimal, octal, shorthand, or IPv6 representations to bypass IP filters. |
| DNS-based bypass | Using domains that resolve to restricted IP addresses. |
| Subdomain matching | Exploiting weak URL prefix validation. |
| URL credential abuse | Using the `@` character to manipulate URL parsing. |
| Open redirect | Redirecting server-side requests to restricted destinations. |

## Mitigation

- Validate URLs using proper URL parsers.
- Prefer strict allow lists based on exact hostnames.
- Resolve DNS records and validate destination IP addresses.
- Block private, loopback, and link-local address ranges.
- Disable unnecessary redirect following.
- Restrict outbound network traffic.
- Apply network segmentation and least-privilege principles.

## Skills Developed

- Identifying SSRF vulnerabilities
- Analyzing server-side HTTP requests
- Understanding internal network exposure
- Bypassing URL validation mechanisms
- Exploiting open redirects
- Understanding cloud metadata risks
- Analyzing web application security controls

## Tools and Technologies

- Burp Suite
- HTTP requests
- URL parsing
- DNS resolution
- Linux
- TryHackMe AttackBox

## Platform

[TryHackMe - Intro to SSRF](https://tryhackme.com/room/ssrf)

## Completion

Flag obtained: `THM{YOU_WORKED_OUT_THE_SSRF}`
