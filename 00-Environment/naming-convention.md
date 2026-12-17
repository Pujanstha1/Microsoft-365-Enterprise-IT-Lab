# Naming Convention

A consistent convention keeps project objects separate from the tenant's earlier lab objects and makes policies, groups and logs searchable.

## Prefix
`SCS` = **S**outhern **C**ross **S**olutions. Every object created for this project carries it, except staff accounts, which are identified by their company name attribute.

## Users
| Item | Rule | Example |
|---|---|---|
| User principal name | `firstname.lastname@<tenant>.onmicrosoft.com` | `priya.nair@…` |
| Mail nickname | `firstname.lastname` | `priya.nair` |
| Display name | `Firstname Lastname` | Priya Nair |
| Emergency accounts | `scs-emergency01`, `scs-emergency02`, display name `SCS Emergency Access 0X` | – |
| Temporary test users | `labtestN`, display name `LABTEST User N`, always deleted afterwards | – |

## Required user attributes
Dynamic groups and licensing depend on these, so they must be exact.
| Attribute | Rule |
|---|---|
| Department | One of: `IT`, `HR`, `Finance`, `Sales`, `Marketing`, `Operations`, `Customer Support` (exact spelling and case) |
| Company name | `Southern Cross Solutions` for current staff, `Former Employee` for leavers |
| Job title | As per [user-roster.md](user-roster.md). Managers contain the word `Manager` |
| Usage location | `AU` (required before a licence can be assigned) |
| Manager | Set for every non-manager. Needed for OneDrive handover on offboarding |

## Groups
| Type | Pattern | Example |
|---|---|---|
| Assigned department group | `SG-SCS-<Department>` | `SG-SCS-Finance` |
| Dynamic group | `SG-SCS-Dyn-<Purpose>` | `SG-SCS-Dyn-AllStaff` |
| Special-purpose group | `SG-SCS-<Purpose>` | `SG-SCS-Emergency-Access` |
| Pilot group for a policy | `SG-SCS-CA-Pilot-<Policy>` | `SG-SCS-CA-Pilot-MFA` (planned) |

## Planned conventions for later labs
| Object | Pattern |
|---|---|
| Conditional Access policy | `CA-SCS-<Number>-<Description>` |
| Intune policy | `INT-SCS-<Platform>-<Description>` |
| Lab devices | `SCS-WIN-001` |
| Shared mailboxes | `<function>@<tenant>.onmicrosoft.com` |

## Lab document naming
- Lab folders: `LabNN-Short-Title`, each with a `README.md` and a `screenshots/` folder.
- Screenshots: descriptive, numbered filenames (for example `03-dynamic-rule-validated.png`).
- Support tickets are numbered `#SCS-NNN` and recorded in the README of the lab where they were worked.
