# Enterprise SOC Lab – Phase 05: Active Directory Administration

## Project Overview

Following the successful deployment of Active Directory Domain Services (AD DS) and the successful domain join of the Windows 10 workstation, this phase focused on building the logical administrative structure of the Active Directory environment.

Rather than relying on the default **Users** and **Computers** containers, a structured Organizational Unit (OU) hierarchy was created to better reflect how enterprise environments organise users, workstations, security groups and administrative resources.

The first domain user account and security groups were also created to establish the identity management framework that will be used throughout the remainder of the Enterprise SOC Lab.

This administrative foundation prepares the environment for enterprise file services, Group Policy deployment and centralized identity management.

---

# Objectives

- Create an enterprise Organizational Unit hierarchy
- Create dedicated administrative Organizational Units
- Create user Organizational Units
- Create workstation Organizational Units
- Create security group Organizational Units
- Create the first standard domain user
- Create enterprise security groups
- Verify Active Directory administration

---

# Environment

| Component | Configuration |
|------------|---------------|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Operating System | Windows Server 2022 |
| Domain | corp.lab |
| NetBIOS | CORP |
| Management Tool | Active Directory Users and Computers |

---

# Active Directory Users and Computers

All administrative tasks were completed using **Active Directory Users and Computers (ADUC)**.

ADUC provides centralized management of users, computers, Organizational Units and security groups within the Active Directory environment.

This console is one of the primary administration tools used by Windows Server administrators for day-to-day identity management.

<img width="1094" height="666" alt="AD users and computers 1" src="https://github.com/user-attachments/assets/4bbf0755-9314-4869-91f3-967c18d8a7c9" />

*Figure 1 – Active Directory Users and Computers management console.*

---

# Organizational Unit Design

To improve administration and prepare the environment for future Group Policy deployment, a structured Organizational Unit hierarchy was created.

Rather than storing objects inside the default Active Directory containers, dedicated Organizational Units were created for administrative resources, users, workstations and security groups.

This approach provides a cleaner administrative structure and enables policies to be applied to specific object types.

The following Organizational Units were created at the root of the domain:

| Organizational Unit | Purpose |
|---|---|
| **_Administration** | Privileged administrative accounts and resources |
| **People** | Standard user accounts, organised by department |
| **Workstations** | Domain-joined endpoint devices |
| **Servers** | Member servers (prepared for future phases) |
| **Groups** | Security groups |
| **Staging** | Holding location for newly joined computers before they are moved to their final OU |

Within **People**, a sub-OU was created for each department:

- Executives
- Finance
- HR
- IT
- Marketing
- Operations
- Sales

<img width="1087" height="966" alt="ADUC with people expanded" src="https://github.com/user-attachments/assets/2227ab71-1a87-40a0-a46b-931da43cb304" />

*Figure 2 – Organizational Unit hierarchy, including department sub-OUs within People.*

---

# Administration Organizational Unit

The **_Administration** Organizational Unit was created to contain privileged administrative accounts and future administrative resources.

Separating privileged objects from standard users improves security and allows administrative policies to be managed independently from normal user accounts.

---

# People Organizational Unit

The **People** Organizational Unit was created to contain standard domain user accounts.

Each department has its own sub-OU, mirroring a typical enterprise structure. This allows department-specific Group Policies and delegated administration to be applied later without affecting other departments.

---

# Workstations Organizational Unit

The **Workstations** Organizational Unit was created to contain all domain-joined endpoint devices.

As additional systems are added to the environment they will be placed inside this Organizational Unit where workstation-specific Group Policies can later be applied.

---

# Groups Organizational Unit

The **Groups** Organizational Unit was created to store Active Directory Security Groups.

Maintaining security groups inside a dedicated Organizational Unit improves administration and keeps the directory structure organised as the environment grows.

---

# Creating the First Domain User

The first standard domain user account (**John Smith**, logon name `john.smith`) was created within the **People → IT** Organizational Unit.

This account will be used throughout the remainder of the project for authentication testing, file permission validation, Group Policy testing and security monitoring exercises.

Creating a dedicated test account reflects enterprise best practice by avoiding the use of administrative accounts for everyday activities.

<img width="1088" height="958" alt="People IT john smith" src="https://github.com/user-attachments/assets/d4599d52-9f98-4e7f-af56-9b782cd90255" />

*Figure 3 – John Smith Active Directory user account.*

---

# Reviewing User Properties

Following account creation, the user properties were reviewed to verify the account configuration.

At this stage the account was configured with the required password settings and prepared for future assignment to enterprise security groups.

<img width="1090" height="959" alt="John Smith properties" src="https://github.com/user-attachments/assets/01ebabf3-53a5-4219-ae77-495cedddbafa" />

*Figure 4 – User account properties.*

---

# Creating Security Groups

Enterprise security groups were created to support role-based administration.

Rather than assigning permissions directly to individual users, enterprise environments use security groups to simplify administration and improve scalability.

The following Global Security Groups were created:

- GG_Finance_Users
- GG_HR_Users
- GG_IT_Users
- GG_Marketing_Users
- GG_Operations_Users
- GG_Sales_Users

The following Domain Local Security Groups were also created in preparation for the next phase:

- DL_Finance_RW
- DL_HR_RW
- DL_IT_RW
- DL_Marketing_RW
- DL_Operations_RW
- DL_Sales_RW

Groups follow the naming convention defined in Phase 01: `GG_<Department>_Users` for role groups and `DL_<Department>_RW` for resource access.

John Smith was added to **GG_IT_Users** as the first test member. Nesting of Global groups into Domain Local groups is completed in the next phase.

The implementation of Microsoft's AGDLP permission model and assignment of resource permissions will be completed during **Phase 06 – Enterprise File Server & AGDLP**.

<img width="1251" height="889" alt="AD Check Users in GG" src="https://github.com/user-attachments/assets/f9a491e8-9628-488b-88eb-de341861f5d0" />

*Figure 5 – Enterprise security groups.*

---

# Validation

The Active Directory administrative structure was verified by confirming:

- Organizational Units were successfully created.
- The Organizational Unit hierarchy matched the planned enterprise design.
- The John Smith domain user account was successfully created in People → IT.
- John Smith is a member of GG_IT_Users.
- Global Security Groups were created successfully.
- Domain Local Security Groups were created successfully.
- Active Directory administration reflected the planned enterprise structure.

<img width="650" height="706" alt="AD Check groups user memberof" src="https://github.com/user-attachments/assets/eaea5ad6-5a4f-4d46-aa63-7105d6306d08" />

*Figure 6 – John Smith's group membership confirming assignment to GG_IT_Users.*

---

# Enterprise Benefits

Creating a structured Active Directory environment provides several operational benefits:

- Improved administration
- Simplified identity management
- Better Group Policy organisation
- Easier delegation of administration
- Improved scalability
- Cleaner Active Directory structure
- Simplified auditing
- Easier onboarding and offboarding of users

These practices closely align with Microsoft recommendations for enterprise Active Directory deployments.

---

# Security Considerations

Identity management forms the foundation of enterprise security.

Maintaining a structured Organizational Unit hierarchy reduces administrative complexity while providing a consistent location for users, computers and security groups.

Separating administrative accounts from standard users also reduces the likelihood of accidental privilege misuse and simplifies administrative auditing.

Establishing this structure before assigning permissions reduces the risk of inconsistent access control and supports future implementation of the principle of least privilege.

---
# Troubleshooting

## Issue – Unable to delete a duplicate Organizational Unit

**Symptom:** A duplicate **Groups** OU had been created inside **People**. Attempting to delete it returned:

> *"You do not have sufficient privileges to delete Groups, or this object is protected from accidental deletion."*

<img width="1271" height="399" alt="AD accidental deletion protection in action" src="https://github.com/user-attachments/assets/8d046618-0148-425c-943a-048e944b8764" />

*Figure 7 – Deletion blocked by accidental deletion protection.*

**Root cause:** OUs created in ADUC are **protected from accidental deletion** by default. This is a safety feature, not a permissions problem.

**Fix:**
1. Confirmed the duplicate OU was empty (security groups are stored in the root **Groups** OU).
2. Enabled **View → Advanced Features** in ADUC.
3. Opened the OU's **Properties → Object** tab and cleared **Protect object from accidental deletion**.
4. Deleted the empty OU and disabled Advanced Features again.

**Verification:** The OU hierarchy now contains a single **Groups** OU at the domain root (see Figure 2).

**Lesson:** Accidental deletion protection prevents an administrator from wiping out an entire OU, including every user and computer inside it, with one click. Always confirm an OU is empty before removing the protection.

---

# Lessons Learned

This phase demonstrated the importance of designing Active Directory before implementing access control.

Creating Organizational Units first provides a scalable administrative structure that simplifies future Group Policy deployment.

Separating users, computers and security groups into dedicated Organizational Units results in a cleaner environment that more closely resembles production Active Directory deployments.

Creating security groups before assigning permissions also prepares the environment for Microsoft's recommended AGDLP access model, which will be implemented during the next phase.

---

# Snapshot

A VirtualBox snapshot was created after successfully completing the Active Directory administration phase.

This snapshot captures the environment before enterprise file services and permission management are introduced, providing a stable recovery point for future lab exercises.

<img width="1922" height="642" alt="Snapshot list DC01" src="https://github.com/user-attachments/assets/43d23dca-61b9-4425-a868-891e06d255ae" />

*Figure 8 – VirtualBox snapshot after Phase 05.*

---

# Next Phase

The next phase focuses on implementing enterprise file services and Microsoft's AGDLP access control model.

Topics include:

- Creating enterprise file shares
- Configuring SMB share permissions
- Configuring NTFS permissions
- Implementing AGDLP
- Assigning resource permissions
- Testing access using John Smith
- Validating effective permissions

---

# SOC Analyst Perspective

Although Active Directory administration is typically associated with Windows administration, it is equally important within a Security Operations Centre (SOC).

Identity-based attacks frequently target Active Directory through account creation, privilege escalation and group membership changes.

Understanding how Active Directory is structured enables SOC analysts to recognise abnormal administrative activity and investigate identity-related alerts more effectively.

Examples of suspicious activity include:

- Unexpected user account creation
- Unauthorized Organizational Unit modifications
- Creation of unusual security groups
- Unexpected changes to administrative accounts
- Abnormal authentication behaviour

Security solutions such as Microsoft Defender for Endpoint, Microsoft Sentinel and Windows Security Event Logs generate telemetry whenever these actions occur.

Developing a solid understanding of Active Directory administration improves an analyst's ability to investigate identity-based attacks and detect privilege escalation within enterprise environments.

---

