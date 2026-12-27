# Intro to AD Lateral Movement

## Overview

This TryHackMe room explores lateral movement techniques in Active Directory environments. It demonstrates how attackers can use compromised credentials, NTLM hashes, remote execution tools, and SSH tunnels to move between network hosts.

The exercises cover PsExec, Evil-WinRM, Pass-the-Hash, credential reuse, and SSH SOCKS proxy pivoting.

## Learning Objectives

- Understand lateral movement in Active Directory.
- Execute commands remotely using PsExec and Evil-WinRM.
- Perform Pass-the-Hash attacks.
- Reuse harvested credentials and NTLM hashes.
- Configure SSH SOCKS proxies for network pivoting.
- Identify Windows event logs related to remote execution.
- Understand defensive measures against lateral movement.

## Network Information

| Host | IP Address | Role |
|---|---|---|
| WebServer | `192.168.13.71` | Linux pivot host |
| WRK | `192.168.13.61` | Windows workstation |
| SERVER1 | `192.168.13.51` | Windows server |
| ROOTDC | `192.168.13.100` | Domain Controller |

Initial access:
- Username: `jdoe`
- Password: `Summer2026!`

## Tasks and Answers

### Task 1 — Introduction

**Answer:**
- No answer needed.

### Task 2 — What is Lateral Movement?

1. Authentication technique using an NTLM hash without knowing the plaintext password:
   `Pass-the-Hash`

2. Windows group that allows access through WinRM:
   `Remote Management Users`

### Task 3 — Remote Execution Methods

1. Windows Event ID indicating service installation:
   `7045`

2. Flag found in `flag3a.txt` on WRK:
   `THM{ps3x3c_syst3m_sh3ll}`

3. NT hash found in `loot.txt` on WRK:
   `fa0af7f6a73316dd59f0be812dbf3c12`

4. Flag found in `flag3b.txt` on SERVER1:
   `THM{w1nrm_r3m0t3_sh3ll}`

### Task 4 — Pass-the-Hash and Credential Reuse

1. NetExec option for authenticating with local SAM credentials:
   `--local-auth`

2. Flag found in `flag4.txt` on SERVER1:
   `THM{p4ss_th3_h4sh_ftw}`

3. Domain Administrator NT hash:
   `2508e1ce9cfcfe1011a74c34297b05ea`

### Task 5 — Pivot! Pivoooot! Piiiivot!

1. Nmap option required to scan through a SOCKS proxy:
   `-sT`

2. Flag found in `flag5.txt` on the Domain Controller:
   `THM{d0m41n_c0mpr0m1s3d_v1a_p1v0t}`

### Task 6 — Mitigations

1. Windows feature that generates unique passwords for local administrators:
   `Windows LAPS`

2. Event ID indicating installation of a new service:
   `7045`

### Task 7 — Conclusion

**Answer:**
- No answer needed.

## Key Concepts

- **Lateral Movement:** Moving from one compromised system to another within a network.
- **PsExec:** A tool for executing processes on remote Windows systems.
- **WinRM:** Windows Remote Management, a protocol for remote administration.
- **Evil-WinRM:** A tool used to interact with Windows systems through WinRM.
- **Pass-the-Hash:** An authentication technique that uses an NTLM hash instead of a plaintext password.
- **Credential Reuse:** Using credentials obtained from one system to access another.
- **SSH SOCKS Proxy:** A method of tunneling traffic through an SSH connection to reach otherwise inaccessible network segments.
- **Windows LAPS:** A Windows feature that manages and rotates local administrator passwords.
- **Windows Event ID 7045:** Records the installation of a new service.

## Tools Used

- PsExec
- Evil-WinRM
- NetExec
- Nmap
- SSH
- Impacket
- Windows Event Viewer

## Security Recommendations

- Use Windows LAPS to manage local administrator passwords.
- Avoid password reuse across systems.
- Restrict administrative privileges.
- Monitor suspicious remote service installations.
- Audit WinRM access and remote execution activity.
- Protect NTLM credentials and reduce NTLM usage where possible.
- Segment networks to limit lateral movement.
- Monitor unusual SSH tunnels and proxy traffic.

## Disclaimer

This write-up is for educational purposes and documents techniques practiced in the TryHackMe lab environment. Perform lateral movement and security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — Intro to AD Lateral Movement](https://tryhackme.com/room/introtolateralmovement)
