# Active Directory Deployment

## Project Overview

This phase of the Enterprise SOC Lab focused on deploying the core identity infrastructure for the environment.

A new Active Directory forest was created using Windows Server 2022. The server was promoted to the first Domain Controller within the new domain, providing centralised authentication, authorisation, DNS services, and directory management for all future domain-joined systems.

This deployment forms the foundation of the enterprise environment that will be expanded throughout the remainder of the project.

---

## Objectives

- Deploy Windows Server 2022
- Configure a static IP address
- Install Active Directory Domain Services (AD DS)
- Install the DNS Server role
- Create a new Active Directory forest
- Verify Domain Controller health
- Establish a baseline snapshot before additional configuration

---

## Environment

| Component | Configuration |
|----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows Server 2022 |
| Server Name | DC01 |
| Domain Name | corp.lab |
| NetBIOS Name | CORP |
| Domain Role | Domain Controller |
| DNS | Installed |
| Active Directory | Installed |

---

## Network Configuration

| Setting | Value |
|---------|-------|
| Internal IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | Local Domain Controller |
| Internal Network | VirtualBox Internal Network |

---

## Validation

The deployment was validated using Microsoft's built-in diagnostic tools.

Health checks performed included:

- Domain Controller advertising
- Active Directory connectivity
- SYSVOL availability
- NETLOGON share
- RID Manager
- Replication status
- Service health

The environment successfully passed the primary health validation checks required for continued deployment.

---

## Snapshot

A VirtualBox snapshot was created immediately following successful validation of the Domain Controller.

This snapshot represents the baseline state of the Active Directory environment before users, organisational units, Group Policy Objects, or client workstations are introduced.

---

## Next Phase

The next stage of the project will focus on:

- Active Directory organisational design
- Organisational Units (OUs)
- User accounts
- Security groups
- Domain administration
- Windows 10 domain join

- ---

## SOC Analyst Perspective

Although this phase focused on infrastructure deployment, several security-relevant events occurred during the promotion of the Domain Controller.

Key activities included:

- Installation of Active Directory Domain Services (AD DS)
- Creation of a new Active Directory forest
- DNS service installation and configuration
- SYSVOL and NETLOGON share creation
- Kerberos Key Distribution Center (KDC) initialization
- Active Directory database (NTDS.dit) creation
- Domain Controller advertisement

From a defensive security perspective, these activities generate telemetry that can be observed through Windows Event Logs, Microsoft Defender for Endpoint, Microsoft Sentinel, and other SIEM platforms. Understanding normal deployment behaviour provides valuable context when investigating suspicious activity involving Domain Controllers.
