# Security+ SY0-701 — Lab 10: Security Architecture and Network Design

## Objective
Understand network segmentation, DMZs, VLANs, Zero Trust, VPNs, and defense in depth.

## 1. Key Concepts
- **Network segmentation:** Divides a network into separate sections to limit access and contain threats.
- **DMZ (Demilitarized Zone):** Isolates public-facing servers from internal systems.
- **VLAN (Virtual Local Area Network):** Logically separates devices on a shared physical network.
- **Zero Trust:** Requires verification of users and devices before granting access.
- **Defense in depth:** Uses multiple layers of security controls.
- **Honeypot:** A decoy system designed to attract and detect attackers.
- **NAC (Network Access Control):** Evaluates devices before granting network access.
- **Microsegmentation:** Applies security boundaries to individual workloads or systems.
- **VPN (Virtual Private Network):** Provides an encrypted connection for remote access.

## 2. Hands-On Lab Environment
- Ubuntu Server: `192.168.64.6`
- Windows 11: `192.168.64.9`
- Domain: `butlerlab.local`
- Both systems currently share the `192.168.64.0/24` subnet.

## 3. Practical Exercises and Findings

1. Identified that the Ubuntu server and Windows workstation share the same subnet.
2. Reviewed how a DMZ isolates public-facing servers from internal systems.
3. Identified VLANs as a method of logical network segmentation.
4. Identified VPNs as a means of protecting remote connections over public networks.

**Note:** These were security architecture exercises. No VLAN, DMZ, or VPN was configured in the lab.

## 4. Security+ Exam Connections
- Network segmentation
- DMZ architecture
- VLANs
- Zero Trust
- Defense in depth
- Honeypots
- Network Access Control
- Microsegmentation
- VPN encryption

**Portfolio status:** Exam preparation in progress; certification not yet earned.