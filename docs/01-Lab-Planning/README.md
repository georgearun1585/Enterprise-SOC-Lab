# Enterprise SOC Lab - Phase 01 - Lab Planning

---

# Project Overview

The Enterprise SOC Lab was designed to simulate a small enterprise Windows environment suitable for learning Windows administration, Active Directory, enterprise networking, file services, Group Policy, Microsoft Defender, Microsoft Sentinel, and Security Operations Centre (SOC) investigations.

Rather than deploying isolated virtual machines, the objective was to build a scalable enterprise environment that mirrors the design principles commonly found within production networks. The lab will be expanded over multiple phases, allowing additional infrastructure, security tooling, and attack simulations to be introduced while maintaining a realistic enterprise architecture.

This repository documents each stage of the build process and serves as both a practical learning environment and a professional portfolio demonstrating enterprise infrastructure deployment from the ground up.

---

# Objectives

The objectives for this phase were to:

- Design the overall enterprise architecture.
- Select the virtualisation platform.
- Plan network segmentation.
- Define server and workstation roles.
- Establish naming conventions.
- Plan the Active Directory environment.
- Prepare for future Group Policy implementation.
- Create a scalable environment suitable for Windows Administration and SOC training.

---

# Environment

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Host Operating System | Windows 11 |
| Server Operating System | Windows Server 2022 Standard |
| Client Operating System | Windows 10 Enterprise |
| Domain Name | corp.lab |
| Domain Controller | DC01 |
| Client Workstation | WIN10-01 |
| Internal Network | 192.168.10.0/24 |

---

# Virtualisation Platform

Oracle VirtualBox was selected because it provides an excellent balance between functionality, flexibility and hardware requirements. It supports multiple isolated network types, snapshots, and enterprise operating systems without requiring expensive licensing.

![VirtualBox Manager]<img width="1506" height="723" alt="VirtualBox Manager showing all VMs" src="https://github.com/user-attachments/assets/87139d0a-4900-48a6-a780-ad63a69731c1" />


*Figure 1 – Oracle VirtualBox Manager showing the Enterprise SOC Lab virtual machines.*

---

# Host Hardware Planning

The host computer was evaluated to ensure sufficient CPU, memory and storage resources were available to support multiple enterprise virtual machines simultaneously.

The initial deployment includes:

- Windows Server 2022 Domain Controller
- Windows 10 Enterprise Workstation

Future phases will introduce:

- Additional Windows workstations
- Linux systems
- Microsoft Defender for Endpoint
- Microsoft Sentinel
- Additional enterprise infrastructure

![Host Hardware]<img width="807" height="1270" alt="Host-system Specs" src="https://github.com/user-attachments/assets/2cfcbbba-b2fa-4319-bfb9-b656d8d95f85" />

*Figure 2 – Host hardware specifications used to support the Enterprise SOC Lab.*

---

# Virtual Machine Resource Planning

Each virtual machine was allocated sufficient CPU cores, memory and storage to provide realistic enterprise performance while remaining within the available hardware resources.

## DC01 Hardware Configuration

![DC01 Hardware]<img width="827" height="792" alt="VM hardware settings CPU-RAM for DC01" src="https://github.com/user-attachments/assets/d3d5910d-5ea0-4509-9e8a-b14ad96cc33d" />


*Figure 3 – Hardware configuration assigned to the Windows Server 2022 Domain Controller.*

---

## WIN10-01 Hardware Configuration

![WIN10 Hardware]<img width="821" height="803" alt="VM hardware settings  for WIN10-01" src="https://github.com/user-attachments/assets/c1027c05-c5b2-402a-b059-e89d0d9ae2e3" />


*Figure 4 – Hardware configuration assigned to the Windows 10 Enterprise workstation.*

---

# Network Design

The enterprise environment uses a dual-network architecture.

The first adapter provides controlled internet connectivity through a NAT Network for downloading Windows Updates, software packages and future security tooling.

The second adapter uses an isolated Internal Network, allowing communication between enterprise systems while preventing unnecessary exposure to external networks.

This design reflects common enterprise network segmentation practices where management traffic and internal services remain separated from internet-facing connectivity.

---

## DC01 - NAT Network Adapter

The primary network adapter provides outbound internet connectivity for software installation, Windows Updates and package downloads.

![DC01 NAT Adapter]<img width="1497" height="1051" alt="VM Manager Netowrk settings DC01 adapter1" src="https://github.com/user-attachments/assets/611398af-283b-4984-a6db-0e308f877575" />


*Figure 5 – DC01 configured with a NAT Network adapter.*

---

## DC01 - Internal Network Adapter

The second adapter connects the Domain Controller to the isolated enterprise network where all domain communication will occur.

![DC01 Internal Adapter]<img width="1357" height="1103" alt="VM Manager Netowrk settings DC01 adapter2" src="https://github.com/user-attachments/assets/c71bcf51-87a5-4175-9327-aa75050fcaaf" />


*Figure 6 – DC01 connected to the Internal Network.*

---

## WIN10-01 - Internal Network Adapter

The Windows 10 workstation communicates with the Domain Controller using the isolated Internal Network.

![WIN10 Internal Adapter]<img width="1461" height="1172" alt="VM Manager Netowrk settings WIN10-01 adapter2" src="https://github.com/user-attachments/assets/9ef333b8-ec82-4c6c-8a6f-6470d1a494e3" />


*Figure 7 – WIN10-01 connected to the Internal Network.*

---

## NAT Network Configuration

The NAT Network was configured within VirtualBox to provide internet access to the virtual machines without exposing internal enterprise services.

![NAT Network] <img width="1340" height="1173" alt="VM Manager Netowrk settings WIN10-01" src="https://github.com/user-attachments/assets/05d270fc-a086-4605-b80b-b0e666e9a316" />

*Figure 8 – VirtualBox NAT Network configuration.*

---

## Internal Network Configuration

The Internal Network provides isolated communication between enterprise systems and forms the foundation of the Active Directory environment.

![Internal Network]<img width="1911" height="1023" alt="VirtualBox Internal Network configuration" src="https://github.com/user-attachments/assets/dcb16968-3313-4578-b4c1-711153f972fb" />


*Figure 9 – VirtualBox Internal Network configuration.*

---

# Naming Convention

A consistent naming convention was established before deployment to simplify administration, troubleshooting and future SOC investigations.

| Component | Naming Standard |
|----------|-----------------|
| Domain Controller | DC01 |
| Client Workstation | WIN10-01 |
| Domain | corp.lab |


<img width="2400" height="1706" alt="planned-hostnames-table" src="https://github.com/user-attachments/assets/418a6925-3383-42df-8ca5-7688e059c5fe" />

*Figure 10 – Planned naming convention for enterprise systems.*

---

# Enterprise Architecture

Before deployment, the complete enterprise architecture was planned to ensure future scalability.

The planned environment includes:

- Internet Connectivity
- NAT Network
- Internal Enterprise Network
- Windows Server 2022 Domain Controller
- Windows 10 Enterprise Workstation
- Future Active Directory Domain Services
- Microsoft Defender for Endpoint
- Microsoft Sentinel


<img width="3000" height="1800" alt="enterprise-network-diagram" src="https://github.com/user-attachments/assets/a71a7e99-374b-4955-a0c0-a85c26ab294e" />

*Figure 11 – Planned Enterprise SOC Lab network architecture.*

---

# Next Phase

Phase 02 covers the installation and baseline configuration of Windows Server 2022, including operating system installation, networking, Windows Updates and preparation for Active Directory Domain Services.

---

# SOC Analyst Perspective

Although no security tooling was deployed during this phase, effective security begins with sound infrastructure design.

Implementing clear naming conventions, network segmentation and a documented architecture provides the foundation for asset management, security monitoring, threat hunting and incident response. As the lab grows, these planning decisions will simplify investigations by making systems easier to identify, relationships easier to understand and network traffic easier to analyse.
