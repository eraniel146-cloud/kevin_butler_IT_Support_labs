# Security+ SY0-701 — Lab 11: Cloud Security and Shared Responsibility

## Objective
Understand cloud service models, shared responsibility, and security controls used to protect cloud environments.

## Key Concepts

- **IaaS (Infrastructure as a Service):** Customer manages operating systems, applications, and configurations. Provider manages physical infrastructure.
- **PaaS (Platform as a Service):** Provider manages the platform and infrastructure; customer manages applications and data.
- **SaaS (Software as a Service):** Provider manages the application and underlying infrastructure; customer manages users, access, and data.
- **Shared Responsibility Model:** Cloud provider and customer each have security responsibilities.
- **Public Cloud:** Cloud services delivered over shared provider infrastructure.
- **Private Cloud:** Cloud infrastructure dedicated to one organization.
- **Hybrid Cloud:** Combines public and private cloud environments.
- **CASB (Cloud Access Security Broker):** Provides visibility and security policy enforcement for cloud applications.
- **Container:** Packages an application and its dependencies in an isolated environment.
- **Serverless Computing:** Provider manages the underlying servers while the customer focuses on application code and data.

## Hands-On Security Exercise

### Scenario: Microsoft 365 Account Security

Reviewed a simulated account compromise and employee access scenario.

### Security Checks and Responses

1. Review recent sign-in activity for unfamiliar locations, devices, and IP addresses.
2. Reset compromised account passwords.
3. Revoke active sessions.
4. Verify MFA (Multifactor Authentication) is enabled.
5. Apply least privilege to user permissions.
6. Use Conditional Access to evaluate device compliance and access conditions.
7. Protect cloud-stored data through encryption.
8. Use SIEM (Security Information and Event Management) to collect and analyze security events.
9. Use CASB controls to monitor cloud application usage.
10. Disable departing employees' accounts and revoke active sessions.

**Exercise note:** These were conceptual scenario-based exercises. No Microsoft 365 tenant was accessed or modified.

## Findings and Security Relevance

- Cloud security responsibilities vary by service model.
- IaaS provides customers with the greatest operating system control.
- SaaS providers manage the underlying infrastructure, but customers remain responsible for their data and access.
- MFA, Conditional Access, encryption, and least privilege help reduce unauthorized access.
- SIEM and CASB capabilities support cloud security monitoring and policy enforcement.

## Security+ Exam Connections

- Cloud service models: IaaS, PaaS, and SaaS.
- Shared responsibility.
- Public, private, and hybrid cloud.
- Cloud access security.
- Identity and access management.
- MFA and Conditional Access.
- Cloud monitoring and encryption.

## Portfolio Status

- Lab completed.
- Knowledge check: 8/10.
- Hands-on scenario exercise: 10/10.
- Security+ SY0-701 exam preparation in progress; certification not yet earned.