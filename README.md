# Southern Cross Solutions: Microsoft 365 Administration Capstone
![Southern Cross Solutions](./screenshots/company-banner.png)
This repository holds my hands-on Microsoft 365 administration labs for **Southern Cross Solutions**, a fictional 20-person Australian company. I act as its Level 1/2 IT Support Engineer and Microsoft 365 administrator, working through **22 labs** grouped into **9 phases**.

## Licence and services

These labs use a **Microsoft 365 E5 (without Audio Conferencing)** licence.

| Service | Used for |
|---|---|
| Microsoft 365 admin center | Users, licences and tenant settings |
| Microsoft Entra ID | Identities, groups, roles, MFA, Conditional Access and Identity Protection |
| Microsoft Intune | Device enrolment, compliance, configuration and app deployment |
| Microsoft Defender | Phishing investigation and anti-phishing policy |
| Microsoft Purview | Audit logs, retention and data loss prevention (DLP) |
| Exchange Online | Shared mailboxes, distribution lists and message trace |
| Microsoft Teams | Teams membership and permissions |
| SharePoint and OneDrive | Permissions, sharing and file recovery |
| PowerShell and Microsoft Graph | Automation, reporting and bulk management |

## The company

| Department | Staff |
|---|---|
| IT | 3 |
| HR | 2 |
| Finance | 3 |
| Sales | 4 |
| Marketing | 2 |
| Operations | 3 |
| Customer Support | 3 |
| **Total** | **20** |

## Lab plan

| Phase | Labs |
|---|---|
| 1. Foundation | 1. Tenant assessment<br>2. Admin roles, RBAC and emergency access<br>3. Create 20 users, groups and dynamic groups<br>4. Group-based licensing |
| 2. User lifecycle | 5. Onboarding with Temporary Access Pass<br>6. Password reset, unlock and SSPR<br>7. Offboarding (preserve mailbox and OneDrive) |
| 3. Identity security | 8. MFA and Conditional Access (report-only, then enforced)<br>9. Location policy and legacy authentication block<br>10. Identity Protection and risky sign-in investigation |
| 4. Intune | 11. Intune setup and device enrolment<br>12. Compliance policy and configuration profile<br>13. App deployment<br>14. Device-based Conditional Access and non-compliance troubleshooting |
| 5. Defender and Purview | 15. Phishing investigation and anti-phishing policy<br>16. Audit log, retention and DLP |
| 6. Exchange, Teams and SharePoint | 17. Shared mailbox, distribution lists and message trace<br>18. Teams and SharePoint permissions<br>19. OneDrive sharing and recovery |
| 7. PowerShell and Graph | 20. Reporting and bulk CSV user management |
| 8. Incident scenarios | 21. Compromised account, end to end<br>22. "Cannot sign in" and "device non-compliant" tickets |
| 9. Polish and buffer | Final READMEs, repository front page, interview rehearsal and evidence capture |

## Folder structure

Each phase has its own folder, with one folder per lab inside it.

```text
.
├── README.md
├── 01-Foundation/
│   ├── Lab01-Tenant-Assessment/
│   ├── Lab02-Admin-Roles-and-Emergency-Access/
│   ├── Lab03-Users-and-Groups/
│   └── Lab04-Group-Based-Licensing/
├── 02-User-Lifecycle/
│   ├── Lab05-Onboarding-Temporary-Access-Pass/
│   ├── Lab06-Password-Reset-Unlock-SSPR/
│   └── Lab07-Offboarding/
├── 03-Identity-Security/
│   ├── Lab08-MFA-and-Conditional-Access/
│   ├── Lab09-Location-Policy-and-Legacy-Auth/
│   └── Lab10-Identity-Protection/
├── 04-Intune/
│   ├── Lab11-Setup-and-Enrolment/
│   ├── Lab12-Compliance-and-Configuration/
│   ├── Lab13-App-Deployment/
│   └── Lab14-Device-Based-Conditional-Access/
├── 05-Defender-and-Purview/
│   ├── Lab15-Phishing-Investigation/
│   └── Lab16-Audit-Retention-DLP/
├── 06-Exchange-Teams-SharePoint/
│   ├── Lab17-Shared-Mailbox-and-Message-Trace/
│   ├── Lab18-Teams-and-SharePoint-Permissions/
│   └── Lab19-OneDrive-Sharing-and-Recovery/
├── 07-PowerShell-and-Graph/
│   └── Lab20-Reporting-and-Bulk-Management/
├── 08-Incident-Scenarios/
│   ├── Lab21-Compromised-Account/
│   └── Lab22-Sign-In-and-Compliance-Tickets/
└── 09-Polish-and-Buffer/
```

## How each lab works

1. **Concept:** what the feature is and why it matters.
2. **Scenario:** a realistic business request.
3. **Tasks:** completed one at a time, using both the GUI and PowerShell.
4. **Verification:** tested as an employee account.
5. **Troubleshooting ticket:** investigated first, before the answer.
6. **Write-up:** a README in the lab folder.

Anything simulated is labelled as simulated.

## Conventions

- **Naming:** `SCS` prefix throughout, for example `SG-SCS-Finance` and `M365-SCS-Sales`.
- **Domain:** the tenant's default `onmicrosoft.com` domain.
- **Language:** Australian English.
- **Secrets:** passwords and other credentials are never committed.
