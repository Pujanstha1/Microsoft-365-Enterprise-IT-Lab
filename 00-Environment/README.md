# 00 – Environment: Southern Cross Solutions

This folder describes the simulated organisation and the Microsoft 365 tenant used throughout the capstone. Read it first: every lab in this repository assumes the company, naming rules and security baseline documented here.

## Purpose
The capstone simulates the IT department of **Southern Cross Solutions**, a fictional Melbourne-based company of 20 staff. I act as the Junior IT Support Engineer and Microsoft 365 administrator: onboarding and offboarding staff, handling password and sign-in tickets, securing identity, and (in later labs) managing devices, security incidents and compliance.

## Ground rules
- **Only completed work is documented.** A lab is marked *Done* only after every step was performed and verified in the tenant. Anything simulated is labelled as simulated.
- **Verify as the user.** Configuration is tested by signing in as a real employee account, not only from the admin portal.
- **Fictional data only.** All employees are fictional. Tenant IDs, passwords, Temporary Access Pass values, personal email addresses and phone numbers are never published.
- **Every lab follows one structure:** Overview, Business scenario, Objectives, Tools, Workflow and findings, Expected outcome, Security considerations, Troubleshooting (with a ticket record), What I learned.

## Environment at a glance
| Item | Detail |
|---|---|
| Platform | Microsoft 365 E5 trial tenant (Microsoft Entra ID, Exchange Online, Teams, SharePoint, OneDrive; Intune, Defender and Purview in later labs) |
| Tenant domain | `<tenant>.onmicrosoft.com` (default domain, no custom domain) |
| Fictional company | Southern Cross Solutions, Melbourne |
| Staff | 20 employees across 7 departments (plus one leaver used for the offboarding lab) |
| Licensing | Microsoft 365 E5 assigned through the dynamic group `SG-SCS-Dyn-AllStaff` |
| Administrators | 2 named Global Administrators, 2 emergency access accounts, 1 Helpdesk Administrator |
| Trial expiry | 14 January 2027 (evidence for E5-dependent features is captured before expiry) |
| Naming prefix | `SCS` for every object created for this project |
| Status | Labs 01–07 complete, Lab 08 in progress (as of 17 Dec 2026) |

## Documents in this folder
| File | What it contains |
|---|---|
| [company-profile.md](company-profile.md) | The fictional company, departments, reporting lines and the people used in lab scenarios |
| [user-roster.md](user-roster.md) | Every account created for the project, with department, title and manager |
| [scs-users.csv](scs-users.csv) | The CSV used to bulk-create the 20 staff with Microsoft Graph PowerShell |
| [group-inventory.md](group-inventory.md) | All `SG-SCS` groups, dynamic membership rules and member counts |
| [naming-convention.md](naming-convention.md) | Naming and attribute rules for users, groups, policies and devices |
| [licence-plan.md](licence-plan.md) | Licence capacity, group-based licensing design and observed behaviour |
| [security-baseline.md](security-baseline.md) | Security posture found in Lab 01, controls added since, and open risks |
| [architecture.md](architecture.md) | Diagrams of identity lifecycle, groups, licensing and access |

## Lab index
| Lab | Title | Status | Folder |
|---|---|---|---|
| 01 | Tenant assessment (read-only baseline) | Done | `01-Foundation/Lab01-Tenant-Assessment` |
| 02 | Administrative roles and emergency access | Done | `01-Foundation/Lab02-Admin-Roles` |
| 03 | Users and groups (bulk creation, dynamic groups) | Done | `01-Foundation/Lab03-Users-and-Groups` |
| 04 | Licensing (group-based) | Done | `01-Foundation/Lab04-Licensing` |
| 05 | Onboarding with Temporary Access Pass | Done | `02-User-Lifecycle/Lab05-User-Onboarding` |
| 06 | Password reset, account unlock and SSPR | Done | `02-User-Lifecycle/Lab06-Password-Reset` |
| 07 | Offboarding (mailbox and OneDrive handover) | Done | `02-User-Lifecycle/Lab07-User-Offboarding` |
| 08 | MFA and Conditional Access (report-only, then pilot) | In progress | `03-Identity-Security/Lab08-MFA-Conditional-Access` |
| 09 | Location policy and legacy-authentication block | Planned | `03-Identity-Security` |
| 10 | Identity Protection and risky sign-in investigation | Planned | `03-Identity-Security` |
| 11–14 | Intune: enrolment, compliance, configuration, apps, device-based access | Planned | `04-Intune` |
| 15–16 | Defender phishing investigation; Purview audit, retention and DLP | Planned | `05-Defender-Purview` |
| 17–19 | Exchange mail flow, Teams and SharePoint permissions, OneDrive | Planned | `06-Exchange-Teams-SharePoint` |
| 20 | PowerShell and Graph reporting, bulk management | Planned | `07-PowerShell-Automation` |
| 21–22 | End-to-end incident scenarios | Planned | `08-Incident-Scenarios` |

*Update the status column as each lab is committed.*
