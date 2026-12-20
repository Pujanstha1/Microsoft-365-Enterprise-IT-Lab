# Lab 14: Device-Based Conditional Access and Non-Compliance Troubleshooting

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 20 Dec 2026 · **Ticket:** #SCS-015 (simulated)

## Overview
This lab builds a Conditional Access (CA) policy that requires a compliant device for Microsoft 365, tests it in **report-only** mode on one managed PC, then deliberately makes the device non-compliant to prove the policy reacts. The policy was never enforced, so nobody was blocked.

## Business scenario
The IT Manager wants Microsoft 365 reachable only from managed, healthy devices. Only one of 20 staff (Marcus Chen, `SCS-WIN-001`) has an enrolled, compliant device, so enforcing the policy for everyone would lock out the other 19 people.

## Objectives
- Check device compliance before building the policy.
- Create a one-person pilot group and a report-only policy.
- Force a reversible compliance failure and read the evidence at each layer.
- Roll back and write a ticket.

## Tools
- Microsoft Entra admin center 
- Microsoft Intune admin center 
- Entra sign-in logs 
- Microsoft Graph PowerShell (read-only, run in macOS `pwsh`) 
- Microsoft Edge 
- Windows 11 Pro PC

## Lab at a glance

| Task | What I did | Result |
|---|---|---|
| 14.1 | Created pilot group `SG-SCS-CA-Pilot-Compliant-Device`, checked device state in Intune and Graph | Group has 1 member (Marcus); device `IsCompliant True`; emergency group has 2 members |
| 14.2 | Built `CA-SCS-Require-Compliant-Device` in Report-only | Policy state `enabledForReportingButNotEnforced`; Marcus's sign-in: **Report-only: Success** |
| 14.3 | Added temporary policy `INT-SCS-Win-Compliance-TEST-OSMin` (minimum OS 10.0.30000.0) and synced | Device **Not compliant**, `IsCompliant False`; Sign-in: **Report-only: Failure** |
| 14.3 | Unassigned the test policy and synced | Device back to Compliant after Rollback |
| 14.4 | Ticket #SCS-015 | Resolved; root cause was a compliance policy demanding a higher OS build than the device has |

---

## Task 14.1: Pre-flight checks and a one-person pilot group

### Concept
"Require device to be marked as compliant" blocks access to Microsoft 365 unless the device is enrolled in Intune **and** passes the compliance policy. It is high-risk: anyone on an unmanaged device (a home Mac, a phone) is locked out. So I check the starting state first and never aim the first version at everyone.

### Scenario
Daniel wants Microsoft 365 reachable only from managed, healthy devices. There is exactly one enrolled device (`SCS-WIN-001`, used by Marcus). Of the existing MFA pilot group (Priya, Rohan, Marcus, Tom) only Marcus has a managed device, so reusing `SG-SCS-CA-Pilot-MFA` would lock out three people. A new pilot group with only Marcus is needed.

### Steps
1. **Create the pilot group.** Entra admin center → Groups → New group. Type **Security**, name `SG-SCS-CA-Pilot-Compliant-Device`, description "Pilot Security Group for Compliant Devices", membership **Assigned**, add **Marcus Chen only**. No admin or emergency accounts. Rollback: remove Marcus or delete the group.

   ![New group](screenshots/14.1-new-group-pilot-compliant-device.png)

2. **Check the device state in Intune.** Devices → Windows → `SCS-WIN-001`, note compliance status and last check-in. Then open **Device compliance** for the per-policy view.

   ![Per-policy compliance](screenshots/14.1-device-compliance-per-policy.png)

3. **Cross-check with read-only Graph PowerShell** (no IDs copied):

```powershell
Connect-MgGraph -Scopes "Group.Read.All","Device.Read.All"
Get-MgDevice -Filter "startsWith(displayName,'SCS-WIN-')" | Select-Object DisplayName, IsCompliant, TrustType, OperatingSystem
$g = Get-MgGroup -Filter "displayName eq 'SG-SCS-Emergency-Access'"
(Get-MgGroupMember -GroupId $g.Id).Count
```

   ![Graph output](screenshots/14.1-graph-iscompliant-true-emergency-count.png)

4. **Confirm the group** in the Entra portal and read the member count.

   ![Pilot group members](screenshots/14.1-pilot-group-members.png)

### Expected result
`SCS-WIN-001` compliant, emergency group 2 members, pilot group 1 member (Marcus).

### What I observed
- New Group form: Security, `SG-SCS-CA-Pilot-Compliant-Device`, Assigned, **1 member selected**, no owners. The Entra roles toggle is off.
- Pilot group Members page: **"1 group member found": Marcus Chen** (Member, User).
- Device compliance for `SCS-WIN-001` lists 2 items, both **Compliant**: `Default Device Compliance Policy` and `INT-SCS-Win-Compliance-Baseline` .
- Graph: `SCS-WIN-001  IsCompliant True  TrustType AzureAd  OperatingSystem Windows`, and the emergency group member count is **2**.


### Knowledge check
**Why shouldn't the first version of this policy target `SG-SCS-Dyn-AllStaff`?**<br>
Only one of the 20 staff has an enrolled, compliant device, so a "require compliant device" policy aimed at everyone would block the other 19 the moment it was enforced. Starting with a one-person pilot in report-only mode shows the effect without locking anyone out.

---

## Task 14.2: Build the policy in report-only mode

### Concept
"Require device to be marked as compliant" checks the device identity in Entra and its compliance state (from Intune) at sign-in. **Report-only** evaluates the policy and records the result in the sign-in logs but enforces nothing.

### Scenario
Daniel wants proof the policy works before anyone can be locked out. Marcus is the only in-scope user, and his sign-ins from `SCS-WIN-001` should evaluate as a pass.

### Steps
1. Entra ID → Conditional Access → Policies → New policy. Name `CA-SCS-Require-Compliant-Device`.
2. **Users:** include `SG-SCS-CA-Pilot-Compliant-Device`; exclude `SG-SCS-Emergency-Access`.
3. **Target resources:** select **Office 365**, not All resources. With All resources a compliance requirement can also catch device enrolment itself, which can stop a new PC from ever becoming compliant. Office 365 limits the first version to Exchange, Teams, SharePoint and OneDrive.
4. **Grant:** Grant access → **Require device to be marked as compliant**.
5. **Enable policy:** **Report-only** → Create. Rollback: set to Off.

   ![New CA policy](screenshots/14.2-new-ca-policy-grant-compliant-report-only.png)

6. On `SCS-WIN-001`, sign in as Marcus to Microsoft 365 in **Microsoft Edge**, the browser that passes the device identity.

   ![Edge session](screenshots/14.2-edge-copilot-profile-marcus.png)

7. After about 5 minutes: Entra ID → Monitoring and health → Sign-in logs, filter to Marcus, open the newest sign-in and read the **Report only** tab.

   ![Sign-in report-only success](screenshots/14.2-signin-report-only-success.png)

8. Read-only policy state check:

```powershell
Connect-MgGraph -Scopes "Policy.Read.All"
Get-MgIdentityConditionalAccessPolicy | Where-Object DisplayName -like "CA-SCS-*" | Select-Object DisplayName, State
```

   ![Graph policy states](screenshots/14.2-graph-ca-policy-states.png)

### Expected result
The new policy shows `enabledForReportingButNotEnforced`, and Marcus's sign-in shows **Report-only: Success**.

### What I observed
- **Policy form:** Users "Specific users included and specific users excluded" (my red note: include `SG-SCS-CA-Pilot-Compliant-Device`, exclude `SG-SCS-Emergency-Access`), Target resources "1 resource included" "(Office 365)" l, Grant access with **Require device to be marked as compliant** ticked, Enable policy **Report-only**. The portal warns "Don't lock yourself out! Make sure that your device is compliant."
- **Policy details** after creation: State "Report-only (policy is evaluated but not enforced)", requirement "Require device to be marked as compliant", 1 group included, excluded "0 users, 1 group, 0 roles", 1 resource included, created.

  ![Policy details](screenshots/14.2-ca-policy-details-report-only.png)

- **Sign-in log**, Report only tab: `CA-SCS-Require-Compliant-Device` (RequireCompliantDevice) **Report-only: Success**. The other four policies (`Block-Non-Australia`, `Block-Legacy-Auth`, `SignInRisk-MFA`, `UserRisk-PasswordChange`) are **Not applied**.
- **Graph states:** `CA-SCS-Require-MFA-Pilot` is `enabled`; the other five CA-SCS policies, including the new one, are `enabledForReportingButNotEnforced`.
- The sign-in came after the policy was created, and was evaluated by the new policy.

### Knowledge check
**If the report-only result had been Failure for Marcus, what would that tell you, and what would have happened to him if the policy had been enforced?**<br>
Failure means the device did not meet "compliant" at that sign-in (not enrolled, or a compliance policy failing). If the policy had been enforced, Marcus would have been blocked from Office 365 on that device. 

---

## Task 14.3: Deliberately break compliance and watch the policy react

### Concept
Compliance is not permanent. A device can pass today and fail tomorrow (BitLocker turned off, a setting drifts, a new policy lands). In report-only mode I can see the effect without blocking anyone, and I read the evidence at each layer.

### Scenario
Daniel asks: "If Marcus's laptop falls out of compliance, will the policy actually catch it?" I prove it with evidence.

### Safe way to break it
- **Option A (used):** add a second, temporary compliance policy with a minimum OS version higher than the PC's build. Easy to undo, no data risk.
- Option B (not used): turn off Windows Firewall. Quicker but changes the device itself.
- I did **not** decrypt BitLocker or touch the recovery key.

### Steps (Option A)
1. Intune → Devices → Compliance → Create policy → **Windows 10 and later**, profile type **Windows 10/11 compliance policy**.

   ![Create policy](screenshots/14.3-create-compliance-policy-platform.png)

2. Name `INT-SCS-Win-Compliance-TEST-OSMin`. Device Properties → **Minimum OS version `10.0.30000.0`**. Keep the default action. Assign to `SG-SCS-Devices-Windows`.

   ![Policy review](screenshots/14.3-test-osmin-policy-review.png)

3. On `SCS-WIN-001`, sync (Settings → Accounts → Access work or school → Info → Sync).

   ![PC sync](screenshots/14.3-pc-sync-successful.png)

4. In Intune read the overall status, then **Device compliance** for the test policy.

   ![Device not compliant](screenshots/14.3-device-not-compliant.png)
   ![Per-policy not compliant](screenshots/14.3-device-compliance-test-policy-noncompliant.png)

5. Graph check:

```powershell
Get-MgDevice -Filter "startsWith(displayName,'SCS-WIN-')" | Select-Object DisplayName, IsCompliant
```

   ![IsCompliant False](screenshots/14.3-graph-iscompliant-false.png)

6. Sign in again as Marcus in Edge, wait about 5 minutes, read the Report-only result.

   ![Report-only failure](screenshots/14.3-signin-report-only-failure.png)

7. Policy Monitor view:

   ![Policy monitor](screenshots/14.3-test-osmin-monitor-noncompliant.png)

8. **Rollback:** edit the test policy's assignments and remove `SG-SCS-Devices-Windows` (do not delete the policy), sync the PC and Intune, and confirm the device returns to Compliant.

   ![Rollback](screenshots/14.3-rollback-unassign-group.png)

### Expected result
Test policy Not compliant, device Not compliant, report-only result **Failure**, Marcus not blocked. After rollback the device returns to Compliant.

### What I observed
- **Policy review:** description "Minimun OS Compliance for Windows" (typo in my description), Minimum OS version `10.0.30000.0`, action "Mark device noncompliant: Immediately", included group `SG-SCS-Devices-Windows`, Status Active, "1 devices, 0 users".
- **PC sync:** "The sync was successful".
- **Intune device overview:** **Not compliant**, Corporate, Intune.
- **Device compliance:** 3 items. `Default Device Compliance Policy` Compliant, `INT-SCS-Win-Compliance-Baseline` Compliant, **`INT-SCS-Win-Compliance-TEST-OSMin` Not compliant**. This confirms only the new policy failed; the original two still pass, and one failed policy makes the whole device Not compliant.
- **Graph:** `SCS-WIN-001  IsCompliant False`.
- **Test policy Monitor:** Compliant 0, Noncompliant **1**, Others 0, Total 1.
- **Sign-in log**, entry, Report only tab: `CA-SCS-Require-Compliant-Device` **Report-only: Failure**; the other four policies **Not applied**. The earlier entry is the Success from Task 14.2, and there is also a sign-in just before.
- **Rollback screen:** the test policy's Assignments edit page shows "No groups selected" under Included groups. 


### Why the result changed
Intune judges compliance, Entra stores that state on the device object, and Conditional Access reads it at each sign-in. The CA policy never changed. Only the **device state** changed, because the test policy demanded OS 10.0.30000.0 and the PC runs a lower build.

### Knowledge check
**The device was compliant at 6:36 pm and then went Not compliant. Why did the report-only result change without anyone changing the CA policy?**<br>
Compliance is evaluated again and the CA policy re-reads the device's current state at each sign-in. The extra compliance policy made the device Not compliant, so the same, unchanged CA policy now evaluated to Failure. 

---

## Task 14.4: Troubleshooting ticket #SCS-015

### Concept
A non-compliance ticket needs evidence from three layers, in order: the device's compliance status in Intune, the failing policy and setting, and the Conditional Access sign-in result. Good tickets use exact values.

### Scenario
Marcus reports: "Microsoft 365 might block me soon. IT says my laptop isn't compliant, but I haven't changed anything." The ticket is written as if the policy had been enforced. The scenario is **simulated**: the non-compliance was induced on purpose.

### Ticket #SCS-015

| Field | Entry |
|---|---|
| Incident | Marcus reports Microsoft 365 might block him because IT says his laptop is non-compliant and he has changed nothing. Simulated; the non-compliance was induced deliberately. |
| Investigation | 1. Intune: `SCS-WIN-001` **Not compliant**.<br>2. Device compliance: `INT-SCS-Win-Compliance-TEST-OSMin` **Not compliant**; Default Device Compliance Policy and `INT-SCS-Win-Compliance-Baseline` Compliant.<br>3. Policy setting: Minimum OS version required **10.0.30000.0**; device build is **10.0.26300.9974** (from the Lab 13 Company Portal device report).<br>4. Graph: `IsCompliant False`.<br>5. Sign-in log: `CA-SCS-Require-Compliant-Device` **Report-only: Failure**. |
| Root cause | A compliance policy requiring a minimum OS version higher than the device's build made the device Not compliant. |
| Resolution | Removed `SG-SCS-Devices-Windows` from the test policy's assignments (policy kept, not deleted), synced the PC and Intune. |
| Verification | Intune showed `SCS-WIN-001` Compliant. `IsCompliant` after rollback and the post-rollback sign-in. |
| Status | Resolved |

### Knowledge check
**If a user says "I'm blocked from Microsoft 365 and I think it's my device", what is the first thing you check?**<br>
The user's sign-in log entry for the blocked attempt: the error and which CA policy was applied, because it says whether the device or something else was the cause. Then the device's compliance status in Intune, then the failing policy and setting. 

---

## Expected outcome
A report-only policy that shows Success on a compliant device and Failure on a non-compliant one, with no user blocked.

## Results summary

| Check | Result | Evidence |
|---|---|---|
| Pilot group | 1 member (Marcus) | Members page |
| Emergency group | 2 members | Graph count |
| Device before test | Compliant (2 policies), `IsCompliant True`, `AzureAd` | Device compliance, Graph |
| Policy state | Report-only, `enabledForReportingButNotEnforced` | Policy details, Graph |
| Sign-in| Report-only: Success | Sign-in log |
| After test policy | Device Not compliant, `IsCompliant False` | Overview, Device compliance, Graph |
| Sign-in | Report-only: Failure | Sign-in log |
| Rollback | Test policy unassigned, not deleted | Assignments screen |
| Back to Compliant | After Rollback | Intune > Device |



## Troubleshooting
For a "blocked" report, read the user's sign-in log first (error and policy name), then the device's compliance status, then the failing policy and setting.<br> The browser matters: Edge passes the device identity, other browsers can trigger a certificate prompt. After a rollback, expect a delay before Entra and CA see the new compliance state.


## What I learned
- Report-only records what would have happened and enforces nothing.
- One failed compliance policy makes the whole device Not compliant.
- Compliance is re-evaluated at each sign-in; the CA policy does not change, the device state does.
- Scope the first version small (one pilot user, Office 365, emergency accounts excluded).
- "Report-only: Failure" means "would have been blocked", not "was blocked".
