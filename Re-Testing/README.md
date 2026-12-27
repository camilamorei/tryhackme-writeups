# Re-Testing — TryHackMe

## Overview

**Room:** Re-Testing
**Platform:** TryHackMe
**Path:** Jr Penetration Tester
**Category:** Pentesting Methodologies and Reporting
**Difficulty:** Not specified
**Estimated Time:** 90 minutes

This room covers the process of verifying vulnerability remediations after a penetration test. It explains how to distinguish a re-test from a full reassessment, classify remediation outcomes, identify incomplete fixes, and produce reliable evidence for auditors.

## Learning Objectives

- Understand the difference between re-testing and full reassessment.
- Define remediation windows and engagement scope.
- Classify findings as Pass, Fail, Partial Pass, or Risk Accepted.
- Identify incomplete vendor patches and ineffective fixes.
- Test alternative SQL Injection payloads.
- Collect and organize evidence.
- Produce a professional re-test report.

## Tasks and Answers

### Task 1 — Introduction

**Question:**
I have successfully started the machine.

```text
No answer needed
```

### Task 2 — Re-Testing vs. Full Reassessment

**Question 1:** A client rebuilt their entire e-commerce platform after remediation. Should they request a re-test or a full reassessment?

```text
Full Reassessment
```

**Question 2:** What document governs whether re-testing is included in the original engagement?

```text
SOW
```

### Task 3 — Scoping the Re-Test Engagement

**Question 1:** What is the term for the period between report delivery and the re-test?

```text
Remediation Window
```

**Question 2:** What is the outcome recorded when a client formally decides not to fix a finding?

```text
Risk Accepted
```

### Task 4 — Pass, Fail, and Everything Between

**Question:** The original SQLi payload is blocked, but a variant still returns all user records. What is the re-test outcome?

```text
Fail
```

### Task 5 — Common Pitfalls in Re-Testing

**Question 1:** CVE-2023-43208 arose from an incomplete patch for which earlier CVE?

```text
CVE-2023-37679
```

**Question 2:** Which pitfall describes incomplete vendor patches?

```text
Incomplete Vendor Patches
```

### Task 6 — Verifying the SQLi Fix

**Question 1:** What HTTP response code is returned when submitting the original SQLi payload?

```text
200
```

**Question 2:** What URL path does the application redirect to when the alternative payload succeeds?

```text
/dashboard
```

**Question 3:** What is the overall re-test result for Finding F-01?

```text
Fail
```

### Task 7 — Evidence Collection and the Re-Test Report

**Question:** Which column captures the specific fix applied by the developer?

```text
Notes
```

### Task 8 — Conclusion

```text
No answer needed
```

## Key Concepts

### Re-Test vs. Full Reassessment

- **Re-Test:** Verifies whether previously identified vulnerabilities have been fixed.
- **Full Reassessment:** Evaluates the entire attack surface again, usually after significant infrastructure or application changes.

### Re-Test Outcomes

| Outcome | Meaning |
|---|---|
| Pass | The vulnerability and its root cause have been addressed. |
| Fail | The vulnerability remains exploitable. |
| Partial Pass | The risk has been reduced but not completely eliminated. |
| Risk Accepted | The client formally accepts the remaining risk. |

### Remediation Verification

A successful re-test must verify the actual root cause, not simply confirm that the original proof-of-concept payload is blocked.

For SQL Injection, parameterized queries are the recommended remediation instead of relying on blocklists.

### Evidence Collection

A professional re-test report should include:

- Finding ID and original severity.
- Remediation type.
- Re-test result.
- Evidence of successful remediation or continued exploitation.
- Notes describing the developer's changes.
- Date, target URL, and tools used.

## Practical Tools

- **Burp Suite:** HTTP History and Repeater for testing web requests.
- **Nmap:** Service and version detection.
- **WhatWeb:** Web technology identification.
- **Browser Developer Tools:** HTTP response and application behavior inspection.

## Main Takeaway

Blocking an exploit payload does not necessarily mean the vulnerability has been fixed.

A proper re-test must verify that the underlying vulnerability has been eliminated. Testing alternative payloads is essential to identify incomplete remediations and avoid false positives in security reports.

## Disclaimer

This write-up is intended for educational purposes and documents the answers and concepts covered in the TryHackMe room.

All practical testing should be performed only in authorized environments.

## Room Link

https://tryhackme.com/room/retesting
