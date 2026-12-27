# Introduction to Wordlists — TryHackMe

## Overview

This room explores the fundamentals of wordlists and their applications in ethical hacking and penetration testing.

It covers gathering information through OSINT, creating custom wordlists, cleaning and refining data, and using tools such as CeWL, Crunch, ffuf, and Hydra.

## Learning Objectives

- Understand what wordlists are and how they are used.
- Gather company-specific information using OSINT.
- Extract usernames and other useful information.
- Create and clean custom wordlists.
- Use wordlists for directory enumeration and password testing.

## Tasks and Answers

### Task 1 — Introduction

1. `I’m ready to learn about wordlists!`

### Task 2 — Wordlists

1. `crunch`

### Task 3 — Gathering Information for Custom Wordlists

1. `4` — Unique email addresses scraped with CeWL.
2. `1` — PDF files found.
3. `4` — Email addresses extracted from PDF files.
4. `security` — Last username in `users_from_emails.txt`.

### Task 4 — Creating and Cleaning Wordlists

1. `161` — Number of words in `words_clean.txt`.
2. `Helios2009!` — 10th password in `pass_helios.txt`.
3. `-u` — Option used by sort to remove duplicate lines.
4. `%` — Crunch template character representing a digit.

### Task 5 — Using Your Wordlist

1. `200` — HTTP status code for `helios/`.
2. `alex.johnson` — Username discovered by Hydra.
3. `THM{w0rdlists_win_rooms}` — Flag.

### Task 6 — Conclusion

No answer needed.

## Tools Used

- **CeWL:** Generates custom wordlists by crawling websites.
- **Crunch:** Creates wordlists based on specified character sets and patterns.
- **sort:** Sorts lines and helps remove duplicates.
- **ffuf:** Performs web directory and content discovery.
- **Hydra:** Tests authentication credentials in authorized environments.

## Key Concepts

### Wordlists

Wordlists are text files containing possible values such as:

- Usernames
- Passwords
- Directory names
- Domain-specific terms

### OSINT

Open-Source Intelligence (OSINT) involves collecting publicly available information to build targeted wordlists.

### Wordlist Cleaning

Cleaning improves wordlist quality by removing duplicate entries, sorting content, and filtering irrelevant data.

## Disclaimer

This writeup is intended for educational purposes and authorized cybersecurity testing only.

## Platform

[TryHackMe — Introduction to Wordlists](https://tryhackme.com/room/introductiontowordlists)
