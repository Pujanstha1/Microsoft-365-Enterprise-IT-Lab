# User Roster

All accounts below are fictional. Staff were bulk-created in Lab 03 from [scs-users.csv](scs-users.csv); Lucy Harper was created through the admin center in Lab 05. Every staff account carries these attributes: **Company name** `Southern Cross Solutions`, **Country** Australia, **Usage location** AU, and an exact **Department** spelling (dynamic groups read these values).

## Staff (20)
| # | Name | Department | Job title | Manager |
|---|---|---|---|---|
| 1 | Daniel Whitfield | IT | IT Manager | – |
| 2 | Priya Nair | IT | Service Desk Analyst | Daniel Whitfield |
| 3 | Marcus Chen | IT | Security Analyst | Daniel Whitfield |
| 4 | Sarah Mitchell | HR | HR Manager | – |
| 5 | Olivia Brandt | HR | HR Coordinator | Sarah Mitchell |
| 6 | Rohan Mehta | Finance | Finance Manager | – |
| 7 | Emily Tran | Finance | Accountant | Rohan Mehta |
| 8 | Jack Donnelly | Finance | Accounts Payable Officer | Rohan Mehta |
| 9 | Hannah Cooper | Sales | Sales Manager | – |
| 10 | Tom Nguyen | Sales | Account Executive | Hannah Cooper |
| 11 | Aisha Rahman | Sales | Account Executive | Hannah Cooper |
| 12 | Ben Kowalski | Sales | Sales Coordinator | Hannah Cooper |
| 13 | Zoe Papadopoulos | Marketing | Marketing Manager | – |
| 14 | Ethan Lowe | Marketing | Digital Marketing Specialist | Zoe Papadopoulos |
| 15 | Michael Sutherland | Operations | Operations Manager | – |
| 16 | Grace Liu | Operations | Logistics Coordinator | Michael Sutherland |
| 17 | Harrison Webb | Operations | Project Coordinator | Michael Sutherland |
| 18 | Chloe Anderson | Customer Support | Support Team Leader | – |
| 19 | Nikhil Sharma | Customer Support | Support Officer | Chloe Anderson |
| 20 | Mia Fernandez | Customer Support | Support Officer | Chloe Anderson |

Department totals: IT 3, HR 2, Finance 3, Sales 4, Marketing 2, Operations 3, Customer Support 3.

## Other accounts created for the project
| Account | Type | Notes |
|---|---|---|
| Lucy Harper | Leaver | Finance Accountant, manager Rohan Mehta. Offboarded in Lab 07: account disabled (not deleted), company name changed to `Former Employee`, mailbox converted to a shared mailbox, hidden from the address list, Full Access granted to Rohan, licence removed |
| SCS Emergency Access 01 and 02 | Emergency access (break-glass) | Cloud-only, unlicensed, permanent Global Administrator, members of `SG-SCS-Emergency-Access`. Credentials are held offline and are not published |
| `LABTEST` users (5) | Temporary | Created and deleted during the licence-exhaustion ticket in Lab 04 |

## Pre-existing directory objects
The tenant already contained 52 users (two named administrators plus 50 users from an earlier lab build) and 26 groups. These were **not modified**; everything created for this project is identifiable by the `SCS` naming convention (see [naming-convention.md](naming-convention.md)).

## Directory totals
| Point in time | Users | Groups |
|---|---|---|
| Before Lab 02 | 52 | 26 |
| After Lab 03 (20 staff, 2 emergency accounts, 11 new groups) | 74 | 37 |
| After Lab 05 (Lucy Harper created) | 75 | 37 |
