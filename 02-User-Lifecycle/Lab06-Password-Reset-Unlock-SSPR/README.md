# Lab 06: Password Reset, Account Unlock and Self-Service

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 17 Dec 2026

## Overview
Password and access problems are the most common service-desk tickets. This lab covers delegated admin resets with a least-privilege role, self-service password reset (SSPR), and diagnosing a disabled account from logs.

## Business scenario
The service desk analyst must reset staff passwords without holding tenant-wide admin rights, and the IT manager wants staff to resolve forgotten passwords themselves.

## Objectives
- Assign the Helpdesk Administrator role and test its limits.
- Reset a password with identity verification and audit evidence.
- Enable SSPR and test it as an employee.
- Distinguish a disabled account from a smart-lockout event using the sign-in log.

## Tools
Microsoft Entra admin center · Sign-in and audit logs · Microsoft Authenticator

## Lab at a glance
| Task | Manager's question / scenario | What was done | Result |
|---|---|---|---|
| 6.1 | "Priya is our first service desk analyst. Give her only what she needs to reset passwords." | Assigned Helpdesk Administrator (Active, permanent) to Priya Nair | Role shows under her Assigned roles |
| 6.2 | Ticket #SCS-006: "Marcus Chen has forgotten his password and can't get into Outlook." | Priya reset Marcus's password, tried (and failed) to reset an emergency account | Marcus signed in; admin accounts protected; audit log shows Priya as actor |
| 6.3 | "Marcus shouldn't need to ring us at 7 am. Can staff fix this themselves?" | Enabled SSPR for `SG-SCS-Dyn-AllStaff`, Marcus reset his own password | Self-service reset succeeded and is audited |
| 6.4 | Ticket #SCS-007: "Ben Kowalski gets 'Your account has been locked' when he tries to sign in." | Disabled Ben's account, reproduced, investigated, re-enabled | Root cause: account disabled; fixed |

---

## Workflow and findings

### Task 6.1: Assign the Helpdesk Administrator role to Priya

**Concept.** The Lab 02 role table says a service desk analyst needs **Helpdesk Administrator**. This role can reset passwords and force sign-out for **non-admin users** and manage service requests, but it can't change tenant settings or touch admin accounts. Here it is an *Active, permanent* assignment. In larger organisations it would be **Eligible** through Privileged Identity Management, so the analyst activates it only when needed.

**Compromise noted.** In production Priya would use a **separate admin account** (for example `priya.nair-admin`) for these tasks, or an eligible PIM assignment, and her ordinary account for email. Her everyday account reads email and browses the web, so it is more exposed to phishing, and an admin role on it raises the stakes. For the lab the role was assigned to her normal account to keep the user count down.

**Scenario.** The manager says: *"Priya is our first service desk analyst. Give her only what she needs to reset passwords."*

**Steps (Entra admin center)**
1. Go to **Entra ID → Roles & admins → Helpdesk Administrator**.
2. Select **Add assignments**, search for **Priya Nair**, tick her and choose **Next**.
3. Choose **Active** and **Permanently assigned**, add the justification "Service Desk Analyst", and select **Assign**.

![Helpdesk Administrator role](screenshots/6.1-helpdesk-administrator-role.png)

![Add assignments: selecting Priya Nair](screenshots/6.1-add-assignment-select-priya.png)

![Assignment type Active, permanent, with justification](screenshots/6.1-assignment-active-permanent.png)

**Verify.** **Users → Priya Nair → Assigned roles** shows Helpdesk Administrator.

![Priya's assigned roles](screenshots/6.1-priya-assigned-roles.png)

Optional PowerShell check (read-only); Priya should be the only member, and the Global Administrator count should still be 4:
```powershell
Connect-MgGraph -Scopes "RoleManagement.Read.Directory","Directory.Read.All"
$role = Get-MgDirectoryRole -Filter "displayName eq 'Helpdesk Administrator'"
Get-MgDirectoryRoleMember -DirectoryRoleId $role.Id |
Select-Object @{n='Name';e={$_.AdditionalProperties.displayName}}
```

**Knowledge check: what is one risk of giving an admin role to a person's everyday account?**
That account is exposed to phishing through email and web browsing, so one compromised session would hand an attacker admin rights.

---

### Task 6.2: Reset a password as the service desk analyst (ticket #SCS-006)

**Concept.** On the service desk a password reset is an **identity decision before it's a technical one**. If you reset an account for the wrong person, you've handed it to an attacker. The routine is: verify who is asking, reset, pass the temporary password over a separate channel, and force a change at next sign-in. Everything is recorded in the **audit log**, which is the evidence.

**Scenario.** Ticket #SCS-006: *"Marcus Chen has forgotten his password and can't get into Outlook."*

**Part A: reset as Priya (not as Global Admin)**
1. In an **InPrivate/Incognito** window sign in to `entra.microsoft.com` as Priya.
2. Go to **Entra ID → Users → Marcus Chen → Reset password → Reset password**.
3. Copy the temporary password shown. It appears once and is not saved in notes, the repo or a ticket.

![Priya resetting Marcus's password](screenshots/6.2-reset-password-marcus-as-priya.png)

**Part B: prove Priya's limits**
1. Still signed in as Priya, open **Users → SCS Emergency Access 01 → Reset password** and attempt the reset.
2. It should be blocked. No confirmation is accepted, because this test checks that the portal blocks her.

Result: the reset was refused with *"The password can not be reset. This may be due to an incorrect level of administrative privilege or if trying to reset your own password."* This confirms Helpdesk Administrator cannot touch admin accounts.

![Priya blocked from resetting the emergency account](screenshots/6.2-priya-blocked-on-emergency-account.png)

**Part C: Marcus signs in**
1. In a new InPrivate window go to `https://www.microsoft365.com` and sign in as Marcus with the temporary password.
2. Set a new password, register **Microsoft Authenticator** (his first sign-in, so first registration), and confirm Outlook opens.

Signing in with the temporary password prompted *Update your password* ("this is the first time you are signing in, or because your password has expired"):

![Marcus is forced to update his password](screenshots/6.2-marcus-update-password.png)

![Marcus registers Microsoft Authenticator](screenshots/6.2-marcus-register-authenticator.png)

Outlook opened for Marcus and the test email Priya sent in an earlier lab was in his mailbox:

![Marcus's mailbox with the test email](screenshots/6.2-marcus-outlook-test-email.png)

**Part D: evidence (as Global Admin)**
1. Go to **Entra ID → Monitoring & health → Audit logs**.
2. Filter by activity *Reset password (by admin)* for the last 24 hours and open the entry for Marcus. Note **Initiated by (actor)**.

The entry shows **Reset password (by admin)**, category UserManagement, status **success** ("Successfully completed reset."), on 17/12/2026 at 11:46 am, initiated by user `priya.nair@<tenant>.onmicrosoft.com`.

![Audit log: Reset password (by admin) by Priya](screenshots/6.2-audit-reset-password-by-admin.png)

**Expected result met.** Marcus's reset succeeded and he signed in, Priya's attempt on the emergency account failed, and the audit log shows Priya as the actor.

**Knowledge check: before resetting Marcus's password on a real call, what should Priya do first?**
Verify his identity (for example call back on the number HR holds, or confirm details only he and HR would know), and confirm the request is genuine. Then pass the temporary password over a separate channel and force a change at next sign-in.

---

### Task 6.3: Enable self-service password reset (SSPR)

**Concept.** Every reset done by hand is a ticket. **SSPR** lets users reset their own password after proving who they are with methods they registered earlier, such as Authenticator. You choose who is covered and how many methods they must pass. **Production would require two methods.** For the lab **one** is required, because each test user has only registered Authenticator, and a two-method rule would lock them out of resetting.

**Scenario.** The manager says: *"Marcus shouldn't need to ring us at 7 am. Can staff fix this themselves?"*

**Steps (Entra admin center)**
1. Go to **Entra ID → Password reset → Properties**, set **Self service password reset enabled** to **Selected**, choose `SG-SCS-Dyn-AllStaff` and save.
2. Go to **Password reset → Authentication methods** and set **Number of methods required to reset** to **1**. Leave security questions unticked (a weaker method, not needed).
3. Confirm **Microsoft Authenticator** is **Enabled** in **Authentication methods → Policies** and targets All users or the all-staff group. Microsoft now manages SSPR methods through the Authentication methods policy, so only the method count and security questions remain on the Password reset blade.
4. **Password reset → Registration:** set **Require users to register when signing in** to **Yes** and save.
5. **Password reset → Notifications:** set **Notify users on password resets** to **Yes** and save.

![SSPR enabled for the all-staff group](screenshots/6.3-sspr-enabled-for-all-staff.png)

A notice in the portal stated that security questions will no longer be available as of March 2027.

**Test as Marcus**
1. In a fresh InPrivate window go to `https://aka.ms/sspr` and enter his username.

   ![SSPR: enter username](screenshots/6.3-sspr-enter-username.png)

2. Complete the captcha, then approve the **Authenticator** prompt on the phone (Authenticator was already registered for Marcus).

   ![SSPR: verify with Authenticator](screenshots/6.3-sspr-verify-authenticator.png)

3. Once verified, set a new password.

   ![SSPR: choose a new password](screenshots/6.3-sspr-new-password.png)
   ![SSPR: reset complete](screenshots/6.3-sspr-reset-complete.png)

4. Sign in at `https://www.microsoft365.com` with the new password.

**Evidence.** Audit logs show the SSPR flow (all *Success*, 17/12/26): "Update SSPR Settings / SSPR Settings modified" at 12:16:36 pm, then for Marcus "User submitted their user ID" and "User was presented with verification options" (12:28:31 pm), "User started the mobile app notification verification option" (12:29:29 pm), "User completed the mobile app notification verification option" and "User completed all verification steps required to reset their password" (12:29:51 pm).

![Audit log: SSPR flow](screenshots/6.3-audit-sspr-flow.png)

`[Optional: confirm a "Reset password (self-service)" entry appears for Marcus in the audit log.]`

**Expected result met.** Marcus reset his own password with no admin involved.

**Knowledge check: why do users need to register their methods before they need SSPR?**
Registering requires signing in and proving identity, which a locked-out user can't do. With nothing registered there is nothing to verify against, so SSPR can't work and it becomes a service-desk ticket again.

---

### Task 6.4: Troubleshoot a locked account (ticket #SCS-007)

**Concept.** "My account is locked" can mean two different things with different fixes:
- **Disabled account:** an admin or HR process set *Account enabled* to No. Error code **50057**. Someone with the right role must re-enable it.
- **Smart lockout:** too many wrong passwords. Error code **50053**. It clears itself after a short time, or the user can reset via SSPR.

The sign-in log shows which one it is, so you never guess.

**Scenario.** Ticket #SCS-007: *"Ben Kowalski gets 'Your account has been locked' when he tries to sign in."*

**Steps**
1. **Inject the fault.** **Entra ID → Users → Ben Kowalski → Edit properties → Settings**: untick **Account enabled** and save.

   ![Disabling Ben's account](screenshots/6.4-disable-ben-account.png)

2. **Reproduce.** In an InPrivate window, sign in at `https://www.microsoft365.com` as Ben with his temporary password (read from the initial-passwords CSV, not screenshotted). The message shown: *"Your account has been locked. Contact your support person to unlock it, then try again."*

   ![Account locked message](screenshots/6.4-account-locked-message.png)

3. **Investigate, in this order:**
   - **Sign-in logs → filter to Ben → open the failed entry:** read the **Failure reason** and **error code**. *(No screenshot was taken of this entry.)*
   - **Users → Ben Kowalski → Overview:** check whether **Account enabled** is No.
   - **Audit logs → Activity: Update user** for Ben: note who changed it and when. The entries show the change made by the Global Administrator account.

   ![Audit log: Update user for Ben (Tenant ID redacted)](screenshots/6.4-audit-update-user-redacted.png)

4. **Resolve.** As Global Admin: **Users → Ben Kowalski → Edit properties → Settings**, tick **Account enabled** and save.
5. **Verify.** Retry the sign-in in a fresh window. Ben now reaches the **Update your password** prompt, which is expected for a new account. Stopped there without completing it.

   ![Ben reaches the update-password prompt after the fix](screenshots/6.4-ben-update-password-after-fix.png)

**Ticket #SCS-007**

| Field | Entry |
|---|---|
| Incident | Ben Kowalski reports "Your account has been locked" at sign-in |
| Investigation | Checked the sign-in log error code and failure reason, then the account's **Account enabled** status, then the audit log (Update user) for the change |
| Root cause | Account disabled by an administrator (Account enabled = No). Log error: `[exact code and message from the sign-in log; expected 50057 for a disabled account]` |
| Resolution | Re-enabled the account |
| Verification | Sign-in reached the expected "Update your password" prompt |
| Status | Resolved |

A smart-lockout event (too many wrong passwords, error 50053) would show a different error code and clears automatically; it was not simulated in this lab.

---

## Expected outcome
Staff can reset their own passwords, the service desk can reset standard users but not admins, and every change is auditable.

## Results summary
| Check | Result |
|---|---|
| Priya's role | Helpdesk Administrator, Active, permanent |
| Priya resets Marcus (standard user) | Succeeded, audited as *Reset password (by admin)* |
| Priya resets emergency account (admin) | Blocked |
| SSPR | Enabled for `SG-SCS-Dyn-AllStaff`, 1 method required (lab setting) |
| Marcus self-service reset | Succeeded, SSPR flow in audit log |
| Ben "locked" ticket | Disabled account, re-enabled |

## Security considerations
- Verify identity (call back on the number HR holds) before any reset; never act on an unverified request.
- Temporary passwords are shown once and not recorded; none appear in this repository.
- Helpdesk Administrator cannot reset admin passwords, which prevents privilege escalation.
- Production SSPR should require two methods; one was used here because test users registered only Authenticator.
- Users must register methods before they are locked out, since registering requires signing in.
- Tenant IDs are not published; the one screenshot showing it has the value blacked out.

## Troubleshooting
See tickets #SCS-006 and #SCS-007. Always read the sign-in log error code first to tell a disabled account (50057) from smart lockout (50053).

## What I learned
- Least-privilege delegation and how to prove its limits.
- SSPR configuration under the Authentication methods policy model.
- Using sign-in and audit logs as evidence rather than guessing.
