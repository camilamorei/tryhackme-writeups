# IDOR

## Overview

This room explores Insecure Direct Object Reference (IDOR) vulnerabilities, a type of Broken Access Control that occurs when applications fail to verify whether users are authorized to access specific resources.

The exercises cover plaintext, encoded, hashed, and unpredictable identifiers, as well as practical IDOR exploitation.

## Topics Covered

- Insecure Direct Object Reference (IDOR)
- Broken Access Control
- Broken Object Level Authorization (BOLA)
- Plaintext identifiers
- Base64 encoded identifiers
- MD5 hashed identifiers
- Unpredictable identifiers
- Parameter mining
- API endpoint analysis
- Horizontal privilege escalation

## Practical Exercises

- Identifying IDOR vulnerabilities in web applications
- Manipulating object references
- Decoding Base64 identifiers
- Analyzing hashed identifiers
- Testing access controls between multiple accounts
- Identifying IDOR vulnerabilities in API requests
- Accessing unauthorized user information
- Exploiting customer API endpoints

## Common IDOR Locations

- URL parameters
- API endpoints
- AJAX requests
- Form data
- HTTP headers
- Cookies
- File references

## Mitigation

- Implement server-side authorization checks for every request.
- Verify resource ownership before returning or modifying data.
- Never rely on hidden or unpredictable identifiers as the only security measure.
- Apply the principle of least privilege.
- Monitor unauthorized access attempts.
- Perform access control testing across different user accounts.

## Skills Developed

- Identifying access control vulnerabilities
- Analyzing HTTP requests and responses
- Manipulating encoded and hashed identifiers
- Testing authorization mechanisms
- Enumerating API endpoints
- Exploiting horizontal privilege escalation
- Understanding insecure object references

## Tools and Technologies

- Burp Suite
- Browser Developer Tools
- Base64
- MD5
- HTTP
- REST APIs
- TryHackMe AttackBox

## Platform

[TryHackMe - IDOR](https://tryhackme.com/room/idor)

## Completion

Flag obtained: `THM{IDOR-VULN-FOUND}`

Practical findings:
- User ID 1: `adam84`
- User ID 3: `j@fakemail.thm`
