# Enterprise SOC Lab

**A hybrid Microsoft enterprise environment built from scratch – on-premises Active Directory, Microsoft Entra ID and security monitoring – fully documented with screenshots, validation and real troubleshooting.**

![Status](https://img.shields.io/badge/status-in%20progress-blue) ![Windows Server 2022](https://img.shields.io/badge/Windows%20Server-2022-0078D4) ![Active Directory](https://img.shields.io/badge/Active%20Directory-corp.lab-0078D4) ![Entra ID](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4)

---

## About This Project

This repository documents the design, build and security configuration of a simulated enterprise network running in Oracle VirtualBox.

Every phase is implemented by hand, validated, and written up the way an enterprise change would be documented: objectives, configuration, evidence, troubleshooting and lessons learned.

The goal is to demonstrate practical skills across **Windows infrastructure, identity and access management, endpoint management and security operations**.

---

## Architecture

<img width="3000" height="1800" alt="Enterprise lab architecture" src="https://github.com/user-attachments/assets/a71a7e99-374b-4955-a0c0-a85c26ab294e" />

*Hybrid architecture: on-premises AD (corp.lab) on an isolated internal network, extending to Microsoft Entra ID, Microsoft 365 and Microsoft security services. Solid outlines are built; dashed outlines are planned.*

| Component | Details |
|---|---|
| Domain | `corp.lab` (NetBIOS: `CORP`) |
| Domain Controller | DC01 – Windows Server 2022 – AD DS, DNS, Group Policy, file services |
| Workstation | WIN10-01 – Windows 10 Enterprise – domain joined |
| Networks | `intnet` 192.168.10.0/24 (internal, no gateway) · `NatNetwork` 10.0.2.0/24 (internet) |
| Cloud | Microsoft Entra ID tenant |

---

## What's Been Built

### On-Premises Infrastructure

| Phase | Topic | Highlights | Status |
|:---:|---|---|:---:|
| 01 | [Lab Planning](docs/01-Lab-Planning/) | Network design, naming convention, VM sizing | ✅ |
| 02 | [Windows Server 2022 Installation](docs/02-Windows-Server-Installation/) | Dual-NIC design, static addressing, baseline updates | ✅ |
| 03 | [Active Directory Deployment](docs/03-Active-Directory/) | New forest, DNS, DC health validation with `dcdiag` | ✅ |
| 04 | [Windows 10 Domain Join](docs/04-Windows-10-Domain-Join/) | Domain join, Kerberos verification | ✅ |
| 05 | [Active Directory Administration](docs/05-Active-Directory-Administration/) | Department OU design, users, security groups | ✅ |
| 06 | [Enterprise File Server & AGDLP](docs/06-Enterprise-File-Server-%26-AGDLP/) | Share + NTFS permissions, AGDLP, Effective Access | ✅ |
| 07 | [Group Policy & Security Baseline | Defender AV, firewall, advanced audit policy](docs/07-Group-Policy-&-Security-Baseline)| 🚧 |

### Cloud Identity – Microsoft Entra ID

| Section | Topic | Status |
|:---:|---|:---:|
| — | [Lab Overview](docs/cloud/entra-ID/Enterprise-ID-Lab/) | ✅ |
| 1 | [Department Security Groups](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-01/) | ✅ |
| 2 | [Cloud User Creation (Joiner)](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-02/) | ✅ |
| 3 | [Member vs Guest Accounts](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-03/) | ✅ |
| 4 | [Administrative Roles & Least Privilege](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-04/) | ✅ |
| 5 | [Password Reset & Session Revocation](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-05/) | ✅ |
| 6 | [Leaver & Offboarding Workflow](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-06/) | ✅ |
| 7 | [Mover Process](docs/cloud/entra-ID/Enterprise-ID-Lab/Section-07/) | ✅ |
| 🔧 | [Failed Sign-In Investigation](docs/cloud/entra-ID/Enterprise-ID-Lab/Troubleshooting/Failed-Signin/) | ✅ |

Sections 2, 6 and 7 together cover the full **Joiner–Mover–Leaver (JML)** identity lifecycle.

---

## Real Problems Solved

Building the lab produced genuine faults. Each one was diagnosed and fixed during the build:

| Problem | Root Cause | Fix |
|---|---|---|
| Clients resolved the DC to the wrong IP; Group Policy failed (Event 1055) | DC01's DNS service was listening on, and registering, its NAT adapter address | Restricted DNS to the internal interface; removed stale records |
| Domain user denied access to a share despite correct group membership | Domain Local group missing from the folder's NTFS permissions | Re-applied `DL_IT_RW` – Modify; validated share and NTFS layers separately |
| Parent folder unintentionally shared | `C:\Shares` shared alongside the department folder | Removed the share – least privilege |
| Duplicate OU could not be deleted | Accidental deletion protection | Removed the protection only after confirming the OU was empty |
| Rebuilt workstation skipped the default Computers container | The rejoin reused the old computer account | Removed the stale object and rejoined cleanly |

---

## Skills Demonstrated

- **Windows Server & Active Directory:** AD DS, DNS, OU design, users and groups, AGDLP, Group Policy
- **Identity & Access Management:** Kerberos, least privilege, Entra ID roles, JML lifecycle, session revocation
- **Networking:** dual-homed design, static addressing, name resolution troubleshooting
- **Endpoint Security:** Microsoft Defender Antivirus policy, Windows Firewall, advanced audit policy
- **Troubleshooting:** `nslookup`, `nltest`, `dcdiag`, `gpresult`, `klist`, `Get-Acl`, Event Viewer
- **Documentation:** structured, evidence-based technical write-ups

---

## Roadmap

| Phase | Topic |
|:---:|---|
| 08 | Windows 11 client |
| 09 | Configuration Manager (SCCM) – site server, application deployment, patching, OSD |
| 10 | Hybrid identity – Entra Connect Sync |
| 11 | Microsoft Intune & co-management |
| 12 | Microsoft 365 & Conditional Access |
| 13 | Microsoft Defender for Endpoint |
| 14 | Splunk SIEM & Sysmon |
| 15 | Microsoft Sentinel |
| 16 | Attack simulation & incident response |

---

## Documentation Standard

Each phase follows the same structure: **Overview → Objectives → Environment → Implementation → Validation → Troubleshooting → Lessons Learned → SOC Analyst Perspective**.

The full index is in [`docs/`](docs/).

---

## Disclaimer

This project is built entirely in a personal lab environment for educational purposes. No production systems or third-party environments are used.
