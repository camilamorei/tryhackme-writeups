# The Blue Team Perspective – TryHackMe

## Overview

This room explores cybersecurity from the defender's perspective, introducing Security Operations Center (SOC) workflows, SIEM platforms, log analysis, incident response, and threat intelligence.

The practical investigation uses Splunk and security event data to identify attacker activity, investigate suspicious requests, and understand how defenders detect and respond to attacks.

## Learning Objectives

- Understand SOC structures, roles, and responsibilities.
- Learn SIEM fundamentals using Splunk.
- Analyze Windows Event Logs and web server logs.
- Recognize common attack patterns.
- Understand the incident response lifecycle.
- Learn MITRE ATT&CK and the Pyramid of Pain.
- Investigate a simulated attack against Wayne Corp.

## Tasks and Answers

### Task 1 – Introduction

- No answer needed.

### Task 2 – Inside the SOC: How Defenders Operate

| Question | Answer |
|---|---|
| SOC challenge illustrated by the Target breach | `Alert Fatigue` |
| Metric measuring the average time between initial compromise and detection | `MTTD` |

### Task 3 – Your First SIEM: Navigating Splunk

| Question | Answer |
|---|---|
| Splunk field that classifies ingested data | `sourcetype` |
| Number of distinct sourcetypes | `22` |
| BOTSv1 dataset generation date | `August 2016` |

### Task 4 – Reading the Logs: Attack Patterns in Event Data

| Question | Answer |
|---|---|
| Source IP with the highest number of IPS-triggered signatures | `40.80.148.42` |
| IP generating more than 100 HTTP 404 responses | `40.80.148.42` |

### Task 5 – When Things Go Wrong: The Incident Response Lifecycle

| Question | Answer |
|---|---|
| NIST phase before an incident is detected | `Preparation` |
| Phase that failed during the SolarWinds SUNBURST incident | `Detection and Analysis` |

### Task 6 – Know Your Enemy: Threat Intelligence Basics

| Question | Answer |
|---|---|
| Third level of specificity below techniques | `Sub-techniques` |
| Pyramid of Pain layer that causes the greatest difficulty for attackers | `TTPs` |
| MITRE ATT&CK technique for executing commands through scripting interpreters | `T1059` |

### Task 7 – Putting It All Together: The Wayne Corp Investigation

| Question | Answer |
|---|---|
| Primary external attacker IP | `40.80.148.42` |
| URI receiving the most POST requests | `/joomla/index.php/component/search/` |
| Final flag | `THM{Blue-T34M-Perspective}` |

### Task 8 – Conclusion

- No answer needed.

## Key Concepts

### Security Operations Center (SOC)

A SOC is responsible for monitoring, detecting, analyzing, and responding to security incidents.

Common SOC responsibilities include:

- Security monitoring.
- Alert triage.
- Threat detection.
- Incident investigation.
- Incident response.

### SIEM – Security Information and Event Management

A SIEM collects and correlates security events from multiple sources to help analysts identify suspicious activity.

Splunk is a platform used to search, analyze, and visualize machine-generated data.

Important Splunk concepts:

- `sourcetype`: Classifies the format of ingested data.
- `source`: Identifies where the data originated.
- `index`: Organizes stored event data.
- `host`: Identifies the machine that generated the event.

### Log Analysis

Logs provide evidence of activities occurring across systems and applications.

Examples of suspicious behavior include:

- Repeated failed authentication attempts.
- Unusual HTTP requests.
- Excessive HTTP 404 responses.
- Unexpected external connections.
- Suspicious process execution.

### Incident Response Lifecycle

The NIST incident response lifecycle includes:

1. Preparation.
2. Detection and Analysis.
3. Containment, Eradication, and Recovery.
4. Post-Incident Activity.

### Threat Intelligence

Threat intelligence helps defenders understand adversaries, their techniques, and their behavior.

Important frameworks:

- **MITRE ATT&CK:** A knowledge base of adversary tactics, techniques, and procedures.
- **Pyramid of Pain:** Describes how difficult it is for attackers to change indicators and behaviors after defenders detect them.

The Pyramid of Pain includes:

1. Hash Values.
2. IP Addresses.
3. Domain Names.
4. Network/Host Artifacts.
5. Tools.
6. TTPs.

## Tools and Technologies

- Splunk
- SIEM
- Windows Event Logs
- Web Server Logs
- MITRE ATT&CK
- Pyramid of Pain
- NIST Incident Response Framework

## Security Takeaways

- Effective monitoring is essential for detecting attacks.
- Alert fatigue can cause important security events to be overlooked.
- Log analysis helps identify suspicious behavior and reconstruct attack activity.
- SIEM platforms centralize security data and improve detection capabilities.
- Incident response requires structured procedures.
- Threat intelligence helps organizations understand and anticipate adversary behavior.
- Red and Blue Teams can work together through Purple Team exercises to improve security controls.

## Disclaimer

This write-up documents an authorized TryHackMe educational environment. All techniques and investigations are intended for learning and authorized security testing.

## Room Link

https://tryhackme.com/room/theblueteamperspective
