# Phase 05 – Active Directory Administration

## Project Overview

Following the successful deployment of the Active Directory Domain Services (AD DS) environment and the successful domain join of the Windows 10 workstation, this phase focused on building the logical administrative structure of the Active Directory environment.

Rather than storing all objects in the default Active Directory containers, a structured Organizational Unit (OU) hierarchy was created to better reflect how enterprise environments organise users, computers and administrative resources. Security groups were then implemented using Microsoft's AGDLP model to simplify permission management and prepare the environment for future Group Policy deployment and enterprise file permissions.

Completing this phase establishes a scalable administrative framework that closely resembles production Active Directory environments and provides the foundation for centralized identity and access management.

---

# Objectives

- Create an enterprise Organizational Unit hierarchy
- Create dedicated administrative containers
- Create user Organizational Units
- Create workstation Organizational Units
- Create security group Organizational Units
- Create standard domain user accounts
- Create Global Security Groups
- Create Domain Local Security Groups
- Implement Microsoft's AGDLP access model
- Verify Active Directory administration

---

# Environment

| Component | Configuration |
|------------|---------------|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Operating System | Windows Server 2022 |
| Domain | corp.lab |
| NetBIOS Name | CORP |
| Management Console | Active Directory Users and Computers |
| Authentication | Active Directory |

---

# Active Directory Users and Computers

All administrative tasks during this phase were completed using **Active Directory Users and Computers (ADUC)**.

ADUC provides centralized administration of Active Directory objects including users, computers, Organizational Units, groups and domain resources.

It serves as the primary management console used by Windows administrators for day-to-day identity management.

📸 **Paste Active Directory Users and Computers console here**

*Figure 1 – Active Directory Users and Computers management console.*

---

# Organizational Unit Design

To improve administration and prepare the environment for future Group Policy deployment, a structured Organizational Unit hierarchy was created.

Instead of using the default **Users** and **Computers** containers, separate Organizational Units were created for different object types.

This approach improves delegation, simplifies administration and allows Group Policy Objects (GPOs) to target specific resources.

The following Organizational Units were created:

- _Administration
- People
- Groups
- Workstations

📸 **Paste complete Organizational Unit hierarchy here**

*Figure 2 – Organizational Unit hierarchy within the corp.lab domain.*

---

# Administration Organizational Unit

The **_Administration** Organizational Unit was created to contain privileged administrative accounts and future administrative resources.

Separating privileged accounts from standard users is considered a security best practice as it enables different security policies, auditing and Group Policy settings to be applied independently.

📸 **Paste _Administration OU here**

*Figure 3 – Administrative Organizational Unit.*

---

# People Organizational Unit

The **People** Organizational Unit was created to store standard user accounts within the domain.

This separation provides better organisation than storing users inside the default Users container and allows future user-based Group Policies to be linked directly to the OU.

📸 **Paste People OU here**

*Figure 4 – People Organizational Unit.*

---

# Workstations Organizational Unit

The **Workstations** Organizational Unit was created to contain all domain-joined endpoint devices.

This Organizational Unit will later receive workstation-specific Group Policies including security baselines, Defender configuration, BitLocker policies and Windows Update settings.

📸 **Paste Workstations OU here**

*Figure 5 – Workstations Organizational Unit.*

---

# Groups Organizational Unit

The **Groups** Organizational Unit stores the Active Directory Security Groups used throughout the environment.

Keeping security groups inside their own Organizational Unit simplifies administration and makes permission management significantly easier as the environment grows.

📸 **Paste Groups OU here**

*Figure 6 – Groups Organizational Unit.*

---

# Creating the First Domain User

The first standard domain user account (**John Smith**) was created inside the **People** Organizational Unit.

This account will be used throughout the remainder of the project for:

- Authentication testing
- File permission validation
- Group Policy testing
- Access control validation
- Security monitoring

Creating a dedicated test account prevents administrative accounts from being used for normal day-to-day activities and mirrors enterprise best practices.

📸 **Paste John Smith user account here**

*Figure 7 – John Smith Active Directory user account.*

---

# User Properties

After the user account was created, the account configuration was reviewed to verify that the object had been created successfully.

At this stage the account was configured with the required password settings before being assigned to the appropriate security groups.

📸 **Paste General tab here**

*Figure 8 – John Smith user properties.*

---

# Creating Security Groups

Role-based access control was implemented using Active Directory Security Groups.

Rather than assigning permissions directly to individual users, users become members of security groups which are then granted permissions to enterprise resources.

This approach greatly simplifies administration and follows Microsoft's recommended security practices.

The following security groups were created:

### Global Groups (GG)

- GG_IT_Users
- GG_HR_Users
- GG_Finance_Users
- GG_Sales_Users
- GG_Management_Users
- GG_All_Staff

### Domain Local Groups (DL)

- DL_IT_RW
- DL_HR_RW
- DL_Finance_RW
- DL_Sales_RW
- DL_Management_RW
- DL_All_Staff_RW

📸 **Paste Security Groups list here**

*Figure 9 – Global and Domain Local security groups.*

---

# Implementing AGDLP

Microsoft recommends using the **AGDLP** model for assigning permissions within Active Directory.

AGDLP stands for:

- **A** – Accounts
- **G** – Global Groups
- **DL** – Domain Local Groups
- **P** – Permissions

Instead of assigning permissions directly to user accounts, users are placed into Global Security Groups.

Those Global Security Groups are then nested inside Domain Local Groups which are assigned permissions to enterprise resources.

This significantly reduces administrative overhead and provides a scalable access control model.

The first implementation followed this structure:

```text
John Smith
      │
      ▼
GG_IT_Users
      │
      ▼
DL_IT_RW
      │
      ▼
Enterprise Resource Permissions
```

📸 **Paste GG_IT_Users properties here**

*Figure 10 – Global Security Group.*

📸 **Paste DL_IT_RW properties here**

*Figure 11 – Domain Local Security Group.*

📸 **Paste GG_IT_Users nested inside DL_IT_RW here**

*Figure 12 – AGDLP group nesting.*

📸 **Paste John Smith Member Of tab here**

*Figure 13 – John Smith assigned to GG_IT_Users.*

---

# Validation

The Active Directory administrative structure was validated by confirming the following:

- All Organizational Units were successfully created.
- The Organizational Unit hierarchy matched the planned enterprise design.
- The **John Smith** domain user account was successfully created.
- Global Security Groups were created without errors.
- Domain Local Security Groups were created without errors.
- Group nesting was configured according to the Microsoft AGDLP model.
- John Smith was successfully assigned to the appropriate Global Security Group.
- Active Directory replication completed successfully (single Domain Controller environment).

The completed structure now provides a scalable administrative framework that supports future Group Policy deployment, delegated administration and enterprise resource permissions.

📸 **Paste completed Active Directory structure here**

*Figure 14 – Completed Active Directory administrative structure.*

---

# Enterprise Benefits

Implementing a structured Active Directory hierarchy provides several operational and security benefits:

- Simplifies administration of users and computers.
- Enables targeted Group Policy deployment.
- Supports delegated administration.
- Reduces administrative overhead.
- Improves scalability as the environment grows.
- Simplifies permission management.
- Reduces the risk of assigning permissions directly to user accounts.
- Aligns with Microsoft Active Directory best practices.

By implementing Organizational Units and AGDLP before assigning permissions, future changes can be made by modifying group memberships rather than individual resource permissions.

---

# Security Considerations

Active Directory is one of the highest-value targets within an enterprise environment.

Poorly organised Organizational Units or incorrectly assigned permissions can significantly increase the impact of a security breach.

Implementing AGDLP helps reduce these risks by separating identity management from permission assignment.

Key security advantages include:

- Reduced privilege creep.
- Easier access reviews.
- Simplified auditing.
- Consistent permission assignments.
- Faster user onboarding and offboarding.
- Reduced likelihood of permission misconfiguration.

This administrative structure provides a strong foundation for implementing least privilege across the environment.

---

# Lessons Learned

This phase reinforced several key Active Directory administration concepts.

Creating Organizational Units before deploying Group Policies provides a clean administrative structure and simplifies future management.

Separating users, workstations and security groups into dedicated Organizational Units makes the environment significantly easier to administer than relying on the default Active Directory containers.

Implementing Microsoft's AGDLP model demonstrated how enterprise organisations manage permissions at scale without assigning permissions directly to individual users.

These concepts are fundamental to enterprise Windows administration and are widely used in production Active Directory environments.

---

# Snapshot

A VirtualBox snapshot was created after successfully completing the Active Directory administrative configuration.

This restore point captures the environment prior to implementing enterprise file services and access permissions, allowing the lab to be quickly restored if future configuration changes introduce unexpected issues.

📸 **Paste VirtualBox snapshot here**

*Figure 15 – VirtualBox snapshot after completing Phase 05.*

---

# Next Phase

The next phase focuses on implementing enterprise file services using the Active Directory structure created during this phase.

Topics include:

- Creating enterprise file shares.
- Configuring SMB share permissions.
- Configuring NTFS permissions.
- Applying AGDLP to resource access.
- Validating effective permissions.
- Testing user access using John Smith.
- Preparing the environment for Group Policy deployment.

---

# SOC Analyst Perspective

Although Active Directory administration is traditionally a systems administration responsibility, it has significant relevance to Security Operations.

Identity is one of the primary attack surfaces in modern enterprise environments. Threat actors frequently attempt to escalate privileges by creating new accounts, modifying group memberships or abusing existing administrative groups.

Understanding how Active Directory is structured enables SOC analysts to quickly identify abnormal administrative activity and distinguish legitimate changes from malicious behaviour.

Examples of suspicious Active Directory activity include:

- Creation of unexpected user accounts.
- Unauthorized Organizational Unit modifications.
- Addition of users to privileged security groups.
- Changes to nested group memberships.
- Privilege escalation through administrative groups.
- Unusual authentication activity from newly created accounts.

Security tools such as Microsoft Defender for Endpoint, Microsoft Sentinel and Windows Security Event Logs generate telemetry whenever these administrative actions occur. Analysts who understand the normal Active Directory structure can investigate these events more efficiently and identify indicators of compromise earlier in the attack lifecycle.

Building this administrative foundation not only supports future Windows administration tasks but also develops the practical knowledge required for Security Operations Centre (SOC) investigations involving identity, authentication and privilege escalation.

---

# Screenshot Checklist

| # | Screenshot | Purpose |
|---|------------|---------|
| 1 | Active Directory Users and Computers | ADUC management console |
| 2 | Complete Organizational Unit hierarchy | Enterprise OU design |
| 3 | _Administration OU | Administrative container |
| 4 | People OU | User container |
| 5 | Workstations OU | Computer container |
| 6 | Groups OU | Security Groups container |
| 7 | John Smith user account | Standard domain user |
| 8 | John Smith Properties (General) | User configuration |
| 9 | Security Groups list | Global and Domain Local groups |
| 10 | GG_IT_Users properties | Global Security Group |
| 11 | DL_IT_RW properties | Domain Local Security Group |
| 12 | GG_IT_Users nested inside DL_IT_RW | AGDLP implementation |
| 13 | John Smith Member Of tab | Group membership validation |
| 14 | Final Active Directory structure | Validation |
| 15 | VirtualBox snapshot | Phase completion |

---
