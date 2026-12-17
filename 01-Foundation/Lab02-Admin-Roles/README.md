# Lab 02: Administrative Roles and Emergency Access

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 16 Dec 2026

## Overview
Role-based access control (RBAC) limits what each administrator can do, and emergency access ("break-glass") accounts guarantee the tenant can be recovered if normal admins are locked out. This lab creates two emergency accounts, secures them with MFA, and defines which roles IT staff should hold instead of Global Administrator.

## Business scenario
Before any security policy is changed, the IT manager asks: *Make sure we can't lock ourselves out, and tell me who should have which admin role.*

## Objectives
- Create two cloud-only emergency access accounts and assign permanent Global Administrator.
- Group them for later Conditional Access exclusions.
- Register MFA on them, in line with Microsoft's mandatory MFA enforcement.
- Verify the sign-ins in the sign-in logs.
- Map IT job functions to least-privilege roles.

## Tools
Microsoft Entra admin center · Microsoft Graph PowerShell (read-only) · Microsoft Authenticator

## Workflow and findings

### 2.1 Emergency accounts
**Concept:** Microsoft's guidance is two cloud-only emergency accounts, permanently assigned Global Administrator, not tied to any individual, for when normal admins are locked out (bad Conditional Access policy, lost MFA device). Mandatory MFA enforcement covers them too, so they are not password-only (see 2.3 and 2.4).

**Steps:** Entra ID → Users → All users → New user → Create new user. Created `scs-emergency01` ("SCS Emergency Access 01") and `scs-emergency02` ("SCS Emergency Access 02") on the `.onmicrosoft.com` domain: cloud-only, unlicensed, no groups or roles yet, each with a unique random password of 25+ characters stored in a password manager (not in the repository). User count went from 52 to 54.

![Two emergency access accounts created](screenshots/2.1-emergency-accounts-created.png)

### 2.2 Role assignment
**Concept:** a role can be **Active** (usable now) or **Eligible** (just-in-time via PIM). Emergency accounts must be Active and permanent, because a just-in-time activation step can't be relied on during an outage.

**Steps:** Entra ID → Roles & admins → Global Administrator → Add assignments → selected both accounts → Active, permanently assigned, justification "Emergency access".

![Global Administrator assignments](screenshots/2.2-global-admin-assignments.png)

Verified with Graph (read-only):
```powershell
Connect-MgGraph -Scopes "RoleManagement.Read.Directory","Directory.Read.All"
$role = Get-MgDirectoryRole -Filter "displayName eq 'Global Administrator'"
(Get-MgDirectoryRoleMember -DirectoryRoleId $role.Id).Count
```
![Global Administrator count via Graph](screenshots/2.2-graph-global-admin-count.png)

Global Administrator count after assignment: **4**, all Active: two named admins and two emergency accounts.

### 2.3 Group and passkey policy
**Concept:** passkeys (FIDO2) are phishing-resistant: a cryptographic key held on a security key, phone or PC, unlocked with a PIN, fingerprint or face, and only valid for the genuine Microsoft sign-in page. The policy can be targeted at a group, and the group is also the single reference point for Conditional Access exclusions in later labs.

**Part A, group:** Entra ID → Groups → New group. Security group `SG-SCS-Emergency-Access`, Assigned membership, with the 2 accounts as members.

![Emergency access group](screenshots/2.3-emergency-access-group.png)

**Part B, passkey policy:** Entra ID → Authentication methods → Policies → Passkey (FIDO2). Opted in to passkey profiles (cannot be undone; harmless for this lab), allowed self-service set up, set the Default passkey profile to **Device-bound** only, then enabled the method and targeted it at `SG-SCS-Emergency-Access` only.

![Passkey policy: configure](screenshots/2.3-passkey-policy-configure.png)

![Passkey policy: enable and target](screenshots/2.3-passkey-policy-enable-and-target.png)

### 2.4 MFA registration
**Steps (InPrivate window):** signed in at `aka.ms/mysecurityinfo` as each emergency account, set a new random 25+ character password (stored in the password manager), then followed the "More information required" prompts to register **Microsoft Authenticator** (Add account → Work or school account → Scan QR code, then approved the test sign-in).

![Sign in to Security info](screenshots/2.4-mysecurityinfo-step1.png)
![Authenticator setup, step 2](screenshots/2.4-mysecurityinfo-step2.png)
![Authenticator setup, step 3](screenshots/2.4-mysecurityinfo-step3.png)
![Authenticator setup, step 4](screenshots/2.4-mysecurityinfo-step4.png)
![Authenticator setup, step 5](screenshots/2.4-mysecurityinfo-step5.png)
![Authenticator setup, step 6](screenshots/2.4-mysecurityinfo-step6.png)

On signing in again, `scs-emergency01` was prompted to create a passkey from the Authenticator app, which was completed:

![Passkey prompt from Authenticator](screenshots/2.4-passkey-prompt-in-authenticator.png)

![Passkey created](screenshots/2.4-passkey-created.png)

Security info for `scs-emergency01` now lists Password, Microsoft Authenticator (push MFA) and a **Passkey (Device bound)** held in Microsoft Authenticator on an Android device:

![Security info methods](screenshots/2.4-security-info-methods.png)

Verified from the admin side (Users → SCS Emergency Access 01 → Authentication methods):

![Authentication methods in Entra](screenshots/2.4-entra-authentication-methods.png)

- Both accounts registered **Microsoft Authenticator**.
- A **device-bound passkey** was created for `scs-emergency01` (screenshots above). Passkey status for `scs-emergency02`: `[ ]` (confirm).

### 2.5 Verification and role mapping
**Part A, sign-in evidence:** Entra ID → Monitoring & health → Sign-in logs, filtered by user. The log for `scs-emergency01` shows **Success** entries (including the Microsoft Authentication Broker sign-in after passkey creation). The earlier *Interrupted* entries are the MFA registration prompts, and one *Failure* preceded the successful sign-in.

![Sign-in logs for scs-emergency01](screenshots/2.5-sign-in-logs.png)

**Part B, role permissions (read-only):** 
Go to **Entra ID** → **Roles & admins** and open **Helpdesk Administrator**
<br>Read the Description tab for each role, noting what each can and can't reset.

![Helpdesk Administrator](screenshots/2.5-role-helpdesk-administrator.png)

Do the same for **User Administrator** and **Authentication Administrator**, and note one difference between each pair.

![User Administrator](screenshots/2.5-role-user-administrator.png)
![Authentication Administrator](screenshots/2.5-role-authentication-administrator.png)

| Job function | Role | Rationale |
|---|---|---|
| Service desk analyst | Helpdesk Administrator | Resets passwords for non-admin users only; cannot touch admin accounts |
| IT manager | User Administrator | Manages users, groups and licences without tenant-wide control |
| Security analyst | Security Reader (Security Operator if response actions are needed) | Read-only access to security data and sign-in activity |

## Expected outcome
Admin lockout protection in place before any Conditional Access policy exists, and a least-privilege role model ready for the staff created in Lab 03.

## Security considerations
- **Lab-only compromise:** Authenticator on a personal phone (including the device-bound passkey) was used because no FIDO2 security key was available. In production, use two hardware security keys stored in separate secure locations, and don't rely on a personal device, which can be lost, broken or leave with an employee.
- Emergency accounts are unlicensed (no mailbox to phish) and unused for daily work. Any sign-in by them should raise an alert; alerting is not configured in this lab.
- Emergency accounts are excluded from Conditional Access policies so a faulty policy can't lock out the last way into the tenant. They are still protected by Microsoft's mandatory MFA for admin portals and by a registered Authenticator method. In production they should use hardware passkeys and have sign-in alerts.
- Passwords and Tenant IDs are not published.

## Knowledge checks
- **Why cloud-only on `.onmicrosoft.com`?** They must not depend on on-premises AD, directory sync or a custom domain, any of which can fail or be misconfigured in the same outage they exist to recover from.
- **Why target the passkey policy at a group?** To limit the blast radius: only the accounts that need the strongest method get it and nothing changes for other users until ready (least privilege applied to configuration changes).
- **Why isn't a personal phone a good long-term break-glass method?** It can be lost, broken or taken by an employee who leaves, and it is tied to one person.

## Troubleshooting
| Symptom | Likely cause | Resolution |
|---|---|---|
| *Common issue, not encountered in this lab:* sign-in prompts "More information required" | Mandatory MFA requires a registered method on first sign-in | Register Authenticator via `aka.ms/mysecurityinfo` |

## What I learned
- Why two cloud-only emergency accounts matter, and why Microsoft's mandatory MFA now applies to them too.
- Active versus eligible role assignments, and why break-glass roles are permanent and active.
- Why Helpdesk Administrators can't reset admin passwords (it would allow privilege escalation).
- How to read sign-in logs to prove an authentication worked.
- How to choose the least-privilege role for a job function.
