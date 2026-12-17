# Licence Plan

## Subscription
| Item | Detail |
|---|---|
| Subscription | Microsoft 365 E5 (trial) |
| Total licences | 25 |
| Trial expiry | 14 January 2027 |
| Recurring billing | Off |
| Verified service plans (Lab 01) | Microsoft Entra ID P2, Intune, Microsoft Defender (endpoint and email), Advanced Auditing, Exchange Online, all with provisioning status `Success`. One legacy plan, `INTUNE_O365`, showed `PendingActivation` and is not used |

The service plans were checked in the tenant before any lab depended on them. A licence being active does not guarantee that each plan inside it is provisioned.

## Design: group-based licensing
Microsoft 365 E5 (all service plans on) is assigned to the **dynamic group `SG-SCS-Dyn-AllStaff`**, not to individual users.

- A user whose **Company name** is `Southern Cross Solutions` joins the group automatically and receives the licence.
- A leaver's licence is released by changing the Company name to `Former Employee` (dynamic membership cannot be edited by hand).
- Users must have a **Usage location** set (AU) before a licence can be assigned, because Microsoft services are not available in every country.

## Capacity
| Stage | Consumed | Free |
|---|---|---|
| Before licensing the staff (one admin account licensed) | 1 | 24 |
| After assigning E5 to `SG-SCS-Dyn-AllStaff` (20 staff) | 21* | 4* |
| After onboarding Lucy Harper (Lab 05) | 22* | 3* |
| After offboarding Lucy Harper (Lab 07) | 21 | 4 |

* Figures marked with an asterisk are the expected values and were not recorded at the time. Confirm them against your own notes (Billing > Licenses) before publishing, or delete the rows.

## Observed behaviour
| Scenario | What happened |
|---|---|
| Pool exhausted (Lab 04 test) | Five temporary users were added to the all-staff group. The group saved without error, but members beyond the available seats received a `CountViolation` error and no mailbox. Resolved by deleting the test accounts |
| Leaver's mailbox (Lab 07) | The mailbox was converted to a shared mailbox **before** the licence was removed. The manager kept access after the licence was released |

## Operating rules
1. Check free licences before onboarding more than a few people.
2. Convert a leaver's mailbox to shared before releasing the licence.
3. Reclaim licences from leavers and unused accounts before buying more.
4. Licence errors occur per user, not per group, so check the user's licence state when someone reports no access.

## Trial expiry
Several features used in later labs depend on E5. Evidence is captured before 14 January 2027, and any feature that stops working after expiry will be documented here with what was observed.
