# Phishing Basics — TryHackMe

## Overview

This room introduces phishing attacks, social engineering techniques, and the tools used to understand and simulate phishing campaigns.

## Learning Objectives

- Understand the fundamentals of phishing.
- Identify different types of phishing attacks.
- Learn how psychological manipulation is used in phishing.
- Understand phishing techniques and email authentication.
- Analyze phishing campaign metrics.
- Get introduced to the Social Engineering Toolkit (SET).

## Tasks and Answers

### Task 1 — Introduction

No answer needed.

### Task 2 — Phishing 101

1. Primary channel used in smishing attacks: `SMS`
2. Phishing attack targeting a CEO or other high-level executive: `Whaling`

### Task 3 — Psychology of Phishing

1. An offer that expires in 24 hours: `Urgency`
2. An executive leveraging their position: `Authority`
3. Exclusive product knowledge: `Curiosity`
4. Account credentials found in a data breach: `Fear`

### Task 4 — Phishing Techniques

1. Technique that relies on misspelled domain names: `Typosquatting`
2. Email anti-spoofing measures: `DKIM, DMARC, SPF`

### Task 5 — Anatomy of a Phishing Campaign

1. Risk level associated with a 6% credential entry rate: `High risk`
2. Metric measuring the percentage of users who open an attachment: `Attachment Detonation Rate`
3. Recommended action for a 10% click rate: `Focused security awareness training`

### Task 6 — The Social Engineering Toolkit

1. Flag:

`THM{you_just_got_phished!}`

### Task 7 — Conclusion

No answer needed.

## Key Concepts

### Types of Phishing

- **Phishing:** Fraudulent messages designed to trick victims into revealing information or performing actions.
- **Spear Phishing:** Targeted phishing directed at a specific person or organization.
- **Whaling:** Phishing targeting senior executives and other high-profile individuals.
- **Smishing:** Phishing conducted through SMS messages.
- **Vishing:** Phishing conducted through voice calls.

### Psychological Principles

- **Urgency:** Pressuring victims to act quickly.
- **Authority:** Impersonating someone with power or influence.
- **Curiosity:** Using intriguing information to encourage interaction.
- **Fear:** Creating anxiety about consequences such as account compromise.

### Email Authentication

- **SPF:** Specifies which mail servers are authorized to send email for a domain.
- **DKIM:** Uses a digital signature to help verify email authenticity.
- **DMARC:** Defines how receiving servers should handle messages that fail SPF or DKIM checks.

### Phishing Campaign Metrics

Campaign metrics help security teams evaluate the effectiveness of phishing simulations and identify users who may need additional awareness training.

Examples include click rates, credential submission rates, and attachment interaction rates.

## Disclaimer

This repository contains educational notes and answers from TryHackMe rooms. All activities are intended for authorized cybersecurity learning and controlled environments.

## Platform

[TryHackMe](https://tryhackme.com/)
