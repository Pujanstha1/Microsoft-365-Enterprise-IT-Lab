# Lab 11: Intune Setup and Windows Device Enrolment

**Company:** Southern Cross Solutions (fictional)
**Tenant:** Pujans Directory
**Date:** 19 December 2026
**Role:** Junior IT Support Engineer

---

## Overview

Microsoft Intune manages devices the way Entra ID manages identities. This lab prepares the tenant for device enrolment, joins a physical Windows 11 Pro PC to Entra ID, enrols it in Intune, verifies it in both portals, and then troubleshoots a device that lost its enrolment (ticket #SCS-012).

## Business scenario

Southern Cross is issuing its first company laptop. The IT manager wants it managed from the employee's first sign-in.

![alt text](<screenshots/IT Admin to Ready Laptop Workflow.png>)

## Objectives

- Distinguish `Entra registered`, `Entra joined` and `hybrid joined` devices
- Configure device joining and automatic MDM enrolment
- Enrol a Windows 11 PC and verify it in Entra and Intune
- Diagnose a device that is not enrolled

## Tools

- Microsoft Intune admin center 
- Microsoft Entra admin center 
- Windows 11 Pro (physical PC, Dell XPS 13 9370) 
- `dsregcmd` 
- Event Viewer 
- Microsoft Graph PowerShell

## Lab at a glance

| Task | Goal | Key result |
|---|---|---|
| 11.1 | Configure the tenant for enrolment | MDM authority Intune; join limited to `SG-SCS-Dyn-AllStaff`; MDM user scope Some |
| 11.2 | Prepare the PC (before state) | Windows 11 Pro 26H2, build 26300.9974, renamed `SCS-WIN-001` |
| 11.3 | Join and enrol as an employee | `AzureAdJoined : YES`, `MdmUrl` populated |
| 11.4 | Verify in Entra and Intune | Entra joined, MDM Intune, primary user Marcus Chen, Corporate |
| 11.5 | Troubleshoot "joined but not enrolled" (#SCS-012) | Scope None plus Retire removed the device; restored and re-joined |

---

## Task 11.1: Configure the tenant for device enrolment

### Concept

Three terms are constantly mixed up:

- **Entra registered:** a *personal* (BYOD) device that signs in to work apps. The company has light control.
- **Entra joined:** a *company* device whose sign-in is an Entra account. This is what this lab uses.
- **Hybrid joined:** a company device joined to both on-premises Active Directory and Entra (covered later).

**MDM** (mobile device management) lets Intune push settings and apps to the device. <br>**Automatic enrolment** enrols a device into Intune the moment it joins Entra, but only for users inside the **MDM user scope**. <br>If the scope is **None** , the device joins Entra and Intune never sees it. <br>That is the classic Intune fault, and ticket `#SCS-012` in `Task 11.5` recreates it.

The E5 trial includes Intune Plan 1, so licensing is already fine.

### Scenario

The manager says: "Make sure the laptop will be managed from the moment the employee signs in for the first time."

### Steps

**Part A: Check Intune is reachable**

1. `intune.microsoft.com` → sign in as Global Admin.
2. **Tenant administration → Tenant status**. Note the MDM authority and any alerts. Change nothing.

**Part B: Allow users to join devices** (Entra admin center)

1. **Entra ID → Devices → Device settings**.
2. **Users may join devices to Microsoft Entra:** **Selected** → add `SG-SCS-Dyn-AllStaff` → Save.
3. Leave **Require Multifactor Authentication to register or join devices** at **No**. The Conditional Access MFA pilot policy already covers pilot users, and Microsoft recommends enforcing MFA through Conditional Access instead.

**Part C: Turn on automatic enrolment**

1. **Entra ID → Mobility → Microsoft Intune**.
2. **MDM user scope:** **Some** → select `SG-SCS-Dyn-AllStaff` → Save. Leave the URLs at their defaults.

### Expected result

Intune opens without errors, device joining is limited to Southern Cross staff, and automatic MDM enrolment is scoped to the same group.

### What I observed

**Tenant status:** <br>MDM authority **Microsoft Intune**, account status **Active**, tenant location Australia 0101, total licensed users 21, total Intune licenses 25, and **Total enrolled devices 0**. <br>A banner asks to update firewall configurations for new Intune endpoints, which I did not act on.

![Intune tenant status](screenshots/11.1-intune-tenant-status.png)

**Device settings:** <br>**Selected**, 1 member selected (`SG-SCS-Dyn-AllStaff`); <br>MFA to join or register is **No**; maximum devices per user 50; <br>the Global Administrator role is **not** added as a local administrator on joined devices; <br>"Registering user is added as local administrator" is **None**.

![Entra device settings](screenshots/11.1-entra-device-settings.png)

**Mobility:** <br>MDM user scope **Some**, **1 group selected**, `SG-SCS-Dyn-AllStaff`<br>- **Save**

![MDM user scope Some](screenshots/11.1-mdm-user-scope-some.png)

### Knowledge check

**If the MDM user scope were None, what would happen when Marcus joins his laptop to Entra?**<br>
The laptop would join Entra, but automatic enrolment would not run for him, so it would appear in Entra with no MDM and never show up in Intune (it wouldn't be discovered by Intune).

---

## Task 11.2: Prepare the PC and capture a "before" state

### Concept

Enrolment problems usually come from a device's *starting state*: 
- the wrong Windows edition (Device should have any **Professional Version** like **Windows 10, 11 Pro**, Home Edition has limited features with `Entra` and `Intune`), 
- a leftover work account, a stale device record or a wrong name. So the state is recorded before anything is changed. 

The one change made is the computer name i.e, `SCS-WIN-001`, because the device appears in the portals under the name it has when it joins.

### Scenario

The manager says: "The laptop arrives today. Get it ready so the first sign-in goes smoothly."

### Steps (on the PC, as the local administrator)

1. **Settings → System → About:** record device name, edition, version and OS build.
2. **Settings → Accounts → Access work or school:** it should list nothing.
3. **Windows Update:** install updates and check date, time and region are right for Melbourne.
4. **Rename the PC** to `SCS-WIN-001` and restart.
5. Capture the before state:

```powershell
dsregcmd /status | Select-String "AzureAdJoined|EnterpriseJoined|DomainJoined|WorkplaceJoined"
```
```powershell
    azuread joined   no
    domainjoined:    no
    workplacejoined: no
```

6. In the admin browser, check for stale records in **Entra ID → Devices → All devices** and **Intune → Devices → All devices**.

### Expected result

Windows 11 Pro, named `SCS-WIN-001`, no work account, all four join states **NO**.

### What I observed

| Item | Value |
|---|---|
| Device name | `SCS-WIN-001` (renamed; the previous name was `Pujan`, from my notes) |
| Model | Dell XPS 13 9370 (physical PC) |
| Edition | Windows 11 Pro |
| Version / OS build | 26H2 / 26300.9974 |
| `AzureAdJoined` / `EnterpriseJoined` / `DomainJoined` / `WorkplaceJoined` | NO / NO / NO / NO|
| Entra device list | 1 device, an old record named `vm1` from an earlier lab|
| Intune device list | None (confirmed by "Total enrolled devices 0" in Task 11.1) |

![System About after rename](screenshots/11.2-system-about-before-join.png)


### Knowledge check

**What is the difference between `Entra registered` and `Entra joined`?**<br>
`Entra Registered` is a personal device that merely signs in to work apps with light company control. `Entra Joined` is a company device where the Entra account is the Windows sign-in itself, giving the company full management.

---

## Task 11.3: Join the PC to Entra ID and enrol it in Intune

### Concept

Joining with an employee's account makes that employee the device's **primary user**, which ties the device to a person so compliance and access results make sense. Joining with an admin account would make the device look administrator-owned and cache the admin identity on a shared machine. So the join uses **Marcus Chen**, who is in `SG-SCS-Dyn-AllStaff` (allowed to join, in MDM scope), licensed with E5, and has MFA registered.

### Scenario

Marcus has been given the first laptop and the PC is set up on his first day.

### Steps (on the PC, signed in as the local administrator)

1. **Settings → Accounts → Access work or school → Connect**.
2. On the Microsoft account window, do not type an email. Select **Join this device to Microsoft Entra ID**.
3. Sign in as Marcus and approve the **Authenticator** prompt.
4. On "Make sure this is your organization", select **Join**, then **Done**.
5. Sign out, then sign in as Marcus (**Other user**, full email and password).
6. Set up a PIN if Windows Hello asks. Do not set up biometrics.
7. After about 10 minutes: **Access work or school → the work account → Info → Sync**.
8. Verify:

```powershell
dsregcmd /status | Select-String "AzureAdJoined|TenantName|MdmUrl"
```

### Expected result

The PC is joined to the tenant, Marcus signs in with his work account, and `MdmUrl` is populated.

### What I observed

The join started from **Accounts → Access work or school → Connect**, using the "Join this device to Microsoft Entra ID" link.

![Join this device link](screenshots/11.3-set-up-work-account-join-link.png)

Signing in as Marcus triggered an **Approve sign in request** with number matching in Microsoft Authenticator, so the MFA requirement applies to a real device join.

![Authenticator approval](screenshots/11.3-authenticator-approval-marcus.png)

The "Make sure this is your organization" dialog showed: connecting to `pujansuccessgmail.onmicrosoft.com`, user `marcus.chen@pujansuccessgmail.onmicrosoft.com`, **User type: Administrator**.

![Confirm organization dialog](screenshots/11.3-confirm-organization-dialog.png)

> **Observation to follow up:** Windows labelled Marcus "Administrator" in this dialog. Marcus is a normal staff member in this tenant, and the device settings in Task 11.1 do not add the registering user as a local administrator. I have not investigated what the label refers to. To check, open Marcus in Entra → **Assigned roles**, and on the PC run `net localgroup administrators`.

**You're all set:** "This device is connected to Pujans Directory", with instructions to switch account and sign in as Marcus.

![All set](screenshots/11.3-all-set-connected.png)

After signing in as **Other user**, Settings shows **Marcus Chen** and his work address as the signed-in account.

![Signed in as Marcus](screenshots/11.3-signed-in-as-marcus.png)

**Access work or school → Managed by Pujans Directory:** management server `https://r.manage.microsoft.com/devicegatewayproxy/cimhandler.ashx`, and **"The sync was successful, 12/19/2026 5:17:40 PM"**. The Exchange ID is redacted in this copy.

![Managed by Pujans Directory, sync successful](screenshots/11.3-managed-by-sync-successful.png)

`dsregcmd` confirms the join and the enrolment: **`AzureAdJoined : YES`**, **`TenantName : Pujans Directory`**, **`MdmUrl : https://enrollment.manage.microsoft.com/enrollmentserver/discovery.svc`**. The populated `MdmUrl` is the proof that Intune enrolment happened, not just the Entra join.

![dsregcmd after join](screenshots/11.3-dsregcmd-joined-mdmurl.png)

### Knowledge check

**Why join with Marcus's account and not the admin account?**<br>
So Marcus becomes the primary user and the device belongs to a person in the portals, and so the admin identity (and its credentials or tokens) is never cached on a machine that staff use.

---

## Task 11.4: Verify the device in Entra and Intune

### Concept

The same laptop has two records: 
- an **identity** in Entra (who it is, how it joined) and 
- a **managed device** in Intune (what it runs, whether it is compliant, when it last checked in). 

**Ownership** matters: Corporate devices can be fully wiped and tightly controlled, while Personal devices limit actions to removing company data. A manually enrolled device sometimes arrives as Personal.

### Scenario

The manager asks: "Is the new laptop actually under our control, and is it recorded as ours?"

### Steps

1. **Entra → Devices → All devices → `SCS-WIN-001`:** note join type, MDM, compliant, owner.
2. **Intune → Devices → Windows → `SCS-WIN-001`:** note primary user, ownership, compliance, OS version, last check-in.
3. Select **Sync** and confirm the check-in time updates.
4. If Ownership says `Personal`, change it to `Corporate` under **Properties → Edit**.
5. Cross-check with Graph (read-only):

```powershell
Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"
Get-MgDeviceManagementManagedDevice | Where-Object DeviceName -eq "SCS-WIN-001" |
Select-Object DeviceName, UserPrincipalName, ManagedDeviceOwnerType, ComplianceState, OsVersion, LastSyncDateTime
```

### Expected result

Both records exist, MDM reads Microsoft Intune, the primary user is Marcus, and a recent check-in is shown. Compliance may read Compliant or Not evaluated because no compliance policy exists yet.

### What I observed

**Entra** (device registered 19/12/2026, 5:05:15 pm):

| Property | Value |
|---|---|
| Join type | **Microsoft Entra joined** |
| Owner / UPN | Marcus Chen / `marcus.chen@…` |
| MDM | **Microsoft Intune** |
| Security settings management | Microsoft Intune |
| Compliant | **Yes** |
| OS version | 10.0.26300.9974 |
| Groups | None |

![Entra device properties](screenshots/11.4-entra-device-properties.png)

**Intune device list:** 1 device. `SCS-WIN-001`, managed by **Intune**, ownership **Corporate**, compliance **Compliant**, OS version 10.0.26300.9974, primary user Marcus Chen, last check-in 19/12/2026, 5:23 pm.

![Intune Windows devices](screenshots/11.4-intune-windows-devices-list.png)

**Intune device overview:** badges Compliant, Corporate, Intune; model XPS 13 9370, manufacturer Dell Inc.; primary user Marcus Chen; management name `marcus.chen_Windows_12/19/2026_6:05 AM` (UTC). The serial number is redacted in this copy.

![Intune device overview](screenshots/11.4-intune-device-overview.png)

**Sync** from the portal completed: Notifying device 5:38:04 pm, Policies 5:38:42 pm (**No policy updates**), Applications 5:38:42 pm (**No application updates**), all Completed.

![Sync status](screenshots/11.4-intune-sync-status.png)

**Properties → Ownership: Corporate.** This was already correct, so no change was needed.

![Ownership Corporate](screenshots/11.4-intune-ownership-corporate.png)

**Graph cross-check:**

| Field | Value |
|---|---|
| DeviceName | SCS-WIN-001 |
| UserPrincipalName | `marcus.chen@…` |
| ManagedDeviceOwnerType | company |
| ComplianceState | compliant |
| OSVersion | 10.0.26300.9974 |
| LastSyncDateTime | 19/12/2026 6:39:13 am (UTC) |

![Graph managed device](screenshots/11.4-graph-managed-device.png)

> **Clock note:** Graph shows UTC (6:39 am) and the Intune portal shows local time (UTC+11), so 6:39:13 am UTC is 5:39 pm. Always say which clock you quote.
>
> **Why Compliant:** the device reports Compliant, and the sync shows "No policy updates". No compliance policy exists yet, so Compliant here means nothing was evaluated against it, not that the device is secure. Lab 12 changes this.

### Knowledge check

**Why does it matter if a company laptop is recorded as Personal rather than Corporate?**<br>
`Personal` limits what IT can do (a remote action removes only company data, with no full wipe), and it can change which compliance and enrolment rules apply. <br>A company laptop should be `Corporate` so it can be fully controlled.

---

## Task 11.5: Troubleshoot "joined but not enrolled" (ticket #SCS-012)

### Concept

The classic Intune fault is a device that **joined Entra but never reached Intune**. The usual causes are the MDM user scope, a missing licence, or a stale record. This task recreates the first cause on the lab PC.

### Scenario

Ticket #SCS-012 as raised: *"Marcus's new laptop shows in Entra but not in Intune, and we can't push anything to it."*

### Steps

**Inject the fault**

1. **Entra → Mobility → Microsoft Intune:** set **MDM user scope** to **None** → Save.
2. **Intune → `SCS-WIN-001` → … → Remove data → Retire** → confirm.
3. Wait 5 to 10 minutes and refresh **Intune → Devices → Windows**.

**Reproduce on the PC** (admin PowerShell)

```powershell
dsregcmd /status | Select-String "AzureAdJoined|MdmUrl"
deviceenroller.exe /c /AutoEnrollMDM
```

Then check (*in windows, Normal User*) **Start** → **Event Viewer → Applications and Services Logs → Microsoft → Windows → DeviceManagement-Enterprise-Diagnostics-Provider → Admin**.

**Investigate:** Entra device list, Intune device list, MDM user scope, Marcus's licence.

**Resolve:** set the MDM user scope back to **Some → `SG-SCS-Dyn-AllStaff`**, re-run the enrolment command, then re-check both portals and **Ownership**.

**Verify**

```powershell
dsregcmd /status | Select-String "AzureAdJoined|MdmUrl"
```

### What I observed

**MDM user scope set to None** (with the URLs still at their defaults):

![MDM user scope None](screenshots/11.5-mdm-user-scope-none.png)

**Retire:** the menu path:  <br>**Intune Admin Center → Devices → SCS-WIN-001 → Overview → ...(Top Right) → Remove data → Retire**. <br>The confirmation dialog says the device "won't be managed by Intune" and, importantly, **"Retiring a device isn't supported for Entra-joined Windows devices."**

![Retire device dialog](screenshots/11.5-retire-device-dialog.png)

> **Why this matters:** the lab text says Retire leaves the Entra join alone, but the portal's own dialog warns that Retire is not supported for Entra-joined Windows devices. That warning may be related to what why Entra Id lost connection to the Users Windows in coming step.

In Windows (computer `SCS-WIN-001`), `Start Menu` → **Event Viewer** (`DeviceManagement-Enterprise-Diagnostics-Provider/Admin`). The latest entries include:

| Time | Level | Event ID |
|---|---|---|
| 6:23:52 PM | Information | 601 |
| 6:23:51 PM | Error | 454 |
| 6:23:51 PM | Error | 404 |
| 6:23:42 PM | Information (833 ×2, 839 ×2, 601); Error (454 ×2) | |
| 6:23:40 PM | Information | 601 |
| 6:23:19 to 6:23:12 PM | Warning | 2900, 2914 |

![Event Viewer admin log](screenshots/11.5-event-viewer-admin-log.png)

**What I observed:**

- After the `Retire`, the device was **missing from both** `Entra` and `Intune`. The ticket says "shows in Entra but not in Intune", but what I saw was that it was gone from both portals.
- `dsregcmd` then showed `AzureAdJoined`, `DomainJoined` and `WorkplaceJoined` all **NO**, so the PC had lost its Entra join.
- Marcus's licence was intact.
- After restoring the scope, re-running the enrolment command was not enough. I had to **redo the Task 11.3 join** as Marcus, after which the device appeared in Entra and Intune again.
- Final check: 
- `AzureAdJoined : YES`
- `TenantName : Pujans Directory`
- `MdmUrl : https://enrollment.manage.microsoft.com/enrollmentserver/discovery.svc`. 

Ownership: **Corporate**.

### Ticket #SCS-012

| Field | Entry |
|---|---|
| Incident | Marcus's laptop was missing from Intune and Entra after the MDM scope was set to None and the device was retired (the ticket as raised said "shows in Entra but not in Intune") |
| Investigation | `dsregcmd`: `AzureAdJoined`, `DomainJoined`, `WorkplaceJoined` all NO. Event Viewer (DeviceManagement-Enterprise-Diagnostics-Provider, Admin): event 601 (information), 454 and 404 (errors). Device absent from both Entra and Intune. Marcus's licence intact |
| Root cause | MDM user scope was None, so the device was not enrolled (confirmed). The device also lost its Entra join after the Retire. This is an observation: the cause is not confirmed, and Intune's Retire dialog warns the action is not supported for Entra-joined Windows devices |
| Resolution | Restored the MDM user scope to Some (`SG-SCS-Dyn-AllStaff`) and re-joined the PC as Marcus (repeated Task 11.3) |
| Verification | `AzureAdJoined : YES`, `MdmUrl` populated, device present in Entra and Intune, Ownership **Corporate** |
| Status | Resolved |

### Knowledge check

**Why did re-running `deviceenroller.exe /c /AutoEnrollMDM` not fix it on its own?**<br>
That command only triggers MDM enrolment for a device that is already Entra joined. This PC had lost its join, so it first had to be joined again before enrolment could happen.

---

## Expected outcome

A company laptop that is `Entra` joined, `Intune` enrolled, owned as `Corporate`, and tied to a named primary user.

## Troubleshooting

Check, in order:

1. `dsregcmd /status` on the PC (joined? `MdmUrl` present?)
2. The MDM user scope in **Entra → Mobility**
3. The user's licence and group membership
4. Both device lists (Entra and Intune)
5. Event Viewer (`DeviceManagement-Enterprise-Diagnostics-Provider/Admin`)

## What I learned

- The difference between registered, joined and hybrid joined devices
- Why the MDM user scope silently decides whether a joined device is managed
- Reading `dsregcmd` and Event Viewer to diagnose enrolment
- That "Compliant" without a policy is not evidence of security
