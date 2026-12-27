# DevSecOps Basics – TryHackMe

## Overview

This room introduces the evolution of software development practices, the DevOps movement, and the importance of integrating security throughout the Software Development Lifecycle (SDLC).

It explores the concepts of Agile, Waterfall, DevOps, Shifting Left, DevSecOps culture, and the importance of collaboration between development, operations, and security teams.

## Learning Objectives

- Understand the evolution of software development methodologies.
- Learn the principles behind DevOps.
- Understand the DevOps infinite loop.
- Learn the concept of Shifting Left.
- Understand how security integrates into the development lifecycle.
- Explore DevSecOps culture and collaboration.
- Identify common challenges when implementing DevSecOps.

## Tasks and Answers

### Task 1 – Introduction

- No answer needed.

### Task 2 – DevOps: A New Era

| Question | Answer |
|---|---|
| Methodology based on self-organising teams | `Agile` |
| Methodology based on automation and integration | `DevOps` |
| Traditional project management approach | `Waterfall` |
| What does DevOps emphasize? | `Building trust` |

### Task 3 – The Infinite Loop

| Question | Answer |
|---|---|
| Automated testing and frequent code merging | `CI/CD` |
| Collecting performance and stability data | `Monitoring` |
| Provisioning infrastructure through reusable code | `IaC` |

### Task 4 – Shifting Left

| Question | Answer |
|---|---|
| Accounting for security from the earliest development stages | `Shift Left` |
| Development approach integrating security throughout the lifecycle | `DevSecOps` |

### Task 5 – DevSecOps: Security Shifts Left

| Question | Answer |
|---|---|
| Challenge that leads to a siloed culture | `Security Silos` |
| Challenge affecting risk prioritization | `Lack of Visibility & Prioritisation` |
| Challenge caused by overcomplicated security processes | `Stringent Processes` |

### Task 6 – DevSecOps Culture

| Question | Answer |
|---|---|
| How to make security scalable | `Promote autonomy of teams` |
| How to support teams in understanding risk and educating on security flaws | `Visibility and Transparency` |
| Key factors for flexibility | `Understanding and Empathy` |

### Task 7 – Exercise: Fuel Trouble

| Question | Answer |
|---|---|
| Software Development Model in Comic 1 | `Waterfall` |
| Software Development Model in Comic 2 | `Agile` |
| Software Development Model in Comic 3 | `DevOps` |
| Final flag | `THM{ONE_TWO_THREE}` |

### Task 8 – Conclusion

- No answer needed.

## Key Concepts

### Waterfall

Waterfall is a traditional software development methodology that follows a sequential process.

Each development phase must generally be completed before the next one begins.

Typical phases include:

1. Requirements.
2. Design.
3. Implementation.
4. Testing.
5. Deployment.
6. Maintenance.

### Agile

Agile is an iterative development methodology focused on collaboration, flexibility, and continuous improvement.

It allows teams to adapt to changing requirements and deliver software incrementally.

### DevOps

DevOps combines development and operations practices to improve collaboration and automate software delivery.

Its main objectives include:

- Continuous Integration.
- Continuous Delivery.
- Automation.
- Monitoring.
- Collaboration.
- Faster and more reliable deployments.

### The DevOps Infinite Loop

The DevOps lifecycle is commonly represented as a continuous loop:

1. Plan.
2. Code.
3. Build.
4. Test.
5. Release.
6. Deploy.
7. Operate.
8. Monitor.

This loop encourages continuous feedback and improvement.

### Shifting Left

Shifting Left means introducing activities such as security testing and quality assurance earlier in the development lifecycle.

Finding vulnerabilities earlier generally reduces remediation costs and prevents insecure code from reaching production.

### DevSecOps

DevSecOps integrates security into DevOps practices.

Instead of treating security as a final checkpoint, it makes security a shared responsibility throughout the development process.

Important practices include:

- Static Application Security Testing (SAST).
- Dynamic Application Security Testing (DAST).
- Software Composition Analysis (SCA).
- Infrastructure as Code security.
- Automated security testing.
- Dependency vulnerability scanning.
- Secret detection.

## Security Takeaways

- Security should be integrated from the beginning of development.
- Development, operations, and security teams should collaborate.
- Automation helps make security scalable.
- Visibility and transparency improve risk awareness.
- Teams need autonomy and appropriate security guidance.
- Continuous testing helps identify vulnerabilities before deployment.
- Empathy and communication are essential for building a strong DevSecOps culture.

## Disclaimer

This write-up documents an authorized TryHackMe educational room. The concepts and techniques are presented for educational purposes.

## Room Link

https://tryhackme.com/room/devsecopsbasics
