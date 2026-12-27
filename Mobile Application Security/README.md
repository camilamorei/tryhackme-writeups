# Mobile Application Security

## Overview

This TryHackMe room introduces mobile application penetration testing, covering application architecture, testing methodologies, static and dynamic analysis, and common mobile vulnerabilities.

The practical challenge involves analysing Android APK and iOS IPA packages using MobSF to identify hardcoded credentials, exposed components, and insecure configurations.

## Learning Objectives

- Understand how mobile applications are structured.
- Learn mobile application penetration testing methodologies.
- Perform static analysis using MobSF.
- Understand dynamic analysis and runtime instrumentation.
- Identify common vulnerabilities from the OWASP Mobile Top 10.
- Analyse Android and iOS application packages.
- Discover hardcoded secrets and insecure configurations.

## Tasks and Answers

### Task 1 — Introduction

**Answer:**
```text
No answer needed
```

### Task 2 — How Mobile Applications Work

**Answers:**

1. Application configuration and permissions file:
```text
AndroidManifest.xml
```

2. Mobile operating system isolation model:
```text
Sandbox
```

### Task 3 — The Mobile Pentesting Methodology

**Answers:**

1. Number of testing phases:
```text
4
```

2. Testing approach with full source code and documentation access:
```text
White-box
```

### Task 4 — Static Analysis

**Answers:**

1. Open-source automated mobile static analysis tool:
```text
MobSF
```

2. OWASP Mobile Top 10 category covering hardcoded credentials:
```text
Improper Credential Usage
```

### Task 5 — Dynamic Analysis

**Answers:**

1. Tool used to bypass SSL pinning:
```text
Objection
```

2. Technique used to observe or modify a running application's behaviour:
```text
Runtime Instrumentation
```

### Task 6 — Common Mobile Vulnerabilities

**Answers:**

1. OWASP category covering sensitive data stored insecurely:
```text
Insecure Data Storage
```

2. Binary protection check for modified devices:
```text
Root and jailbreak detection
```

### Task 7 — Practical Challenge: Leaky Package

**Android APK Analysis**

1. Hardcoded API key:
```text
AIzaSyHX3mR9vKcT8nP2wY5dL0qJ7eZbFgVuN4o
```

2. Database password:
```text
Helix@2024!DBroot
```

3. Exported Activity without protection:
```text
com.tryhackme.leakypackage.AdminPanelActivity
```

**iOS IPA Analysis**

4. Info.plist key disabling App Transport Security:
```text
NSAllowsArbitraryLoads
```

5. Sensitive value found in internal_config.plist:
```text
HelixiOS_Secret_9mK2P!wX
```

### Task 8 — Conclusion

**Answer:**
```text
No answer needed
```

## Tools and Commands

### MobSF

Mobile Security Framework (MobSF) is an automated tool for analysing Android and iOS applications.

### APK Analysis

Useful commands for inspecting Android packages:

```bash
unzip -q LeakyPackage.apk -d apk
strings -a apk/classes3.dex
apktool d -f -s LeakyPackage.apk -o apk_decoded
```

### IPA Analysis

Useful commands for inspecting iOS packages:

```bash
unzip -q LeakyPackage.ipa -d ipa
plutil -p ipa/Payload/*.app/Info.plist
plutil -p ipa/Payload/*.app/internal_config.plist
```

## Key Concepts

- **APK:** Android application package format.
- **IPA:** iOS application package format.
- **AndroidManifest.xml:** Defines Android application components, permissions, and configuration.
- **Info.plist:** Stores iOS application configuration.
- **MobSF:** Automated mobile application security analysis framework.
- **Static Analysis:** Examining application code and files without executing the application.
- **Dynamic Analysis:** Examining an application while it is running.
- **SSL Pinning:** Restricts which certificates an application trusts.
- **Frida:** Dynamic instrumentation toolkit.
- **Objection:** Runtime mobile exploration toolkit.
- **OWASP Mobile Top 10:** Awareness list of common mobile application security risks.

## Security Recommendations

- Never hardcode sensitive credentials or API secrets in application packages.
- Protect exported Android components with appropriate permissions.
- Disable debugging in production builds.
- Keep App Transport Security enabled on iOS.
- Avoid storing sensitive information in plaintext.
- Implement proper authentication and authorization.
- Apply code obfuscation and tamper detection where appropriate.

## Disclaimer

This write-up is for educational purposes and documents techniques practised in the TryHackMe lab environment. Perform security testing only on systems you own or have explicit permission to assess.

## Room Link

[TryHackMe — Mobile Application Security](https://tryhackme.com/room/mobilesecurity)
