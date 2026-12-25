NoScope: Finding RCE
Overview
This room explores the discovery and exploitation of a Remote Code
Execution (RCE) vulnerability in Alf.io, an open-source event management
platform built with Java and Spring Boot.

The room focuses on CVE-2026-35482, a vulnerability involving a
JavaScript sandbox escape in Mozilla Rhino. It demonstrates how an
insecurely exposed Java class reference can bypass sandbox restrictions
and allow arbitrary operating system command execution.

Throughout the room, I explored how NoScope uses AI-powered autonomous
penetration testing to identify vulnerabilities, validate exploits, and
demonstrate their real-world impact.
What I Learned
AI-Powered Penetration Testing
Learned how NoScope automates security assessments using specialized AI
agents to map attack surfaces, identify potential vulnerabilities,
generate targeted payloads, and validate findings.
Understanding CVE-2026-35482
Studied a Remote Code Execution vulnerability affecting vulnerable
versions of Alf.io.

The vulnerability originates from the returnClass object exposed to
JavaScript extension scripts. This object allows access to Java classes
through Class.forName(), bypassing the sandbox's blacklist-based
security restrictions.
JavaScript Sandbox Escape
Explored how the Mozilla Rhino JavaScript engine isolates scripts from
the underlying Java Virtual Machine (JVM).

Learned why blacklist-based filtering can be insufficient when dangerous
functionality remains accessible through alternative references and
reflection.
Java Reflection and Remote Code Execution
Investigated how Java reflection can be abused to access restricted
functionality.

The exploitation process involved: - Accessing Java classes through
returnClass.forName(). - Loading java.lang.Runtime. - Obtaining the
Runtime instance through reflection. - Calling Runtime.exec() to
execute operating system commands.
Exploiting Alf.io Extensions
Practiced exploiting the vulnerability through Alf.io's administration
panel and extension system.

Learned how to register a malicious extension and configure it to
execute when the EVENT_STATUS_CHANGE event is triggered.
Reverse Shell
Applied the vulnerability to achieve remote command execution and
establish a reverse shell connection with the target machine.

This exercise demonstrated how an application-level sandbox escape can
lead to operating system-level command execution.
Tools and Technologies
- NoScope: AI-powered autonomous penetration testing.
- Mozilla Rhino: JavaScript engine used for script execution.
- Java Reflection: Accessing Java classes and methods dynamically.
- Netcat: Listening for incoming reverse shell connections.
- Python HTTP Server: Hosting the reverse shell script.
- Bash: Executing the reverse shell payload.
- Alf.io: Vulnerable event management application.
Practical Experience
During the practical exercises, I investigated a vulnerable Alf.io
instance running version 2.0-M5-2509-1.

The challenge involved understanding the vulnerability, registering a
malicious extension through the administration panel, and triggering its
execution through an event status change.

I also observed how NoScope independently identified and validated the
vulnerability, demonstrating the potential of autonomous AI-driven
security testing.
Key Takeaways
This room demonstrated how insecure sandbox implementations can expose
critical functionality and lead to complete compromise of an application
server.

It reinforced the importance of secure JavaScript sandboxing, proper
access control, safe handling of Java reflection, and avoiding security
mechanisms based solely on blacklists.

It also provided practical insight into AI-assisted penetration testing
and how automated vulnerability discovery can help identify and validate
security issues.

Platform: TryHackMe
Category: Offensive Security / Web Exploitation
Vulnerability: CVE-2026-35482
Target: Alf.io
Status: Completed
