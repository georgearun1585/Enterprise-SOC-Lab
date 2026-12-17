# Documentation

Welcome to the documentation for the **Enterprise SOC Lab** project.

This repository documents the design, implementation, administration, and security configuration of a Windows enterprise environment built from the ground up using Oracle VirtualBox.

The project is designed to demonstrate practical skills in:

- Windows Server Administration
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy
- Enterprise File Services
- Windows Client Administration
- Identity and Access Management
- Microsoft Defender
- Security Operations Centre (SOC) fundamentals
- Security Monitoring and Incident Response

Rather than simply documenting completed tasks, each phase explains the planning, implementation, validation, and security considerations behind the configuration. The goal is to mirror the documentation standards commonly used within enterprise IT environments while showcasing practical administration and cybersecurity skills.

---

# Documentation Structure

## On-Premises Infrastructure

| Phase | Description | Status |
|------|-------------|:------:|
| 01 | [Lab Planning](01-Lab-Planning/) | ✅ Complete |
| 02 | [Windows Server 2022 Installation](02-Windows-Server-Installation/) | ✅ Complete |
| 03 | [Active Directory Deployment]([03-Active-Directory/](https://github.com/georgearun1585/Enterprise-SOC-Lab/blob/main/docs/03-Active-Directory/%20README.md)) | ✅ Complete |
| 04 | [Windows 10 Domain Join](04-Windows-10-Domain-Join/) | ✅ Complete |
| 05 | [Active Directory Administration](05-Active-Directory-Administration/) | ✅ Complete |
| 06 | [Enterprise File Server & AGDLP](06-Enterprise-File-Server-%26-AGDLP/) | ✅ Complete |
| 07 | Group Policy & Security Baseline | 🚧 In Progress |

## Cloud Identity – Microsoft Entra ID

| Section | Description | Status |
|------|-------------|:------:|
| — | [Entra ID Identity Lab – Overview](cloud/entra-ID/Enterprise-ID-Lab/) | ✅ Complete |
| 1 | [Department Security Groups](cloud/entra-ID/Enterprise-ID-Lab/Section-01/) | ✅ Complete |
| 2 | [Cloud User Creation](cloud/entra-ID/Enterprise-ID-Lab/Section-02/) | ✅ Complete |
| 3 | [Member vs Guest Accounts](cloud/entra-ID/Enterprise-ID-Lab/Section-03/) | ✅ Complete |
| 4 | [Administrative Roles & Least Privilege](cloud/entra-ID/Enterprise-ID-Lab/Section-04/) | ✅ Complete |
| 5 | [Password Reset & Session Revocation](cloud/entra-ID/Enterprise-ID-Lab/Section-05/) | ✅ Complete |
| 6 | [Leaver & Offboarding Workflow](cloud/entra-ID/Enterprise-ID-Lab/Section-06/) | ✅ Complete |
| 7 | [Mover Process](cloud/entra-ID/Enterprise-ID-Lab/Section-07/) | ✅ Complete |
| 🔧 | [Troubleshooting – Failed Sign-In Investigation](cloud/entra-ID/Enterprise-ID-Lab/Troubleshooting/Failed-Signin/) | ✅ Complete |
## Roadmap

| Phase | Description | Status |
|------|-------------|:------:|
| 08 | Windows 11 Client | ⬜ Planned |
| 09 | Configuration Manager (SCCM) – Site, Apps, Patching, OSD | ⬜ Planned |
| 10 | Hybrid Identity – Entra Connect Sync | ⬜ Planned |
| 11 | Microsoft Intune & Co-Management | ⬜ Planned |
| 12 | Microsoft 365 & Conditional Access | ⬜ Planned |
| 13 | Microsoft Defender for Endpoint | ⬜ Planned |
| 14 | Splunk SIEM & Sysmon | ⬜ Planned |
| 15 | Microsoft Sentinel | ⬜ Planned |
| 16 | Attack Simulation & Incident Response | ⬜ Planned |

---

# Project Goals

The Enterprise SOC Lab has been designed to:

- Build a realistic Windows enterprise environment.
- Demonstrate enterprise Windows administration skills.
- Implement industry-standard Active Directory design principles.
- Develop practical experience with identity and access management.
- Produce realistic security telemetry for SOC investigations.
- Document every implementation step using professional technical documentation.
- Create a portfolio that reflects enterprise IT and cybersecurity practices.

---

# Documentation Standard

Each phase follows a consistent documentation structure:

- Project Overview
- Objectives
- Environment
- Implementation
- Validation
- Troubleshooting *(where applicable)*
- Snapshot *(where applicable)*
- Next Phase
- SOC Analyst Perspective

This consistent format makes the project easy to navigate while demonstrating structured documentation practices commonly used in enterprise environments.

---

# Repository Structure

```text
docs/
├── 01-Lab-Planning
├── 02-Windows-Server-Installation
├── 03-Active-Directory-Deployment
├── 04-Active-Directory-Administration
├── 05-Windows-10-Domain-Join
├── 06-Enterprise-File-Server-AGDLP
└── 07-Group-Policy
```

---

# About This Project

This lab is being developed as a long-term learning and portfolio project to demonstrate practical enterprise Windows administration and cybersecurity skills.

Every configuration is implemented manually, validated, documented, and version controlled through GitHub to reflect a structured and repeatable deployment process.
