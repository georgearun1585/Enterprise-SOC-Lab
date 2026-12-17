# Enterprise SOC Lab – Phase 03: Active Directory Deployment

---

# Project Overview

This phase focused on deploying the core identity infrastructure for the Enterprise SOC Lab by installing Active Directory Domain Services (AD DS) and promoting Windows Server 2022 to the first Domain Controller.

A new Active Directory forest named **corp.lab** was created, establishing the foundation for centralized authentication, authorization, DNS resolution, and directory services. The Domain Controller became the central management point for all future users, computers, security groups, and Group Policy Objects that will be deployed throughout the remainder of the project.

Completing this phase transformed the environment from a standalone Windows Server into a fully functioning enterprise Active Directory domain.

---

# Objectives

The objectives of this phase were to:

- Install Active Directory Domain Services (AD DS)
- Install the DNS Server role
- Create a new Active Directory forest
- Promote the server to a Domain Controller
- Configure the Domain Controller
- Verify Active Directory functionality
- Validate DNS installation
- Confirm Domain Controller health
- Create a baseline snapshot before further configuration

---

# Environment

| Component | Configuration |
|----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows Server 2022 Standard |
| Server Name | DC01 |
| Domain Name | corp.lab |
| NetBIOS Name | CORP |
| Domain Role | Domain Controller |
| Active Directory | Installed |
| DNS Server | Installed |

---

# Network Configuration

The Domain Controller retained the static IP address configured during Phase 02.

| Setting | Value |
|---------|-------|
| Internal IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Preferred DNS | 192.168.10.10 |
| Internal Network | VirtualBox Internal Network |

<img width="1921" height="975" alt="01  Static IPv4 Configuration (Internal Adapter)" src="https://github.com/user-attachments/assets/d880d3be-9a7d-49d5-975b-d9bc4efda00b" />

*Figure 1 – Static IPv4 configuration assigned to the Domain Controller.*

---

# Installing Active Directory Domain Services

Active Directory Domain Services and the DNS Server role were installed using the **Add Roles and Features Wizard** within Server Manager.

The installation also included the required management tools, allowing administration of Active Directory following server promotion.

<img width="2191" height="1007" alt="02 Add Roles Wizard" src="https://github.com/user-attachments/assets/a9472fa0-9055-46ae-9f18-6c289edbcdbd" />

*Figure 2 – Installing the Active Directory Domain Services and DNS Server roles.*

---

# Installing Required Server Roles

The **Active Directory Domain Services** and **DNS Server** roles were selected for installation.

DNS is a critical dependency of Active Directory and provides domain name resolution for all domain-joined systems.

<img width="2189" height="1004" alt="03 AD DS DNS selected" src="https://github.com/user-attachments/assets/50001f5d-8ea2-4b12-86b9-e7c3b7ecc425" />

*Figure 3 – Active Directory Domain Services and DNS Server selected for installation.*

---

# Installation Complete

After the installation completed successfully, Server Manager displayed the notification indicating that post-deployment configuration was required.

This notification allows the server to be promoted to a Domain Controller.

 AD DS installation completed successfully.*

---

# Promoting the Server to a Domain Controller

The post-deployment configuration wizard was launched from Server Manager.

A new Active Directory forest was created using the domain name:

**corp.lab**

This server became the first Domain Controller within the forest.

 – Creating the new Active Directory forest.

---

# Domain Controller Configuration

The Domain Controller Options page was configured with:

- Forest Functional Level
- Domain Functional Level
- DNS Server
- Global Catalog
- Directory Services Restore Mode (DSRM) password

Since this was the first Domain Controller within the forest, no Read Only Domain Controller (RODC) options were required.

<img width="3439" height="1402" alt="4,5,6 8 Install complete New forest DC options" src="https://github.com/user-attachments/assets/94113fe1-f7f8-4049-88c2-d1adfbfe60e8" />

*Figure 4 – installation, forest, Domain Controller configuration options.*

---

# DNS Configuration

A delegation warning was displayed because no existing parent DNS infrastructure existed.

This warning is expected when creating a brand-new Active Directory forest in an isolated lab environment and does not affect functionality.


---

# NetBIOS Configuration

Active Directory automatically generated the NetBIOS name:

**CORP**

This short name is used by legacy authentication protocols and remains visible during user logon and administrative tasks.

<img width="3434" height="1413" alt="8 NetBIOS name" src="https://github.com/user-attachments/assets/f2dad309-8794-4fe3-a929-cbfc163b161b" />

*Figure 5 – NetBIOS name automatically configured as CORP.*

---

# Prerequisites Check

Before promoting the server, Microsoft's prerequisite validation confirmed that all required services and configuration settings were present.

Although several informational warnings were displayed, no blocking errors prevented promotion.

---

# Domain Controller Promotion

After validation completed successfully, Windows promoted the server to a Domain Controller.

During promotion, the following tasks were completed automatically:

- Active Directory database creation
- SYSVOL creation
- NETLOGON share creation
- Kerberos configuration
- DNS configuration
- Forest creation
- Domain creation

The server restarted automatically to complete the promotion process.

<img width="1880" height="996" alt="10 DC promotion complete" src="https://github.com/user-attachments/assets/8c45c4c9-6221-44b2-b500-0e6431c4f20b" />

*Figure 6 – Domain Controller promotion completed successfully.*

---

# First Domain Login

Following the restart, the login screen reflected the newly created domain.

The Administrator account now authenticated against:

**CORP\Administrator**

This confirmed that Active Directory was operational.

<img width="1918" height="1080" alt="11 CORP Administrator logon" src="https://github.com/user-attachments/assets/6ecc524e-dde2-4090-bb45-9811348cb7d2" />

*Figure 7 – First successful logon to the newly promoted Domain Controller.*

---

# Server Manager Verification

After logging in, Server Manager confirmed that the server was operating as a Domain Controller.

The Active Directory Domain Services and DNS Server roles were successfully installed and available for administration.

<img width="1019" height="726" alt="12 ServerManager Dashboard  after AD DS" src="https://github.com/user-attachments/assets/f8436d75-646e-456e-9786-676dd4d383bb" />

*Figure 8 – Server Manager showing the installed server roles.*

---

# Active Directory Verification

Active Directory Users and Computers was opened to verify successful forest creation.

The **corp.lab** domain was present and ready for creation of users, computers, Organizational Units, and security groups.

<img width="1094" height="666" alt="13 AD users and computers 1" src="https://github.com/user-attachments/assets/976e164c-eabc-4718-a5f3-5edfa2c2b7c6" />

*Figure 9 – Newly created corp.lab Active Directory domain.*

---

# DNS Verification

DNS Manager confirmed creation of the Forward Lookup Zone for **corp.lab** together with the required Active Directory service records.

These records allow domain-joined computers to locate Domain Controllers and authenticate successfully.

<img width="3440" height="1440" alt="14 DNS Manager" src="https://github.com/user-attachments/assets/7bc8ec50-ebc8-43e5-8534-6b0f03406229" />

*Figure 10 – DNS successfully configured for the corp.lab domain.*

---

# Domain Controller Health Validation

The health of the Domain Controller was verified using Microsoft's built-in diagnostic tools.

Validation included:

- Domain Controller advertising
- Active Directory connectivity
- DNS registration
- SYSVOL availability
- NETLOGON availability
- RID Manager
- Replication health
- Service status

The environment successfully passed all primary health checks required for continued deployment.

<img width="3439" height="1440" alt="15 DCdiag" src="https://github.com/user-attachments/assets/40ba5ea7-aedb-410d-b89b-c7a7dda6bc8e" />

*Figure 11 – Domain Controller health validation using dcdiag.*

---

# SYSVOL and NETLOGON Verification

The required Active Directory shares were verified using the **net share** command.

The presence of both **SYSVOL** and **NETLOGON** confirmed that Active Directory replication and authentication resources had been created successfully.

<img width="3431" height="1440" alt="16 Netshare on DC01" src="https://github.com/user-attachments/assets/53f45de6-bcd5-44fd-9d9f-7742f33680ce" />

*Figure 12 – Verification of SYSVOL and NETLOGON shares.*

---

# Validation

The deployment was validated by confirming:

- Active Directory Domain Services installed successfully
- DNS Server installed successfully
- New Active Directory forest created
- Domain Controller promotion completed
- Server restarted successfully
- CORP domain available
- corp.lab Active Directory domain accessible
- DNS Forward Lookup Zone created
- Domain Controller health checks passed
- SYSVOL and NETLOGON shares created successfully

The environment successfully completed all validation checks and was ready for enterprise identity administration.

---

# Snapshot

A VirtualBox snapshot was created immediately after successful validation of the Domain Controller.

This snapshot represents the baseline state of the Active Directory environment before Organizational Units, users, security groups, Group Policy Objects, and domain-joined workstations are introduced.

---

# Next Phase

The next stage of the project focuses on:

- Windows 10 deployment
- Windows 10 domain join
- Domain authentication
- Kerberos validation
- Preparing enterprise endpoints for centralized management

---

# SOC Analyst Perspective

Although this phase focused on infrastructure deployment, it generated numerous security-relevant events that are routinely monitored within enterprise environments.

Key activities included:

- Active Directory Domain Services installation
- DNS Server installation
- Creation of a new Active Directory forest
- Domain Controller promotion
- Active Directory database (NTDS.dit) creation
- SYSVOL and NETLOGON share creation
- Kerberos Key Distribution Center (KDC) initialization
- Domain Controller advertisement
- DNS service registration

These activities generate telemetry within Windows Event Logs, Microsoft Defender for Endpoint, Microsoft Defender XDR, and Microsoft Sentinel.

Understanding the normal sequence of events during Domain Controller deployment enables SOC analysts to distinguish legitimate administrative activity from malicious behaviour such as unauthorized Domain Controller promotion, rogue Active Directory deployments, privilege escalation, or attempts to compromise enterprise identity infrastructure.
