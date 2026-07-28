# Enterprise SOC Lab - Phase 01 - Lab Planning

---

# Project Overview

The Enterprise SOC Lab was designed to simulate a small enterprise Windows environment suitable for learning Windows administration, Active Directory, enterprise networking, file services, Group Policy, and Security Operations Centre (SOC) investigations.

Rather than creating isolated virtual machines, the objective was to build a realistic enterprise infrastructure that could be expanded over time while following industry best practices.

This project serves as both a practical learning environment and a professional portfolio demonstrating the deployment and administration of enterprise Windows infrastructure from the ground up.

# Objectives

The objectives for this phase were to:

- Plan the overall enterprise lab architecture.
- Select the virtualisation platform.
- Design the network topology.
- Define the server and workstation roles.
- Establish naming conventions.
- Plan Active Directory deployment.
- Prepare for future Group Policy implementation.
- Design a scalable environment suitable for Windows Administration and SOC training.
# Environment

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Host Operating System | Windows 11 |
| Server Operating System | Windows Server 2022 Standard |
| Client Operating System | Windows 10 Enterprise |
| Domain Name | corp.lab |
| Domain Controller | DC01 |
| Client Computer | WIN10-01 |
| Internal Network | 192.168.10.0/24 |

# Lab Design

The lab was designed using a two-network adapter configuration.

The first network adapter uses NAT networking to provide internet connectivity for Windows updates, software installation, and package downloads.

The second network adapter uses an isolated Internal Network allowing communication between enterprise devices without exposing internal services externally.

This design closely resembles the separation commonly found within production enterprise environments where internal services operate independently from internet-facing connectivity.

# Screenshots

> 📷 VirtualBox Manager

> 📷 DC01 Virtual Machine Settings

> 📷 Virtual Network Configuration

> 📷 Planned Enterprise Network Diagram

# Validation

The following planning decisions were successfully completed:

- Virtualisation platform selected.
- Enterprise naming convention established.
- Network topology designed.
- Domain name selected.
- Server and workstation naming standards defined.
- Environment prepared for Windows Server installation.

# Next Phase

Phase 02 covers the installation and initial configuration of Windows Server 2022, including basic server configuration, networking, Windows Updates, and preparation for Active Directory deployment.

# SOC Analyst Perspective

Although no security tooling was deployed during this phase, proper planning forms the foundation of every enterprise environment.

Clearly defined naming conventions, network segmentation, and infrastructure planning simplify asset identification, incident response, forensic investigations, and security monitoring throughout the lifecycle of the environment.
