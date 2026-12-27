# Password Cracking

## Overview

This room introduces password cracking techniques, password storage mechanisms, hash identification, and tools commonly used to recover passwords from hashes.

## Learning Objectives

- Understand how passwords are stored and protected.
- Learn the difference between hashing and encryption.
- Identify common hash types.
- Understand salts and password security.
- Explore wordlists and password attack strategies.
- Use John the Ripper and Hashcat to crack password hashes.

## Tasks and Answers

### Task 1 – Introduction

No answer needed.

### Task 2 – How Passwords Are Stored

1. `one-way`
2. `salt`
3. `bcrypt`

### Task 3 – Identifying Hash Types

1. `64`
2. `raw-sha256`

### Task 4 – Wordlists and Attack Strategies

1. `/usr/share/wordlists/rockyou.txt`
2. `Rule-based`
3. `mask`

### Task 5 – Cracking with John the Ripper and Hashcat

1. `Hashcat`
2. `3`
3. `--show`

### Task 6 – Practical

1. `MD5`
2. `1400`
3. `123456`
4. `password`
5. `hayden07`

### Task 7 – Conclusion

No answer needed.

## Key Concepts and Tools

### Hashing
Hashing is a one-way process that converts data into a fixed-length value. Passwords are commonly stored as hashes instead of plaintext.

### Salt
A salt is random data added to a password before hashing. It helps prevent attackers from using precomputed hash tables and ensures identical passwords can produce different hashes.

### bcrypt
A password hashing algorithm designed to be computationally expensive, making brute-force attacks more difficult.

### Wordlists
Files containing possible passwords used in dictionary attacks. A common example is `rockyou.txt`.

### Attack Strategies
- **Dictionary Attack:** Tests passwords from a wordlist.
- **Rule-based Attack:** Modifies words using predefined rules.
- **Mask Attack:** Tests passwords following a specified pattern.
- **Brute-force Attack:** Attempts every possible combination.

### Tools
- **John the Ripper:** Password cracking tool that supports multiple hash formats.
- **Hashcat:** Advanced password recovery tool supporting different algorithms and attack modes.
- **Hash Identification:** Helps determine which algorithm produced a given hash.

## Hashcat Reference

| Algorithm | Hashcat Mode |
|---|---:|
| MD5 | `0` |
| SHA-256 | `1400` |
| NTLM | `1000` |
| bcrypt | `3200` |

## Disclaimer

This writeup was created for educational purposes as part of the TryHackMe learning environment. All techniques should only be used in authorized labs and systems.

## Room Link

[TryHackMe – Password Cracking](https://tryhackme.com/room/passwordcracking)
