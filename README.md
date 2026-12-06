![CyberRed — Offensive Security](assets/cyberred-banner.svg)

# CyberRed

![Track](https://img.shields.io/badge/TRACK-OFFENSIVE_SECURITY-b91c3c?style=flat-square) ![Alignment](https://img.shields.io/badge/CEH-v13-881337?style=flat-square) ![License](https://img.shields.io/badge/LICENSE-MIT-4b5563?style=flat-square)

**Offensive Security & Ethical Hacking | CyberForge Cyber Range**

Hands-on, independent security engineering training. Principles first. Tools second. Demonstrate competency rather than merely complete a walkthrough.

## CyberForge lab architecture

One shared cyber range, three security disciplines. CyberRed uses a segmented Proxmox VE environment for authorized offensive assessments, while CyberBlue provides defensive visibility and CyberPurple is planned for integrated control validation.

![CyberForge logical range architecture](assets/cyberforge-lab-overview.svg)

| Security zone | Existing baseline | Proposed expansion |
|---|---|---|
| Offensive | Kali Linux | Parrot Security OS |
| Target systems | Windows 11 test endpoint | Windows Server AD DS/DNS and separate domain-joined Windows 11 workstation |
| Defensive | Ubuntu SOC, Linux Mint | Additional telemetry as training requires |

**Resource orchestration:** The planned Red, Blue and Purple operating profiles start only the workloads required for an exercise. Cross-zone access must be explicitly scoped and validated; no unrestricted routing is implied. This public architecture omits internal addresses and management details. Existing inventory reflects the documented baseline, not a live host audit.

## Training methodology

![Assessment lifecycle](cyberred-module-01/assets/assessment-lifecycle.svg)

All exercises are restricted to explicitly authorized, isolated lab assets. No third-party targets, secrets or proprietary course materials.

## Training command center

[![Module 01 — Ethical Hacking Fundamentals](cyberred-module-01/assets/module-01-banner.svg)](cyberred-module-01/README.md)

| Module | Training domain | Status |
|---|---|---|
| [01](cyberred-module-01/README.md) | Ethical Hacking & Offensive Security Fundamentals | Training guide available |
| 02 | Footprinting and Reconnaissance | Planned |
| 03 | Scanning Networks | Planned |
| 04 | Enumeration | Planned |
| 05 | Vulnerability Analysis | Planned |
| 06 | System Hacking | Planned |
| 07 | Malware Threats | Planned |
| 08 | Sniffing | Planned |

Each module includes principles, lab prerequisites, controlled exercises, validation, independent qualification and sanitized portfolio evidence.

## CyberForge ecosystem

| Track | Mission |
|---|---|
| CyberForge | Shared range infrastructure and orchestration |
| **CyberRed** | Offensive security and authorized assessments |
| [CyberBlue](https://github.com/AnthonyKSec/CyberBlue) | Defensive security and SOC engineering |
| CyberPurple (planned) | Adversary simulation and control validation |

## Status

Module 01 training guide published. No lab qualification or new infrastructure deployment is claimed.

## License

Original content: [MIT License](LICENSE). Third-party resources retain their respective licenses. This independent project is not an official EC-Council course.
