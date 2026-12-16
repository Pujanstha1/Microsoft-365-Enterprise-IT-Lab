# Lab 01: Microsoft 365 Tenant Assessment

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 16 Dec 2026

## Overview
Before changing anything in a Microsoft 365 tenant, an administrator documents what is already there. This lab is a read-only assessment of identity, licensing, administrative access, directory contents and sign-in protection, using the admin portals and Microsoft Graph PowerShell.

## Business scenario
On day one at Southern Cross Solutions, the IT manager asks: *What tenant are we on, how is it protected, who can change anything, what licences do we have, and what already exists in the directory?*

## Objectives
- Identify the tenant, its default domain and its baseline security posture.
- Verify licences and the service plans inside Microsoft 365 E5.
- Identify who holds administrative roles.
- Inventory existing users and groups.
- Check Conditional Access for existing policies.

## Tools
Microsoft Entra admin center · Microsoft 365 admin center · Microsoft Graph PowerShell (read-only scopes)

## Workflow and findings

### 1.1 Tenant and security baseline
**Steps:** Entra admin center → Entra ID → Overview → Properties. Recorded tenant name, tenant ID (private), primary domain, technical contact and country/region. Opened **Manage security defaults**, noted the state and closed with Cancel (nothing saved).

- Tenant name: `[ ]` · Default domain: `[ ].onmicrosoft.com` (Tenant ID recorded privately, not published)
- **Security defaults: Disabled**

![Tenant properties and security defaults](screenshots/1.1-tenant-properties-security-defaults.png)

### 1.2 Licences and service plans
**Concept:** a subscription (SKU) is what you buy (e.g. Microsoft 365 E5) and contains many service plans (Exchange Online, Entra ID P2, Intune, Defender). A feature is only available if its plan is provisioned, so plans are verified before building on them.

**Part A, GUI:** admin.microsoft.com → Billing → Your products → Microsoft 365 E5, then Billing → Licenses to confirm the counts.

- Subscription: Microsoft 365 E5 (trial), `[ ]` total / `[ ]` assigned, expiry `[ ]`

![Microsoft 365 E5 licences in the admin center](screenshots/1.2-m365-e5-licences-portal.png)

**Part B, PowerShell (read-only):**
```powershell
Install-Module Microsoft.Graph -Scope CurrentUser   # skip if already installed
Connect-MgGraph -Scopes "Organization.Read.All"
Get-MgSubscribedSku | Select-Object SkuPartNumber, ConsumedUnits, @{n='Total';e={$_.PrepaidUnits.Enabled}}
```
![Connect-MgGraph and Get-MgSubscribedSku](screenshots/1.2-graph-connect-get-sku.png)

Sign-in uses the device-code flow (open the device login page and enter the code shown). Graph confirms the sign-in:

![Microsoft Graph Command Line Tools sign-in confirmation](screenshots/1.2-graph-device-sign-in-confirmation.png)

Service plans inside E5:
```powershell
(Get-MgSubscribedSku | Where-Object SkuPartNumber -like "*E5*").ServicePlans |
Where-Object ServicePlanName -match "AAD_PREMIUM|INTUNE|ATP|MTP|M365_ADVANCED_AUDIT|INFORMATION_PROTECTION|EXCHANGE_S" |
Select-Object ServicePlanName, ProvisioningStatus
```
![E5 service plans and provisioning status](screenshots/1.2-e5-service-plans.png)

- Verified as provisioned (`Success`): Entra ID P2, Intune (`INTUNE_A`, `INTUNE_P2`), Defender (`WINDEFATP`, `MTP`, `ATP_ENTERPRISE`), Advanced Auditing, Exchange Online.
- `INTUNE_O365` showed `PendingActivation`; not required for this project.

### 1.3 Administrative roles
**Concept:** Entra ID uses role-based access control; each person gets the smallest role that covers their job (least privilege). Keep at least two Global Admins so one lost account doesn't lock you out, and plan emergency access ("break-glass") accounts, created in Lab 02.

**Part A, GUI:** Entra ID → Roles & admins → Global Administrator → Assignments (checked both **Eligible** and **Active** tabs), then scanned the roles list for other assignments.

![Global Administrator assignments](screenshots/1.3-global-admin-assignments.png)

No other roles have assignments:

![Roles list showing no other assignments](screenshots/1.3-no-other-role-assignments.png)

**Part B, PowerShell (read-only):**
```powershell
Connect-MgGraph -Scopes "RoleManagement.Read.Directory","Directory.Read.All"
$role = Get-MgDirectoryRole -Filter "displayName eq 'Global Administrator'"
Get-MgDirectoryRoleMember -DirectoryRoleId $role.Id |
Select-Object @{n='Name';e={$_.AdditionalProperties.displayName}}, @{n='UPN';e={$_.AdditionalProperties.userPrincipalName}}
```
![Global Administrator members via Graph](screenshots/1.3-graph-global-admin-members.png)

- Global Administrators: **2**, both **Active** (no eligible/PIM assignments).
- No other directory roles assigned.
- **Observation:** no emergency access accounts exist yet; this is addressed in Lab 02.

### 1.4 Directory inventory
**Concept:** member users (cloud-only unless synced), guest users (B2B), security groups, Microsoft 365 groups and dynamic groups (Entra P1+, included in E5). Knowing what exists prevents duplicates and breaking anything in use.

**Part A, GUI:** Entra ID → Users → All users (total, then filter User type = Guest); Entra ID → Groups → All groups (Membership type and Group type columns). Nothing opened, edited or deleted.

![All users](screenshots/1.4-all-users.png)

![All groups with membership type and group type](screenshots/1.4-all-groups.png)

**Part B, PowerShell (read-only):**
```powershell
Connect-MgGraph -Scopes "User.Read.All","Group.Read.All"
(Get-MgUser -All).Count
(Get-MgUser -All -Filter "userType eq 'Guest'" -ConsistencyLevel eventual).Count
Get-MgGroup -All |
Select-Object DisplayName, SecurityEnabled,
@{n='Type';e={ if($_.GroupTypes -contains 'DynamicMembership'){'Dynamic'} elseif($_.GroupTypes -contains 'Unified'){'M365'} else {'Security'} }} |
Group-Object Type | Select-Object Name, Count
```
![User and group counts via Graph](screenshots/1.4-graph-user-group-counts.png)

| Item | Count |
|---|---|
| Users | 52 |
| Guest users | 0 |
| Groups | 26 (15 security, 11 Microsoft 365, 0 dynamic) |

Existing objects belong to an earlier lab build and were left untouched. New objects for this project use the `SCS` prefix.

### 1.5 Conditional Access
**Concept:** Conditional Access is an if-then engine (if a user signs in from a given app, location or device, then require MFA, a compliant device or block). Policy states are **On**, **Report-only** or **Off**. Existing policies targeting All users could affect new starters, so they must be known before Lab 03.

**Part A, GUI:** Entra ID → Conditional Access → Policies.

![Conditional Access policies list](screenshots/1.5-conditional-access-policies.png)

**Part B, PowerShell (read-only):**
```powershell
Connect-MgGraph -Scopes "Policy.Read.All"
Get-MgIdentityConditionalAccessPolicy |
Select-Object DisplayName, State,
@{n='IncludeUsers';e={$_.Conditions.Users.IncludeUsers -join ','}},
@{n='ExcludeUsers';e={$_.Conditions.Users.ExcludeUsers.Count}},
@{n='Grant';e={$_.GrantControls.BuiltInControls -join ','}}
```
![Conditional Access policies via Graph](screenshots/1.5-graph-conditional-access.png)

- Conditional Access policies: **0**

## Expected outcome
A documented baseline of the tenant before any change, with no existing configuration modified.

## Risk assessment
| Finding | Risk | Planned action |
|---|---|---|
| Security defaults off and no Conditional Access policies | No tenant-level MFA or legacy-auth blocking | Lab 08 and Lab 09 (policies tested in Report-only first) |
| No emergency access accounts | Admin lockout risk if a policy misfires | Lab 02 |
| Two Global Admins, both permanently active | Standing privilege | Lab 02, with PIM covered later |

## Security considerations
- Every step was read-only. Role and policy panes were closed without saving.
- Tenant ID, UPNs and licence identifiers are not published.

## Knowledge checks
- **If security defaults are enabled, why can't we create a Conditional Access policy yet?** They are mutually exclusive, so security defaults must be switched off first.
- **Why at least two Global Admins but not ten?** Two avoids lockout if one account is lost; more widens the attack surface and breaks least privilege.
- **Why a different prefix (`SCS`) for new objects?** It keeps new objects distinct from the old lab build, so nothing in use is duplicated or broken.
- **Why Report-only first for a new policy?** It logs what the policy would do without enforcing it, so you can catch lockouts before turning it on.

## Troubleshooting
| Symptom | Cause | Resolution |
|---|---|---|
| `INTUNE_O365` shows `PendingActivation` | Legacy Office-only Intune plan | Not needed; ignored |
| PowerShell Graph cmdlets prompt for consent | Scopes requested on first `Connect-MgGraph` | Approve read-only scopes only |

## What I learned
- The difference between a subscription (SKU) and the service plans inside it, and why plans must be verified before building on them.
- Security defaults and Conditional Access are mutually exclusive, so with both off the tenant has no baseline enforcement.
- Least privilege: why you keep two Global Admins, not ten.
- How to produce the same inventory through the portal and with Microsoft Graph PowerShell.
