# Enterprise SOC Lab – Phase 04: Windows 10 Domain Join

---

# Project Overview

This phase focused on deploying a Windows 10 Enterprise workstation and joining it to the **corp.lab** Active Directory domain.

The workstation was configured with a static IP address on the internal enterprise network before being joined to the domain. Once joined, the computer was moved into the appropriate Organizational Unit (OU), allowing future Group Policy Objects (GPOs), security settings and administrative controls to be centrally managed through Active Directory.

Successfully joining the workstation established the first domain-connected endpoint within the Enterprise SOC Lab, creating the foundation for enterprise identity management, endpoint administration and future security monitoring.

---

# Objectives

The objectives of this phase were to:

- Deploy Windows 10 Enterprise.
- Configure network connectivity.
- Verify communication with the Domain Controller.
- Join the workstation to the **corp.lab** domain.
- Restart the workstation.
- Verify successful domain authentication.
- Move the computer into the Workstations Organizational Unit.
- Validate Kerberos authentication.

---

# Environment

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows 10 Enterprise |
| Workstation Name | WIN10-01 |
| Workstation IP Address | 192.168.10.20 |
| Domain | corp.lab |
| Domain Controller | DC01 |
| Internal Network | 192.168.10.0/24 |
| Authentication | Active Directory |

---

# Windows 10 Installation

Windows 10 Enterprise was installed as the first client workstation within the Enterprise SOC Lab.

Following installation, the Out-of-Box Experience (OOBE) was completed before configuring networking and preparing the workstation for domain integration.

> <img width="1021" height="841" alt="Windows 10 Desktop" src="https://github.com/user-attachments/assets/621b5c2e-d370-423b-9e56-3db112954e72" />


*Figure 1 – Windows 10 Enterprise successfully installed and ready for enterprise configuration.*

---

# Initial Configuration

The workstation was renamed **WIN10-01** in accordance with the enterprise naming convention established during the planning phase.

Using consistent workstation naming improves administration, inventory management and simplifies security investigations across enterprise environments.

> <img width="1022" height="846" alt="Computer Name (WIN10-01)" src="https://github.com/user-attachments/assets/390594ff-d483-4a70-bb04-10e0491cf918" />


*Figure 2 – Workstation renamed to WIN10-01 following the enterprise naming convention.*

---

# Virtual Machine Configuration

The workstation virtual machine was provisioned with sufficient hardware resources to support enterprise workloads while remaining lightweight enough to run efficiently alongside the Domain Controller.

The workstation was configured with:

- 4 GB Memory
- 2 Virtual CPUs
- 50 GB Virtual Disk
- Dual Network Adapters
  - NAT Network
  - Internal Network

> <img width="849" height="669" alt="VirtualBox Hardware Settings (WIN10-01)" src="https://github.com/user-attachments/assets/e8b04a46-b1f8-452d-a3a6-81cff820579e" />


*Figure 3 – VirtualBox hardware configuration assigned to the Windows 10 workstation.*

---

# Network Configuration

The workstation was configured with both a NAT adapter and an Internal Network adapter.

The Internal Network adapter was assigned a static IPv4 address and configured to use the Domain Controller as its preferred DNS server, allowing the workstation to locate Active Directory services.

> <img width="841" height="664" alt="Network Adapter Configuration" src="https://github.com/user-attachments/assets/c74e8de5-5d91-43e7-babc-e90775aa6b56" />


*Figure 4 – Windows 10 configured with NAT and Internal Network adapters.*

---

## Static IPv4 Configuration

The workstation was assigned a static IPv4 configuration to ensure reliable communication with the Domain Controller.

| Setting | Value |
|---------|-------|
| IP Address | 192.168.10.20 |
| Subnet Mask | 255.255.255.0 |
| Gateway | None |
| Preferred DNS | 192.168.10.10 |

> <img width="1024" height="770" alt="Static IPv4 Configuration " src="https://github.com/user-attachments/assets/878210d2-e67f-4ad0-b6cf-02c4e6dbe293" />
 

*Figure 5 – Static IPv4 configuration assigned to the workstation.*

---

## Network Connectivity Verification

Before joining the domain, network connectivity between the workstation and Domain Controller was verified.

Successful communication confirmed that DNS resolution and IP connectivity were functioning correctly.

Recommended verification commands included:

- `ping dc01`
- `ping corp.lab`
- `nslookup corp.lab`

><img width="1017" height="771" alt="Ping  nslookup verification" src="https://github.com/user-attachments/assets/3fec4ece-729d-4364-85c3-7b057395ec9f" />



*Figure 6 – Successful communication between WIN10-01 and DC01.*

---

# Joining the Domain

After verifying network connectivity, the workstation was joined to the **corp.lab** Active Directory domain using domain administrator credentials.

The workstation was restarted to complete the domain join process.

> <img width="1024" height="780" alt="Domain Join confirmation" src="https://github.com/user-attachments/assets/126ab1a9-ccd8-419d-9542-3551008bc4da" />


*Figure 7 – WIN10-01 successfully joined to the corp.lab domain.*

---

# Active Directory Verification

Following the restart, the workstation appeared within the Active Directory **Computers** container before being moved into the **Workstations** Organizational Unit.

This prepares the workstation for future Group Policy deployment and centralized administration.

> <img width="1041" height="985" alt="WIN10-01 visible in Active Directory Users and Computers" src="https://github.com/user-attachments/assets/206cc2ba-644a-43a3-bb28-0579c0b531ee" />
<img width="836" height="1058" alt="WIN10-01 visible in Active Directory Users and Computers moved to Workstation" src="https://github.com/user-attachments/assets/adbc9963-95fb-4787-a0b1-f8c70409d672" />



*Figure 8 – WIN10-01 visible within Active Directory.*

---

# Domain User Authentication

The workstation was tested by signing in using a domain user account.

Successful authentication confirmed communication with the Domain Controller and proper Active Directory integration.

> <img width="1028" height="773" alt="Domain User Login" src="https://github.com/user-attachments/assets/a051fc03-607b-4383-8c01-618412c88bde" />


*Figure 9 – Successful domain user logon.*

---

# Kerberos Authentication Verification

Kerberos tickets were verified using the `klist` command.

The presence of a valid Ticket Granting Ticket (TGT) confirmed that Kerberos authentication was functioning correctly following the domain join.

> <img width="1027" height="772" alt="Kerberos `klist` output" src="https://github.com/user-attachments/assets/20a6d255-d91d-40d7-bd4f-9af2e3981f17" />


*Figure 10 – Kerberos Ticket Granting Ticket successfully issued after domain authentication.*

---

# Next Phase

The next phase focuses on Active Directory administration, including creating Organizational Units, users, security groups and implementing the AGDLP permission model.

---

# SOC Analyst Perspective

Joining endpoints to Active Directory establishes centralized identity management and authentication across the enterprise.

From a SOC perspective, domain-joined systems generate significantly richer security telemetry than standalone workstations. Authentication events, Kerberos activity, Group Policy processing and user logon events become available for monitoring within Microsoft Defender for Endpoint and Microsoft Sentinel. These logs provide valuable evidence during threat hunting, incident response and forensic investigations, enabling analysts to correlate activity across users, devices and services.
