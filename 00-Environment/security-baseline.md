# Security Baseline

## Starting position (Lab 01, 16 Dec 2026, read-only assessment)
| Control | Finding |
|---|---|
| Security defaults | Disabled |
| Conditional Access policies | 0 |
| Global Administrators | 2, both permanently active, no other directory roles assigned |
| Emergency access accounts | None |
| Directory | 52 users, 0 guests, 26 groups (15 security, 11 Microsoft 365, 0 dynamic) |

**Conclusion:** nothing in the tenant enforced MFA for staff or blocked legacy authentication. This is the gap that Labs 08 and 09 address, in report-only mode first.

## Controls added so far
| Control | Detail | Lab |
|---|---|---|
| Emergency access accounts | Two cloud-only, unlicensed, permanent Global Administrators in `SG-SCS-Emergency-Access`, registered with Microsoft Authenticator | 02 |
| Passkey (FIDO2) method | Enabled and targeted only at the emergency access group, device-bound. Available but no passkey registered | 02 |
| Least-privilege roles | Service desk analyst holds Helpdesk Administrator; tested to confirm it cannot reset an admin account | 02, 06 |
| Group-based licensing | Licences follow dynamic group membership | 04 |
| Temporary Access Pass | Enabled for all staff: one-time use, 60-minute default lifetime, replaces temporary passwords for first sign-in | 05 |
| Self-service password reset | Enabled for all staff with Microsoft Authenticator; one method required (lab setting) | 06 |
| Offboarding procedure | Disable, revoke sessions, remove methods, convert mailbox, hand over data, then release licence | 07 |

## Open risks and planned work
| Risk | Why it matters | Planned action |
|---|---|---|
| No Conditional Access policies | Staff sign-ins are not protected by MFA at tenant level | Lab 08: report-only policy, pilot, then enforce |
| Legacy authentication not blocked | Older protocols bypass MFA | Lab 09 |
| No sign-in risk handling | Compromised accounts may go unnoticed | Lab 10 |
| Emergency account sign-in alerting not configured | A break-glass sign-in should always raise an alert | Add alert once logging is reviewed |
| Emergency accounts use Authenticator on a personal phone | A personal device can be lost, damaged or compromised. Production should use two hardware FIDO2 keys stored separately | Documented as a lab-only compromise (Lab 02) |
| SSPR requires only one method | Production should require two | Documented as a lab setting (Lab 06) |
| Admin role on an everyday account (Priya Nair) | Everyday accounts face email and web threats. Production would use a separate admin account or PIM-eligible role | Documented as a lab compromise (Lab 06) |
| No device management | Unmanaged devices can access company data | Labs 11–14 |
| Leaver's shared mailbox retained | Needed for handover, but should have a review date | Review and delete once the business no longer needs it |

## Notes
- Microsoft separately enforces MFA for its administrator portals. This is not a Conditional Access policy and does not protect staff access to email or Teams.
- Emergency accounts will be excluded from policies that could lock them out, but never exempted from MFA.
- Policies are tested in report-only mode and read in the sign-in logs before enforcement.
