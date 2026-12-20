# Lab 13: Application Deployment with Intune

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 20 Dec 2026 · **Ticket:** #SCS-014

## Overview
Intune can install software on managed devices so the user never has to find an installer or hold admin rights. This lab deploys a **Required** app to a device group, offers an **Available** (self-service) app to a user group, reads install status in Intune and on the device, and troubleshoots an app that never reaches the user because of a targeting error.

## Business scenario
The IT manager wants every company laptop to get the Company Portal automatically so staff can install approved software themselves. Staff also sometimes need to open compressed files, so an approved tool must be offered for self-service.


   ![Cover Photo](screenshots/cover_photo.png)

## Objectives
- Compare app types and assignment intents (Required, Available, Uninstall).
- Deploy an app to a device group and an app to a user group.
- Read install status in Intune and on the device.
- Read the device-side MDM log and recognise a benign error.
- Diagnose a targeting failure by checking assignment, group membership and install status in order.

## Tools
Microsoft Intune admin center · Microsoft Entra admin center · Company Portal · Event Viewer · Windows PowerShell (`Get-AppxPackage`) · Microsoft Graph PowerShell

## Lab at a glance

| Task | What I did | Result |
|---|---|---|
| 13.1 | Company Portal (Store app, new) as **Required** to `SG-SCS-Devices-Windows` | Installed on `SCS-WIN-001`, version 11.2.2115.0 |
| 13.2 | WinZip Microsoft Store Edition as **Available for enrolled devices** to `SG-SCS-Dyn-AllStaff` | Offered in Company Portal, Marcus installed it, Intune shows Installed 1, Failed 0 |
| 13.3 | Read Apps → Monitor → App install status and the MDM Admin event log | 0% failure for both apps; Event 404 `FakePolicy` is unrelated to any app |
| 13.4 | Ticket #SCS-014: Microsoft To Do assigned only to `SG-SCS-Finance` | Root cause targeting; fixed by adding `SG-SCS-Dyn-AllStaff`; To Do shows Installed 1 |


---

## Task 13.1: Deploy a required app (Company Portal)

### Concept
Intune has several app types:

| App type | Best for |
|---|---|
| Microsoft Store app (new) | Apps in the Microsoft Store catalog, with the simplest setup. Used in this lab |
| Win32 app (`.intunewin`) | Most business software. Needs packaging, an install command and detection rules. The most common type in real jobs |
| Line-of-business (`.msi`) | A single MSI installer |
| Web link | A shortcut to a site |

Each assignment has an **intent**:
- **Required**: installs automatically with no user action. Intune also reinstalls it if it is removed.
- **Available for enrolled devices**: appears in the Company Portal for the user to install.
- **Uninstall**: removes the app.

Assigning to a **device group** installs the app whichever user signs in. Assigning to a **user group** installs it for that person wherever they sign in. Company Portal is the self-service store, so it is deployed first and as Required: it cannot depend on itself.

### Scenario
The manager says: "Every company laptop should get the Company Portal automatically, so staff can install approved software themselves."

### Steps (Intune admin center)
1. Apps → Windows → Create.
2. App type **Microsoft Store app (new)** → Select.

   ![Select app type](screenshots/13.1-select-app-type-store-new.png)

3. Choose **Search the Microsoft Store app (new)**, type `Company Portal`, pick the entry published by **Microsoft Corporation** and select it.

   ![Search Company Portal](screenshots/13.1-search-company-portal.png)

4. App information: leave the proposed name. **Install behavior: System**.

   ![App information](screenshots/13.1-company-portal-app-information.png)

5. Assignments → **Required** → Add group → `SG-SCS-Devices-Windows`.

   ![Required assignment](screenshots/13.1-company-portal-assign-required-device-group.png)

6. Review + create → Create.

   ![Review and create](screenshots/13.1-company-portal-review-create.png)

7. After creating, sync the PC (Settings → Accounts → Access work or school → Info → Sync) and sync from Intune (`SCS-WIN-001` → Sync). Wait 10 to 20 minutes.
8. In Intune, open Apps → Windows → Company Portal and check install status. On the PC, open Company Portal.
9. Cross-check on the PC:

```powershell
Get-AppxPackage *CompanyPortal* | Select-Object Name, Version
```

10. Cross-check from an admin PowerShell session:

```powershell
Connect-MgGraph -Scopes "DeviceManagementApps.Read.All"
Get-MgDeviceAppManagementMobileApp | Where-Object DisplayName -like "Company Portal*" |
  Select-Object DisplayName, PublishingState
```

### Expected result
Install status **Installed**, Company Portal on the PC, `Get-AppxPackage` listing it, and `PublishingState : published`.

### What I observed
- **App created** at `20/12/2026, 12:00:14` (Intune local time), Assigned **Yes**, with Device and User status all 0 before any sync.

  ![Overview before install](screenshots/13.1-company-portal-overview-before-install.png)

- **PC sync**, Settings → Accounts → Managed by Pujans Directory (Marcus Chen), Last Attempted Sync "The sync was successful". The Exchange ID was already blacked out in my original screenshot. See the discrepancy note: this screenshot reads `12:44:20 AM`, which does not fit the timeline.

  ![PC sync](screenshots/13.1-pc-sync-successful.png)

- **Intune sync** of `SCS-WIN-001` at `12:11 pm`: Notifying device Completed, Policies Not started (no policy updates), **Applications In progress, "1 offered"**, Scripts Completed. Header: Compliant, Corporate, Intune.

  ![Intune sync](screenshots/13.1-intune-sync-status-company-portal.png)

- **Result in Intune**: Device status **Installed 1** (total 1), User status **Installed 1**, Failed 0.

  ![Overview installed](screenshots/13.1-company-portal-overview-installed.png)

- **User install status**: Marcus Chen, Failures 0, Installs 1, Pending 0. (This is the *User* install status report. The device-level report is in Task 13.3 and in the Company Portal device report below.)

  ![User install status](screenshots/13.1-company-portal-user-install-status.png)

- **On the PC**, Company Portal opens (Pujans Directory), shows "Can access company resources", device `SCS-WIN-001`, Dell XPS 13 9370, Ownership Corporate, Last checked `12/20/2026 12:19:18 PM`.

  ![Company Portal on PC](screenshots/13.1-company-portal-running-on-pc.png)

- **PowerShell cross-check** (Windows PowerShell 5.1) returned `Microsoft.CompanyPortal 11.2.2115.0`.

  ![Get-AppxPackage](screenshots/13.1-get-appxpackage-company-portal.png)

- **Device install status** for Company Portal (Apps → Company Portal → Device install status, banner "This report may be delayed") lists two `SCS-WIN-001` rows, both **Installed**, app version 11.2.2115.0, Windows 10.0.26300.9974: one with UPN "No user" (device-context install) and one with Marcus's UPN.

  ![Device install status](screenshots/13.2-company-portal-device-install-status.png)


### Knowledge check

**What is the difference between Required and Available, and why was this assigned to a device group?**<br>
Required installs automatically with no user action (and is reinstalled if removed). Available only lists the app in Company Portal for the user to choose. Company Portal is assigned to the device group so every company laptop gets it whoever signs in, and so it exists before any Available app is needed. 

---

## Task 13.2: Deploy an available app (self-service)

### Concept
An **Available** app appears in the Company Portal catalogue and the employee installs it when needed. This offers optional approved software without giving anyone admin rights. With Install behavior **System**, the install runs in the system context, so a standard user does not need to be an administrator.

### Scenario
The manager says: "Staff sometimes need to open compressed files. Offer an approved tool they can install themselves."

### Steps (Intune admin center)
1. Apps → Windows → Create → Microsoft Store app (new).

   ![Select app type](screenshots/13.2-select-app-type-store-new.png)

2. Search the Store for the approved tool and **check the Publisher column**, because lookalike apps exist. The lab asked for 7-Zip (Igor Pavlov), but 7-Zip did not appear in my search *(from my notes, search not captured)*. I used **WinZip Microsoft Store Edition** (publisher WinZip Computing) as a **lab-only stand-in**. WinZip is a subscription product, so in a real company licensing and approval would be checked first.
3. Leave Install behavior **System**.

   ![WinZip app information](screenshots/13.2-winzip-app-information.png)

4. Assignments → **Available for enrolled devices** → Add group → `SG-SCS-Dyn-AllStaff`. Leave Required empty.

   ![Available assignment](screenshots/13.2-winzip-assign-available-allstaff.png)

5. Review + create → Create.

   ![Review and create](screenshots/13.2-winzip-review-create.png)

### Install it as Marcus
1. Sync the PC and Intune and wait.

   ![Intune sync](screenshots/13.2-intune-sync-status-winzip.png)

2. Open Company Portal on the PC. WinZip appears under "Recently published apps".

   ![Company Portal home](screenshots/13.2-company-portal-home-winzip-offered.png)

3. Open WinZip and select Install. The page shows **Installing…** with the Install button greyed out.

   ![Installing](screenshots/13.2-company-portal-winzip-installing.png)

4. Confirm the install. Store apps install to a protected packages location, so the lab's `Test-Path "C:\Program Files\7-Zip\7zFM.exe"` check does not apply. Use the package identity instead:

```powershell
Get-AppxPackage *WinZip* | Select-Object Name, Version
```

### What I observed
- **Intune sync**: Applications In progress. App created.
- **Overview**: Device status **Installed 1**, User status **Installed 1**, Failed 0.

  ![WinZip overview](screenshots/13.2-winzip-overview-installed.png)

- **User install status**: Marcus Chen, Failures 0, Installs 1, Pending 0.

  ![WinZip user install status](screenshots/13.2-winzip-user-install-status.png)


### Knowledge check
**Why was this app assigned to a user group when Company Portal was assigned to a device group?**<br>
Company Portal must be on every company laptop whoever signs in, so it targets devices. WinZip is optional software that belongs to people (staff), so it targets users and each person decides whether to install it. *(Original blank, my wording; please replace.)*

---

## Task 13.3: Reading install status and logs

### Concept
When an app "never arrives" or fails, the answer is in the evidence. Look in this order:
1. **Intune admin center (server side):** Installed, Pending or Failed, and any error code.
2. **Windows event log (device side):** did the device receive and process the policy? For Store (new) apps the MDM diagnostics provider log is the main evidence.
3. **Intune Management Extension (IME) logs:** these only apply to **Win32** apps, so there are none for WinZip.

**Win32 detection rules (discussion only, nothing configured).** A Win32 app is a packaged installer Intune knows nothing about, so you tell Intune how to check it is installed: a file path, a registry key or an MSI product code. After install Intune runs the rule. If it finds the app the status is Installed; if not, Failed or retried. A UWP/Store app has a package identity (like the `WinZipComputing` package), so no manual rule is needed.

### Scenario
Daniel Whitfield asks Priya: "A user says an app is missing. How do you tell whether it failed or never arrived?" This task practises reading the evidence first.

### Steps
1. Intune → Apps → **Monitor** → **App install status**.

   ![Monitor menu](screenshots/13.3-apps-monitor-app-install-status-menu.png)

2. Note the counts per app.
3. On `SCS-WIN-001`, open Event Viewer → Applications and Services Logs → Microsoft → Windows → DeviceManagement-Enterprise-Diagnostics-Provider → **Admin**. Look for entries around the install time and note one Event ID and its level.

### What I observed
- **App install status** lists 2 apps, both Windows: Company Portal 11.2.2115.0 and WinZip Microsoft Store Edition 2026.1102.637.0, each with **Install failure 0%, Device failures 0, User failures 0**.

  ![App install status](screenshots/13.3-app-install-status-two-apps.png)

- **Event Viewer, Admin log** (830 events).<br> The selected entry is **Event 404.<br> Error**, source `DeviceManagement-Enterprise-Diagnostics-Provider`, user SYSTEM, computer `SCS-WIN-001`. <br>The message is an MDM ConfigurationManager command failure for the CSP URI `./Device/Vendor/MSFT/Policy/ConfigOperations/ADMXInstall/Receiver/Properties/Policy/FakePolicy/Version`, result "The system cannot find the file specified."

  ![Event 404](screenshots/13.3-event-viewer-event-404-fakepolicy.png)

### Interpretation
- The message names an ADMX-ingestion path ending in `FakePolicy`. It names no app, no package and no assignment.
- The same Event 404 repeats at 12:11:30, 12:19:07, 12:37:38, 12:44:29, 1:10:42, 1:11:08, 1:11:55, 1:12:20 and 1:29:55 PM. Several of those are **before** WinZip existed (it was created at 13:09:29), so the error cannot be caused by the WinZip deployment. It tracks MDM syncs, not installs. I also did not see an app-related error in the visible rows.
- It is widely reported as a benign entry, which is consistent with what I saw, but I did not look it up in Microsoft documentation during the lab.

### Expected result
Intune shows 1 installed and 0 failed. The device log shows activity around the install time with no app-related error entries.

### Knowledge check
**If a Win32 app's detection rule points to the wrong file path, what does Intune report even though the app installed fine?**<br>
Intune runs the rule, does not find the file and reports the install as **Failed** (or keeps retrying), even though the app is on the PC. *

---

## Task 13.4: A deployment that never arrives (ticket #SCS-014)

### Concept
Most "the app isn't there" tickets are **targeting failures**, not install failures: the user or device was not in the assigned group. Check assignment first, then group membership, then install status, and only then logs.

### Scenario
Ticket #SCS-014: Marcus says an approved Microsoft app should be in the Company Portal but he cannot find it. The lab named Microsoft Whiteboard, but Whiteboard was not available in my Store search, so **Microsoft To Do** was used instead *(from my notes; the Whiteboard search was not captured)*.

### Steps

**1. Inject the fault**
Apps → Windows → Create → Microsoft Store app (new), search `Microsoft To Do`, pick the Microsoft Corporation entry.

![Select app type](screenshots/13.4-select-app-type-store-new.png)
![Search To Do](screenshots/13.4-search-microsoft-to-do.png)


![App information](screenshots/13.4-to-do-app-information.png)

Assignments → **Available for enrolled devices** → add `SG-SCS-Finance`. Marcus works in IT, so he is not a member. 

![Fault injected](screenshots/13.4-to-do-assign-available-finance-fault.png)


![Overview before sync](screenshots/13.4-to-do-overview-before-sync.png)

**2. Sync the Windows PC and Intune > Devices > `SCS-WIN-001`

![PC sync](screenshots/13.4-pc-sync-successful.png)
![Intune sync](screenshots/13.4-intune-sync-status.png)

Company Portal → Apps shows **only WinZip** (Installed). Microsoft To Do is not offered.

![No To Do](screenshots/13.4-company-portal-apps-no-to-do.png)

**3. Investigate in order**

a. *Intune → Apps → Windows apps.* To Do exists and is **Assigned: Yes**, so an assignment exists.

![Windows apps list](screenshots/13.4-windows-apps-list-to-do-assigned.png)

b. *App Properties → Assignments.* Intent **Available for enrolled devices**, group `SG-SCS-Finance` only, Required empty.

![Properties](screenshots/13.4-to-do-properties-assignment-finance.png)

c. *Entra → Users → Marcus Chen → Groups.* <br>His memberships: Default Directory, Pujan IT HelpDesk, `SG-SCS-CA-Pilot-MFA`, `SG-SCS-Dyn-AllStaff`, `SG-SCS-IT`. **`SG-SCS-Finance` is not in the list.**

![Marcus groups](screenshots/13.4-entra-marcus-groups.png)

d. *Intune → Troubleshooting + support → Marcus Chen.* Summary: Applications Installed **2**, Failed 0, **Available for install 0**. Available for install 0 is the symptom: nothing is being offered to him. Policy 4 compliant, Compliance 2 compliant, 1 device enrolled.

![Troubleshoot summary](screenshots/13.4-troubleshoot-marcus-summary.png)

Managed Apps lists only Company Portal and WinZip, both Installed. No To Do.

![Managed apps](screenshots/13.4-troubleshoot-managed-apps.png)

**4. Resolve**
Edit the app's assignments and add `SG-SCS-Dyn-AllStaff` under Available for enrolled devices, keeping the original Finance row. Review + save. Marcus is a member of `SG-SCS-Dyn-AllStaff`, which is why the fix works.

![Edit assignment](screenshots/13.4-edit-assignment-add-allstaff.png)
![Review and save](screenshots/13.4-edit-assignment-review-save.png)

**5. Verify**
After syncing again, Company Portal → Home shows **Microsoft To Do** under Recently published apps. Install the App.

![To Do offered](screenshots/13.4-company-portal-home-to-do-offered.png)

Apps → Monitor → App install status now lists 3 apps.

![Three apps](screenshots/13.4-app-install-status-three-apps.png)

To Do overview: Device status **Installed 1**, User status **Installed 1**, Failed 0.

![To Do installed](screenshots/13.4-to-do-overview-installed.png)

### Ticket #SCS-014

| Field | Entry |
|---|---|
| Incident | Marcus Chen reported that an approved Microsoft app (Microsoft To Do) was missing from the Company Portal. Microsoft Whiteboard was not available in the Store search, so To Do was used |
| Investigation | No install-status entry or offer for Marcus (Troubleshoot shows Available for install 0). Properties showed it Available only to `SG-SCS-Finance`. Marcus's Entra group list does not include that group, because he works in IT. Device troubleshooting showed nothing unusual |
| Root cause | Targeting error: the app was assigned only to a department group Marcus is not in, so it was never offered to him |
| Resolution | Added `SG-SCS-Dyn-AllStaff` to Available for enrolled devices |
| Verification | After syncing the PC and Intune, the app appeared in Company Portal and Intune shows Installed 1 for both device and user, 0 failed |
| Status | Resolved |

---

## Expected outcome
One app delivered silently, one offered for self-service, and a repeatable method for "my app isn't there" tickets: assignment and intent, then group membership, then install status, then device logs.

## Results summary

| Item | Result | Evidence |
|---|---|---|
| Company Portal Required to device group | Installed 1, Failed 0, version 11.2.2115.0 | Overview, `Get-AppxPackage`, Device install status |
| WinZip Available to `SG-SCS-Dyn-AllStaff` | Installed 1, Failed 0 | Overview, User install status |
| App install status | Company Portal and WinZip 0% failure | Apps → Monitor |
| Event 404 `FakePolicy` | Not caused by an app (repeats at every sync, earlier than WinZip) | Event Viewer |
| Ticket #SCS-014 | Targeting error, fixed, To Do Installed 1 | Properties, Entra, Troubleshoot, Overview |

## Security considerations
- Install only apps from known publishers and check the Publisher column. Lookalike apps exist.
- Self-service installs with Install behavior System need no local admin rights for the user.
- Subscription and licensed apps (like WinZip) need licence approval before deployment.
- Assignments follow groups, so check group membership before suspecting the device.

## What I learned
- App types and the Required, Available and Uninstall intents.
- Device versus user assignment, and why Company Portal is Required to devices.
- Store apps use package identity, so check them with `Get-AppxPackage`, not `Test-Path` on Program Files.
- Reading Intune install status, both the User and Device reports, and the MDM diagnostics log.
- An error in the log is only relevant if its message and timing match the problem.
- "Assigned: Yes" does not mean assigned to the right people. Check the group.
