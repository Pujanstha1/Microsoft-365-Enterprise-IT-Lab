# Lab 12: Device Compliance Policy and Configuration Profile

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 19-20 Dec 2026 · **Ticket:** #SCS-013

## Overview
A **compliance policy** defines what a healthy device looks like and reports the result. <br>A **configuration profile** changes settings on the device. <br>This lab creates both on a real Windows 11 Pro PC (`SCS-WIN-001`, enrolled in Lab 11), finds out why it fails compliance, fixes the failures in the right order, troubleshoots a stale result, closes the "no policy" loophole and pushes a visible Edge setting.

## Business scenario
The IT manager wants every company laptop encrypted, firewalled, protected and up to date, and wants to see which devices are not.

## Objectives
- Group devices dynamically and assign policies to the group.
- Build a compliance policy and read the per-setting results.
- Diagnose and fix real failures (one firmware, one software) in the right order.
- Close the "no policy" loophole.
- Push a configuration profile and verify it on the device.
- Troubleshoot a compliance result that disagrees with the real device state.

## Tools
- Microsoft Intune admin center 
- Microsoft Entra admin center 
- Windows 11 Pro PC 
- `msinfo32` 
- `manage-bde` 
- Control Panel 
- Event Viewer 
- Edge policy page (`edge://policy`) 
- Microsoft Graph PowerShell

## Lab at a glance

| Task | What I did | Result |
|---|---|---|
| 12.1 | Dynamic device group and compliance policy `INT-SCS-Win-Compliance-Baseline` | Group has 1 member; policy created and assigned |
| 12.2 | Synced and read the per-setting verdict | `noncompliant`: BitLocker and Secure Boot failed, 6 other settings passed |
| 12.3 | Diagnosed both failures read-only | UEFI mode with Secure Boot **Off**; disk not encrypted |
| 12.4 | Enabled Secure Boot in firmware first | Secure Boot reads **Compliant** in Intune; only BitLocker left |
| 12.5 | `INT-SCS-Win-BitLocker` disk encryption policy | Disk Fully Encrypted, recovery key in Intune, but compliance still showed BitLocker failing |
| 12.6 | Ticket #SCS-013: BitLocker still non-compliant | After a restart and sync from both ends, `ComplianceState : compliant` |
| 12.7 | "No policy" default to Not compliant; Edge startup profile | Default set; `edge://policy` shows both policies OK; Edge opens microsoft365.com |

---

## Task 12.1: Create the device group and the compliance policy

### Concept
A compliance policy defines what "healthy" means (OS version, firewall, antivirus, encryption). It **evaluates and reports**; by itself it does not block anything. Blocking comes from Conditional Access (Lab 14). A configuration profile (Task 12.7) is different because it **changes** settings on the device. One checks, the other fixes.

Policies are assigned to a **group**, not to individual devices. A dynamic group means every new `SCS-WIN-*` laptop is picked up automatically.

### Scenario
The manager says: "Every Southern Cross laptop must be encrypted, firewalled, protected and up to date. Show me which ones aren't."

### Steps

**Part A: Dynamic device group (Entra admin center)**
1. Entra ID → Groups → New group.
2. Group type **Security**, Name `SG-SCS-Devices-Windows`, Membership type **Dynamic Device**. Description: "Security Group for all Employee Laptops".
3. Edit dynamic query → Rule syntax, then paste:
   ```
   (device.displayName -startsWith "SCS-WIN-")
   ```
4. Save and Create. After a few minutes open Members.

**Part B: Compliance policy (Intune admin center → Devices → Compliance → Create policy)**
1. Platform **Windows 10 and later**, profile type **Windows 10/11 compliance policy**.
2. Name `INT-SCS-Win-Compliance-Baseline`, description "Baseline Compliance Policy".
3. Compliance settings:

   | Section | Setting | Value |
   |---|---|---|
   | Device Health | Require BitLocker | Require |
   | Device Health | Require Secure Boot | Require |
   | Device Properties | Minimum OS version | `10.0.22621.0` (Windows 11 22H2; the PC is on build 26300) |
   | System Security | Firewall, Antivirus, Antispyware | Require |
   | System Security | Microsoft Defender Antimalware, Real-time protection | Require |

4. Actions for noncompliance: default **Mark device noncompliant, immediately**.
5. Assignments: include `SG-SCS-Devices-Windows`.
6. Review + create → Create.

**Verify (PowerShell, read-only)**
```powershell
Connect-MgGraph -Scopes "Group.Read.All","DeviceManagementConfiguration.Read.All"
Get-MgGroup -Filter "displayName eq 'SG-SCS-Devices-Windows'" |
  ForEach-Object { (Get-MgGroupMember -GroupId $_.Id).Count }
Get-MgDeviceManagementDeviceCompliancePolicy | Where-Object DisplayName -like "INT-SCS-*" |
  Select-Object DisplayName, CreatedDateTime
```

### Expected result
A member count of 1 for the group and one row for the policy.

### What I observed

**New group form** (Security, `SG-SCS-Devices-Windows`, Dynamic Device):

![New group form](screenshots/12.1-new-group-dynamic-device.png)

**Rule syntax** `(device.displayName -startsWith "SCS-WIN-")`:

![Dynamic rule syntax](screenshots/12.1-dynamic-rule-syntax.png)

**Members:** "1 group member found", `SCS-WIN-001` (type Device):

![Group members](screenshots/12.1-group-members-scs-win-001.png)


**Compliance policy creation:**

![Create policy: platform and profile type](screenshots/12.1-create-compliance-policy-platform.png)

![Basics](screenshots/12.1-compliance-policy-basics.png)

**Review + create** confirms every setting: BitLocker Require, Secure Boot Require, Minimum OS `10.0.22621.0`, Firewall, Antivirus, Antispyware, Microsoft Defender Antimalware and Real-time protection all Require. Action: Mark device noncompliant, Immediately. Included group `SG-SCS-Devices-Windows`, Active, "1 devices, 0 users", no excluded groups.

![Policy review](screenshots/12.1-compliance-policy-review.png)

**Right after creation** the policy's Monitor tab shows Compliant 0, Noncompliant 0, Others 0, Total 0. This is the "not evaluated yet" state the lab warns about: the device has not checked in, so there is no verdict to chase.

![Policy monitor before check-in](screenshots/12.1-policy-monitor-zero-before-checkin.png)

**PowerShell:** member count `1`, one policy row `INT-SCS-Win-Compliance-Baseline`, created `19/12/2026 12:18:59 pm`. That is Graph (UTC); in local time the policy was created at **11:18:59 pm AEDT on 19 Dec**.

![Graph group count and policy](screenshots/12.1-graph-group-count-and-policy.png)

### Knowledge check
**If a laptop fails this compliance policy, does Intune stop it working? Where would the blocking be configured?**<br>
No. The policy only evaluates and reports. Blocking is done by a **Conditional Access** policy with "Require device to be marked as compliant" (Lab 14). (The Compliance settings page in Task 12.7 even warns: "At least one compliance policy is assigned, but you're not using Entra Conditional Access for compliance.")

---

## Task 12.2: Force a check-in and read the verdict

### Concept
A new policy does not apply instantly. The device has to check in, evaluate itself and report back, which can take up to about an hour on its own. A manual **Sync** speeds it up. Until the result arrives a device shows Not evaluated or In grace period, and an engineer who forgets this chases a fault that is not there. Once the verdict arrives, Intune lists the result **per setting**.

### Scenario
The manager asks: "Which of our rules did the new laptop fail, and why?"

### Steps
1. On the PC, signed in as Marcus: Settings → Accounts → Access work or school → work account → Info → **Sync**.
2. In Intune: Devices → Windows → `SCS-WIN-001` → **Sync**.
3. Wait 10 to 15 minutes, refresh, note Compliance.
4. Device compliance → `INT-SCS-Win-Compliance-Baseline` → read each setting's status.
5. Cross-check in PowerShell:
   ```powershell
   Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"
   Get-MgDeviceManagementManagedDevice | Where-Object DeviceName -eq "SCS-WIN-001" |
     Select-Object DeviceName, ComplianceState, LastSyncDateTime
   ```

### Expected result
`ComplianceState : noncompliant`, with BitLocker as a failing setting.

### What I observed

**Intune sync status** (11:29 to 11:30 pm local): Notifying device Completed; **Policies: Failed, "0 of 1 succeeded"**; Applications Completed, "No application updates". The device header reads **Not compliant · Corporate · Intune**, last check-in 19/12/2026 11:28 pm.

![Sync status](screenshots/12.2-intune-sync-status-policies-failed.png)

**Device compliance list** for `SCS-WIN-001`: `Default Device Compliance Policy` shows **Compliant**, and `INT-SCS-Win-Compliance-Baseline` shows **Error**. Both were last contacted 19/12/2026, 11:28 pm. The first row is Intune's built-in policy, the same mechanism the "no policy" default in Task 12.7 controls.

![Device compliance list](screenshots/12.2-device-compliance-baseline-error.png)

**Per-setting results** (8 items):

| Setting | State |
|---|---|
| Firewall, Anti-Spyware, Antivirus, Microsoft Defender Antimalware, Minimum OS version, Real-time protection | Compliant |
| **BitLocker** | **Not compliant** |
| **Secure Boot** | **Not compliant** |

![Per-setting results](screenshots/12.2-per-setting-bitlocker-secureboot-noncompliant.png)

**PowerShell:** `SCS-WIN-001  noncompliant  19/12/2026 12:30:01 pm` (UTC, so 11:30:01 pm local, matching the sync pane).

![Graph noncompliant](screenshots/12.2-graph-noncompliant.png)

**Surprise to note:** the lab expected only BitLocker to be certain to fail. Secure Boot failed too, which is what Task 12.3 investigates. The list-level state for the baseline policy reads **Error** while the per-setting view shows two clear Not compliant rows; the screenshots do not say why the two views word it differently.

### Knowledge check
**Which settings did the PC fail, and what has to change?**<br>
- BitLocker (the disk must be encrypted) and 
- Secure Boot (it must be switched on in the firmware).

---

## Task 12.3: Diagnose both failures (read-only)

### Concept
A failing rule says *what* is wrong, not *why*. Secure Boot can be "Not compliant" for three different reasons, each with a different fix:

| Cause | What you'd see | Fix |
|---|---|---|
| UEFI mode, Secure Boot switched off | BIOS Mode: UEFI, Secure Boot State: Off | Enable in firmware settings |
| Legacy BIOS mode | BIOS Mode: Legacy | Needs a disk conversion and a firmware change; can stop the PC booting if done wrong |
| Not supported by hardware | Secure Boot State: Unsupported | Cannot be fixed |

BitLocker also needs a TPM and a device Windows reports as encryption-capable.

### Scenario
"Don't change anything yet. Tell me why it failed and whether it's safe to fix."

### Steps (on the PC, as Marcus, no admin rights needed)
1. Windows + R, type `msinfo32`, Enter.
2. In System Summary note **BIOS Mode**, **Secure Boot State**, **Device Encryption Support** and the hypervisor / virtualization-based security lines.
3. If Device Encryption Support does not say it meets prerequisites, copy the reason word for word.
4. Windows Security → Device security: note whether Secure boot is enabled, off or unsupported.

Do not open the BIOS, change firmware or turn on BitLocker yet.

### Expected result
A clear answer: a UEFI machine with Secure Boot turned off (easy fix), or something riskier?

### What I observed

![msinfo32 System Summary](screenshots/12.3-msinfo32-uefi-secureboot-off.png)

| Item | Value in the screenshot |
|---|---|
| OS | Microsoft Windows 11 Pro, 10.0.26300 Build 26300 |
| System name / model | `SCS-WIN-001`, Dell Inc. XPS 13 9370 |
| BIOS | Dell Inc. 1.21.0, 7/6/2022 |
| **BIOS Mode** | **UEFI** |
| **Secure Boot State** | **Off** |
| PCR7 Configuration | Elevation Required to View |
| User name | `AzureAD\MarcusChen` |
| Time zone | AUS Eastern Daylight Time |
| Kernel DMA Protection | Off |
| Virtualization-based security | Running (Hypervisor enforced Code Integrity configured and running) |
| App Control for Business policy | Enforced |
| Automatic Device Encryption Support | Elevation Required to View |

**Diagnosis:** UEFI with Secure Boot switched off, the easy first case in the table. It is a **firmware** setting, so it cannot be pushed by Intune. BitLocker is a **software** setting and can be.

Two details worth recording:
- **Device Encryption Support** could not be read from the standard session ("Elevation Required to View"), so the lab's step 3 had nothing to copy. 
- The Intune **Encryption report** (Task 12.5) lists the TPM version as **2.0** and Encryption readiness **Ready**, which supports the "device can be encrypted" prerequisite. The TPM maker and firmware version (`Nuvoton`, `7.2.0.1`).

### Knowledge check
**Why can an Intune profile turn on BitLocker but not Secure Boot?**<br>
BitLocker is an operating-system feature that MDM can configure. Secure Boot is a state held in the UEFI firmware, below Windows, which an MDM policy cannot change; someone has to enable it in the firmware menu.

---

## Task 12.4: Enable Secure Boot, then check the result

### Concept
**Order matters.** BitLocker's TPM *seals* the disk to the firmware's boot configuration. If BitLocker is turned on first and Secure Boot is changed afterwards, the TPM sees a different boot state and demands the **recovery key** at next startup. So the firmware is changed first, while the disk is still unencrypted, and then the disk is encrypted. Plan the dependency, then act.

### Scenario
"Fix the Secure Boot failure. Make sure we can't lock the laptop out."

### Steps (on the PC, as the local administrator)
1. Settings → System → Recovery → Advanced startup → **Restart now**.
2. Troubleshoot → Advanced options → **UEFI Firmware Settings** → Restart.
3. In the firmware menu find **Secure Boot** (under Security, Boot or Authentication).
4. Set it to **Enabled**. If greyed out, apply Secure Boot Mode: Standard or Restore/Install default Secure Boot keys, then retry.
5. Change nothing else (not the boot mode UEFI/Legacy/CSM, not the drive settings).
6. Save and exit (usually F10), let Windows start, sign in as Marcus.

**Rollback:** if the PC will not start, re-enter the firmware and set Secure Boot back to Disabled.

**Verify:** `msinfo32` Secure Boot State should read **On**; Windows Security → Device security shows Secure boot enabled; sync from the PC and from Intune and re-check the compliance view.

---

1. Settings → System → Recovery → Advanced startup → **Restart now**.
![advaced_startup](screenshots/reset_now.png)

2. Troubleshoot → Advanced options → **UEFI Firmware Settings** → Restart.
![advanced_options](screenshots/advanced_options.png)

3. In the firmware menu find **Secure Boot** (under Security, Boot or Authentication).
![secure_boot_screen](screenshots/secure_boot_screen.png)


### Expected result
Secure Boot State **On**; Intune shows Secure Boot **Compliant** and BitLocker is the only failing rule left.

### What I observed
- **Firmware vendor:** Dell Inc. (System Manufacturer and BIOS vendor, BIOS 1.21.0 dated 7/6/2022, from the `msinfo32` screenshot above). The firmware menu itself was not screenshotted, so the exact menu path and label used for Secure Boot are from my notes only.
- **Sync after the change:** on the PC, *Managed by Pujans Directory* shows "The sync was successful, 12/20/2026 12:44:20 AM" (PC clock 12:44 AM, 12/20/2026). The management server address is `https://r.manage.microsoft.com/devicegatewayproxy/cimhandler.ashx`. (The Exchange ID is blacked out.)

![PC sync successful](screenshots/12.4-pc-sync-successful-after-firmware.png)

- **Intune verdict after the change:** **Secure Boot is now Compliant** and **BitLocker is the only Not compliant** rule. The other six settings stay Compliant.

![Secure Boot compliant, BitLocker not](screenshots/12.4-per-setting-secureboot-compliant.png)

The "after" `msinfo32` (Secure Boot State: On) and Windows Security → Device security screenshots were **not captured**. The proof that Secure Boot is now on is the Intune per-setting result above. See *Evidence gaps*.

### Knowledge check
**Why enable Secure Boot before BitLocker, not after?**<br>
BitLocker's TPM protector is bound to the boot configuration measured at encryption time. Changing the firmware afterwards looks like tampering, so Windows would ask for the recovery key at the next boot. Changing the firmware first, on an unencrypted disk, avoids that.

---

## Task 12.5: Encrypt the PC with an Intune BitLocker policy

### Concept
BitLocker is software, so Intune can push it. A disk-encryption policy tells the PC to turn BitLocker on; Windows encrypts the drive and escrows the **recovery key** in Entra ID. That key is the lifeline: if Marcus forgets his PIN or the firmware changes, the help desk fetches it from the portal. Without it the data is gone.

The silent-encryption recipe needs **Require Device Encryption = Enabled**, **Allow Warning For Other Disk Encryption = Disabled**, then **Allow Standard User Encryption = Enabled**. User-driven encryption normally needs local admin rights; Marcus is meant to be a standard user, the realistic case, so the lab checks whether it works.

### Scenario
"Encrypt the laptop without bothering the employee, and make sure we can always recover it."

### Steps (Intune admin center)
1. Endpoint security → Disk encryption → Create policy.
2. Platform **Windows**, profile **BitLocker**.
3. Name `INT-SCS-Win-BitLocker`.
4. Settings: Require Device Encryption **Enabled**; Allow Warning For Other Disk Encryption **Disabled**; Allow Standard User Encryption **Enabled** (it appears after the previous setting is Disabled). Everything else default.
5. Assign to `SG-SCS-Devices-Windows`.
6. Review + create → Create.
7. Sync the PC and Intune, wait 15 to 30 minutes.
8. Check Intune Hardware (Encrypted), Devices → Monitor → Encryption report, the recovery key (without opening or copying it) and BitLocker in the compliance view.

> Setting the warning to Disabled means BitLocker proceeds even if other encryption software is present. That is fine on a lab PC but a **data-loss risk in production**.

### Expected result
Either **success** (Encrypted: Yes, recovery key listed, BitLocker Compliant) or an honest failure to encrypt silently because Marcus is a standard user, which becomes ticket #SCS-013.

### What I observed

**Creating the policy** (Endpoint security | Disk encryption, Platform Windows, Profile BitLocker):

![Create BitLocker profile](screenshots/12.5-create-bitlocker-profile.png)

**Review:** Require Device Encryption **Enabled**, Allow Warning For Other Disk Encryption **Disabled**, Allow Standard User Encryption **Enabled**; 1 scope tag (Default); assigned to `SG-SCS-Devices-Windows`, Active, Include.

![BitLocker policy review](screenshots/12.5-bitlocker-policy-review.png)

**On the PC** after syncing (20 Dec 8:58 AM): *Areas managed by Pujans Directory* lists **Policies: BitLocker, Security**. This shows the encryption policy reached the device. Last attempted sync: "The sync was successful, 12/20/2026 8:58:22 AM".

![PC areas managed](screenshots/12.5-pc-areas-managed-bitlocker-security.png)

**Intune sync** (8:59 am): Notifying device Completed; **Policies: Partial success, "1 of 2 succeeded"**; Applications Completed. Device header still **Not compliant · Corporate · Intune**, last check-in 20/12/2026 08:59 am. The screenshot does not show which of the two policies was the one that did not succeed.

![Intune sync partial success](screenshots/12.5-intune-sync-partial-success.png)

**Encryption report** at this point: `SCS-WIN-001`, OS version `10.0.26300.9974`, TPM version 2.0, Encryption readiness **Ready**, Encryption status **Not encrypted**. The page itself warns that "Recently updated information can take up to 24 hours to be available in this report."

![Encryption report: not encrypted](screenshots/12.5-encryption-report-not-encrypted.png)

**Recovery key check:** *SCS-WIN-001 | BitLocker recovery keys* lists one key, Drive Type **Operating system drive**, with a Show Recovery Key link. I did not open or copy it.

![Recovery key present](screenshots/12.5-bitlocker-recovery-key-present.png)

**Compliance view at this point:** BitLocker is **still Not compliant**; Secure Boot and the other six rules are Compliant. This is the situation behind ticket #SCS-013.

![BitLocker still not compliant](screenshots/12.5-per-setting-bitlocker-still-noncompliant.png)

**Did encryption happen silently for the standard user?** <br>The disk did end up fully encrypted (Task 12.6) after the policy was applied. The screenshots cannot show whether Marcus saw a prompt, and they do not show whether Marcus is actually a standard user: the `manage-bde` check was run from a separate **Administrator** PowerShell, and the Lab 11 join dialog labelled Marcus "User type: Administrator". So *silent encryption for a standard user is not proven*. To confirm: check Marcus's roles in Entra and run `net localgroup administrators` on the PC.

### Knowledge check
**Why must the recovery key be stored in Entra before we rely on BitLocker?**
Because the recovery key is the only way back in if the TPM state changes or the user is locked out. If BitLocker is on and the key was never backed up, the data cannot be recovered. The key must be confirmed in Entra/Intune first.

---

## Task 12.6: Troubleshooting ticket #SCS-013 (BitLocker still non-compliant)

### Concept
Work from the outside in: did the policy arrive, did Windows try to encrypt, and what state is the disk in now? Intune answers the first; the PC answers the other two. Read first, change nothing.

### Scenario
`SCS-WIN-001` shows BitLocker non-compliant after the encryption policy was applied.

### Steps
**Part A: Intune (read-only):** the BitLocker policy's device status; Devices → Windows → `SCS-WIN-001` → Hardware, Encrypted; Devices → Monitor → Encryption report details.

**Part B: the PC as Marcus:** Control Panel → BitLocker Drive Encryption (C: On/Off/Suspended/Encrypting); Event Viewer → Applications and Services Logs → Microsoft → Windows → BitLocker-API → Management, note the two most recent entries.

**Part C: the PC as local administrator (read-only):**
```powershell
manage-bde -status C:
```
Note Conversion Status, Percentage Encrypted, Protection Status and Key Protectors. Do not enable, suspend or resume BitLocker and do not run any repair command.

**Part D: restart and re-evaluate:**
1. Real restart (not Shut down or Fast Startup); sign in as Marcus.
2. Sync from the PC (Access work or school → Info → Sync) and from Intune → `SCS-WIN-001` → Sync.
3. Wait 15 minutes and re-check Device compliance → `INT-SCS-Win-Compliance-Baseline`.
4. Cross-check with Graph:
   ```powershell
   Get-MgDeviceManagementManagedDevice | Where-Object DeviceName -eq "SCS-WIN-001" |
     Select-Object DeviceName, ComplianceState, LastSyncDateTime
   ```

If it were still non-compliant after the restart and 30 minutes, change nothing and capture the event 813 message text plus the policy's Device status.

### Expected result
`ComplianceState : compliant` and every setting Compliant, including BitLocker and Secure Boot.

### What I observed

**Part A, Encryption report details** (Device encryption status pane for `SCS-WIN-001`): Encryption readiness **Ready**, Encryption status **Encrypted**, Profiles `INT-SCS-Win-BitLocker`, **Profile state summary: Succeeded**, **Status details: Success**. (This is the per-device pane from the Encryption report; the policy's own Device status blade was not screenshotted.) Compare with the earlier report row that said *Not encrypted*: the report caught up.

![Encryption report: encrypted](screenshots/12.6-encryption-report-encrypted-succeeded.png)

**Part B, Control Panel:** **C: BitLocker on**, with the banner "For your security, some settings are managed by your system administrator."

![Control Panel](screenshots/12.6-control-panel-c-bitlocker-on.png)

**Part B, Event Viewer** (BitLocker-API / Management, 96 events). The most recent entries are all timestamped 12/20/2026 around **9:12:28 to 9:12:30 AM**, in repeating groups: **Information 893**, **Warning 813**, **Information 881**, Task Category None. The newest entry is **Event 893** (Information) and the one below it is **813** (Warning). The text of event 893 reads: *"BitLocker determined that the TCG log is invalid for use of Secure Boot. The filtered TCG log for PCR[7] is included in this event."* The message text of the 813 warning is not visible in the screenshot.

![Event Viewer](screenshots/12.6-event-viewer-bitlocker-api.png)

> My notes wrote the newest information event as **892**. The screenshot shows **893**, so the README uses 893. The 881 and 813 IDs match my notes.

**Part C, `manage-bde -status C:`** (Administrator PowerShell):

| Field | Value |
|---|---|
| Size | 335.44 GB |
| BitLocker Version | 2.0 |
| Conversion Status | **Fully Encrypted** |
| Percentage Encrypted | **100.0%** |
| Encryption Method | XTS-AES 128 |
| Protection Status | **Protection On** |
| Lock Status | Unlocked |
| Key Protectors | **Numerical Password, TPM** |

![manage-bde](screenshots/12.6-manage-bde-status.png)

Every source on the PC and in the Encryption report agreed the disk was encrypted, yet the compliance rule still said Not compliant. A **recovery key exists** in Intune (Task 12.5), and the Numerical Password protector on the PC is the matching protector type.

**Part D, after the restart and syncs.** Intune now shows `SCS-WIN-001` **Compliant · Corporate · Intune**, last check-in 20/12/2026 09:53 am, management name `marcus.chen_Windows_12/19/2026_9:53 AM`. (Serial number blacked out.)

![Intune device compliant](screenshots/12.6-intune-device-compliant.png)

**Per-setting view:** all 8 rules **Compliant**, including BitLocker and Secure Boot.

![All settings compliant](screenshots/12.6-per-setting-all-compliant.png)

**Graph:** `SCS-WIN-001  compliant  19/12/2026 10:53:29 pm`. That is UTC; it equals **9:53:29 am on 20 Dec local**, matching the Intune check-in above.

![Graph compliant](screenshots/12.6-graph-compliant.png)

### Ticket #SCS-013

| Field | Entry |
|---|---|
| Incident | `SCS-WIN-001` showed BitLocker non-compliant after the encryption policy was applied |
| Investigation | `manage-bde`: Fully Encrypted 100%, Protection On, TPM and Numerical Password protectors. Control Panel: C: BitLocker on. Encryption report details: Ready / Encrypted, profile state Succeeded. Intune Hardware "Encrypted: Yes" (from my notes, not screenshotted). Only the compliance rule disagreed. |
| Root cause | **Most likely stale compliance data**: the device was encrypted but had not re-evaluated since the change. This is inferred from the outcome, not proven (see below). |
| Resolution | Restarted the PC (from my notes) and synced from both the PC and Intune |
| Verification | `ComplianceState : compliant`, `LastSyncDateTime 19/12/2026 10:53:29 pm` UTC (= 20/12/2026 9:53 am AEDT); all 8 settings Compliant |
| Status | Resolved |

**How firm is the root cause?** The compliance verdict changed only after the restart-and-sync, and the encryption was already complete before it, so a stale evaluation is the simplest explanation. But the restart and the two syncs happened together, so the evidence cannot say *which* step mattered. Also, the BitLocker-API log contains a Secure Boot related message (893, "TCG log is invalid for use of Secure Boot") and a warning (813) around the time the policy applied. Their cause and meaning are not established here; the full 813 text is a follow-up if this ever recurs.

### Knowledge check
**Four sources said "encrypted" and the compliance rule said "not compliant". What should a support engineer do first before changing anything?**
Compare independent sources (device, portal reports, logs) to confirm which one is out of date, then restart and sync from both the device and Intune and re-check. Do not suspend, re-enable or repair BitLocker just because one status disagrees.

---

## Task 12.7: Close the "no policy" loophole, then push a configuration profile

### Concept
1. **The default.** Intune treats a device with no compliance policy as **Compliant**. A new laptop that slips through unassigned would then pass a future Conditional Access "require compliant device" rule. Switching the default to **Not compliant** makes "no policy" a failure.
2. **A configuration profile.** The compliance policy only checks. A configuration profile changes settings. A harmless, visible one: make Edge open Microsoft 365 on startup.

### Steps

**Part A: Change the default**
1. Intune → Devices → Compliance → **Compliance settings** tab.
2. Set **Mark devices with no compliance policy assigned as** to **Not compliant**.
3. Leave **Compliance status validity period (days)** at **30**.
4. Save.

This PC has a policy, so it stays compliant. The change is recorded as configured and **not separately tested**, because testing would mean un-assigning the policy from the only device.

**Part B: Configuration profile**
1. Devices → Windows → Configuration → Create → New policy.
2. Platform **Windows 10 and later**, profile type **Settings catalog**.
3. Name `INT-SCS-Win-Edge-Startup` (description: "This Configuration makes Edge open Microsoft 365 on startup.").
4. Add settings → Microsoft Edge → **Startup, home page and new tab page**, and tick **Action to take on startup** and **Sites to open when the browser starts**. Where both (Device) and (User) versions exist, choose **(Device)**, because the profile is assigned to a device group.
5. Set **Action to take on Microsoft Edge startup** to **Open a list of URLs** and add `https://www.microsoft365.com` as the site.
6. Assign to `SG-SCS-Devices-Windows`. Review + create → Create.

**Verify:** sync PC and Intune, wait 10 to 15 minutes; in Intune check the profile's Device status; on the PC open `edge://policy`, **Reload policies**, note Status and Source; close Edge completely and reopen it.

### Expected result
Device status Succeeded; Edge lists both policies with status OK and a platform source; Edge opens microsoft365.com on startup.

### What I observed

**Compliance settings tab:** *Mark devices with no compliance policy assigned as* shows **Not compliant**, validity period **30** days. A banner reads "At least one compliance policy is assigned, but you're not using Entra Conditional Access for compliance." The screenshot shows the **Save** button highlighted but was taken before or at the moment of saving; a "saved" confirmation is not shown.

![No-policy default](screenshots/12.7-no-policy-default-not-compliant.png)

**Creating the profile.** Configuration list (already showing `INT-SCS-Win-BitLocker`) and the Create a profile pane with Windows 10 and later / Settings catalog:

![Create settings catalog profile](screenshots/12.7-create-settings-catalog-profile.png)

![Edge profile basics](screenshots/12.7-edge-profile-basics.png)

**Settings:** Microsoft Edge → *Startup, home page and new tab page* ("65 of 68 settings in this subcategory are not configured"). **Sites to open when the browser starts (Device): Enabled**, with `https://www.microsoft365.com`; **Action to take on Microsoft Edge startup (Device): Enabled, Open a list of URLs**.

![Edge profile settings](screenshots/12.7-edge-profile-settings.png)

**Assignment:** `SG-SCS-Devices-Windows`, Active, "1 devices, 0 users", no filter.

![Edge profile assignment](screenshots/12.7-edge-profile-assignment.png)

**Two policies now exist** (Windows | Configuration, "2 policies", both scope tag Default):

| Policy | Type | Last modified (local) |
|---|---|---|
| `INT-SCS-Win-BitLocker` | BitLocker | 20/12/2026, 08:36:12 |
| `INT-SCS-Win-Edge-Startup` | Settings catalog | 20/12/2026, 10:23:55 |

![Two policies](screenshots/12.7-configuration-two-policies.png)

The BitLocker policy was last modified at 08:36 local, after the 12:44 AM sync that followed the firmware change, which supports the firmware-first order in Task 12.4.

**`edge://policy`** after **Reload Policies** (Microsoft Edge Policies):

| Policy name | Policy value | Source | Applies to | Level | Status |
|---|---|---|---|---|---|
| `RestoreOnStartup` | `4` | Platform | Device | Mandatory | **OK** |
| `RestoreOnStartupURLs` | `["https://www.microsoft365.com"]` | Platform | Device | Mandatory | **OK** |

Policy Precedence: "No policies set". `RestoreOnStartup` value 4 is Edge's "open a list of URLs" action, which matches the profile setting.

![edge://policy](screenshots/12.7-edge-policy-page.png)

**Edge reopened:** the address bar shows `https://www.microsoft365.com` and the tab "Sign in to your account" with a Microsoft *Pick an account* prompt (Marcus Chen, "Connected to Windows"). The page is still loading (stop button showing), and it redirected to sign-in as expected for a work account. This is consistent with Edge opening the configured page on startup.

![Edge opens microsoft365.com](screenshots/12.7-edge-startup-microsoft365.png)

The profile's **Device status: Succeeded** in Intune was not screenshotted; it is recorded from my notes. The `edge://policy` result is the on-device proof.

### Knowledge check
**Compliance policy versus configuration profile: what's the difference in one line?**
A compliance policy *checks* the device against rules and reports the result; a configuration profile *changes* settings on the device.

---

## Evidence gaps (not in the screenshots)

| Item | Where it is stated | What the screenshot should show | How to capture |
|---|---|---|---|
| Firmware menu with Secure Boot set to Enabled | Task 12.4 | The Secure Boot option and its value (Dell firmware) | Phone photo of the firmware screen, or note the menu path |
| `msinfo32` after the change: Secure Boot State **On** | Task 12.4 | System Summary line | Win + R, `msinfo32` |
| Windows Security → Device security | Tasks 12.3, 12.4 | "Secure boot" enabled / off | Windows Security app |
| TPM manufacturer and version (Nuvoton 7.2.0.1) | Task 12.3 | TPM details | `tpm.msc` or `Get-Tpm` (admin) |
| Intune Hardware tab "Encrypted: Yes" | Task 12.6 | The Encrypted field | Devices → `SCS-WIN-001` → Hardware |
| BitLocker policy **Device status** blade | Task 12.6 | `SCS-WIN-001` status | Endpoint security → Disk encryption → `INT-SCS-Win-BitLocker` → Device status |
| Event **813** message text | Task 12.6 | The warning's first lines | Event Viewer → BitLocker-API → Management → open event 813 |
| The restart before the final sync | Task 12.6 | Restart evidence | Event Viewer → System, event 6005/6006 or Settings → Windows Update |
| Marcus's account type (standard vs administrator) | Task 12.5 | Local group membership | `net localgroup administrators`; Entra role assignments |
| Saved confirmation of the no-policy default | Task 12.7 | Save notification | Re-open Compliance settings after saving |
| Edge profile **Device status: Succeeded** | Task 12.7 | The device row | Devices → Configuration → `INT-SCS-Win-Edge-Startup` → Device status |
| `vm1` not in the group | Task 12.1 | `vm1` shown as not a member | Entra → Devices, check `vm1`'s name |



## Expected outcome
A device that is encrypted, Secure Boot protected, compliant, and carries a managed setting, with a documented fix path for each failure.

**Result:** `SCS-WIN-001` ended **Compliant** (8 of 8 settings), **Fully Encrypted** (XTS-AES 128, TPM and recovery-password protectors, recovery key present in Intune), with Secure Boot Compliant, the no-policy default set to Not compliant, and Edge startup policies reporting OK.

## Results summary

| Item | Result |
|---|---|
| Device group `SG-SCS-Devices-Windows` | 1 member (`SCS-WIN-001`) |
| Policy `INT-SCS-Win-Compliance-Baseline` | 8 settings, assigned to the group |
| First verdict | `noncompliant` (BitLocker, Secure Boot) |
| Secure Boot cause | UEFI mode, Secure Boot State Off (firmware) |
| After firmware fix | Secure Boot Compliant; BitLocker only failure |
| `INT-SCS-Win-BitLocker` | Applied; disk Fully Encrypted 100%, recovery key in Intune |
| Ticket #SCS-013 | Resolved by restart and sync from both ends; final `compliant` |
| No-policy default | Not compliant, validity 30 days (not separately tested) |
| `INT-SCS-Win-Edge-Startup` | `edge://policy`: both policies OK, Source Platform, Level Mandatory |

## Security considerations
- **Fix dependencies in order:** firmware first, then encryption, or the TPM will ask for the recovery key.
- **Recovery keys** are stored in Entra ID / Intune. I confirmed one exists but did not open, copy or publish it; the key ID in the screenshot is truncated.
- **"Compliant" without a policy is meaningless**, so the default is now Not compliant.
- **Compliance alone blocks nothing.** Conditional Access with "require compliant device" enforces it (Lab 14).
- **"Allow Warning For Other Disk Encryption: Disabled"** lets BitLocker proceed over third-party encryption: acceptable on a lab PC, a data-loss risk in production.
- **Standard-user encryption** depends on the policy setting and on Marcus's real account type, which is still to be confirmed.
- **Check independent sources** before acting on a single failing status; do not suspend or repair BitLocker just to clear a red mark.
- **Published screenshots:** the device serial number and the Exchange ID are blacked out. The screenshots still show the personal Gmail admin address in the portal header, the tenant domain, Marcus's UPN and the Entra object IDs in the group-members view. Redact those before making the repo public.

## Troubleshooting
When a compliance rule disagrees with other evidence, compare independent sources first (device, Intune reports, logs), then restart and sync from **both ends** (Settings → Access work or school → Info → Sync, and Intune → Sync), and wait before changing anything. Remember that Graph shows UTC and the portal shows local time when comparing timestamps.

## What I learned
- Compliance policy versus configuration profile.
- Secure Boot is firmware and BitLocker is software, and the order matters.
- Compliance data can lag behind the real device state, and several reports update on different schedules.
- How to read per-setting compliance results, the Encryption report and `edge://policy`.
- Graph PowerShell timestamps are UTC.
- Why the "no policy" default should be Not compliant before Conditional Access is switched on.
