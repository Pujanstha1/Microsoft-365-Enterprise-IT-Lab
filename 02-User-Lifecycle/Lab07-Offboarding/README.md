# Lab 07: Employee Offboarding

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 17 Dec 2026

## Overview
Offboarding must end a leaver's access immediately while preserving the business data they held. Order matters: cut access, hand over data, and only then remove groups and licences. Getting the order wrong can lock out a former employee too late, or destroy data the business still needs (a soft-deleted mailbox, files lost with the account).

## Business scenario
HR reports that Lucy Harper (Finance Accountant) has resigned and today is her last day. Her manager, Rohan Mehta, needs her emails and files, and her access must end immediately.

## Objectives
- Inventory what the leaver holds before changing anything.
- Block sign-in, revoke sessions and remove authentication methods.
- Preserve the mailbox and OneDrive and hand them to the manager.
- Remove groups and licences in the correct order.
- Troubleshoot a failed handover (ticket #SCS-008).

## Tools
Microsoft Entra admin center · Exchange admin center and Exchange Online PowerShell · Microsoft 365 and SharePoint admin centers · Sign-in logs · Outlook on the web

## Lab at a glance
| Task | Scenario | What was done | Result |
|---|---|---|---|
| 7.1 | HR: "Lucy resigned. Her last day is today. Her manager Rohan needs her emails and files, and her access should end immediately." | Read-only inventory of groups, licence, MFA methods, mailbox, OneDrive, manager | Table of what Lucy holds (below) |
| 7.2 | "Access must end now." | Disabled account, revoked sessions, deleted authentication methods, tested sign-in | Sign-in refused, error **50057** |
| 7.3 | "Rohan needs Lucy's client emails and working files." | Converted mailbox to shared, granted Full Access, hid it, gave Rohan OneDrive access | Rohan reads the mailbox and opens the OneDrive |
| 7.4 | "The mailbox is safe. Now remove everything else." | Changed Company name so the dynamic rules dropped Lucy, removed her from the assigned group | No groups, no licence, mailbox still readable |
| 7.5 | Ticket #SCS-008: "Rohan can no longer open Lucy's mailbox. He needs a client's email today." | Removed his permission, reproduced, diagnosed, re-granted | `FullAccess` was missing; fixed |

---

## Workflow and findings

### Task 7.1: Pre-offboarding inventory (read-only)

**Concept.** Offboarding is risky in two directions. Cut access too late and a former employee can still read company data. Cut it carelessly and you destroy data the business needs, such as client emails or files in OneDrive. So the first step is a **read-only inventory**: what does this person hold, and what must be saved? The licence is the trap: **removing a licence first can put the mailbox into a soft-deleted state**, recoverable for about 30 days (see Lab 04), so the order of later steps matters. Nothing is changed in this task.

**Scenario.** HR emails: *"Lucy Harper resigned. Her last day is today. Her manager Rohan Mehta needs her emails and files, and her access should end immediately."*

**Part A: Entra (GUI).** Go to **entra.microsoft.com → Entra ID → Users → Lucy Harper** and record:
- **Groups:** every group she belongs to
- **Licenses:** the licence and whether it is inherited
- **Authentication methods:** which are registered
- **Devices:** any listed (none)
- **Manager:** Rohan Mehta

Groups:
![Lucy's group memberships](screenshots/7.1-lucy-groups.png)
<br>Licences:
![Lucy's licences (inherited from the group)](screenshots/7.1-lucy-licences.png)
<br>Authentication Methods:
![Lucy's authentication methods](screenshots/7.1-lucy-authentication-methods.png)

---

**Part B: Mailbox (GUI).<br>** Go to **admin.exchange.microsoft.com → Recipients → Mailboxes → Lucy Harper** and note the mailbox type (**User mailbox**).

![Lucy's mailbox: user mailbox with a "Convert to shared mailbox" option](screenshots/7.1-lucy-mailbox-type.png)

**Part C: OneDrive.**
#### Go to [Onedrive Login](https://onedrive.live.com/login)
#### OR
```powershell
Connect-MgGraph -Scopes "User.Read.All","Files.Read.All"
Get-MgUserDrive -UserId "lucy.harper@<tenant>.onmicrosoft.com" |
Select-Object Name, WebUrl, DriveType
```
If Lucy never opened OneDrive, this can return a "drive not found" error, which is an accurate finding rather than a fault. The OneDrive page for Lucy displayed *"Give us a moment to set things up..."*, i.e. first-time provisioning.

![OneDrive check for Lucy](screenshots/7.1-lucy-onedrive-check.png)

**Inventory (reused as the offboarding checklist)**

| Item | Finding |
|---|---|
| Groups | `SG-SCS-Dyn-AllStaff`, `SG-SCS-Dyn-Finance`, `SG-SCS-Finance` |
| Licence | Microsoft 365 E5, inherited from the all-staff group |
| MFA methods | Temporary Access Pass, Microsoft Authenticator |
| Devices | None |
| Mailbox | User mailbox |
| OneDrive | Provisioned |
| Manager | Rohan Mehta |

**Knowledge check: why do we take the inventory before disabling her account?**
<br>Once the account is disabled and access removed, you can no longer see (or safely act on) what she held. The inventory records exactly what has to be saved or removed, so nothing is forgotten and nothing the business needs is destroyed by accident.

---

### Task 7.2: Cut off access immediately

**Concept.** Cutting access has three separate parts, and doing only one leaves gaps:
1. **Block sign-in** stops new logins.
2. **Revoke sessions** invalidates existing refresh tokens. A signed-in browser or phone can otherwise keep working until its token expires, which can take up to an hour or so.
3. **Remove authentication methods** means that if the account is ever re-enabled by mistake, her old phone can't approve sign-ins.

The account is **not** deleted and the licence and groups are **not** touched yet, because the mailbox and OneDrive depend on them for the handover.

**Scenario.** It's Lucy's last day. HR says access must end now.

**Part A: block and revoke (Entra admin center)**
1. **Entra ID → Users → Lucy Harper → Edit properties → Settings**, untick **Account enabled**, **Save**.

   ![Account enabled unticked](screenshots/7.2-disable-account-enabled-unticked.png)

2. On her **Overview** page select **Revoke sessions** and confirm.

   ![Revoke sessions](screenshots/7.2-revoke-sessions.png)

3. Go to **Authentication methods** and delete all methods (Microsoft Authenticator and the Temporary Access Pass).

   ![Deleting authentication methods](screenshots/7.2-delete-authentication-methods.png)

4. *Reset password.* This could not be done at this point because the account was already disabled. It is part of the hardening process, so **any password reset must be done before disabling the account**.

**Part B: PowerShell equivalent**
```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Revoke-MgUserSignInSession -UserId "lucy.harper@<tenant>.onmicrosoft.com"
(Get-MgUser -UserId "lucy.harper@<tenant>.onmicrosoft.com" -Property AccountEnabled).AccountEnabled
```
The last line should print `False`.

**Part C: test**
1. In an **InPrivate window** try to sign in at `https://www.microsoft365.com` as Lucy. Result: *"Your account has been locked. Contact your support person to unlock it, then try again."*

   ![Account locked message](screenshots/7.2-account-locked-message.png)

2. **Monitoring & health → Sign-in logs**, filtered to Lucy, open the failed entry:
   - Sign-in error code: **50057**
   - Failure reason: **The user account is disabled.**

   ![Sign-in log: error 50057, account disabled](screenshots/7.2-sign-in-log-error-50057.png)

**Expected result met.** The sign-in is refused and the log shows a failure for a disabled account.

**Knowledge check: why revoke her sessions as well as disabling the account?**
Disabling stops new sign-ins, but a browser or phone that is already signed in can keep working until its token expires. Revoking sessions kills those existing tokens immediately.

---

### Task 7.3: Preserve and hand over the mailbox and OneDrive

**Concept.** Her mailbox has to outlive her licence. A **shared mailbox** under 50 GB needs no licence, so the pattern is: **convert it to shared first, grant her manager Full Access, then remove the licence**. In the other order the mailbox falls into the 30-day soft-deleted state and can't be converted any more. Her OneDrive files need their own handover route, separate from the mailbox.

**Scenario.** Rohan Mehta needs Lucy's client emails and her working files.

**Part A: convert and delegate the mailbox**

GUI: **admin.exchange.microsoft.com → Recipients → Mailboxes → Lucy Harper → Convert to shared mailbox**.

![Converting to a shared mailbox](screenshots/7.3-convert-to-shared-mailbox.png)

Then delegation: **Delegation → Read and manage (Full Access)**, adding her manager Rohan Mehta.

![Mailbox delegation: Full Access for Rohan](screenshots/7.3-mailbox-delegation-full-access-rohan.png)

PowerShell equivalent (the permission and hide-from-address-list steps are easier here):
```powershell
Connect-ExchangeOnline
$lucy  = "lucy.harper@<tenant>.onmicrosoft.com"
$rohan = "rohan.mehta@<tenant>.onmicrosoft.com"
Set-Mailbox -Identity $lucy -Type Shared
Add-MailboxPermission -Identity $lucy -User $rohan -AccessRights FullAccess -AutoMapping $true
Set-Mailbox -Identity $lucy -HiddenFromAddressListsEnabled $true
```
The conversion done in the GUI left the hide-from-address-list flag at `False`, so it was fixed separately with the last command. Verify:
```powershell
Get-Mailbox $lucy | Select-Object RecipientTypeDetails, HiddenFromAddressListsEnabled
Get-MailboxPermission $lucy | Where-Object { $_.User -like "*rohan*" } | Select-Object User, AccessRights
```
Expect `SharedMailbox`, `True`, and Rohan with `FullAccess` (confirmed in Task 7.4, step 1).

**Part B: OneDrive access for Rohan**
1. **admin.microsoft.com → Users → Active users → Lucy Harper → OneDrive → Create link to files**, and copy the link (the personal-site URL for Lucy's OneDrive).

   ![Create link to files in the OneDrive tab](screenshots/7.3-onedrive-create-link-to-files.png)

2. Check the retention period for deleted users in the **SharePoint admin center** (a tenant setting): **30 days**. The default is 30 days and it can be changed (range 30 to 3650 days).

   ![OneDrive retention setting](screenshots/7.3-onedrive-retention-setting.png)

   Why it matters for Lucy:
   - The count starts when the user account is **deleted**, not when it is disabled, so it is not running yet.
   - Once the period ends, the OneDrive stays in a deleted state for another 93 days, and only a SharePoint Administrator can restore it.
   - By default, when a user is deleted their manager is automatically given access to the OneDrive. That is another reason the manager field was filled in at creation.

3. Make Rohan a **site collection administrator** of Lucy's OneDrive:
   - **admin.microsoft.com → Show all → SharePoint**, then **More features** (bottom of the left menu) and, under **User profiles**, **Open**.
   - **Manage User Profiles**, type "Lucy" and select **Find**.
   - Right-click the **Lucy Harper** entry and choose **Manage site collection owners**.
   - Add **Rohan Mehta** and select **OK**.

   ![SharePoint admin center: More features, User profiles](screenshots/7.3-sharepoint-more-features-user-profiles.png)
   ![Manage User Profiles](screenshots/7.3-manage-user-profiles.png)

   The first search returned no results; searching again returned two matches, so the correct entry (**Lucy Harper**, not another user with a similar name) was chosen:

   ![Find profile: no results on the first attempt](screenshots/7.3-find-profile-no-results.png)
   ![Find profile: Manage site collection owners](screenshots/7.3-find-profile-manage-site-collection-owners.png)
   ![Site collection owners dialog](screenshots/7.3-site-collection-owners-dialog.png)
   ![People picker finding Rohan Mehta](screenshots/7.3-people-picker-rohan.png)
   ![Rohan added as site collection administrator](screenshots/7.3-rohan-added-as-site-collection-admin.png)

**Part C: test as Rohan**
1. In an InPrivate window sign in to `outlook.office.com` as Rohan. Lucy's mailbox did not appear in the folder list (automapping can take up to an hour), so it was added manually: right-click **Folders → Add shared folder or mailbox**, then enter Lucy's address.

   ![Rohan adding Lucy's mailbox manually](screenshots/7.3-rohan-add-shared-mailbox-in-outlook.png)

2. Rohan opens Lucy's inbox. It is visible, including the test message and the password-reset notification emails.

   ![Rohan reading Lucy's inbox](screenshots/7.3-rohan-reads-lucy-inbox.png)

3. OneDrive: open the link from Part B in the same window. Lucy's files open from Rohan's OneDrive via the link.

   ![Rohan opening Lucy's OneDrive](screenshots/7.3-rohan-opens-lucy-onedrive.png)

**Why Lucy isn't under "Browse files by" in Rohan's OneDrive.** That view only lists people who have **shared files with Rohan**. Being a site collection administrator gives him access to the whole site but does not create an entry in his "Shared" or "People" lists. So Rohan reaches the files with the link (a manager would usually bookmark it), which is by design.

**Handover checklist**
- Rohan has the OneDrive link and Full Access to the mailbox.
- Lucy's OneDrive doesn't appear in his "Shared" lists by design.
- Rohan should copy anything the business needs into his own OneDrive or a team SharePoint site before the retention period (30 days after deletion) ends.
- Optional proof he can *do* something with the access: select a file in Lucy's OneDrive and confirm **Download** and **Copy to** are available.

**Expected result met.** Rohan reads Lucy's mailbox from his own Outlook, and the mailbox is hidden from the address book so nobody emails it by mistake.

**Knowledge check: why must we convert to shared before we remove the licence?**
Removing the licence first puts the mailbox into the 30-day soft-deleted state, and a soft-deleted mailbox can't be converted. Converting first keeps it as a licence-free shared mailbox that the manager can keep reading.

---

### Task 7.4: Remove access, groups and the licence in the right order

**Concept.** The order is **mailbox saved, then groups removed, then licence removed**. Two details trip people up:
1. Lucy's licence is **inherited** from the dynamic group `SG-SCS-Dyn-AllStaff`, and you can't remove a member from a dynamic group by hand, because the rule decides. To drop her, change the attribute the rule reads. Her **Company name** is the right one, so it is set to `Former Employee`.
2. **Don't clear her Manager field**: OneDrive handover and the manager notification use it.

**Scenario.** The mailbox is safe with Rohan. Now everything else is removed.

**Steps**
1. **Confirm the mailbox state first** (stop if it says UserMailbox):
   ```powershell
   Connect-ExchangeOnline
   $lucy = "lucy.harper@<tenant>.onmicrosoft.com"
   Get-Mailbox $lucy | Select-Object RecipientTypeDetails, HiddenFromAddressListsEnabled
   Get-MailboxPermission $lucy | Where-Object { $_.User -like "*rohan*" } | Select-Object User, AccessRights
   ```
   Output: `SharedMailbox`, `True`, and Rohan with `{FullAccess}`.

   ![PowerShell verification: SharedMailbox, hidden, Rohan FullAccess](screenshots/7.4-powershell-verify-shared-and-fullaccess.png)

2. **Change the rule input.** In Entra, **Users → Lucy Harper → Edit properties → Job information**, set **Company name** to `Former Employee`, leave Department and Manager as they are, and **Save**.

   ![Company name changed to Former Employee](screenshots/7.4-company-name-former-employee.png)

3. **Wait about 5-10 minutes**, then check Lucy's **Groups** and **Licenses** tabs. She loses `SG-SCS-Dyn-AllStaff`, `SG-SCS-Dyn-Finance` and the E5 licence.
4. **Remove the assigned group manually:** **Groups → `SG-SCS-Finance` → Members**, select Lucy and **Remove**.

   Lucy is no longer in any group (the "Default Directory" entry shown is the tenant root, not a group):

   ![Lucy has no group memberships](screenshots/7.4-lucy-has-no-groups.png)

   The licence she inherited through the group has been withdrawn:

   ![Lucy has no licence assignments](screenshots/7.4-lucy-has-no-licences.png)

5. **Prove the mailbox survived the licence removal:** Rohan opens Lucy's mailbox again and still reads the inbox (a shared mailbox under 50 GB needs no licence).
6. **Check the licence pool:** E5 back to **21 consumed, 4 free**. The account is kept (disabled), not deleted.

**Expected result met.** Lucy has no groups and no licence, the account stays disabled, and Rohan can still read her mailbox.

**Knowledge check: why couldn't we simply remove Lucy from `SG-SCS-Dyn-AllStaff` by hand?**
Membership of a dynamic group is decided by its rule, so manual removal isn't allowed. You change the attribute the rule reads (Company name) and the rule drops her.

---

### Task 7.5: Troubleshoot a failed handover (ticket #SCS-008)

**Concept.** "I can't see the mailbox" has a short list of causes. Check them in order: the mailbox type, the delegate's permission, the delegate's own licence and sign-in, and whether it is only a sync delay. The permissions list is usually where you find it. The mailbox conversion and the Full Access grant are separate things, and either can be missing.

**Scenario.** Ticket #SCS-008: *Rohan Mehta says he can no longer open Lucy's mailbox in Outlook. He needs a client's email today.*

**Steps**
1. **Inject the fault** (as admin, removes Rohan's permission):
   ```powershell
   Connect-ExchangeOnline
   $lucy  = "lucy.harper@<tenant>.onmicrosoft.com"
   $rohan = "rohan.mehta@<tenant>.onmicrosoft.com"
   Remove-MailboxPermission -Identity $lucy -User $rohan -AccessRights FullAccess -Confirm:$false
   ```
2. **Reproduce.** As Rohan in Outlook on the web, try to open Lucy's mailbox. The exact error:

   > **Can't complete your request**
   > You might not have permission to perform this action.

   ![Rohan blocked from opening the mailbox](screenshots/7.5-rohan-cannot-complete-request.png)

3. **Investigate, in this order:**
   - Mailbox type: `Get-Mailbox $lucy | Select RecipientTypeDetails` (still `SharedMailbox`).
   - The permission: `Get-MailboxPermission $lucy | Where User -like "*rohan*"` (returns nothing).
   - Rohan's own state: licence assigned and account enabled in Entra (both healthy).
4. **Resolve:**
   ```powershell
   Add-MailboxPermission -Identity $lucy -User $rohan -AccessRights FullAccess -AutoMapping $true
   ```
5. **Verify.** Wait 5-10 minutes, repeat the permission check, and have Rohan open Lucy's inbox again.

**Ticket #SCS-008**

| Field | Entry |
|---|---|
| Incident | Rohan Mehta lost access to the departed employee's shared mailbox and needed a client email |
| Investigation | Confirmed the mailbox type was still `SharedMailbox`, listed mailbox permissions (no entry for Rohan), then checked Rohan's own licence and account status (both healthy). Error seen: *"Can't complete your request. You might not have permission to perform this action."* |
| Root cause | The `FullAccess` permission was missing. The mailbox itself and Rohan's account were healthy |
| Resolution | Re-granted `FullAccess` with automapping |
| Verification | Permission check showed `FullAccess`, and Rohan opened Lucy's inbox in Outlook |
| Status | Resolved |

---

## Reusable offboarding checklist
1. Verify the request with HR and the manager.
2. Take a read-only inventory (groups, licences, MFA methods, mailbox, OneDrive, devices).
3. Reset the password if needed, then disable the account and revoke sessions.
4. Remove authentication methods.
5. Convert the mailbox to shared, grant the manager Full Access, hide it from the address list.
6. Give the manager access to OneDrive.
7. Remove groups, then the licence (through the dynamic rule attribute where licences are group-based).
8. Verify the manager can still read the mailbox.
9. Delete the account only when handover is complete.

## Expected outcome
The leaver has no access, and the manager can reach both mailbox and files.

## Results summary
| Check | Before | After |
|---|---|---|
| Account | Enabled | Disabled, sessions revoked, no authentication methods |
| Sign-in test | n/a | Refused, error 50057 "The user account is disabled." |
| Mailbox | User mailbox | Shared mailbox, hidden, Rohan has Full Access |
| OneDrive | Lucy only | Rohan is site collection administrator |
| Groups | 3 | 0 |
| Licence | E5 (inherited) | None; pool back to 21 consumed, 4 free |
| Account | Exists | Kept (disabled), not deleted |

## Security considerations
- Disabling alone is not enough: sessions and authentication methods must be revoked.
- Convert the mailbox **before** removing the licence, otherwise it becomes soft-deleted and cannot be converted.
- Deleting the user also deletes the shared mailbox, and it starts the OneDrive retention clock, so keep the blocked account for as long as the business needs the mailbox.
- Keep the manager field populated, since OneDrive handover notifications use it.
- Do any password reset before disabling the account, as it can't be done afterwards.

## Troubleshooting
See ticket #SCS-008. Always check mailbox type, then permissions, then the delegate's own state.

## What I learned
- The order of offboarding steps and why each exists.
- Shared mailboxes need no licence under 50 GB.
- Dynamic-group licences are removed by changing the rule attribute, not by hand.
- OneDrive handover and retention are separate from the mailbox.
