# Lab 04: License Management

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 17 Dec 2026

## Overview
Microsoft 365 licences are a finite resource. A user only gets `Outlook`, `Teams` and the rest of the suite if a licence seat is available and assigned to them. This lab checks licence capacity, assigns `Microsoft 365 E5` to all staff through a dynamic group (group-based licensing), proves the result by signing in as a real employee, and then deliberately exhausts the licence pool to practise diagnosing and fixing a `CountViolation` error.

## Business scenario
Every Southern Cross employee needs a licence from day one. The IT manager wants this to be automatic rather than assigned user by user, and wants to know what to do when HR onboards more people than there are seats.

## Objectives
- Check licence capacity (and who already holds seats) before assigning anything.
- Assign Microsoft 365 E5 through group-based licensing to `SG-SCS-Dyn-AllStaff`.
- Verify the outcome by signing in as an employee, not just by reading the admin portal.
- Reproduce, diagnose and resolve a `CountViolation` licence error (ticket #SCS-004).
- Confirm that the employee's test email was delivered using a message trace.

## Tools
Microsoft 365 admin center · Microsoft Entra admin center · Microsoft Graph PowerShell · Exchange admin center · Microsoft Authenticator (phone)

## Lab at a glance
| Task | Manager's question / scenario | What was done | Result |
|---|---|---|---|
| 4.1 | "Do we have enough licences for all 20 staff, and who is holding the ones already used?" | Read E5 Total / Assigned / Available and the user list | 25 total, 1 used, 24 free, so proceed |
| 4.2 | "Every employee needs a full licence from day one, and I don't want to assign them one by one." | Assigned E5 to the dynamic group `SG-SCS-Dyn-AllStaff` | 21 of 25 consumed, 4 free |
| 4.3 | "Priya, the new Service Desk Analyst, starts today. Can she sign in and reach her tools?" | Signed in as Priya, changed password, registered MFA, used Outlook and Teams | Works end to end |
| 4.4 | "I have no Outlook and Teams says I don't have a licence." (contractor, ticket #SCS-004) | Created 5 test users to exhaust the pool, investigated, cleaned up | `CountViolation` found and fixed |
| 4.5 | "Did Priya's test email actually arrive?" | Exchange message trace Priya to Marcus | Delivered |

---

## Workflow and findings

### Task 4.1: Check licence capacity before assigning anything

**Concept.** A subscription has a fixed number of licences. Every user who holds one **consumes** a seat, and only free seats can be assigned. **Group-based licensing** assigns a licence to a group, so every current and future member receives it automatically, and a user who leaves the group loses it. If the pool runs out, the group still saves fine, but some members land in an **Error** state and get nothing. So capacity is always checked first. This lab needs 20 free seats for the Southern Cross staff, and the admin account and old lab users may already be using some.

**Scenario.** The manager asks: *"Do we have enough licences for all 20 staff, and who's holding the ones we've already used?"*

**Steps (GUI)**
1. Go to **admin.microsoft.com → Billing → Licenses**.
2. Select **Microsoft 365 E5** (named *Microsoft 365 E5 without Audio Conferencing* in this tenant) and note **Total**, **Assigned** and **Available**.
3. Open the **Users** tab and note who currently holds a licence.

**Expected result.** 25 in total, a consumed count of at least 1 (probably the admin account), a free count, and a short list of licensed users.

**Decision rule.** If Free is 20 or more, proceed. If it is lower, do not remove any licences yet; decide first which old lab licences to reclaim.

**What I observed**

| Subscription | Assigned / Total | Notes |
|---|---|---|
| Microsoft 365 E5 without Audio Conferencing | 1 / 25 (24 available) | Held by the Global Admin; 0 users listed against the subscription at organisation level |
| Microsoft Power Apps for Developer | 2 / 10000 | Free, not relevant for our lab |
| Microsoft Power Automate Free | 2 / 10000 | Free, not relevant for our lab |

24 free is at least 20, so the decision rule says proceed. No other paid subscriptions exist.

![Licences overview](screenshots/4.1-licences-overview.png)

![E5 capacity and licensed users](screenshots/4.1-e5-capacity.png)

**Knowledge check: why must a user's Usage location be set before a licence can be assigned?**
<br>Usage location is a legal and regulatory requirement. Microsoft services and plans are not available in every country because of export and licensing rules, so Microsoft must know where each user will use the service before it grants a licence. If it is blank, the assignment fails. (It is also a governance attribute, but the root reason is availability by country.) Usage location was set to Australia on every account when they were created.

---

### Task 4.2: Assign E5 through a group

**Concept.** The licence is assigned to `SG-SCS-Dyn-AllStaff`, the dynamic group that holds all 20 staff. A new starter gets a licence the moment their `companyName` matches the group rule, and a leaver loses it automatically. This is the model most IT teams aim for.

**Scenario.** The manager says: *"Every Southern Cross employee needs a full licence from day one, and I don't want to assign them one by one."*

**Steps**
1. In the **Microsoft 365 admin center**, go to **Teams & groups → Active teams & groups → `SG-SCS-Dyn-AllStaff`**. (Licences are managed here, not in the Entra admin center.)
2. Choose **Licenses and apps** and select **Microsoft 365 E5 without Audio Conferencing**.
3. Tick **Microsoft 365 E5** and leave **all service plans switched on**.
4. Select **Save**.
5. Wait 5 to 10 minutes for processing, then refresh the Licenses page.

**Expected result.** No processing errors, and E5 consumed moves from 1 to **21**.

![Assigning E5 to the group](screenshots/4.2-group-licence-assignment.png)

**What I observed.** E5 shows **21/25 assigned**: 20 Southern Cross staff plus 1 for `Pujan Shrestha` (Global Admin), leaving 4 free. The subscription lists the group `SG-SCS-Dyn-AllStaff` and the admin user as assignees.

![E5 at 21 of 25 assigned](screenshots/4.2-e5-consumed-21-of-25.png)

Checking a random staff member in Entra ID (Priya Nair) shows the licence as **inherited from the group** `SG-SCS-Dyn-AllStaff`, not assigned directly.

![Priya's licence inherited from SG-SCS-Dyn-AllStaff](screenshots/4.2-priya-inherited-licence.png)

**Knowledge check: if Marcus Chen is removed from `SG-SCS-Dyn-AllStaff`, what happens to his licence?**
<br>Once processing completes, the licence is released back to the pool. Removing an Exchange licence puts the mailbox into a **soft-deleted** state, recoverable for **30 days** by re-licensing, which is why data handover is reviewed before removing licences (offboarding, Lab 07).

---

### Task 4.3: Verify as a real employee

**Concept.** The licence page only says "assigned". Only a sign-in proves the employee can actually use the service. Test as the user, not as the admin. A mailbox is created in the background after the licence lands and can take several minutes, so a brief delay ("mailbox is still being set up") is normal and not an error.

**Scenario.** Priya Nair, the new Service Desk Analyst, starts today. Confirm she can sign in and reach her tools.

**Steps**
1. Get Priya's temporary password from the CSV created in the user-creation lab (it prints in the terminal, so it is **not** screenshotted):
   ```powershell
   Import-Csv ~/scs-initial-passwords.csv | Where-Object UPN -like "priya*"
   ```
2. Open an **InPrivate/Incognito** window so the admin session is unaffected, and go to `https://www.microsoft365.com`.
3. Sign in as Priya's `.onmicrosoft.com` account with the temporary password.
4. When prompted, **set a new password** and save it in the password manager.
5. At **More information required**, register **Microsoft Authenticator** (mandatory MFA applies). Add it as another work account on the same phone that holds the emergency accounts.
6. On the Microsoft 365 home page open **Outlook**, then **Teams**. In Outlook, send a short test email to Marcus Chen.
7. As admin, open **Entra ID → Users → Priya Nair → Licenses** and confirm E5 is inherited from `SG-SCS-Dyn-AllStaff`. Then open **Monitoring & health → Sign-in logs**, filter to Priya, and confirm the successful MFA sign-in.

**Expected result.** Priya signs in with a forced password change and an MFA prompt, sees Outlook and Teams, and sends an email.

**What I observed**

*Sign-in and password change.* Signing in at microsoft365.com in a private window, changing the password at first login, and opening the My Microsoft 365 profile worked.

![Priya's first sign-in and profile](screenshots/4.3-priya-first-sign-in.png)

*MFA registration.* From **View account → My Account → Security info** <br>I started adding a sign-in method. A dialog asks to install the `Microsoft Authenticator` app, and the remaining steps (scan the QR code, name the device in the app) are done on the phone. The page then reports "Authenticator added".

![My Account, Security info](screenshots/4.3-priya-security-info.png)
![Install Microsoft Authenticator dialog](screenshots/4.3-authenticator-setup-dialog.png)
![Authenticator added](screenshots/4.3-authenticator-added.png)

Security info now lists two methods, **Password** and **Microsoft Authenticator**.

![Security info with password and Authenticator](screenshots/4.3-security-info-two-methods.png)

*MFA enforced.* After signing out and back in, the sign-in asked for MFA, which proves MFA is enforced.

![MFA prompt on sign-in](screenshots/4.3-mfa-prompt-on-sign-in.png)

*Passkey (extra).* A passkey was also created for the account.

![Passkey setup, step 1](screenshots/4.3-passkey-setup-1.png)
![Passkey setup, step 2](screenshots/4.3-passkey-setup-2.png)

*Outlook and Teams.* From the home page, Outlook opened first, then Teams. A test email was sent from Outlook to Marcus Chen.

![Outlook test email to Marcus](screenshots/4.3-outlook-test-email.png)

*Admin-side confirmation.* In Entra, Monitoring & health → Sign-in logs, filtered to Priya, shows the successful MFA sign-in.

![Sign-in logs for Priya](screenshots/4.3-sign-in-logs-priya.png)

**Knowledge check: why test as the employee instead of only checking the admin portal?**
The portal shows configuration ("assigned"), not outcome. Only a real sign-in proves the whole chain works: password change, MFA, mailbox provisioning and access to Outlook and Teams.

---

### Task 4.4: Troubleshoot a licence error (ticket #SCS-004)

**Concept.** Group-based licensing fails **per user**, not per group. If the pool is exhausted the group saves fine, but some members land in an **Error** state with `CountViolation` ("not enough licences") and get no mailbox. The group page does not announce this loudly, so a support engineer has to know where to look.

**Scenario.** HR sends five contractors at once. Later one reports: *"I have no Outlook and Teams says I don't have a licence."* Only 4 seats remain, so creating 5 employees means one will not be licensed.

**Warning.** This creates 5 temporary test accounts. They join the all-staff group, consume seats, and are deleted in step 5.

**Steps**

1. **Inject the fault.** Create five test users whose company name puts them in the dynamic all-staff group:
   ```powershell
   Connect-MgGraph -Scopes "User.ReadWrite.All"
   $domain = "<tenant>.onmicrosoft.com"
   1..5 | ForEach-Object {
     New-MgUser -AccountEnabled -DisplayName "LABTEST User $_" `
       -MailNickname "labtest$_" -UserPrincipalName "labtest$_@$domain" `
       -UsageLocation "AU" -CompanyName "Southern Cross Solutions" `
       -PasswordProfile @{ Password = "Tmp!$([guid]::NewGuid().ToString('N').Substring(0,16))Aa1"; ForceChangePasswordNextSignIn = $true } |
       Select-Object DisplayName
   }
   ```
   Wait 5 to 10 minutes for the dynamic group and licensing to process.

   ![Creating the five test users](screenshots/4.4-create-test-users.png)

2. **Investigate, in this order**
   - **Microsoft 365 admin center → Billing → Licenses → Microsoft 365 E5:** note Assigned vs Total.
   - **Group → Licenses** in the portal: look for a warning about users with licence errors and read the error text.
   - **PowerShell:** see which user failed and why:
     ```powershell
     Get-MgUser -All -Property DisplayName,LicenseAssignmentStates |
     Where-Object { $_.LicenseAssignmentStates.State -eq 'Error' } |
     Select-Object DisplayName, @{n='Error';e={($_.LicenseAssignmentStates | Where-Object State -eq 'Error').Error}}
     ```

3. **Expected finding.** Four of the five test users get a licence (25 of 25 consumed) and one shows **Error / CountViolation**.

   *Observed:* E5 shows **25/25 assigned**. Errors & Issues lists **LABTEST User 1** under *Members without licenses (1)*, while *Licensing errors* shows (0), so the portal alone doesn't name the cause.

   ![E5 at 25 of 25 with a member without a licence](screenshots/4.4-e5-25-of-25-errors-and-issues.png)

   PowerShell names the cause: **LABTEST User 1, `CountViolation`**.

   ![Graph shows CountViolation for LABTEST User 1](screenshots/4.4-graph-countviolation.png)

4. **Diagnose the fix options** (nothing was bought):
   - Reclaim a licence from a leaver or an unused account.
   - Buy more seats.
   - Remove a surplus member from the group.

5. **Resolve** by deleting the five test accounts, which frees their licences:
   ```powershell
   Get-MgUser -All -Filter "startswith(displayName,'LABTEST')" | ForEach-Object { Remove-MgUser -UserId $_.Id }
   ```
   Then, in the group's Licenses page, select **Reprocess** if available and re-run the capacity check from Task 4.1.

6. **Expected end state.** Consumed 21, free 4, no users in an Error state. *Observed:* after deleting the five accounts the licences were reclaimed, and the Microsoft 365 admin center shows **21/25 assigned**.

   ![E5 back at 21 of 25 after cleanup](screenshots/4.4-after-cleanup-21-of-25.png)

**Ticket #SCS-004**

| Field | Entry |
|---|---|
| Incident | A contractor reported no Outlook mailbox and Teams saying they have no licence |
| Investigation | Checked E5 assigned vs total (25/25), the group's licence/Errors & Issues pages, and PowerShell for users in an Error state |
| Root cause | Licence pool exhausted (25 of 25), so one group member (LABTEST User 1) received `CountViolation` |
| Resolution | Deleted the five test accounts to free seats |
| Verification | Consumed 21, free 4, no Error states |
| Status | Resolved |

**Production options:** reclaim licences from leavers or unused accounts, buy more seats, or remove surplus members from the group. Note that licences are managed from the Microsoft 365 admin center, not from Entra ID.

---

### Task 4.5: Confirm the email was delivered

**Concept.** A message trace proves delivery to the recipient's mailbox. Reading the message in Marcus's Outlook would mean signing in as him, which is left for the shared mailbox lab.

**Steps**
1. Go to **admin.exchange.microsoft.com → Mail flow → Message trace → Start a trace** (a redirect to another portal is fine).
2. Set **Sender** to Priya's address, **Recipient** to Marcus's address and **Time range** to the last 24 hours, then **Search**.
3. Open the result and note the **Status**.

**Expected result.** **Delivered**. If it shows Pending or nothing, wait a few minutes and search again, because traces can lag.

![Message trace search](screenshots/4.5-message-trace-search.png)

**What I observed.** One result, subject "Test Message", sent from Priya to Marcus on 17 Dec 2026 at 12:50 AM (UTC+10:00), status **Delivered**.

![Message trace result: Delivered](screenshots/4.5-message-trace-delivered.png)

---

## Expected outcome
All 20 staff are licensed automatically through one group, a real employee has been verified end to end, and there is a documented process for licence exhaustion.

## Results summary
| Check | Before | After |
|---|---|---|
| E5 consumed / total | 1 / 25 | 21 / 25 |
| E5 free | 24 | 4 |
| Licence source for staff | None | Inherited from `SG-SCS-Dyn-AllStaff` |
| Priya sign-in | Not tested | Password change, MFA and passkey, Outlook and Teams working |
| Test email Priya to Marcus | Not sent | Delivered |
| Licence errors | `CountViolation` during the fault test | None after cleanup |

## Security considerations
- Group-based licensing removes manual assignment errors and revokes licences automatically on departure.
- Removing a licence soft-deletes the mailbox for 30 days, so data handover is reviewed before removal (Lab 07).
- The five temporary test accounts were deleted after the exercise.
- Temporary passwords were not screenshotted or published.
- Mandatory MFA applied to Priya on first sign-in.

## Troubleshooting
| Symptom | Cause | Resolution |
|---|---|---|
| Contractor has no mailbox and Teams reports no licence | Pool exhausted, so the member is in an Error state with `CountViolation` | Free or buy seats, then reprocess (see ticket #SCS-004) |
| Admin center shows *Licensing errors (0)* but *Members without licenses (1)* | The error detail is only visible per user | Run the Graph query for `LicenseAssignmentStates` with State `Error` |
| Outlook says the mailbox is still being set up | Mailbox is created in the background after the licence lands | Wait a few minutes and refresh; not an error |
| Message trace shows Pending or no result | Trace data can lag | Wait a few minutes and search again |

Lesson: group licensing fails per user, so check the Error state, not just the group.

## What I learned
- Why usage location is required (availability of services by country).
- Group-based licensing, inherited licences and capacity planning (check free seats before assigning).
- Testing as the employee proves the outcome, while the admin portal only shows configuration.
- How to find licence errors with PowerShell when the portal doesn't name the cause.
- How to confirm delivery with a message trace instead of signing in as the recipient.
