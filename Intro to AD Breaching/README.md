# Intro to AD Breaching

## Overview

This room explores common techniques used to gain initial access to Active Directory environments. It focuses on reconnaissance, credential discovery, username enumeration, password spraying, coercion attacks, and security mitigations.

## Learning Objectives

- Understand common Active Directory breach techniques.
- Perform OSINT and target reconnaissance.
- Discover exposed credentials through Git repositories and Jenkins.
- Enumerate valid domain usernames.
- Understand password spraying attacks.
- Explore LDAP passback and NTLM coercion.
- Identify mitigations for common Active Directory weaknesses.

## Tasks and Answers

### Task 1 — Introduction

**Answer:**
- No answer needed.

### Task 2 — Active Directory Breaches

1. `Breaching`
2. `Kerberos`

### Task 3 — OSINT and Target Reconnaissance

1. `42`
2. `first.last`

### Task 4 — Credential Discovery

1. `Jen5k1ns2025!`
2. `MegaCorp01!`

### Task 5 — Username Enumeration and Password Spraying

1. `2`
2. `alice.moore`

### Task 6 — Coercion Attacks

1. Bind DN:
   `CN=svc.ldap,OU=Service Accounts,DC=thm,DC=loc`

2. LDAP password:
   `Pr1ntBind2025!`

3. Cracked password:
   `Trustno1`

### Task 7 — Mitigations

1. `Network Security: LAN Manager authentication level`
2. `636`

### Task 8 — Conclusion

**Answer:**
- No answer needed.

## Key Concepts

- **OSINT:** Collecting publicly available information about a target.
- **Credential Discovery:** Finding exposed passwords and secrets in repositories, logs, and configuration files.
- **Username Enumeration:** Identifying valid accounts in an Active Directory domain.
- **Password Spraying:** Testing a small number of passwords against multiple accounts.
- **LDAP Passback:** Capturing credentials when a device sends authentication information to an attacker-controlled LDAP server.
- **NTLM Coercion:** Forcing a system or user to authenticate to an attacker-controlled resource.
- **LDAPS:** LDAP secured with TLS, commonly using port `636`.

## Security Recommendations

- Never commit credentials or secrets to Git repositories.
- Remove default credentials from applications and services.
- Enforce strong password policies and MFA where possible.
- Monitor password spraying attempts.
- Disable unnecessary NTLM authentication.
- Use LDAPS instead of unencrypted LDAP.
- Restrict access to internal services and sensitive shares.

## Disclaimer

This write-up is for educational purposes and documents techniques practiced in the TryHackMe lab environment. Perform security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — Intro to AD Breaching](https://tryhackme.com/room/introductiontoactivedirectorybreaching)
