# Lab 10: Identity Protection and Risky Sign-ins

**Company:** Southern Cross Solutions (fictional)
**Tenant:** Pujans Directory
**Date:** 18 December 2026
**Role:** Junior IT Support Engineer

---

## Overview

Microsoft Entra ID Protection scores risk on user sign-ins and accounts, and Conditional Access (CA) can act on that risk automatically. This lab:

1. reviews the baseline risk picture,
2. builds two risk-based CA policies in **report-only** mode,
3. triggers a **real** detection with Tor Browser, and
4. investigates it as an analyst (ticket #SCS-011) through to a verdict.

It depends on **Entra ID P2** (part of the E5 trial)

## Business scenario

The IT manager wants the tenant to react automatically if an account looks compromised, and wants to know how an analyst would investigate an alert before it happens for real.

## Objectives

- Understand sign-in risk versus user risk
- Build risk-based Conditional Access policies safely (report-only)
- Trigger and investigate a real detection
- Reach and document a verdict

## Tools

- Microsoft Entra ID Protection 
- Conditional Access 
- Sign-in logs 
- Tor Browser (test only) 
- Microsoft Graph PowerShell

## Lab at a glance

| Task | Goal | Key result |
|---|---|---|
| 10.1 | Review Identity Protection (read-only) | Baseline: no risky users, no detections |
| 10.2 | Risk-based CA policies, report-only | `CA-SCS-SignInRisk-MFA` and `CA-SCS-UserRisk-PasswordChange` verified via Graph |
| 10.3 | Trigger a real detection | 8 `anonymizedIPAddress` detections for Tom in about 90 seconds |
| 10.4 | Investigate like an analyst | Verdict: benign true positive |
| 10.5 | Remediate and document (#SCS-011) | No action needed; risk Remediated by MFA |

---

## Task 10.1: Review Identity Protection (read-only)

### Concept

Identity Protection scores risk on two separate axes:

| | **Sign-in risk** | **User risk** |
|---|---|---|
| Question | Is *this login attempt* suspicious? | Is *this account* probably compromised? |
| Examples | Anonymous network (Tor), impossible travel, unfamiliar properties | Leaked credentials, repeated risky sign-ins |
| Typical response | Ask for MFA | Force a secure password change, or block |
| Scope | One sign-in | The account, until remediated |

Risk levels are **Low, Medium and High**. Detections are either **real-time** (minutes) or **offline** (can take hours), so tests need patience. Before this lab the tenant had P2 but no risk-based policies, so detections would be recorded and nothing would act on them.

### Scenario

You have just taken over security monitoring. The manager asks: "What does our risk picture look like today, and how would we know if an account was under attack?"

### Steps

1. Entra admin center → **ID Protection → Dashboard**. Note the tiles.
2. Open **Risky users**, **Risky sign-ins** and **Risk detections** in turn and note how many entries each holds.
3. Change nothing.
4. Optional read-only cross-check:

```powershell
Connect-MgGraph -Scopes "IdentityRiskyUser.Read.All","IdentityRiskEvent.Read.All"
"Risky users: $((Get-MgRiskyUser -All).Count)"
"Risk detections: $((Get-MgRiskDetection -All).Count)"
```

### Expected result

Zero or very few of each. Any numbers that appear are useful baseline.

### What I observed

**Baseline: risky users 0, risk detections 0.**

The dashboard tiles all read **0** (attacks blocked, users protected, mean time to remediate high-risk users 0 hours, number of high-risk users), each with "No data available".

![ID Protection dashboard](screenshots/10.1-id-protection-dashboard.png)

Risky users: the donut shows **75 users, all at "No Risk"** (100% green), with no new risky users per day over 12/11 to 12/17.

![Risky users baseline](screenshots/10.1-risky-users-baseline.png)

Risky sign-ins (last 7 days): **No results.**

![Risky sign-ins baseline](screenshots/10.1-risky-sign-ins-baseline.png)

Risk detections (last 1 month, risk level High and Medium): **No risk events found.**

![Risk detections baseline](screenshots/10.1-risk-detections-baseline.png)

> **Notes on the baseline:**
> - The Risk detections view was filtered to High and Medium, so it does not rule out Low-risk detections.
> - The 75 in the donut is the total user count in the tenant, which is more than the 20 staff in the earlier labs. I did not investigate what the other accounts are.
> - I did not capture the PowerShell counts, so the baseline above comes from the portal views.

### Knowledge check

**A user's password is leaked on the internet. Sign-in risk or user risk, and what response?**
<br>User risk: the account itself is probably compromised. The response is a forced **secure password change** (with MFA first), or a block.

---

## Task 10.2: Build risk-based Conditional Access policies (report-only)

### Concept

Identity Protection detects risk and **Conditional Access acts on it**. Microsoft's guidance is to configure risk policies in Conditional Access rather than in the older Identity Protection policy pages, because CA gives exclusions, report-only mode and What If.

| Policy | Trigger | Response | Session |
|---|---|---|---|
| `CA-SCS-SignInRisk-MFA` | Sign-in risk **Medium or High** | Require MFA | Sign-in frequency: every time |
| `CA-SCS-UserRisk-PasswordChange` | User risk **High** | Require MFA **and** password change (AND) | Sign-in frequency: every time |

### Scenario

The manager says: "Make the system react automatically if an account looks compromised, but show me the rule first."

### Steps

**Policy 1: sign-in risk** (Conditional Access → Policies → New policy)

1. **Name:** `CA-SCS-SignInRisk-MFA`.
2. **Users:** include `SG-SCS-Dyn-AllStaff`; exclude `SG-SCS-Emergency-Access`.
3. **Target resources:** All resources.
4. **Conditions → Sign-in risk → Configure: Yes:** tick **High** and **Medium**.
5. **Grant:** Require multifactor authentication.
6. **Session → Sign-in frequency:** Every time.
7. **Enable policy:** **Report-only** → Create.

**Policy 2: user risk**

1. **Name:** `CA-SCS-UserRisk-PasswordChange`.
2. **Users:** include `SG-SCS-Dyn-AllStaff`; exclude `SG-SCS-Emergency-Access`.
3. **Target resources:** All resources.
4. **Conditions → User risk → Configure: Yes:** tick **High**.
5. **Grant:** tick **Require multifactor authentication** and **Require password change**.
6. **Session → Sign-in frequency:** Every time.
7. **Enable policy:** **Report-only** → Create.

**Verify (read-only)**

```powershell
Connect-MgGraph -Scopes "Policy.Read.All"
Get-MgIdentityConditionalAccessPolicy | Where-Object DisplayName -like "CA-SCS-*Risk*" |
Select-Object DisplayName, State,
  @{n='Grant';e={$_.GrantControls.BuiltInControls -join ','}},
  @{n='Operator';e={$_.GrantControls.Operator}},
  @{n='SignInFreq';e={$_.SessionControls.SignInFrequency.FrequencyInterval}}
```

### Expected result

Two rows, both `enabledForReportingButNotEnforced`: the sign-in policy with Grant `mfa`, the user-risk policy with Grant `mfa,passwordChange` and operator AND.

### What I observed

Sign-in risk policy: **High** and **Medium** ticked (Low and No risk unticked), Grant access with **Require multifactor authentication**, session **Sign-in frequency: Every time**, **Report-only**. (The red annotations are my own.)

![Create sign-in risk policy](screenshots/10.2-create-signin-risk-policy.png)

User risk policy: **High** only, Grant access with **Require password change**, session **Sign-in frequency: Every time**, **Report-only**. The portal also shows "Require authentication strength: Multifactor authentication" ticked but greyed out. That is the portal's own setting when password change is selected, not something I chose, and a warning confirms password change only works when the policy targets All resources.

![Create user risk policy](screenshots/10.2-create-user-risk-policy.png)

Graph confirms both policies:

| Policy | State | Grant | Operator | SignInFreq |
|---|---|---|---|---|
| `CA-SCS-SignInRisk-MFA` | enabledForReportingButNotEnforced | mfa | OR | everyTime |
| `CA-SCS-UserRisk-PasswordChange` | enabledForReportingButNotEnforced | mfa,passwordChange | AND | everyTime |

![Graph risk policy state](screenshots/10.2-graph-risk-policies-state.png)

> **Issue found and fixed (from my notes):** the first version of the user-risk policy required only a password change. That would let an attacker holding a leaked password simply set a new one, so MFA was added as the first requirement and the sign-in-frequency control was added to both policies. I have no screenshot of the first version, so only the corrected final state is shown above.

### Knowledge check

**Why is "require password change" paired with MFA?**
<br>An attacker who has the leaked password could otherwise sign in and change it. MFA makes the user prove who they are first, so only the real owner can set the new password.

---

## Task 10.3: Trigger a real risk detection

### Concept

Risk cannot be faked with a switch. The standard safe test is to sign in through **Tor Browser**: Tor exit nodes are a known anonymising network, so Entra raises an **Anonymous IP address** detection. Both risk policies are report-only, so nothing blocks the test.

### Scenario

Trigger a genuine detection now so there is something to investigate. Detections can take minutes to hours to appear.

### Safety rules

- Use only **Tom Nguyen** (MFA registered, in the pilot).
- Use Tor Browser for this one sign-in, then close it. Browse nothing else.
- **Never** use Tor with admin or emergency accounts.

### Steps

1. Download Tor Browser from the official site, `torproject.org`.
2. In Tor Browser, go to `https://myapps.microsoft.com` and sign in as Tom. Approve the MFA prompt on the phone. Continue past any security warning, since that is the point of the test.
3. Once the apps page loads, close Tor Browser completely.
4. Wait about 30 minutes, then check **ID Protection → Risk detections** and **Risky sign-ins**, or:

```powershell
Connect-MgGraph -Scopes "IdentityRiskEvent.Read.All","IdentityRiskyUser.Read.All"
Get-MgRiskDetection -All | Where-Object UserPrincipalName -like "tom*" |
Select-Object DetectedDateTime, RiskEventType, RiskLevel, IPAddress
```

5. **Monitoring and health → Sign-in logs**, open Tom's Tor sign-in and read the **Report-only** tab.

### Expected result

A detection of type `anonymizedIPAddress` for Tom. The sign-in itself succeeds because everything is report-only.

### What I observed

The official Tor Project download page (`torproject.org`) was used to get the browser.

![Tor Project download page](screenshots/10.3-torproject-download-page.png)

Tom's My Apps dashboard loaded after the sign-in, so the sign-in succeeded.

![Tom signed in to My Apps](screenshots/10.3-tom-my-apps-signed-in.png)

**Result: 8 `anonymizedIPAddress` detections for Tom** (5 high, 3 medium) between 02:07:49 and 02:09:15 UTC, about 86 seconds, from two addresses: `2001:67c:289c:4::80` and `2a04:52c0:2000:501::82`. One sign-in produces several records because each token request is evaluated separately.

![Graph risk detections for Tom](screenshots/10.3-graph-risk-detections-tom.png)

The sign-in log **Report-only** tab for the 02:09:15Z entry (log set to show UTC):

| Policy | Grant | Session | Result |
|---|---|---|---|
| `CA-SCS-Block-Non-Australia` | Block | | Report-only: **Failure** |
| `CA-SCS-SignInRisk-MFA` | Mfa | SignInFrequency | Report-only: **Success** |
| `CA-SCS-Block-Legacy-Auth` | Block | | Report-only: Not applied |
| `CA-SCS-UserRisk-PasswordChange` | MfaAndChangePassword | SignInFrequency | Report-only: Not applied |

![Sign-in log report-only tab](screenshots/10.3-sign-in-log-report-only-tab.png)

> **Clock note:** PowerShell and the sign-in log (set to UTC) show 02:09 for the same event the portal shows as **1:09 pm** in local time (AEDT, UTC+11). Always record which clock you quote.
>
> **Evidence note:** the screenshots do not show Tor Browser's own window. That the sign-in came through Tor is established by the detection type (`anonymizedIPAddress`), the Tor-exit locations and the Firefox-on-macOS client.

### Knowledge check

**If the policies were switched On, what would the sign-in-risk policy have required of Tom?**
Multifactor authentication, every time (sign-in frequency: every time). The report-only result was Success because MFA was already satisfied.

---

## Task 10.4: Investigate it like an analyst

### Concept

An analyst never just reacts to "high risk". They answer four questions: **Who** was it? **What** happened? **Is it normal** for them? **Did the attacker succeed?** Then they give a verdict: *true positive*, *benign true positive* (detection right, activity legitimate) or *false positive* (detection wrong).

### Scenario

Ticket #SCS-011: *Identity Protection flagged an anonymous-IP sign-in for Tom Nguyen overnight. Investigate and decide whether the account is compromised.*

### Steps (read-only)

1. **ID Protection → Risky sign-ins**, filter to Tom, open an entry.
2. Note on **Basic info**, **Device info** and **Risk info**: risk state, risk detail, IP address, country, client.
3. Open **Multifactor authentication info** and check whether MFA was completed.
4. Open **Risky users**, find Tom, and read his risk state and level.
5. Decide the verdict with one sentence of reasoning.

### What I observed

**Filters.** The Risky sign-ins list showed nothing at first. The default Risk state filter hides resolved items, and Tom's sign-in was already **Remediated** (MFA remediates sign-in risk), so I widened the risk-state filter and the page filled in.

**Risky sign-ins for Tom (last 24 hours): 9 entries, all Remediated.** Seven are from Alkmaar, Noord-Holland, NL (`2a04:52c0:2000:501::82`); two are from **Stockholm, Sweden** (`2001:67c:289c:4::80`).

![Risky sign-ins, all remediated](screenshots/10.4-risky-sign-ins-remediated.png)

**Basic info** for the 1:09:15 pm entry:

| Field | Value |
|---|---|
| Sign-in type | Interactive |
| User | Tom Nguyen |
| Application | My Apps |
| Resource | Microsoft Graph |
| IP address | `2a04:52c0:2000:501::82` |
| Location | Alkmaar, Noord-Holland, NL |
| Status | Success |
| Client app | Browser |

![Risky sign-in basic info](screenshots/10.4-risky-sign-in-basic-info.png)

**Device info and Risk info:**

| Field | Value |
|---|---|
| Browser / OS | Firefox 153.0 on macOS |
| Compliant / Managed | No / No |
| Detection | Anonymous IP address, **Remediated** |
| Detection timing | Real-time |
| Risk level (this detection) | **Medium** |
| Risk detail | **User passed multifactor authentication** |
| Source | Identity Protection |

![Device info and risk info](screenshots/10.4-device-info-and-risk-info.png)

**Multifactor authentication info and policy results:**

- MFA result: *MFA requirement satisfied by claim in the token*. The auth method and auth detail fields are blank.
- **Conditional Access (enforced):** `CA-SCS-Require-MFA-Pilot`, Require multifactor authentication, **Success**.
- **Report-only:** the same four results as in Task 10.3.

![MFA info and policy results](screenshots/10.4-mfa-info-and-policy-results.png)

> **How to read the MFA result:** for the entry I opened, MFA was satisfied by a claim already in the token, so the interactive phone approval belongs to an earlier token request in the same sign-in and is not shown on this entry. The risk detail ("User passed multifactor authentication") and the enforced policy's Success confirm that MFA was completed.

### Investigation summary

| Item | Finding |
|---|---|
| Who | Tom Nguyen, test user, MFA registered, in the pilot |
| Location | Alkmaar, Netherlands (Tor exit); two entries from Stockholm, Sweden |
| Client | Firefox 153.0 on macOS, unmanaged, non-compliant |
| MFA | Passed |
| Risk state | **Remediated**: *User passed multifactor authentication* |
| Enforced policy | `CA-SCS-Require-MFA-Pilot`: Success |
| Report-only | Block-Non-Australia: Failure (would block, outside Australia); SignInRisk-MFA: Success; Block-Legacy-Auth: Not applied; UserRisk-PasswordChange: Not applied (no user risk) |

> **Not captured:** Tom's entry in **Risky users** (his user risk state and level after the test) and the sign-in's **aggregate risk level**. The risk level I can show is that of the detection I opened (Medium); other detections for the same sign-in were High. See "Evidence gaps" below.

### Knowledge check

**Why is "Failure" for `CA-SCS-Block-Non-Australia` not a problem here?**
The policy is report-only, so Failure means "this would have been blocked if enforced". Tor exits are outside Australia, so the location policy would have blocked this sign-in.

---

## Task 10.5: Remediate and document (ticket #SCS-011)

### Verdict

**Benign true positive.** The detection was correct (an anonymous-IP sign-in through Tor), and the activity was legitimate: I did it myself as a test with a dedicated user. MFA was completed, the risk state is Remediated, and the user-risk policy was not triggered.

### Ticket #SCS-011

| Field | Entry |
|---|---|
| Incident | Identity Protection flagged an anonymous-IP sign-in for Tom Nguyen |
| Investigation | Detection type, IP and country, client, device state, MFA result and risk state, as in Task 10.4 |
| Verdict | Benign true positive: correct detection, legitimate (test) activity |
| Resolution | No action needed: MFA remediated the risk. 
| Verification | All 9 risky sign-ins for Tom show **Remediated**; the sign-in log shows the MFA policy as Success.  |
| Status | Resolved |



### Steps to do for a real compromise

1. Contact the user through a trusted channel (not email from the account).
2. Revoke their sessions.
3. Reset the password.
4. Remove authentication methods they do not recognise.
5. Review audit logs for new mail rules or forwarding.
6. Mark the user **Confirmed compromised** so Identity Protection raises their risk.

---

## Evidence gaps

| Missing | What it should show | How to capture |
|---|---|---|
| Tom in **Risky users** after the test | Risk state and level (expected: no active risk; Remediated items hide by default, so widen the risk-state filter) | ID Protection → Risky users → clear filters → search Tom |
| Aggregate risk level for the sign-in | The "Risk level (aggregate)" column or detail | Risky sign-ins → add the column or open the Risk info tab for each entry |
| PowerShell baseline counts | `Risky users` and `Risk detections` counts | Run the Task 10.1 script and screenshot |
| Confirm sign-in safe state | Available or greyed out for a selected row | Select a row, screenshot the toolbar |

## Expected outcome

Risk-based policies ready to enforce, and a documented investigation from detection to verdict.

## Results summary

- Baseline: no risky users and no detections before the test
- Both risk policies verified in report-only (`mfa` OR / `mfa,passwordChange` AND, every-time sign-in frequency)
- Tor test produced 8 `anonymizedIPAddress` detections (5 high, 3 medium) within about 86 seconds, from two exit addresses
- All 9 risky sign-ins were Remediated by MFA
- Verdict: benign true positive, no action needed

## Security considerations

- The Tor test used a dedicated test user, never an admin or emergency account.
- Both risk policies remain in **report-only**. The user-risk policy was **not** exercised: it showed "Not applied" because no high user risk occurred.
- Users must have MFA registered before a sign-in-risk policy can challenge them, or they are locked out of the remedy.
- Identity Protection depends on Entra ID P2, so capture all evidence before the trial ends on 14 January.
- Screenshots show Tom's username, the admin account name and the tenant name. Redact them before publishing.

## Troubleshooting

| Symptom | Check |
|---|---|
| Risky sign-ins or Risky users looks empty after a remediated sign-in | Widen the **Risk state** filter: resolved items are hidden by default, and an empty Risky users list after a remediated sign-in risk is expected |
| Detection not showing yet | Real-time detections take minutes, offline ones hours; widen the date range |
| Times do not match between PowerShell and the portal | PowerShell and the log set to UTC versus portal local time (UTC+11) |
| Different counts in detections and risky sign-ins | One sign-in produces several detections, and each token request is evaluated separately |

## What I learned

- Sign-in risk versus user risk, and the correct remediation for each
- Why a secure password change requires MFA first
- Reading detections, risk states and report-only results together
- Triaging a detection as true, benign true, or false positive
