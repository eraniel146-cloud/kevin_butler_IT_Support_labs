# Security+ SY0-701 — Lab 09: Threats, Vulnerabilities, and Mitigations

## Objective
Understand common cybersecurity threats, vulnerabilities, attack methods, and practical security mitigations.

## 1. Key Security Concepts

- **Threat:** A potential source of harm to a system or organization.
- **Vulnerability:** A weakness that can be exploited.
- **Exploit:** A method used to take advantage of a vulnerability.
- **Risk:** The potential for a threat to exploit a vulnerability and cause harm.
- **Mitigation:** An action taken to reduce risk.

## 2. Threat Actors and Motivations

Common threat actors include:
- Cybercriminals
- Nation-state actors
- Hacktivists
- Malicious insiders
- Script kiddies

Common motivations include financial gain, espionage, political influence, revenge, disruption, and competitive advantage.

## 3. Common Attack Types

- **Phishing:** Fraudulent messages designed to steal information or credentials.
- **Brute-force:** Repeated password attempts to gain unauthorized access.
- **Man-in-the-middle (MITM):** Intercepting communications between two parties.
- **Ransomware:** Encrypting or locking data and demanding payment.
- **SQL injection:** Inserting malicious SQL commands into application input to manipulate a database.
- **Distributed Denial of Service (DDoS):** Overwhelming a service with traffic from multiple sources.

## 4. Security Mitigations

- Regular security patching
- Multifactor authentication (MFA)
- Endpoint protection and antivirus
- Host-based firewalls
- Strong password policies
- Network segmentation
- Security awareness training
- Regular vulnerability assessments

## 5. Hands-On Exercise

### Ubuntu Server — Patch Management

Command used:

`sudo apt list --upgradable`

**Finding:** Ubuntu reported software packages and utilities with available updates.

**Security significance:** Outdated software may contain known vulnerabilities that attackers can exploit.

**Mitigation:** Apply vendor security updates and maintain a regular patching schedule.

Note: Available updates were identified; installation was not performed during this exercise.

### Windows 11 — Endpoint Protection

Navigated to:

Windows Security → Virus & threat protection

**Findings:**
- No current threats reported.
- Security intelligence last updated December 31, 2026.

**Mitigation demonstrated:** Endpoint protection and current security intelligence help detect and defend against malicious software.

### Windows 11 — Firewall Protection

Navigated to:

Windows Security → Firewall & network protection

**Findings:**
- Domain firewall: On
- Private firewall: On
- Public firewall: On

**Mitigation demonstrated:** Windows Defender Firewall provides host-based network traffic filtering across the three network profiles.

## 6. Security Principles Demonstrated

- **Defense in depth:** Using multiple security controls to protect systems.
- **Patch management:** Reducing exposure to known vulnerabilities.
- **Endpoint protection:** Detecting and preventing malicious activity.
- **Firewall protection:** Controlling network traffic.
- **Strong authentication:** MFA helps prevent unauthorized account access.

## 7. Exam Practice Results

Completed a 10-question assessment covering:

- Insider threats
- Vulnerabilities and exploits
- Risk mitigation
- Phishing
- Brute-force attacks
- Man-in-the-middle attacks
- Ransomware
- SQL injection
- DDoS
- Multifactor authentication

**Assessment result: 10/10 correct.**

## 8. Skills Demonstrated

- Identifying common cybersecurity threats and attack methods.
- Recognizing vulnerabilities and associated risks.
- Checking for available Linux software updates.
- Navigating Windows Security.
- Verifying endpoint protection status.
- Checking Windows Firewall profiles.
- Identifying appropriate security mitigations.

**Lab Status:** Completed