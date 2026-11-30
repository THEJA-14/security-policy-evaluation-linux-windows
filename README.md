# Security Policy Evaluation on Linux and Windows

An Ethical Hacking mini-project evaluating how three progressively stricter
security policy configurations affect **security**, **performance**,
**usability**, and **administrative complexity** on both Linux (Ubuntu)
and Windows (Windows 10).

## Overview

Three configurations — **Baseline (A)**, **Moderate (B)**, and **Strict (C)**
— were applied and tested across three policy areas on each OS:

- **Password & Account Lockout Policy**
- **Firewall Policy**
- **Access Control & Service Hardening**

Each configuration was tested against synthetic attack scenarios run from a
Kali Linux attacker VM, and security posture was scored using Lynis.

## Tools Used

| Purpose | Tool |
| --- | --- |
| Brute-force testing | Hydra |
| Port/service scanning | Nmap |
| Security hardening score | Lynis |
| Linux account/lockout policy | PAM (`pam_faillock`, `pam_pwquality`) |
| Linux firewall | ufw |
| Linux access control | AppArmor |
| Windows account/lockout policy | Local Security Policy (`secpol.msc`) |
| Windows firewall | Windows Defender Firewall |
| Windows auditing | Event Viewer |

## Lab Setup

- **Attacker:** Kali Linux (VMware)
- **Linux target:** Ubuntu (`ubuntu-target`)
- **Windows target:** Windows 10

## Key Results

- Security (Lynis hardening index) improved from **58 → 60 → 63** as
  configurations moved from Baseline to Strict.
- Moderate hardening (Config B) defeated brute-force attacks and collapsed
  the open attack surface to a single required port, with minimal usability
  cost.
- Strict hardening (Config C) added further security but with more login
  friction and administrative overhead.

## Repository Structure

```
├── linux/           # PAM, ufw, AppArmor configs and test evidence
├── windows/         # secpol.msc, firewall, and access control evidence
├── screenshots/     # Organized by Area and Configuration (A/B/C)
└── report/          # Final project report
```

## Team

- Ravitheja K L
- Vikas Sajwan
- Ankit Bhatkar

**Guide:** Leela Krishna

## Conclusion

Layered security hardening produces measurable, consistent improvements in
resistance to brute-force attacks, network reconnaissance, and privilege
escalation on both Linux and Windows. Moderate hardening (Config B) offers
the best practical balance of security and usability; Strict hardening
(Config C) is recommended for high-value or internet-facing systems.
