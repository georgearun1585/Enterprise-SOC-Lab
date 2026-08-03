## Section 5 — Password Reset and Session Revocation

A simulated account-recovery process was completed for Alex Morgan, after an unsuccessful account login was detected in signinlogs

<img width="742" height="1274" alt="signin-logs-review-unsuccessful-login" src="https://github.com/user-attachments/assets/3d6972f4-a45c-4a08-95d2-dae138076743" />


### Actions Performed

1. Reset the user's password
   <img width="1617" height="720" alt="reset-password-alexmorgan" src="https://github.com/user-attachments/assets/c6470b90-191f-42a2-b0cb-0738c3269119" />
2. Generated a temporary password
3. Revoked active sign-in sessions
  <img width="1647" height="445" alt="revoked-sessions-alexmorgan" src="https://github.com/user-attachments/assets/c0ee5180-ebbb-4383-b900-8a758fe01704" />
4. Reviewed the audit logs
  <img width="1609" height="640" alt="inspected-auditlogs-alexmorgan" src="https://github.com/user-attachments/assets/91c65536-d2a9-4551-8598-974cc6a8fdd6" />

### Key Difference

- **Password reset** changes the user's credential
- **Revoke sessions** invalidates existing refresh tokens and forces reauthentication
- **Block sign-in** prevents new authentication attempts

### Interview Summary

> During a suspected compromise, I would reset the password, revoke active sessions, review sign-in activity, and verify that the account and authentication methods are secure.

---
