# Intro to Credential Harvesting

## Overview

This TryHackMe room explores how credentials are stored, cached, and exposed in Windows and Active Directory environments.

It covers Windows credential storage mechanisms, credential extraction with Mimikatz, and password/hash extraction using Impacket's SecretsDump.

## Learning Objectives

- Understand Windows and Active Directory credential storage.
- Identify sensitive credential locations.
- Extract credentials using Mimikatz.
- Perform credential harvesting with Impacket SecretsDump.
- Understand NTLM hashes and credential dumping.
- Recognize how user privileges affect credential extraction.

## Tasks and Answers

### Task 1 — Introduction

**Answer:**
- No answer needed.

### Task 2 — Windows & Active Directory Credential Stores

1. Windows component responsible for storing active NTLM and Kerberos credentials:
   `LSASS`

2. Active Directory database file:
   `NTDS.dit`

3. Mimikatz command to export DPAPI Vault credentials:
   `vault::cred /export`

### Task 3 — Credential Extraction With Mimikatz

1. Gmail password of Elon Tusk:
   `MyTusksAreThaB3st`

2. Password of the `svc-app` account:
   `S3rv!c3Acc!`

### Task 4 — Credential Harvesting With Secretsdump

1. Password of `drgonzo`:
   `lasvegas1`

2. Domain Administrator NTLM hash:
   `d71ee9fb6a3f54496bdc6c941f7a2903`

3. Flag found on the Domain Administrator's desktop:

   `THM{gotta_l0ve_cr3dential_st0res}`

### Task 5 — Conclusion

**Answer:**
- No answer needed.

## Key Concepts

- **LSASS:** Windows process responsible for handling local security authentication. It can hold authentication material in memory.
- **NTDS.dit:** Active Directory database containing domain objects and credential-related data.
- **Mimikatz:** A tool used to inspect and extract Windows authentication material.
- **SecretsDump:** An Impacket tool that extracts credential data from Windows systems and Active Directory databases.
- **NTLM Hash:** A password-derived hash used by Windows authentication mechanisms.
- **DPAPI:** Windows Data Protection API, used to protect sensitive user and system data.
- **Credential Harvesting:** The process of collecting stored or cached credentials from a compromised system.

## Tools Used

- Mimikatz
- Impacket SecretsDump
- Hashcat
- John the Ripper
- Windows PowerShell
- Command Prompt

## Security Recommendations

- Restrict administrative privileges using least privilege.
- Enable protections for LSASS, such as Credential Guard where supported.
- Avoid reusing privileged credentials on workstations.
- Monitor suspicious access to LSASS.
- Protect and restrict access to Active Directory database backups.
- Use strong passwords and MFA.
- Regularly audit privileged accounts and credential exposure.

## Disclaimer

This write-up is for educational purposes and documents techniques practiced in the TryHackMe lab environment. Perform credential extraction and security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — Intro to Credential Harvesting](https://tryhackme.com/room/introtocredentialharvesting)
