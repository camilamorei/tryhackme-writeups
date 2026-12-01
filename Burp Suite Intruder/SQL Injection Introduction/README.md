# SQL Injection Introduction

## Overview

This room introduces SQL Injection (SQLi), a web application vulnerability that occurs when user input is improperly incorporated into SQL queries. It explores how attackers can manipulate database queries to retrieve sensitive information, bypass authentication, and exploit vulnerable applications.

## Topics Covered

- SQL fundamentals
- SQL Injection concepts
- In-Band SQL Injection
- Error-Based SQL Injection
- Union-Based SQL Injection
- Blind SQL Injection
- Authentication Bypass
- Boolean-Based SQL Injection
- Time-Based SQL Injection
- Out-of-Band SQL Injection
- SQL Injection remediation and prevention

## SQL Injection Techniques

| Technique | Description |
|---|---|
| Error-Based | Uses database error messages to extract information. |
| Union-Based | Combines results from multiple SELECT statements. |
| Authentication Bypass | Manipulates authentication queries to bypass login mechanisms. |
| Boolean-Based | Uses true or false conditions to infer database information. |
| Time-Based | Uses response delays to extract information. |
| Out-of-Band | Uses external communication channels to retrieve database information. |

## Important SQL Concepts

### UNION

Combines the results of two or more SELECT statements into a single result set.

### information_schema

A built-in MySQL database containing metadata about databases, tables, and columns.

### SQL Injection Testing

Common initial tests include:

```sql
'
```

Boolean conditions can also be used to test how an application handles manipulated SQL queries.

## Practical Applications

- Identifying SQL Injection vulnerabilities
- Extracting database information
- Authentication bypass testing
- Database enumeration
- Testing blind SQL Injection
- Understanding database security weaknesses

## Remediation and Prevention

- Use prepared statements and parameterized queries.
- Validate and sanitize user input.
- Apply the principle of least privilege.
- Avoid exposing detailed database error messages.
- Use secure coding practices.

## Skills Developed

- SQL fundamentals
- Web application penetration testing
- SQL Injection detection and exploitation
- Database enumeration
- Authentication security testing
- Vulnerability remediation

## Tools

- Burp Suite
- Web browser
- TryHackMe AttackBox
- SQL

## Platform

[TryHackMe - SQL Injection Introduction](https://tryhackme.com/room/sqlinjectionlm)
