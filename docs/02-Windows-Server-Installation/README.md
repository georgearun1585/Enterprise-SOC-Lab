# Enterprise SOC Lab – Phase 02: Windows Server 2022 Installation

---

# Project Overview

This phase focused on deploying Windows Server 2022, which serves as the foundation of the Enterprise SOC Lab environment.

The server was installed as a virtual machine using Oracle VirtualBox and configured with the baseline settings required for enterprise administration. Initial configuration included assigning a server name, configuring networking, applying Windows Updates, and preparing the operating system for Active Directory Domain Services deployment.

Completing these baseline configuration tasks ensured the operating system was stable, fully patched and ready for promotion to a Domain Controller during the next phase of the project.

---

# Objectives

The objectives of this phase were to:

- Deploy Windows Server 2022 Standard.
- Complete the initial operating system configuration.
- Apply the enterprise naming convention.
- Configure static networking.
- Install the latest Windows Updates.
- Verify network connectivity.
- Prepare the server for Active Directory Domain Services deployment.

---

# Environment

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows Server 2022 Standard |
| Computer Name | DC01 |
| Network Adapter 1 | NAT Network |
| Network Adapter 2 | Internal Network |
| Internal IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Domain Status | Standalone (Pre-Active Directory) |

---

# Windows Server Installation

Windows Server 2022 Standard was installed as the first server within the Enterprise SOC Lab. The installation followed Microsoft's standard deployment process using the Desktop Experience edition to provide a familiar graphical administration interface.

Following installation, the Out-of-Box Experience (OOBE) was completed and the local Administrator account was configured before beginning post-installation tasks.

> <img width="1918" height="1080" alt="DC01 login page after installation" src="https://github.com/user-attachments/assets/6df3e891-b356-45b0-942e-e011f08a6d14" />


*Figure 1 – Windows Server 2022 successfully installed and ready for initial configuration.*

---

# Initial Configuration

After installation, the server was renamed to **DC01** in accordance with the enterprise naming convention established during the planning phase.

Using consistent hostnames simplifies administration, inventory management and security investigations within enterprise environments.

> <img width="1914" height="981" alt="03  Computer Name changed to DC01" src="https://github.com/user-attachments/assets/e3417264-f91b-486a-a9d9-a20ca8b3fa42" />


*Figure 2 – Server renamed to DC01 following the enterprise naming standard.*

---

# Virtual Machine Configuration

The virtual machine was provisioned with sufficient hardware resources to support Active Directory, DNS and future enterprise services.

The server was configured with:

- 6 GB Memory
- 2 Virtual CPUs
- 50 GB Virtual Disk
- Dual Network Adapters
  - NAT Network
  - Internal Network

<img width="1053" height="719" alt="image" src="https://github.com/user-attachments/assets/8b82f6af-21da-4120-8bcd-8f277f7167a7" />


*Figure 3 – VirtualBox configuration assigned to the Windows Server 2022 virtual machine.*

---

# Network Configuration

The server was configured with two virtual network adapters.

The first adapter uses the VirtualBox NAT Network, providing internet connectivity for Windows activation, Windows Updates and software installation.

The second adapter uses an isolated Internal Network that will later support Active Directory authentication, DNS services and communication with domain-joined client systems.

> <img width="1918" height="976" alt="05  Network Adapter Configuration (NAT + Internal Network)" src="https://github.com/user-attachments/assets/06cc4815-b640-4ba6-a0cb-75c026bedd5b" />


*Figure 4 – Windows Server configured with separate NAT and Internal Network adapters.*

---

## Static IPv4 Configuration

The Internal Network adapter was configured with a static IPv4 address to ensure the server maintains a consistent address for future Active Directory and DNS services.

Configuration:

| Setting | Value |
|---------|-------|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Gateway | None |
| Preferred DNS | 192.168.10.10 *(configured after DNS installation)* |

> <img width="1921" height="975" alt="06  Static IPv4 Configuration (Internal Adapter)" src="https://github.com/user-attachments/assets/10901da7-f10b-4730-8c49-31ab0265e1bb" />


*Figure 5 – Static IPv4 configuration assigned to the Internal Network adapter.*

---

## Network Verification

Following network configuration, connectivity was verified to ensure both network adapters were functioning correctly.

The NAT adapter provided outbound internet access while the Internal Network adapter was prepared for enterprise communication between domain-joined systems.

> <img width="1925" height="973" alt="07 ipconfig all output" src="https://github.com/user-attachments/assets/6d07c922-9ff7-44f0-96c0-cae0b159900a" />


*Figure 6 – Verification of network adapter configuration using ipconfig /all.*

---

# Windows Updates

Before installing any server roles, Windows Update was used to install all available operating system updates.

Applying the latest updates establishes a secure baseline by reducing known vulnerabilities and ensuring compatibility with future Windows Server roles and features.

> <img width="1923" height="987" alt="08  Windows Update showing system fully updated" src="https://github.com/user-attachments/assets/52888361-76fe-40be-9a38-ebd898f90cd9" />

*Figure 7 – Windows Server fully updated before Active Directory deployment.*

---

# Server Manager

Server Manager was reviewed after completing the initial configuration to verify the operating system was functioning normally and ready for role installation.

> <img width="1919" height="977" alt="Server Manager Dashboard" src="https://github.com/user-attachments/assets/987074fc-139d-44a9-b739-1c4cc252fe7d" />


*Figure 8 – Server Manager showing the server in a healthy post-installation state.*

---

# Final System Verification

After completing all baseline configuration tasks, the server was restarted to confirm that all configuration changes had been successfully applied.

The operating system booted normally, networking remained operational and the server was ready for Active Directory Domain Services installation.

> <img width="1911" height="973" alt="image" src="https://github.com/user-attachments/assets/67318280-4ef4-42d4-a94e-4b1530656cf7" />


*Figure 9 – Windows Server successfully restarted following baseline configuration.*

---

# Next Phase

The next phase installs the Active Directory Domain Services and DNS roles before promoting **DC01** as the first Domain Controller for the **corp.lab** forest.

---

# SOC Analyst Perspective

Although this phase focused on operating system deployment rather than security tooling, establishing a secure baseline is a fundamental security practice.

Applying operating system updates, configuring static networking and implementing consistent naming conventions improve asset management, vulnerability management and incident response. Building servers from a known-good baseline also reduces configuration drift and provides a stable foundation for future security monitoring using Microsoft Defender for Endpoint and Microsoft Sentinel.
