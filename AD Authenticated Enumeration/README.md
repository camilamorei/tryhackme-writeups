# AD: Authenticated Enumeration

## Overview

This TryHackMe room explores authenticated enumeration techniques in Active Directory environments. It covers AS-REP Roasting, manual enumeration, BloodHound, and PowerShell-based enumeration using the ActiveDirectory and PowerView modules.

## Learning Objectives

- Understand AS-REP Roasting attacks.
- Identify accounts that do not require Kerberos pre-authentication.
- Perform manual Active Directory enumeration.
- Analyze domain relationships using BloodHound.
- Enumerate users, groups, and computers using PowerShell.
- Use the ActiveDirectory and PowerView modules.

## Tasks and Answers

### Task 1 — Introduction

**Answer:**
- No answer needed.

### Task 2 — AS-REP Roasting

1. Account flag:
   `UF_DONT_REQUIRE_PREAUTH`

2. Enumeration tool:
   `Rubeus`

3. Hashcat mode:
   `18200`

4. Password of `asrepuser1`:
   `qwerty123!`

### Task 3 — Manual Enumeration

1. Number of domain user accounts:
   `31`

2. Full name of `rduke`:
   `Raoul Duke`

3. Number of local accounts on WRK:
   `5`

4. Number of domain groups:
   `21`

### Task 4 — Enumeration With BloodHound

1. Distinguished Name of `asrepuser1`:
   `CN=ASREPUSER1,CN=USERS,DC=TRYHACKME,DC=LOC`

2. Number of users in the Domain Admins group:
   `4`

3. Relationship between `DRGONZ0` and `DOMAIN ADMINS`:
   `MemberOf`

### Task 5 — Enumeration With PowerShell’s ActiveDirectory and PowerView Modules

1. Number of computer accounts found with `Get-DomainComputer`:
   `2`

2. Number of groups returned by `Get-DomainGroup *admin*`:
   `13`

### Task 6 — Conclusion

**Answer:**
- No answer needed.

## Key Concepts

- **AS-REP Roasting:** A Kerberos attack that targets accounts configured without pre-authentication.
- **Kerberos Pre-Authentication:** An authentication mechanism that helps protect against offline password guessing.
- **BloodHound:** A tool for mapping and analyzing relationships and attack paths in Active Directory.
- **PowerView:** A PowerShell tool used for Active Directory reconnaissance.
- **ActiveDirectory Module:** A PowerShell module for managing and querying Active Directory.
- **Distinguished Name (DN):** The full LDAP path identifying an object in Active Directory.
- **Domain Admins:** A highly privileged Active Directory group.

## Tools Used

- Rubeus
- BloodHound
- PowerView
- PowerShell ActiveDirectory Module
- Hashcat

## Security Recommendations

- Require Kerberos pre-authentication for domain accounts.
- Audit accounts with the `UF_DONT_REQUIRE_PREAUTH` flag.
- Monitor suspicious Kerberos authentication requests.
- Restrict membership in privileged groups.
- Review Active Directory permissions and relationships.
- Monitor suspicious PowerShell activity.
- Apply least-privilege principles.

## Disclaimer

This write-up is for educational purposes and documents techniques practiced in the TryHackMe lab environment. Perform security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — AD: Authenticated Enumeration](https://tryhackme.com/room/adauthenticatedenumeration)
