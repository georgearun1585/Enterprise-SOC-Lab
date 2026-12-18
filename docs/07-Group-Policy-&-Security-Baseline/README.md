# Enterprise SOC Lab – Phase 07: Group Policy & Security Baseline

## Project Overview

With the Active Directory structure, users and file services in place, this phase introduced **Group Policy** to centrally enforce security settings on domain workstations.

Rather than configuring each workstation by hand, a single Group Policy Object (GPO) was created and linked to the **Workstations** Organizational Unit. Every computer placed in that OU automatically receives the same security baseline.

The baseline covers three areas that matter to both desktop administration and security operations:

- **Microsoft Defender Antivirus** – real-time protection enforced
- **Windows Defender Firewall** – domain profile enabled with logging
- **Advanced Audit Policy** – logon, logoff, lockout and process creation events recorded for investigation

---

# Objectives

- Review the default Group Policy configuration
- Create a workstation security baseline GPO
- Link the GPO to the Workstations OU
- Enforce Microsoft Defender Antivirus real-time protection
- Configure Windows Defender Firewall for the domain profile
- Enable firewall logging
- Configure Advanced Audit Policy for authentication events
- Enable command-line logging for process creation events
- Verify policy application on the workstation

---

# Environment

| Component | Configuration |
|------------|---------------|
| Domain Controller | DC01 – Windows Server 2022 |
| Workstation | WIN10-01 – Windows 10 Enterprise |
| Domain | corp.lab |
| Management Tool | Group Policy Management Console (GPMC) |
| GPO Name | GPO-Workstation-Security-Baseline |
| Linked To | OU=Workstations,DC=corp,DC=lab |

---

# Group Policy Management Console

Group Policy was managed using the **Group Policy Management Console (GPMC)** on DC01.

Before any changes, the default configuration contained only the **Default Domain Policy** and **Default Domain Controllers Policy**.

<img width="771" height="622" alt="Group Policy Management Initial" src="https://github.com/user-attachments/assets/fe94598e-18e5-4d75-a152-66f1f47f63db" />

*Figure 1 – Group Policy Management Console before the baseline was created.*

---

# Target Organizational Unit

The baseline was designed for workstations only, so it was linked to the **Workstations** OU rather than the domain root.

This keeps workstation settings separate from servers and Domain Controllers, which require different policies.

<img width="695" height="529" alt="AD OU workstations " src="https://github.com/user-attachments/assets/6ab938a9-a1e3-40b8-a9e4-7e0a3c9f3001" />

*Figure 2 – WIN10-01 located in the Workstations OU.*

---

# Creating the Security Baseline GPO

A new GPO named **GPO-Workstation-Security-Baseline** was created and linked directly to the Workstations OU.

The `GPO-<Scope>-<Purpose>` naming format makes it clear what each policy does and where it applies, which matters as the number of GPOs grows.

<img width="1919" height="878" alt="Creating new GPO, worksations" src="https://github.com/user-attachments/assets/68d8d93c-14bc-4d68-8bf8-6e33d05338db" />

*Figure 3 – Creating and linking the GPO to the Workstations OU.*

<img width="1912" height="737" alt="Security Baseline Group Policy  Workstation" src="https://github.com/user-attachments/assets/10dadc9d-3b07-45ce-a549-54103813ebce" />

*Figure 4 – GPO-Workstation-Security-Baseline linked to the Workstations OU.*

<img width="1005" height="786" alt="baseline security edit, computer confguration  policies " src="https://github.com/user-attachments/assets/1e848280-b80f-4bbd-a5d6-c31ff3889c22" />

*Figure 5 – Editing the Computer Configuration of the baseline GPO.*

---

# Microsoft Defender Antivirus

Real-time protection was enforced so that users cannot switch it off.

**Path:** Computer Configuration → Policies → Administrative Templates → Windows Components → Microsoft Defender Antivirus → Real-time Protection

| Setting | Value |
|---|---|
| Turn off real-time protection | **Disabled** |

Setting *"Turn off real-time protection"* to **Disabled** is a double negative: it forces real-time protection **on**.

<img width="1835" height="1018" alt="Group Policy Management  Compuiter configuration Turning on real time protection Mdefender AV" src="https://github.com/user-attachments/assets/a2246f29-bdc2-42d0-8e6b-78077f520d32" />

*Figure 6 – Defender Antivirus real-time protection policy.*

<img width="1236" height="827" alt="Turned on Real time protection Mdefender AV" src="https://github.com/user-attachments/assets/e711d271-bb11-41b2-97ab-f6d5ac6ee86c" />

*Figure 7 – Real-time protection policy configured.*

---

# Windows Defender Firewall

The firewall was configured for the **Domain Profile**, which applies when the workstation is connected to the corporate network.

**Path:** Computer Configuration → Policies → Windows Settings → Security Settings → Windows Defender Firewall with Advanced Security

| Setting | Value |
|---|---|
| Firewall state | **On** |
| Inbound connections | **Block (default)** |
| Outbound connections | **Allow (default)** |
| Log dropped packets | **Yes** |
| Log successful connections | **Yes** |
| Log file | `%systemroot%\system32\logfiles\firewall\pfirewall.log` |
| Size limit | 4,096 KB |

<img width="1915" height="1025" alt="edit security baseline windows firewall advanced settings GP" src="https://github.com/user-attachments/assets/6ce073bb-0d49-4247-ad06-7fdf00c8bb3e" />

*Figure 8 – Windows Defender Firewall with Advanced Security in the GPO.*

<img width="3440" height="1378" alt="fig 9 new" src="https://github.com/user-attachments/assets/fa3b5bd1-94e9-4d29-87e6-d2a1b092d891" />

*Figure 9 – Domain Profile firewall state.*

<img width="3440" height="1383" alt="figure 10" src="https://github.com/user-attachments/assets/ac53d9f6-9157-4fbc-8454-8913ec49d2af" />

*Figure 10 – Firewall logging for dropped and successful connections.*

### Design Decision – Block vs Block All

The inbound setting was initially configured as **Block all connections**. That option ignores every allow rule, including those needed for remote management, Configuration Manager client installation and remote event log collection.

It was changed to **Block (default)**, which still blocks unsolicited inbound traffic while allowing explicitly approved rules. This is the standard enterprise configuration and is required for the endpoint management phases that follow.

---

# Advanced Audit Policy

Advanced Audit Policy was configured so that authentication activity on workstations is recorded in the Security event log.

**Path:** Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies

| Category | Subcategory | Setting | Key Event IDs |
|---|---|---|---|
| Logon/Logoff | Audit Logon | **Success and Failure** | 4624, 4625 |
| Logon/Logoff | Audit Logoff | **Success** | 4634 |
| Logon/Logoff | Audit Account Lockout | **Failure** | 4625 (lockout) |
| Logon/Logoff | Audit Special Logon | **Success** | 4672 |
| Detailed Tracking | Audit Process Creation | **Success** | 4688 |

<img width="1430" height="908" alt="Audit policy audti special logon suceess" src="https://github.com/user-attachments/assets/0f4e5c53-9086-42d6-be31-24d804ca3f01" />

*Figure 11 – Logon/Logoff audit subcategories configured.*

<img width="3440" height="1383" alt="Audit Process Creation Success" src="https://github.com/user-attachments/assets/7fa5a2ed-c31c-43f5-802a-5f6751ae2aeb" />

*Figure 12 – Process creation auditing enabled.*

---

# Command-Line Process Auditing

By default, event 4688 records that a process started but not **how** it was started. Enabling command-line logging adds the full command, which is essential for spotting malicious PowerShell or living-off-the-land activity.

**Path:** Computer Configuration → Policies → Administrative Templates → System → Audit Process Creation

| Setting | Value |
|---|---|
| Include command line in process creation events | **Enabled** |

<img width="1898" height="1021" alt="Audti Process creation, include command line process creation events" src="https://github.com/user-attachments/assets/914cb5a3-bfe3-4e0f-9537-abfe94922ad6" />

*Figure 13 – Command-line logging enabled for process creation events.*

> **Note:** This setting only works when the **Audit Process Creation** subcategory (Figure 12) is also enabled.

---

# Applying and Verifying the Policy

The policy was applied immediately on WIN10-01 using:

```cmd
gpupdate /force
```

<img width="1302" height="873" alt="GPupdate forced on WIN10-01" src="https://github.com/user-attachments/assets/a8e1bb21-5c6e-47cd-8f6d-9b36dbb4e27e" />

*Figure 14 – Group Policy update forced on WIN10-01.*

Applied policies were then confirmed using `gpresult`:

```cmd
gpresult /scope computer /r
```

<img width="690" height="1025" alt="Admin WIN10 01 gpresult scope computer r " src="https://github.com/user-attachments/assets/7bf65e34-60ba-42b1-96ce-98fc6643ec4d" />

*Figure 15 – GPO-Workstation-Security-Baseline applied to the WIN10-01 computer object.*

Running `gpresult /r` as John Smith showed no user GPOs applied. This is expected: the baseline contains **computer** settings only, and John's account sits in the People OU, not the Workstations OU.

<img width="699" height="964" alt="John smith WIN10 01 gpresult r" src="https://github.com/user-attachments/assets/cbeff0e0-2667-41e8-86bb-f1ffd6930b5b" />

*Figure 16 – User policy results for John Smith.*

Each setting was then checked on the workstation itself:

```powershell
Get-MpPreference | Select-Object DisableRealtimeMonitoring
Get-NetFirewallProfile -PolicyStore ActiveStore -Name Domain | Format-List Name, Enabled, LogFileName, LogMaxSizeKilobytes, LogAllowed, LogBlocked
```

<img width="961" height="852" alt="DoubleCheck Realtime Monitoring disabled false " src="https://github.com/user-attachments/assets/06172d78-9ecc-440b-b6b4-225300cfc897" />

*Figure 17 – DisableRealtimeMonitoring = False confirms real-time protection is on.*

<img width="2347" height="612" alt="Defender firewall, domain profile, properties confirmation powershel" src="https://github.com/user-attachments/assets/bbdad158-4781-4cdd-9e0a-5ec4133f3c83" />

*Figure 18 – Firewall domain profile enabled with logging active.*

---

# Validation

The baseline was validated by confirming:

- GPO-Workstation-Security-Baseline created and linked to the Workstations OU
- Policy applied to WIN10-01 (`gpresult`)
- Defender real-time protection enforced and cannot be disabled by users
- Firewall domain profile enabled, with inbound traffic blocked by default
- Firewall logging active for dropped and successful connections
- Logon, logoff, lockout and special logon auditing enabled
- Process creation auditing enabled with command-line logging

---

# Enterprise Benefits

- **Consistency:** every workstation receives identical security settings
- **Scalability:** new workstations are protected the moment they join the Workstations OU
- **Tamper resistance:** users cannot disable centrally enforced settings
- **Auditability:** `gpresult` provides evidence of which policies apply to which device
- **Separation:** workstation settings do not affect servers or Domain Controllers

---

# Security Considerations

Group Policy is one of the most powerful controls in a Windows domain, so changes to it should be treated as high-risk.

- Link GPOs as narrowly as possible (OU level, not domain level) to limit the impact of mistakes
- Test new policies on a pilot OU before wider deployment
- "Block all connections" can silently break management tooling; prefer "Block" with explicit allow rules
- Command-line logging can capture sensitive data such as passwords typed into commands, so access to Security logs must be restricted

---

# Lessons Learned

- Policy settings that use double negatives ("Turn off … = Disabled") must be read carefully and verified on the endpoint.
- Configuring a setting in the GPO is not proof it works. Verification on the client (`gpresult`, `Get-MpPreference`, `Get-NetFirewallProfile`) is what confirms the outcome.
- Some audit settings depend on each other: command-line logging does nothing unless Audit Process Creation is also enabled.
- `gpresult /r` as a standard user only shows user policy; computer policy needs an elevated `gpresult /scope computer /r`.

---

# Snapshot

A VirtualBox snapshot was taken after the baseline was applied and verified, providing a known-good restore point before endpoint management is introduced.

---

# Next Phase

The next phase introduces a **Windows 11** workstation, preparing the environment for Configuration Manager, Intune and co-management:

- Windows 11 Enterprise deployment with TPM 2.0 and Secure Boot
- Domain join and placement in the Workstations OU
- Automatic application of the security baseline

---

# SOC Analyst Perspective

This baseline is what makes workstation activity **visible** to a SOC.

| Event ID | Meaning | What an analyst looks for |
|---|---|---|
| 4624 | Successful logon | Unusual logon times, logon types or source machines |
| 4625 | Failed logon | Password spraying and brute force patterns |
| 4672 | Special privileges assigned | Unexpected administrative logons |
| 4688 | Process created (with command line) | Encoded PowerShell, LOLBins, suspicious parent/child processes |
| Firewall log | Allowed and dropped connections | Lateral movement and unexpected inbound connection attempts |

Without these policies, many attacks would leave little trace on the endpoint. Centrally enforcing them through Group Policy means every workstation produces consistent telemetry, ready to be forwarded to a SIEM such as Splunk or Microsoft Sentinel in later phases.
