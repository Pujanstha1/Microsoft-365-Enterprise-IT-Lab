# Lab 09: Location-Based Access and Legacy Authentication Block

**Company:** Southern Cross Solutions (fictional)
**Tenant:** Pujans Directory
**Date:** 18 December 2026
**Role:** Junior IT Support Engineer

---

## Overview

Lab 08 put an MFA requirement on a pilot group. Lab 09 adds two more Conditional Access (CA) guards that reduce exposure to password attacks:

1. **A location policy** that turns away sign-ins from outside Australia.
2. **A legacy-authentication block** that closes old protocols (POP, IMAP, basic SMTP, old ActiveSync clients) which only use a username and password and can never be asked for MFA.

Both policies were built in **report-only** mode and tested with the **What If** tool. A real overseas sign-in cannot be generated without a VPN, so every test in Task 9.4 and 9.5 is **simulated**, and is labelled that way throughout.

## Business scenario

All Southern Cross Solutions staff work in Australia. The IT manager wants sign-ins from overseas stopped and legacy protocols blocked, without locking out anyone who legitimately works here. Staff do occasionally travel, so there must also be a controlled exception process.

## Objectives

- Create a named location based on country
- Build a default-deny location policy and a legacy-authentication block, both in report-only
- Test both with What If, and label the results as simulated
- Handle a travelling employee with a temporary exception process (ticket #SCS-010)

## Tools

- Microsoft Entra admin center (Conditional Access, Named locations, What If, Groups)
- Microsoft Graph PowerShell (read-only scope `Policy.Read.All`)

## Lab at a glance

| Task | Goal | Key result |
|---|---|---|
| 9.1 | Named location for Australia | `SCS-Australia`, country `AU` only |
| 9.2 | Location policy, report-only | `CA-SCS-Block-Non-Australia`: Block, all locations except `SCS-Australia` |
| 9.3 | Legacy-auth block, report-only | `CA-SCS-Block-Legacy-Auth`: Block, ActiveSync and Other clients |
| 9.4 | Test with What If (simulated) | Policies appear in tests B and C, none in test D |
| 9.5 | Travelling employee, #SCS-010 | Exception group excludes Hannah; removal restores the block |

---

## Task 9.1: Create the named location for Australia

### Concept

A **named location** is a reusable label that CA policies point to: a list of countries or IP ranges. Entra works out a user's country from their **IP address**. That is useful but imperfect: VPNs hide the real location, and some mobile carriers and home networks are geolocated to the wrong place. A country rule is therefore a **risk signal** that reduces exposure, not proof of where a person is.

### Scenario

The IT manager says: "All our staff work in Australia. I don't want sign-ins from overseas, but don't lock out people who are legitimately here."

### Steps

1. Entra admin center → **Entra ID → Conditional Access → Named locations**.
2. Select **Countries location**.
3. **Name:** `SCS-Australia`.
4. **Country lookup method:** Determine location by IP address (IPv4 and IPv6).
5. Search for and tick **Australia**.
6. Leave **Include unknown countries/regions** **unticked**. Traffic the system cannot place is exactly the kind we want to examine, not wave through.
7. Select **Create**.
8. Verify (read-only):

```powershell
Connect-MgGraph -Scopes "Policy.Read.All"
Get-MgIdentityConditionalAccessNamedLocation |
    Select-Object DisplayName, @{n='Countries';e={$_.AdditionalProperties.countriesAndRegions -join ','}}
```

### Expected result

A named location `SCS-Australia` with `AU` as its only country.

### What I observed

The Conditional Access overview was the starting point. The Policy Snapshot showed **1 Enabled, 0 Report-only, 0 Off**, which is the Lab 08 MFA pilot policy, so neither new policy existed yet.

![Conditional Access overview, Named locations](screenshots/9.1-ca-overview-named-locations.png)

The New location (Countries) pane shows name `SCS-Australia`, lookup by IP address, **Include unknown countries/regions unticked** and Australia ticked. The list behind it shows **0 named locations found**, so this was the first one.

![New location (Countries)](screenshots/9.1-new-location-countries.png)

Graph returned one row: `SCS-Australia`, Countries `AU`.

![Graph named location](screenshots/9.1-graph-named-location.png)

### Knowledge check

**Why shouldn't a country block be our only protection?**
<br>Country is worked out from the IP address, so a VPN or a mis-geolocated network can defeat it. It complements MFA and does not replace it.

---

## Task 9.2: Build the location policy in report-only mode

### Concept

The policy says: *for staff, if they sign in from anywhere except Australia, block.* It is written the safe way round: target **all locations** and **exclude** `SCS-Australia`. A new or unknown country is then blocked by default, and nobody has to maintain a list of bad countries. Because it is report-only, it records what it would have blocked and blocks nothing.

### Scenario

The manager says: "Draft a rule that keeps overseas sign-ins out, and show me what it would have caught before it's live."

### Steps

1. **Entra ID → Conditional Access → Policies → New policy**.
2. **Name:** `CA-SCS-Block-Non-Australia`.
3. **Users:** include group `SG-SCS-Dyn-AllStaff`; exclude group `SG-SCS-Emergency-Access`.
4. **Target resources:** All resources.
5. **Conditions → Locations → Configure: Yes**. Include **Any network or location**; exclude **Selected locations: `SCS-Australia`**.
6. **Grant:** Block access → Select.
7. **Enable policy:** **Report-only** → Create.
8. Verify (read-only):

```powershell
Get-MgIdentityConditionalAccessPolicy | Where-Object DisplayName -like "CA-SCS-Block-Non*" |
Select-Object DisplayName, State,
  @{n='Grant';e={$_.GrantControls.BuiltInControls -join ','}},
  @{n='LocInclude';e={$_.Conditions.Locations.IncludeLocations -join ','}},
  @{n='LocExcludeCount';e={$_.Conditions.Locations.ExcludeLocations.Count}}
```

My own admin accounts are not in `SG-SCS-Dyn-AllStaff` and the emergency group is excluded, so even if this policy were switched On by mistake I could not be locked out.

### Expected result

`State: enabledForReportingButNotEnforced`, `Grant: block`, `LocInclude: All`, `LocExcludeCount: 1`.

### What I observed

The policy builder shows include group `SG-SCS-Dyn-AllStaff`, exclude group `SG-SCS-Emergency-Access`, All resources, **Any network or location and 1 excluded**, Grant **Block access**, and **Report-only** selected. (The red annotations are my own.)

![Policy creation, report-only](screenshots/9.2-create-policy-report-only.png)

Graph returned exactly the expected values.

![Graph policy state](screenshots/9.2-graph-policy-state.png)

### Knowledge check

**Why block "all locations except Australia" instead of listing countries to block?**
<br>A blocklist is never complete and always lags behind. Default-deny blocks any country not explicitly allowed, including ones nobody thought of.

---

## Task 9.3: Build the legacy-authentication block in report-only mode

### Concept

**Legacy authentication** covers older protocols and clients such as POP, IMAP, basic SMTP and old Outlook or ActiveSync clients. They send only a username and password, so they **cannot be asked for MFA**. That makes them a favourite for password spray: if the password is guessed, the attacker is in and the MFA policy never runs. As far as I know Exchange Online has already switched off basic authentication for most protocols, but a CA block is still the standard belt-and-braces baseline and also covers anything that is still enabled.

### Scenario

The manager says: "Make sure no one can get into mailboxes with just a password, using old protocols."

### Steps

1. **Conditional Access → Policies → New policy**.
2. **Name:** `CA-SCS-Block-Legacy-Auth`.
3. **Users:** include **All users**; exclude group `SG-SCS-Emergency-Access`.
4. **Target resources:** All resources.
5. **Conditions → Client apps → Configure: Yes**. Untick **Browser** and **Mobile apps and desktop clients**. Tick **Exchange ActiveSync clients** and **Other clients**.
6. **Grant:** Block access.
7. **Enable policy:** **Report-only** → Create.
8. Verify (read-only):

```powershell
Get-MgIdentityConditionalAccessPolicy | Where-Object DisplayName -eq "CA-SCS-Block-Legacy-Auth" |
Select-Object DisplayName, State,
  @{n='Grant';e={$_.GrantControls.BuiltInControls -join ','}},
  @{n='ClientApps';e={$_.Conditions.ClientAppTypes -join ','}}
```

Including **All users** is safe because the policy only matches legacy protocols. A normal browser or Outlook sign-in is not covered, so it cannot lock anyone out.

### Expected result

`State: enabledForReportingButNotEnforced`, `Grant: block`, `ClientApps: exchangeActiveSync,other` and nothing else.

### What I observed

The policy shows **All users included and specific users excluded**, All resources, Client apps **2 included**, Grant **Block access**, Report-only. The Client apps pane has Browser and Mobile apps and desktop clients unticked, and Exchange ActiveSync clients and Other clients ticked.

![Legacy auth policy configuration](screenshots/9.3-legacy-auth-policy-config.png)

Graph confirmed `enabledForReportingButNotEnforced`, `block`, `exchangeActiveSync,other`.

![Graph legacy policy state](screenshots/9.3-graph-legacy-policy-state.png)

### Knowledge check

**Why can't MFA protect a legacy-authentication sign-in?**
These protocols have no way to show an interactive second-factor prompt. They accept a username and password and nothing else, so the only safe option is to block the protocol.

---

## Task 9.4: Test both policies with What If (simulated)

### Concept

I cannot sign in from overseas without a VPN, so **What If** simulates it. It evaluates the policies against a made-up sign-in (who, which app, which country, which client) and lists which would match and what they would do, including report-only ones. It is a **prediction, not a recording of a real sign-in**, so every result in this task is **simulated**.

### Scenario

The manager asks: "Prove the new rules do what we say before we turn anything on."

### Steps

1. **Conditional Access → Policies → What If**.
2. For each test, set **Target resources** to Office 365 (or All resources), fill in the user, country and client app below, run **What If**, and read the **Policies that will apply** tab.

| Test | User | Country | Client app | Expectation |
|---|---|---|---|---|
| A | Tom Nguyen | Australia | Browser | Location policy does not apply; MFA pilot applies (Tom is still in the pilot) |
| B | Tom Nguyen | United States | Browser | `CA-SCS-Block-Non-Australia` applies (Block, report-only) |
| C | Tom Nguyen | Australia | Exchange ActiveSync | `CA-SCS-Block-Legacy-Auth` applies (Block, report-only) |
| D | SCS Emergency Access 01 | United States | Exchange ActiveSync | No policy applies |

### Expected result

Policies appear in tests B and C, none in D, and the location policy stays quiet in test A.

### What I observed (all simulated)

**Test A (Tom, Australia, browser):** 1 policy found, `CA-SCS-Require-MFA-Pilot`, Require multifactor authentication, **On**. The location policy is absent, because Australia is excluded.

![What If test A](screenshots/9.4-what-if-test-a-tom-australia-browser.png)

**Test B (Tom, United States, browser):** 2 policies found: `CA-SCS-Require-MFA-Pilot` (On) and `CA-SCS-Block-Non-Australia` (**Block access, Report-only**).

![What If test B](screenshots/9.4-what-if-test-b-tom-us-browser.png)

**Test C (Tom, Australia, Exchange ActiveSync):** 2 policies found: `CA-SCS-Require-MFA-Pilot` (On) and `CA-SCS-Block-Legacy-Auth` (**Block access, Report-only**).

![What If test C](screenshots/9.4-what-if-test-c-tom-activesync.png)

**Test D (Emergency Access 01, United States, ActiveSync):** **0 policies found, "No policies"**. This confirms the emergency exclusion works for both new policies.

![What If test D](screenshots/9.4-what-if-test-d-emergency-us-activesync.png)

> **Note:** the What If screenshots are cropped to the results table, so the user, country and client app inputs are not visible. The inputs above are the ones I planned for each test, and each result is consistent with them.

### Knowledge check

**Why isn't a What If result the same as a real sign-in log entry?**
What If applies policy logic to hypothetical inputs. It cannot see IP-geolocation accuracy, device or session state, or whether the user could actually complete a prompt. Only the sign-in log (Report-only tab) shows what really happened.

---

## Task 9.5: Handle a travelling employee (ticket #SCS-010)

### Concept

Every location policy needs an exception process. Without one, it turns into either a flood of tickets or a quiet decision to switch the rule off. The safe pattern is a **temporary exception group**: add the traveller for the trip, record an end date, and remove them afterwards.

### Scenario

Ticket #SCS-010: *Hannah Cooper (Sales Manager) is flying to Singapore for a client conference next week and needs email and Teams while she is there.*

### Steps

1. **Show the problem.** What If for Hannah Cooper, country Singapore, client app Browser, Office 365. Note whether `CA-SCS-Block-Non-Australia` appears.
2. **Create the exception group.** Entra ID → Groups → New group: Security, name `SG-SCS-CA-Travel-Exceptions`, Assigned, description *Temporary exceptions to the location policy. Review weekly.*, member Hannah Cooper.
3. **Exclude the group.** Open `CA-SCS-Block-Non-Australia` → Users → Exclude → Groups: add `SG-SCS-CA-Travel-Exceptions` next to the emergency group. Save. The policy stays in Report-only.
4. **Prove the fix.** Re-run the same What If; the block should no longer appear.
5. **Write the end date down:** remove Hannah from the group on her return date.
6. **Close it out as if the trip is over.** Remove Hannah from the group and re-run What If to confirm the block would apply again. Leave the group in place for future trips.

### Expected result

The block applies before the exception, disappears with it, and returns when Hannah is removed.

### What I observed (simulated)

The exception group was created as a Security group, name `SG-SCS-CA-Travel-Exceptions`, the temporary-exception description, Assigned membership, **1 member selected**.

![New travel exceptions group](screenshots/9.5-new-travel-exceptions-group.png)

The policy `CA-SCS-Block-Non-Australia` now excludes **2 groups**: `SG-SCS-CA-Travel-Exceptions` and `SG-SCS-Emergency-Access`. It is still **Report-only**.

![Policy excludes travel group](screenshots/9.5-policy-exclude-travel-group.png)

With the exception in place, What If for Hannah in Singapore shows **0 policies found, "No policies"**.

![What If with exception, no policies](screenshots/9.5-what-if-hannah-exception-no-policies.png)

The **Policies that will not apply** tab explains why. `CA-SCS-Require-MFA-Pilot` and `CA-SCS-Block-Non-Australia` do not apply because of **Users and groups** (Hannah is not in the pilot, and she is now excluded from the location policy), and `CA-SCS-Block-Legacy-Auth` does not apply because of **Client app** (she is using a browser).

![What If with exception, policies not applying](screenshots/9.5-what-if-hannah-policies-not-applying.png)

After removing Hannah from the group (the "trip is over" test), What If shows **1 policy found: `CA-SCS-Block-Non-Australia`, Block access, Report-only**. The block applies again.

![What If after removal](screenshots/9.5-what-if-hannah-after-removal.png)

> **Not captured:** a screenshot of the first What If (before the exception) and of the group membership after removal. The "block applies" result before the exception is the same as the after-removal result above.

### Ticket #SCS-010

| Field | Entry |
|---|---|
| Incident | Sales Manager Hannah Cooper is travelling to Singapore and needs email and Teams |
| Investigation | What If for Hannah in Singapore showed `CA-SCS-Block-Non-Australia` (Block, report-only) would apply |
| Root cause | A Singapore sign-in matches "all locations except Australia", so the trip would be blocked once the policy is enforced. The policy is currently report-only, so this was found proactively |
| Resolution | Created `SG-SCS-CA-Travel-Exceptions`, added Hannah, excluded the group in the policy. Removal date: 15 Jan *(confirm this date; it is not in the lab instructions)* |
| Verification | What If with the exception showed no policy applying. After removing Hannah, the block applied again |
| Status | Resolved |

### Knowledge check

**Why use a time-limited group instead of just excluding Hannah permanently?**
A permanent exception becomes a permanent hole. A group with a written end date, a description that says it is temporary and a weekly review keeps exceptions visible and short-lived.

---

## Expected outcome

Two documented policies ready to enforce, a tested exception process, and no user impacted, because both policies are report-only.

## Results summary

- `SCS-Australia` created (`AU` only, unknown countries excluded)
- `CA-SCS-Block-Non-Australia` and `CA-SCS-Block-Legacy-Auth` both verified as `enabledForReportingButNotEnforced` with Grant `block`
- What If (simulated): the right policies appeared in tests B and C, none for the emergency account in test D
- Ticket #SCS-010 resolved with a temporary exception group, with the block shown to return on removal

## Security considerations

- **Neither policy is enforced yet.** I did not review real sign-ins in the Report-only tab in this lab. They should be reviewed for several days before either policy is switched On.
- A permanent exception becomes a permanent hole. Controls: a written end date, a group description saying it is temporary, regular review, and ideally an access review (Entra ID P2).
- Emergency accounts are excluded so a faulty policy cannot lock out the last way into the tenant (What If test D).
- Country blocking can be bypassed with a local VPN exit, so it complements MFA rather than replacing it.
- Screenshots show the admin account name and tenant name in the page header. Redact them before publishing.

## Troubleshooting

| Symptom | Check |
|---|---|
| Traveller would be blocked | Run What If with their destination country; add to the temporary exception group |
| What If result looks wrong | Check the Country and Client apps fields are filled in |
| Unsure why a policy is not applying | Open **Policies that will not apply**; it gives the reason (Users and groups, Client app, and so on) |
| Policy causing problems once enforced | Set it back to Report-only or Off from an admin or emergency account |

## What I learned

- Default-deny policy design with an exclusion, not a blocklist
- Why legacy authentication is a risk that MFA cannot cover
- How What If simulates results, and what it cannot see
- A repeatable process for temporary exceptions
