# Phase 05 – Active Directory Administration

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

📸 **Paste Active Directory Users and Computers console here**

*Figure 1 – Active Directory Users and Computers management console.*

---

# Organizational Unit Design

To improve administration and prepare the environment for future Group Policy deployment, a structured Organizational Unit hierarchy was created.

Rather than storing objects inside the default Active Directory containers, dedicated Organizational Units were created for administrative resources, users, workstations and security groups.

This approach provides a cleaner administrative structure and enables policies to be applied to specific object types.

The following Organizational Units were created:

- _Administration
- People
- Workstations
- Groups

📸 **Paste complete OU hierarchy here**

*Figure 2 – Enterprise Organizational Unit hierarchy.*

---

# Administration Organizational Unit

The **_Administration** Organizational Unit was created to contain privileged administrative accounts and future administrative resources.

Separating privileged objects from standard users improves security and allows administrative policies to be managed independently from normal user accounts.

📸 **Paste _Administration OU here**

*Figure 3 – Administrative Organizational Unit.*

---

# People Organizational Unit

The **People** Organizational Unit was created to contain standard domain user accounts.

Using a dedicated user Organizational Unit provides a structured location for user management and simplifies future Group Policy deployment.

📸 **Paste People OU here**

*Figure 4 – People Organizational Unit.*

---

# Workstations Organizational Unit

The **Workstations** Organizational Unit was created to contain all domain-joined endpoint devices.

As additional systems are added to the environment they will be placed inside this Organizational Unit where workstation-specific Group Policies can later be applied.

📸 **Paste Workstations OU here**

*Figure 5 – Workstations Organizational Unit.*

---

# Groups Organizational Unit

The **Groups** Organizational Unit was created to store Active Directory Security Groups.

Maintaining security groups inside a dedicated Organizational Unit improves administration and keeps the directory structure organised as the environment grows.

📸 **Paste Groups OU here**

*Figure 6 – Groups Organizational Unit.*

---

# Creating the First Domain User

The first standard domain user account (**John Smith**) was created within the **People** Organizational Unit.

This account will be used throughout the remainder of the project for authentication testing, file permission validation, Group Policy testing and security monitoring exercises.

Creating a dedicated test account reflects enterprise best practice by avoiding the use of administrative accounts for everyday activities.

📸 **Paste John Smith user account here**

*Figure 7 – John Smith Active Directory user account.*

---

# Reviewing User Properties

Following account creation, the user properties were reviewed to verify the account configuration.

At this stage the account was configured with the required password settings and prepared for future assignment to enterprise security groups.

📸 **Paste John Smith General tab here**

*Figure 8 – User account properties.*

---

# Creating Security Groups

Enterprise security groups were created to support role-based administration.

Rather than assigning permissions directly to individual users, enterprise environments use security groups to simplify administration and improve scalability.

The following Global Security Groups were created:

- GG_IT_Users
- GG_HR_Users
- GG_Finance_Users
- GG_Sales_Users
- GG_Management_Users
- GG_All_Staff

The following Domain Local Security Groups were also created in preparation for the next phase:

- DL_IT_RW
- DL_HR_RW
- DL_Finance_RW
- DL_Sales_RW
- DL_Management_RW
- DL_All_Staff_RW

At this stage, these groups have been created only.

The implementation of Microsoft's AGDLP permission model and assignment of resource permissions will be completed during **Phase 06 – Enterprise File Server & AGDLP**.

📸 **Paste Security Groups list here**

*Figure 9 – Enterprise security groups.*

---

# Validation

The Active Directory administrative structure was verified by confirming:

- Organizational Units were successfully created.
- The Organizational Unit hierarchy matched the planned enterprise design.
- The John Smith domain user account was successfully created.
- Global Security Groups were created successfully.
- Domain Local Security Groups were created successfully.
- Active Directory administration reflected the planned enterprise structure.

📸 **Paste completed Active Directory structure here**

*Figure 10 – Completed Active Directory administrative structure.*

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

# Lessons Learned

This phase demonstrated the importance of designing Active Directory before implementing access control.

Creating Organizational Units first provides a scalable administrative structure that simplifies future Group Policy deployment.

Separating users, computers and security groups into dedicated Organizational Units results in a cleaner environment that more closely resembles production Active Directory deployments.

Creating security groups before assigning permissions also prepares the environment for Microsoft's recommended AGDLP access model, which will be implemented during the next phase.

---

# Snapshot

A VirtualBox snapshot was created after successfully completing the Active Directory administration phase.

This snapshot captures the environment before enterprise file services and permission management are introduced, providing a stable recovery point for future lab exercises.

📸 **Paste VirtualBox snapshot here**

*Figure 11 – VirtualBox snapshot after Phase 05.*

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

