# Enterprise SOC Lab – Phase 06: Enterprise File Server & AGDLP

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
| Server OS | Windows Server 2022 |
| Client OS | Windows 10 Enterprise |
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

Folders were created for all six departments (Finance, HR, IT, Marketing, Operations and Sales). The **IT** share was used to demonstrate and validate the AGDLP model; the remaining departments follow the same pattern.

> **Design note:** The share is hosted on DC01 due to lab resource limits. In production, file shares would be placed on a dedicated member file server rather than a Domain Controller, reducing the attack surface of the DC.

<img width="2184" height="1012" alt="Server Manager Shares view" src="https://github.com/user-attachments/assets/3b78aa97-5c4e-4c2e-bf08-0a8ace8d7c4b" />


*Figure 1 – Server Manager showing enterprise file shares.*

---

# Creating the SMB Share

The New Share Wizard was used to publish the folder as an SMB share.

Publishing the folder allows authenticated users to access the resource across the network while still allowing Windows to enforce Share and NTFS permissions independently.

 <img width="1631" height="802" alt="Server Man specify permissions" src="https://github.com/user-attachments/assets/505326e7-085e-492a-8410-2b30828d9b8c" />


*Figure 2 – Creating the SMB share.*

---

# Configuring Share Permissions

SMB Share permissions control access before NTFS permissions are evaluated.

For simplicity and to align with Microsoft's recommended practice, the Share Permissions were left open while NTFS permissions were used as the primary access control mechanism.

This approach simplifies administration while allowing NTFS permissions to provide granular security.

<img width="1403" height="887" alt="AD Check Permission for folder share" src="https://github.com/user-attachments/assets/bcd1068a-3952-4741-aa9a-9d0d8c43bbc0" />

*Figure 3 – SMB Share permissions.*

---

# Configuring NTFS Permissions

NTFS permissions provide the primary layer of authorization within Windows.

The Security tab was used to review the default permissions before implementing the organization's access model.

<img width="1052" height="616" alt="Server Man checking permissions" src="https://github.com/user-attachments/assets/2659b838-7508-4b74-8cdb-ee2fe837b33f" />

*Figure 4 – Initial NTFS permissions.*

---

# Reviewing Advanced Security Settings

Advanced Security Settings were reviewed to understand inherited permissions before modifying the Access Control List (ACL).

This view provides visibility into inherited permissions, ownership and effective security entries.

<img width="1052" height="616" alt="Server Man checking permissions" src="https://github.com/user-attachments/assets/c01ae35d-9068-40da-a29a-76cc69d48dc9" />


*Figure 5 – Advanced Security Settings.*

---

# Removing Inherited Permissions

The default inherited permissions granted unnecessary access for this scenario.

Inheritance was disabled and the inherited Access Control Entries (ACEs) were converted into explicit permissions before unnecessary entries were removed.

This process provides tighter administrative control over access to the folder.

<img width="789" height="544" alt="Disabling Inheritance permissions" src="https://github.com/user-attachments/assets/24fa14ee-d52e-47e3-9a30-a41226b2b1e9" />

*Figure 6 – Disabling NTFS inheritance.*

<img width="884" height="741" alt="Deleting Users from permission list" src="https://github.com/user-attachments/assets/7166275f-8f3c-43ff-962d-91ee8c69232d" />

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

<img width="663" height="570" alt="Checking Domain Local resource properties" src="https://github.com/user-attachments/assets/78661554-526f-4f41-a5b2-a313454188af" />

*Figure 8 – GG_IT_Users nested inside DL_IT_RW.*

---

# Assigning Resource Permissions

Once the AGDLP structure had been established, permissions were assigned only to the Domain Local Group.

The **DL_IT_RW** group received **Modify** permissions on the IT share.

No individual user accounts were granted direct permissions.

This follows Microsoft's recommended enterprise access control model.

<img width="775" height="277" alt="View Access permission list for Folder IT" src="https://github.com/user-attachments/assets/6dde699d-9881-4b66-91fb-cdf4dd60bc82" />

*Figure 9 – DL_IT_RW assigned Modify permissions.*

---

# Verifying Effective Access

Windows Effective Access was used to calculate the permissions granted to John Smith after group memberships and nested permissions had been evaluated.

This confirms that Windows correctly resolves inherited group memberships before granting access.

<img width="1525" height="764" alt="View Effective access for folder IT" src="https://github.com/user-attachments/assets/f495d25c-575f-4662-a153-2a864b260b45" />

*Figure 10 – Effective Access verification.*

---

# Testing User Access

Access was tested from the Windows 10 domain workstation using the John Smith account.

The test confirmed:

- Domain authentication succeeded.
- Network connectivity to the share succeeded.
- Group membership was correctly evaluated.
- Resource permissions were enforced successfully.

<img width="1700" height="1397" alt="Kerberos ticket list  klist" src="https://github.com/user-attachments/assets/94d6ee4b-ab17-4260-8cb9-b8f000e21250" />

*Figure 11 – Access verification from WIN10-01.*

---

# Verifying Kerberos Authentication

Kerberos tickets were reviewed using the **klist** utility.

The presence of Kerberos service tickets confirmed that authentication was being performed by Active Directory rather than falling back to NTLM.

This demonstrates that the domain authentication process is functioning correctly.

The Kerberos service ticket for `cifs/DC01.corp.lab` is shown in **Figure 11**.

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

# Troubleshooting

## Issue 1 – Domain user denied access to the IT share

**Symptom:** From WIN10-01, `dir \\DC01\IT` as John Smith returned **"Access is denied"**, even though John was a member of `GG_IT_Users`, which was nested inside `DL_IT_RW`.

**Investigation:**

| Check | Command | Result |
|---|---|---|
| Share permissions | `Get-SmbShareAccess -Name IT` | Everyone – Full Control ✅ |
| NTFS permissions | `(Get-Acl C:\Shares\IT).Access` | **DL_IT_RW missing** ❌ |

<img width="1922" height="995" alt="Fig12-NTFS-before-after_1" src="https://github.com/user-attachments/assets/914ed856-c6e6-458e-aa52-66d95a78eb5c" />

*Figure 12 – NTFS permissions before (DL_IT_RW missing) and after the fix (DL_IT_RW – Modify).*

**Root cause:** The `DL_IT_RW` entry was missing from the folder's NTFS permissions. The share allowed the connection, but NTFS blocked access to the folder itself.

**Fix:** Re-added `DL_IT_RW` with **Modify** permissions on `C:\Shares\IT` (Folder Properties → Security → Edit → Add).

**Verification:** John Smith signed out and back in to refresh his access token, then successfully listed the share and created a test file.

<img width="1026" height="767" alt="Fig13-John-access-denied-then-success_1" src="https://github.com/user-attachments/assets/930533b1-0b08-4cfc-8b79-864adfcb9c7a" />

*Figure 13 – Access denied before the fix, and successful access after.*

**Lesson:** Windows evaluates **both** share permissions and NTFS permissions, and the most restrictive result wins. When troubleshooting access, always check both layers.

---

## Issue 2 – Unintended share of the parent folder

**Symptom:** Server Manager listed an additional share named **Shares**, pointing to `C:\Shares`, the parent folder containing every department's data.

**Root cause:** The parent folder had been shared in addition to the IT folder, exposing the paths of all department folders over the network.

**Fix:** Removed the share using **Server Manager → Shares → Stop Sharing**. The folder and its data were unaffected; only the network share was removed.

**Lesson:** Share only what users need. Even when NTFS permissions protect each subfolder, exposing a parent folder increases the attack surface and contradicts the principle of least privilege.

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
