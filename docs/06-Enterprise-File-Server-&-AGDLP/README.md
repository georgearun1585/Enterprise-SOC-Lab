# Phase 06 – Enterprise File Server & AGDLP

## Project Overview

Following the completion of Active Directory administration, this phase focused on implementing enterprise file services and applying Microsoft's recommended AGDLP access control model.

A departmental file share was created to simulate a real-world enterprise file server. Share permissions and NTFS permissions were configured separately before applying role-based access control using Active Directory Security Groups.

Rather than assigning permissions directly to user accounts, Global Security Groups were nested inside Domain Local Security Groups. Permissions were then assigned only to the Domain Local Groups, providing a scalable and maintainable authorization model.

The completed configuration was validated using Effective Access, Kerberos authentication and end-user testing from the Windows 10 workstation.

---

# Objectives

- Create an enterprise file share
- Configure SMB Share permissions
- Configure NTFS permissions
- Remove unnecessary inherited permissions
- Implement Microsoft's AGDLP model
- Assign resource permissions using Domain Local Groups
- Validate Effective Access
- Test user access from a domain workstation
- Verify Kerberos authentication

---

# Environment

| Component | Configuration |
|------------|---------------|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Client | WIN10-01 |
| Operating System | Windows Server 2022 |
| Domain | corp.lab |
| Share Location | C:\Shares\IT |
| Authentication | Active Directory (Kerberos) |

---

# Creating the Enterprise File Share

A dedicated departmental file share was created on the Domain Controller.

The folder structure was designed to simulate a departmental resource that would later be accessed by authenticated domain users.

The IT department share was created at:

```text
C:\Shares\IT
```

This folder became the protected enterprise resource used throughout the remainder of the lab.

📸 **Paste Server Manager Shares view here**

*Figure 1 – Server Manager showing enterprise file shares.*

---

# Creating the SMB Share

The New Share Wizard was used to publish the folder as an SMB share.

Publishing the folder allows authenticated users to access the resource across the network while still allowing Windows to enforce Share and NTFS permissions independently.

📸 **Paste New Share Wizard (Specify Permissions) here**

*Figure 2 – Creating the SMB share.*

---

# Configuring Share Permissions

SMB Share permissions control access before NTFS permissions are evaluated.

For simplicity and to align with Microsoft's recommended practice, the Share Permissions were left open while NTFS permissions were used as the primary access control mechanism.

This approach simplifies administration while allowing NTFS permissions to provide granular security.

📸 **Paste Share Permissions screenshot here**

*Figure 3 – SMB Share permissions.*

---

# Configuring NTFS Permissions

NTFS permissions provide the primary layer of authorization within Windows.

The Security tab was used to review the default permissions before implementing the organization's access model.

📸 **Paste NTFS Security tab here**

*Figure 4 – Initial NTFS permissions.*

---

# Reviewing Advanced Security Settings

Advanced Security Settings were reviewed to understand inherited permissions before modifying the Access Control List (ACL).

This view provides visibility into inherited permissions, ownership and effective security entries.

📸 **Paste Advanced Security Settings here**

*Figure 5 – Advanced Security Settings.*

---

# Removing Inherited Permissions

The default inherited permissions granted unnecessary access for this scenario.

Inheritance was disabled and the inherited Access Control Entries (ACEs) were converted into explicit permissions before unnecessary entries were removed.

This process provides tighter administrative control over access to the folder.

📸 **Paste Disable Inheritance dialog here**

*Figure 6 – Disabling NTFS inheritance.*

📸 **Paste Removing Users permission screenshot here**

*Figure 7 – Removing unnecessary inherited permissions.*

---

# Implementing AGDLP

Microsoft recommends using the AGDLP model for enterprise authorization.

Instead of assigning permissions directly to users, access is managed using nested Active Directory Security Groups.

The implemented hierarchy was:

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
C:\Shares\IT
```

This approach separates identity management from resource authorization, making permissions significantly easier to manage as the environment grows.

📸 **Paste DL_IT_RW Members tab here**

*Figure 8 – GG_IT_Users nested inside DL_IT_RW.*

---

# Assigning Resource Permissions

Once the AGDLP structure had been established, permissions were assigned only to the Domain Local Group.

The **DL_IT_RW** group received **Modify** permissions on the IT share.

No individual user accounts were granted direct permissions.

This follows Microsoft's recommended enterprise access control model.

📸 **Paste Final NTFS Permission List here**

*Figure 9 – DL_IT_RW assigned Modify permissions.*

---

# Verifying Effective Access

Windows Effective Access was used to calculate the permissions granted to John Smith after group memberships and nested permissions had been evaluated.

This confirms that Windows correctly resolves inherited group memberships before granting access.

📸 **Paste Effective Access screenshot here**

*Figure 10 – Effective Access verification.*

---

# Testing User Access

Access was tested from the Windows 10 domain workstation using the John Smith account.

The test confirmed:

- Domain authentication succeeded.
- Network connectivity to the share succeeded.
- Group membership was correctly evaluated.
- Resource permissions were enforced successfully.

📸 **Paste Command Prompt access test here**

*Figure 11 – Access verification from WIN10-01.*

---

# Verifying Kerberos Authentication

Kerberos tickets were reviewed using the **klist** utility.

The presence of Kerberos service tickets confirmed that authentication was being performed by Active Directory rather than falling back to NTLM.

This demonstrates that the domain authentication process is functioning correctly.

📸 **Paste klist screenshot here**

*Figure 12 – Kerberos authentication verification.*

---

# Validation

The enterprise file server implementation was validated by confirming:

- SMB share created successfully.
- Share permissions configured.
- NTFS permissions configured.
- Inheritance disabled where appropriate.
- Unnecessary permissions removed.
- AGDLP implemented successfully.
- Resource permissions assigned only to Domain Local Groups.
- Effective Access validated.
- Kerberos authentication confirmed.
- Domain user successfully accessed the enterprise resource.

---

# Enterprise Benefits

Implementing AGDLP provides several operational benefits:

- Simplifies permission management.
- Reduces administrative overhead.
- Supports least privilege.
- Enables role-based access control.
- Simplifies onboarding and offboarding.
- Improves scalability.
- Reduces permission sprawl.
- Supports enterprise auditing.

---

# Security Considerations

Separating authentication from authorization significantly improves enterprise security.

Rather than assigning permissions directly to user accounts, permissions are managed through security groups.

This reduces administrative errors, limits privilege creep and makes permission reviews significantly easier during security audits.

Using Effective Access also allows administrators to verify permissions before users access sensitive resources.

---

# Lessons Learned

This phase demonstrated the importance of separating identity management from authorization.

Implementing Microsoft's AGDLP model results in a scalable and maintainable permission structure that closely reflects enterprise Windows environments.

The combination of Share Permissions, NTFS Permissions, Active Directory Security Groups and Kerberos authentication illustrates how Windows controls access to protected resources.

Understanding this process is fundamental for both Windows administrators and SOC analysts investigating authorization or privilege escalation incidents.

---

# Snapshot

A VirtualBox snapshot was created after successfully completing the enterprise file server configuration.

This restore point captures the environment before Group Policy deployment and provides a stable baseline for future administrative tasks.

---

# Next Phase

The next phase focuses on implementing Group Policy Objects (GPOs) to centrally manage users and workstations throughout the domain.

Topics include:

- Group Policy architecture
- Creating and linking GPOs
- Password policies
- Security baselines
- Windows Defender policies
- Desktop restrictions
- Administrative Templates
- Policy verification

---

# SOC Analyst Perspective

Enterprise file servers are frequent targets during cyber attacks because they often contain sensitive business information.

Understanding how Windows evaluates Share Permissions, NTFS Permissions, Active Directory Security Groups and Kerberos authentication enables SOC analysts to investigate unauthorized access more effectively.

During incident response, analysts commonly review:

- Changes to NTFS permissions.
- Unexpected group membership modifications.
- Privilege escalation through nested security groups.
- Kerberos authentication events.
- Access to sensitive file shares.
- Attempts to bypass authorization controls.

Knowledge of AGDLP allows analysts to quickly identify whether suspicious access resulted from direct permissions, inherited permissions or group membership changes.

Understanding these authorization pathways is essential when investigating ransomware activity, insider threats and privilege escalation within enterprise Active Directory environments.
