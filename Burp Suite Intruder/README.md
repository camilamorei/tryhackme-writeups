# Burp Suite: Intruder

## Overview

This room explores Burp Suite's Intruder module, a tool used to automate customised HTTP request attacks. It allows security testers to modify specific parts of requests and send multiple variations of payloads to identify vulnerabilities.

## Topics Covered

- Understanding Burp Suite Intruder
- Configuring payload positions
- Working with payload sets
- Understanding Intruder attack types
- Sniper
- Battering Ram
- Pitchfork
- Cluster Bomb
- Automating brute-force and fuzzing attacks
- Practical challenges using Intruder

## Intruder Attack Types

| Attack Type | Description |
|---|---|
| Sniper | Tests one payload position at a time, cycling through the payload list. |
| Battering Ram | Inserts the same payload into all defined positions simultaneously. |
| Pitchfork | Uses multiple payload sets, pairing values by their position in each list. |
| Cluster Bomb | Tests every possible combination of payloads across positions. |

## Key Concepts

### Positions

Payload positions define which parts of an HTTP request will be modified during an attack.

The `§` symbol marks the beginning and end of a payload position.

### Payloads

Payloads are the values inserted into the selected positions. Burp Suite supports different payload types, including simple lists and numeric sequences.

### Practical Applications

Intruder can be used for:

- Parameter fuzzing
- Authentication testing
- Password brute-forcing
- Identifying unexpected application responses
- Testing access control mechanisms

## Skills Developed

- HTTP request manipulation
- Web application security testing
- Burp Suite Intruder configuration
- Automated fuzzing
- Authentication testing
- Payload analysis

## Tools

- Burp Suite
- TryHackMe AttackBox
- Linux

## Platform

[TryHackMe - Burp Suite: Intruder](https://tryhackme.com/room/burpsuiteintruder)
