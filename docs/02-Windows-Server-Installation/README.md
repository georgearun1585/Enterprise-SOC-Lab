# Enterprise SOC Lab – Phase 02: Windows Server 2022 Installation

---

# Project Overview

This phase focused on deploying Windows Server 2022, which serves as the foundation of the Enterprise SOC Lab environment.

The server was installed as a virtual machine using Oracle VirtualBox and configured with the baseline settings required for enterprise administration. Initial configuration included assigning a server name, configuring networking, applying Windows Updates, and preparing the operating system for Active Directory Domain Services deployment.

Completing these baseline configuration tasks ensured the operating system was stable, fully patched, and ready for promotion to a Domain Controller during the following phase of the project.

---

# Objectives

The objectives of this phase were to:

- Deploy Windows Server 2022.
- Complete the initial operating system configuration.
- Apply the enterprise naming convention.
- Configure static networking.
- Install the latest Windows Updates.
- Verify network connectivity.
- Prepare the server for Active Directory deployment.

---

# Environment

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows Server 2022 Standard |
| Computer Name | DC01 |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Internal Network |
| Internal IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Domain | Standalone (pre-Active Directory) |

---

# Network Configuration

The server was configured using two virtual network adapters.

The first adapter was configured as a NAT interface, providing internet connectivity for Windows activation, software installation, and Windows Updates.

The second adapter was configured as an Internal Network using the 192.168.10.0/24 subnet. This network would later support Active Directory authentication, DNS services, and communication with domain-joined client systems while remaining isolated from external networks.

---

# Implementation

The following tasks were completed during this phase:

- Installed Windows Server 2022 Standard.
- Completed the Out-of-Box Experience (OOBE).
- Assigned the computer name **DC01**.
- Configured the internal network adapter with a static IPv4 address.
- Verified network adapter functionality.
- Installed all available Windows Updates.
- Restarted the server following configuration changes.
- Confirmed successful boot following the restart.
- Verified the server was ready for Active Directory installation.

---

# Validation

The installation was validated by confirming the following:

- Windows Server booted successfully.
- The server name reflected the enterprise naming convention.
- Static IP configuration was correctly applied.
- Windows Updates completed successfully.
- Internet connectivity was available through the NAT adapter.
- Internal networking was functioning correctly.
- The server was ready for Active Directory Domain Services deployment.

---

# Screenshots

The following screenshots were captured during this phase:

- 📷 Windows Server 2022 Desktop
- 📷 Server Manager
- 📷 Computer Name (DC01)
- 📷 Network Adapter Configuration
- 📷 IPv4 Configuration
- 📷 Windows Update
- 📷 ipconfig /all
- 📷 Successful Restart

---

# Snapshot

A VirtualBox snapshot was created following successful installation and baseline configuration of the operating system. This provides a known-good recovery point before installing Active Directory Domain Services.

---

# Next Phase

The next phase installs the Active Directory Domain Services and DNS roles before promoting **DC01** as the first Domain Controller for the **corp.lab** forest.

---

# SOC Analyst Perspective

Although this phase focused on operating system deployment rather than security tooling, establishing a secure baseline is a critical security practice.

Consistent server naming, proper network configuration, and applying operating system updates improve asset management, vulnerability management, and incident response throughout the lifecycle of an enterprise environment. Building systems from a known-good baseline also reduces configuration drift and supports more reliable security monitoring.
