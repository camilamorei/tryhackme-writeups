# XSS Introduction

## Overview

This room introduces Cross-Site Scripting (XSS), a web security vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users.

The exercises cover different types of XSS, browser-side JavaScript execution, and methods of exploiting vulnerable web applications.

## Topics Covered

- Cross-Site Scripting fundamentals
- Reflected XSS
- Stored XSS
- DOM-Based XSS
- JavaScript execution in the browser
- HTML injection
- Event handlers and script execution
- Cookie access using `document.cookie`
- XSS payload construction and filter bypassing

## Practical Exercises

The room provides hands-on exercises involving:

- Injecting JavaScript through URL parameters
- Executing JavaScript using the `alert()` function
- Manipulating page content through the DOM
- Identifying vulnerable input fields
- Exploiting image event handlers
- Bypassing basic input filters
- Triggering JavaScript execution through different HTML contexts

## XSS Types

| Type | Description |
|---|---|
| Reflected XSS | Malicious input is reflected in the server's response. |
| Stored XSS | Malicious scripts are stored by the application and executed when users access the affected content. |
| DOM-Based XSS | Client-side JavaScript modifies the DOM using untrusted input. |

## Mitigation

- Validate and sanitize user input.
- Apply context-aware output encoding.
- Use Content Security Policy (CSP).
- Avoid unsafe DOM methods such as `innerHTML` when handling untrusted data.
- Implement secure cookie attributes, including `HttpOnly`, `Secure`, and `SameSite`.

## Skills Developed

- Identifying XSS vulnerabilities
- Understanding browser-side JavaScript execution
- Analyzing HTML and DOM behavior
- Developing and testing XSS payloads
- Understanding common XSS exploitation techniques
- Recognizing security weaknesses in web applications

## Tools and Technologies

- Burp Suite
- JavaScript
- HTML
- Browser Developer Tools
- TryHackMe AttackBox

## Platform

[TryHackMe - XSS Introduction](https://tryhackme.com/room/xssintroduction)

## Completion

Flag obtained: `THM{XSS_MASTER}`
