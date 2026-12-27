# Metasploit: The Basics

## Overview

This room introduces the Metasploit Framework, its architecture, module categories, payload types, and the basic commands used to perform penetration testing.

## Learning Objectives

- Understand the difference between vulnerabilities, exploits, and payloads.
- Learn the seven Metasploit module categories.
- Understand singles, stagers, and stages.
- Navigate the Metasploit console (`msfconsole`).
- Search for and configure modules.
- Execute modules and manage active sessions.

## Tasks and Answers

### Task 1 – Introduction to the Metasploit Framework

1. `Ready to start!`

### Task 2 – Core Concepts and Module Types

1. `Exploit`
2. `Payload`
3. `Singles`
4. `/`

### Task 3 – Navigating Msfconsole

1. `search type:exploit apache`
2. `info 3`
3. `back`

### Task 4 – Configuring and Running Modules

1. `set LPORT 6666`
2. `setg RHOSTS 10.10.19.23`
3. `unset PAYLOAD`
4. `exploit`
5. `-z`

### Task 5 – Managing Sessions

1. `background`
2. `-i`
3. `sessions -k 2`

### Task 6 – Conclusion

1. `Done!`

## Key Concepts and Tools

### Vulnerability, Exploit, and Payload

- **Vulnerability:** A weakness in a system that could be exploited.
- **Exploit:** Code that takes advantage of a vulnerability.
- **Payload:** Code executed on the target after a successful exploit.

### Metasploit Module Categories

Metasploit organizes its modules into seven categories:

- **Exploits:** Take advantage of vulnerabilities.
- **Auxiliary:** Perform scanning, enumeration, and other supporting tasks.
- **Payloads:** Define the code executed on the target.
- **Post:** Perform actions after gaining access to a system.
- **Encoders:** Transform payloads into different formats.
- **NOPs:** Generate No Operation instructions.
- **Evasion:** Attempt to bypass specific security controls.

### Payload Types

- **Singles:** Self-contained payloads delivered in one package.
- **Stagers:** Small payloads that establish a communication channel.
- **Stages:** Larger payload components downloaded by a stager.

### Useful Metasploit Commands

| Command | Description |
|---|---|
| `msfconsole` | Starts the Metasploit console. |
| `search` | Searches for modules. |
| `use` | Selects a module. |
| `info` | Displays module information. |
| `show options` | Lists module configuration options. |
| `set` | Configures an option. |
| `setg` | Sets a global option. |
| `unset` | Removes a configured option. |
| `exploit` | Executes the selected exploit. |
| `back` | Leaves the current module. |
| `sessions` | Lists active sessions. |
| `background` | Sends the current session to the background. |

## Disclaimer

This writeup is for educational purposes and documents exercises completed in the TryHackMe learning environment. All techniques should only be used against systems for which you have explicit authorization.

## Room Link

[TryHackMe – Metasploit: The Basics](https://tryhackme.com/room/metasploitintro)
