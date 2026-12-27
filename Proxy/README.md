# Proxy

## Overview

This TryHackMe room explores Active Directory privilege escalation through service account misconfigurations and Kerberos delegation.

The objective is to exploit a careless service account configuration, move through the domain, and ultimately obtain Domain Administrator privileges.

## Learning Objectives

- Understand Active Directory service accounts.
- Learn about Kerberos delegation.
- Understand constrained delegation and S4U extensions.
- Identify service account misconfigurations.
- Exploit delegation weaknesses in an authorized lab.
- Understand how delegation abuse can lead to domain compromise.

## Tasks and Answers

### Task 1 — Proxy

**Question:** What's the Administrator flag?

**Answer:**

```text
THM{S4U2S3lf_C0nstr41ned_D3l3g4t10n_2_DA}
```

## Key Concepts

- **Kerberos:** A network authentication protocol used by Active Directory.
- **Service Account:** An account used by applications and services to authenticate.
- **Constrained Delegation:** Allows a service to impersonate users when accessing specific services.
- **S4U2Self:** A Kerberos extension that allows a service to obtain a service ticket on behalf of a user.
- **S4U2Proxy:** A Kerberos extension that allows a service to request tickets to other services on behalf of a user.
- **Privilege Escalation:** Exploiting a misconfiguration or vulnerability to obtain higher privileges.

## Security Recommendations

- Audit service accounts and delegation configurations.
- Apply least-privilege principles.
- Avoid unnecessary delegation permissions.
- Monitor suspicious Kerberos service ticket requests.
- Use strong, managed service account credentials.
- Review accounts with privileged delegation settings.

## Disclaimer

This write-up is for educational purposes and documents techniques practiced in the TryHackMe lab environment. Perform security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — Proxy](https://tryhackme.com/room/proxy)
