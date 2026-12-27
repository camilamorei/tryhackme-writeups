# Intro to AD Authentication

## Overview

This TryHackMe room explores how authentication works in Microsoft Active Directory environments. It covers the two primary authentication protocols used in Windows domains: NTLM and Kerberos.

The room also introduces common authentication weaknesses, practical attack techniques, and methods for detecting and mitigating attacks.

## Learning Objectives

- Understand authentication and authorization in Active Directory.
- Learn how NTLM authentication works.
- Understand Kerberos authentication.
- Identify authentication protocols during Windows logins.
- Explore common Active Directory authentication attacks.
- Understand detection and mitigation techniques.

## Tasks and Answers

### Task 1 — Introduction

```text
No answer needed
```

### Task 2 — Authentication in AD

**Q1. What process verifies the identity of a user?**

```text
Authentication
```

**Q2. What process determines what an authenticated user is allowed to access?**

```text
Authorisation
```

### Task 3 — NetNTLM Authentication

**Q1. Which account is commonly used by Windows services?**

```text
service
```

**Q2. What does the server send to the client during the NetNTLM challenge-response process?**

```text
challenge
```

**Flag 1:**

```text
THM{5cbcc61a-3178-4220-88b4-367c1bbb48e7}
```

### Task 4 — Kerberos Authentication

**Q1. What does TGT stand for?**

```text
Ticket Granting Ticket
```

**Q2. Which account is responsible for issuing Ticket Granting Tickets?**

```text
krbtgt
```

**Q3. Which environment variable can specify the Kerberos credential cache?**

```text
KRB5CCNAME
```

**Flag 2:**

```text
THM{0d3f818a-427a-425c-a451-55e43b83e876}
```

### Task 5 — Weaknesses in AD Authentication

**Flag 3 — SHARE3 (Hash Cracking):**

```text
THM{0eef8df3-c8ea-41ad-acd7-ae0479b2badf}
```

**Flag 4 — SHARE4 (Pass-the-Hash):**

```text
THM{284c6735-b7c1-4221-b072-abf30a54eeda}
```

**Flag 5 — SHARE5 (Kerberoasting):**

```text
THM{5b57e69d-7089-4282-ba04-c72de9bfdb38}
```

**Flag 6 — SHARE6 (Golden Ticket):**

```text
THM{eac75729-86ea-4bab-98de-1c5ce3552f67}
```

### Task 6 — Detections & Mitigations

**Q1. Which Windows Event ID is generated when a Kerberos TGT is requested?**

```text
4768
```

**Q2. Which Authentication Package is displayed in Event ID 4624 during a Pass-the-Hash attack?**

```text
NTLM
```

### Task 7 — Conclusion

```text
No answer needed
```

## Key Concepts and Tools

| Concept | Description |
|---|---|
| Authentication | Verifies the identity of a user or computer. |
| Authorization | Determines which resources an authenticated identity can access. |
| NTLM | Windows challenge-response authentication protocol. |
| NetNTLM | Network-based NTLM challenge-response authentication. |
| Kerberos | Ticket-based authentication protocol used in Active Directory. |
| TGT | Ticket Granting Ticket used to request service tickets. |
| `krbtgt` | Special Active Directory account associated with Kerberos ticket generation. |
| Pass-the-Hash | Authentication using a password hash instead of the plaintext password. |
| Kerberoasting | Attack that targets service account ticket material for offline password cracking. |
| Golden Ticket | Forged Kerberos TGT created using the KRBTGT account secret. |

## Detection and Mitigation

- Monitor Windows Security Event ID 4768 for Kerberos TGT requests.
- Monitor Event ID 4624 for suspicious NTLM authentication.
- Reduce unnecessary NTLM usage.
- Use strong, unique passwords for service accounts.
- Implement Managed Service Accounts where appropriate.
- Apply least-privilege principles.
- Monitor suspicious Kerberos ticket activity.
- Protect the KRBTGT account and its associated credentials.

## Useful Commands

```powershell
# Display the current user
whoami

# Display domain information
systeminfo

# Display Kerberos tickets
klist

# Display current logon sessions
query user

# Check current domain
echo %USERDOMAIN%
```

## Disclaimer

This write-up is for educational purposes and documents exercises performed in the TryHackMe lab environment. All techniques should only be used on systems for which explicit authorization has been granted.

Flags may be specific to the active lab instance. Verify them against your own environment.

## Room Link

[Intro to AD Authentication — TryHackMe](https://tryhackme.com/room/introtoadauthentication)
