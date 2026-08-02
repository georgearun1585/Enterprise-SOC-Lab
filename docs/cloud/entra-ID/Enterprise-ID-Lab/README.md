# Microsoft Entra ID Enterprise Identity Lab

## Project Overview

This lab demonstrates the setup and administration of an enterprise-style Microsoft Entra ID environment using a Microsoft Entra ID Free tenant.

The goal was to build practical experience in:

- Cloud identity administration
- Security group management
- User lifecycle management
- Administrative roles
- Least privilege
- Password resets
- Session revocation
- Account disabling
- Joiner, mover, and leaver processes
- Audit-log review
- Sign-in troubleshooting

> This is a lab environment. It is not a production tenant.

---

## Environment

| Component | Details |
|---|---|
| Platform | Microsoft Entra ID |
| Tenant type | Cloud tenant |
| Licence | Microsoft Entra ID Free |
| Primary domain | `EKITS811.onmicrosoft.com` |
| Admin portal | Microsoft Entra admin centre |
| User type used | Member and Guest |
| Group type used | Security |
| Membership type | Assigned |

---

## Lab Structure

### Department Security Groups

The following cloud security groups were created:

- `SG-NZ-IT-Users`
- `SG-NZ-Finance-Users`
- `SG-NZ-Operations-Users`

### Naming Convention

Example:

```text
SG-NZ-IT-Users
```

Meaning:

- `SG` = Security Group
- `NZ` = New Zealand
- `IT` = Department
- `Users` = User membership group

---
