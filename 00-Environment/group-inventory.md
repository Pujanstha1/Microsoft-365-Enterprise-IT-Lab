# Group Inventory

All groups created for this project use the `SG-SCS` prefix. 26 groups existed before the project and were left untouched (15 security, 11 Microsoft 365).

## Assigned security groups
Membership is maintained by an administrator. In Lab 03 these were populated from each user's Department attribute.

| Group | Purpose | Members |
|---|---|---|
| `SG-SCS-IT` | IT department | 3 |
| `SG-SCS-HR` | HR department | 2 |
| `SG-SCS-Finance` | Finance department | 3 (Lucy Harper removed in Lab 07) |
| `SG-SCS-Sales` | Sales department | 4 |
| `SG-SCS-Marketing` | Marketing department | 2 |
| `SG-SCS-Operations` | Operations department | 3 |
| `SG-SCS-CustomerSupport` | Customer Support department | 3 |
| `SG-SCS-Emergency-Access` | Emergency accounts. Used to target the passkey policy and, in Lab 08, to exclude them from Conditional Access | 2 |

## Dynamic security groups
Membership is calculated from user attributes by Microsoft Entra ID (a Premium feature, included in E5). Each rule includes a `companyName` condition so that users from the earlier lab build are never captured.

| Group | Rule | Members |
|---|---|---|
| `SG-SCS-Dyn-AllStaff` | `(user.companyName -eq "Southern Cross Solutions")` | 20 |
| `SG-SCS-Dyn-Finance` | `(user.department -eq "Finance") and (user.companyName -eq "Southern Cross Solutions")` | 3 |
| `SG-SCS-Dyn-Managers` | `(user.jobTitle -contains "Manager") and (user.companyName -eq "Southern Cross Solutions")` | 6 |

`SG-SCS-Dyn-AllStaff` carries the Microsoft 365 E5 licence and is the target of the Temporary Access Pass and self-service password reset policies.

## Planned groups
| Group | Planned use |
|---|---|
| `SG-SCS-CA-Pilot-MFA` | Pilot group for the first Conditional Access MFA policy (Lab 08) |

## Behaviour notes
- A dynamic group cannot be edited by hand: to remove Lucy Harper from `SG-SCS-Dyn-AllStaff` her **Company name** was changed to `Former Employee`.
- An attribute typo (`Finanace`) silently removed a user from `SG-SCS-Dyn-Finance` (ticket #SCS-003, Lab 03).
- Assigned groups need a manual change when someone moves or leaves, which is why onboarding and offboarding follow a checklist.
