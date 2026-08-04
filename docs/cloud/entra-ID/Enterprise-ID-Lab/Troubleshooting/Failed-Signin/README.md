## Section 8 — Failed Sign-In Investigation

A failed sign-in was generated using an incorrect password.

### Sign-In Result

| Field | Result |
|---|---|
| Status | Failure |
| Error code | `50126` |
| Failure reason | Invalid username or password |
| Application | OfficeHome |
| Client | Browser |
| Authentication requirement | Single-factor authentication |

### Analysis

The account was recognised, but the supplied credentials were invalid.

This was not caused by:

- Licensing
- Conditional Access
- MFA
- Account disablement
- Service outage

### Security Consideration

One failed sign-in is normally user error.

Repeated `50126` failures across many users or IP addresses may indicate:

- Password spraying
- Credential stuffing
- Account compromise attempts

### Troubleshooting structure

> I would review the Entra sign-in event, start with the error code and failure reason, verify the username and account status, check whether the password was recently changed, and reset the password if required. I would also review repeated failures for signs of a wider attack.

---

## Audit Evidence Reviewed

The Entra audit logs were used to confirm:

- User creation
- Group membership changes
- Role assignments
- Role removal
- Password-profile updates
- Account disablement
- Account enablement
- Manager assignment
- User-property updates

Audit logs recorded:

- Activity
- Date and time
- Result
- Target resource
- Initiating administrator
- Source IP address

---

## Skills Demonstrated

- Microsoft Entra ID administration
- Cloud-user creation
- Security-group management
- Role-based access control
- Least privilege
- Separation of duties
- Password reset
- Session revocation
- Account disablement
- Joiner, mover, and leaver processes
- Audit-log analysis
- Sign-in-log investigation
- Identity troubleshooting

---
