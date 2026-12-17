# Lab 08: MFA and Conditional Access

**Company:** Southern Cross Solutions (fictional)
**Tenant:** Pujans Directory
**Date:** 17 December 2026
**Role:** Junior IT Support Engineer

---

## Overview

Multi-factor authentication (MFA) is the single most effective control against stolen passwords, but switching it on for everyone at once locks out anyone who has not registered a second method. In this lab I roll MFA out the safe way using a **Conditional Access (CA)** policy: audit who is ready, pilot with a small group, test in **report-only** mode, enforce, prove a rollback exists, and finally troubleshoot a real user problem with the **What If** tool and the sign-in logs.

## Business scenario

Southern Cross Solutions has 20 staff. Only a handful have registered an MFA method. Management wants MFA enforced, but cannot afford staff being locked out of Teams and Outlook. The IT team agrees on a phased rollout starting with a pilot group of users who are already registered.

## Objectives

- Audit MFA registration across the tenant
- Create a pilot security group
- Build a CA policy that requires MFA for the pilot, excluding emergency access accounts
- Test the policy in report-only mode and read the results
- Enforce the policy and confirm a documented rollback
- Use What If and the sign-in logs to troubleshoot a user (ticket #SCS-009)

## Tools

- Microsoft Entra admin center (Users, Groups, Conditional Access, Sign-in logs, Authentication methods)
- Microsoft Graph PowerShell (read-only scopes)
- Conditional Access What If tool
- Temporary Access Pass (TAP)

## Lab at a glance

| Task | Goal | Key result |
|---|---|---|
| 8.1 | Audit MFA registration and create pilot group | 7 accounts MFA capable; pilot group has 3 members |
| 8.2 | Create CA policy in report-only | `CA-SCS-Require-MFA-Pilot`, state report-only |
| 8.3 | Read report-only results | Priya: Success, Marcus: User action required, Tom: Not applied |
| 8.4 | Enforce and verify rollback | Policy On; Tom added to pilot and hit the registration gap |
| 8.5 | What If and ticket #SCS-009 | Tom fixed with a TAP; log shows Success |

---

## Task 8.1: Audit MFA registration and create the pilot group

### Concept

A CA policy that requires MFA affects every user in scope. Anyone in scope who has no registered method is pushed into registration at next sign-in, or blocked if they cannot complete it. So the first step is a read-only audit of who is **MFA capable**.

### Scenario

Before touching policy, the team needs to know how many of the 20 staff could cope with an MFA requirement tomorrow.

### Steps

1. Entra admin center → **Protection → Authentication methods → User registration details**.
2. Sort by **MFA capable** (descending) to see the registered users first.
3. Optionally cross-check in PowerShell (read-only):

```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All","Reports.Read.All"
Get-MgReportAuthenticationMethodUserRegistrationDetail |
    Select-Object UserDisplayName, IsMfaCapable, IsMfaRegistered, MethodsRegistered |
    Sort-Object IsMfaCapable -Descending
```

4. Create the pilot group: **Groups → New group** → Security, name `SG-SCS-CA-Pilot-MFA`, membership type Assigned.
5. Add the three registered staff members: Marcus Chen, Priya Nair, Rohan Mehta.
6. Do **not** add administrators or emergency access accounts to the pilot group.

### Expected result

Pilot group with only registered, non-admin users.

### What I observed

Exactly **7 accounts** are MFA capable: 
- the two emergency accounts, 
- two named administrator accounts, and 
- three staff (Priya Nair, Marcus Chen, Rohan Mehta). <br>Every other staff member (for example Nikhil, Isla, Archie, Mia, Chloe, Henry, Ruby, Hudson, Mason, Noah, James) shows **Not capable**. Priya and `scs-emergency01` also have a passkey registered.

![User registration details sorted by MFA capable](screenshots/8.1-user-registration-details.png)

The pilot group `SG-SCS-CA-Pilot-MFA` contains 3 members: Marcus Chen, Priya Nair and Rohan Mehta.

![Pilot group members](screenshots/8.1-pilot-group-members.png)

### Knowledge check

**Why pilot only users who are already registered?**
<br>Unregistered users would be forced into registration or blocked the moment the policy is enforced. Starting with registered users proves the policy works without causing lockouts.

---

## Task 8.2: Create the Conditional Access policy in report-only mode

### Concept

**Report-only** evaluates the policy on every sign-in and records what *would* have happened, without enforcing it. It is the safe way to test any new policy.

### Scenario

The pilot group exists. Now the policy that targets it is created, with the emergency accounts excluded so a policy mistake can never lock the admins out.

### Steps

1. Entra admin center → **Protection → Conditional Access → Policies → New policy**.
2. Name: `CA-SCS-Require-MFA-Pilot`.
3. **Users:** include `SG-SCS-CA-Pilot-MFA`; exclude `SG-SCS-Emergency-Access`.
4. **Target resources:** All resources.
5. **Grant:** Require multifactor authentication.
6. **Enable policy:** **Report-only**. Create.
7. Verify the saved state with Graph:

```powershell
Connect-MgGraph -Scopes "Policy.Read.All"
Get-MgIdentityConditionalAccessPolicy |
    Where-Object DisplayName -eq "CA-SCS-Require-MFA-Pilot" |
    Select-Object DisplayName, State
```

### Expected result

State is `enabledForReportingButNotEnforced`.

### What I observed

The policy was created with the pilot group included, the emergency access group excluded, All resources targeted, Require MFA as the grant control and state Report-only.<br>
<br> I have included all the steps mentioned above in one single screenshot below:
![Policy created in report-only](screenshots/8.2-create-policy-report-only.png)

In the above screenshot, we can see `State: enabledForReportingButNotEnforced`, grant control `mfa`, 1 included group and 1 excluded group.
It can also be checked in Powershell:
```powershell
Connect-MgGraph -Scopes "User.Read.All","AuditLog.Read.All","Reports.Read.All"
$scs = (Get-MgUser -All -Property UserPrincipalName,CompanyName |
        Where-Object CompanyName -eq 'Southern Cross Solutions').UserPrincipalName
Get-MgReportAuthenticationMethodUserRegistrationDetail -All |
  Where-Object { $scs -contains $_.UserPrincipalName } |
  Select-Object UserPrincipalName, IsMfaRegistered, IsMfaCapable |
  Sort-Object IsMfaRegistered -Descending
```

![Graph policy state](screenshots/8.2-graph-policy-state.png)

### Knowledge check

**Why exclude the emergency access accounts?**<br>
They are the way back in if a policy or MFA provider fails. If a policy locked everyone out, these accounts must still work.

---

## Task 8.3: Read the report-only results

### Concept

The sign-in log has a **Report-only** tab per sign-in showing how each report-only policy would have evaluated.

### Scenario

Three different users sign in to see the three possible outcomes: a ready user, a pilot user who still needs to complete MFA, and a user outside the pilot.

### Steps

1. Sign in as **Priya** (registered, in pilot), then **Marcus** (in pilot), then **Tom** (not in pilot).
2. Wait about 5 minutes for the logs to populate.
3. Entra admin center → **Monitoring → Sign-in logs**, open each sign-in, **Report-only** tab.
4. Record the result for `CA-SCS-Require-MFA-Pilot`.

### Expected result

| User | In pilot? | Report-only result | Meaning |
|---|---|---|---|
| Priya | Yes | Success | Would have satisfied MFA |
| Marcus | Yes | User action required | Would have been prompted for MFA |
| Tom | No | Not applied | Policy does not target him |

### What I observed

The results matched the expectation. Times in the log are shown in UTC (the lab ran in AEDT, UTC+11).


For Tom, the Result showed `Report-only: Not applied`
![Tom: not applied](screenshots/8.3-report-only-tom-not-applied.png)


For Marcus, the Result showed `Report-only: Not applied`
![Marcus: user action required](screenshots/8.3-report-only-marcus-user-action-required.png)


For Priya, the Result showed `Report-only: Success`
![Priya: success](screenshots/8.3-report-only-priya-success.png)


### Knowledge check

**What would a report-only *Failure* for Priya mean once the policy is On?**<br>
She would be challenged or blocked. A Failure in report-only is the warning to fix registration or policy settings before enforcing.

---

## Task 8.4: Enforce the policy and verify the rollback

### Concept

Enforcement is the point of no return for users, so it is done only after report-only results look right, with a rollback ready and an admin session left open.

### Scenario

Report-only looks clean. Switch the policy On, then test what happens to someone inside and outside the pilot.

### Steps

**Pre-checks**

1. Confirm no admin accounts are in the pilot group.
2. Confirm `SG-SCS-Emergency-Access` is still excluded.
3. Keep an admin session open in another browser.

**Enforce**

4. Open `CA-SCS-Require-MFA-Pilot` → **Enable policy: On** → Save.
5. Test **Priya** (in pilot, registered): she is taken to the MFA step.
6. Test **Tom** (not in pilot): he signs in without an MFA requirement from this policy.
7. Add Tom to `SG-SCS-CA-Pilot-MFA`, then sign in as Tom again: he is shown the "Let's keep your account secure" registration screen because he has no method registered.
8. Check the sign-in log **Conditional access** tab for the result.

**Rollback plan (documented)**

Entra ID → Conditional Access → Policies → `CA-SCS-Require-MFA-Pilot` → **Enable policy** → **Report-only** or **Off** → Save. Use an admin or emergency account, which this policy does not cover.

### Expected result

Policy On; registered pilot users prompted for MFA; unregistered users added to the pilot hit the registration gap.

### What I observed

The policy is **On**.

![Policy enabled On](screenshots/8.4-policy-enabled-on.png)

After adding Tom, the pilot group has 4 members.

![Tom added to pilot group](screenshots/8.4-tom-added-to-pilot-group.png)

Once Tom was in the group, he saw *"Let's keep your account secure / We'll help you set up another way to verify it's you"*, the registration prompt, because he had not registered MFA.

![Tom registration prompt](screenshots/8.4-tom-registration-prompt.png)

Sign-in log, Conditional access tab, for Tom while he was **outside** the pilot and the policy was On: `CA-SCS-Require-MFA-Pilot`, grant control MFA, result **Not applied**.

![Sign-in log: Tom not applied](screenshots/8.4-sign-in-log-tom-not-applied.png)

A sign-in with the policy applied and satisfied shows **Success** on the Conditional access tab.

![Sign-in log: Conditional access success](screenshots/8.4-sign-in-log-conditional-access-success.png)


### Knowledge check

**Why does the unprotected user (Tom) still sign in without MFA?**<br>
Conditional Access only applies to users and groups it targets. Anyone outside the pilot is not covered, so staff remain unprotected until the policy is widened.

---

## Task 8.5: What If and ticket #SCS-009

### Concept

The **What If** tool simulates a sign-in for a user and lists which policies would apply, without anyone signing in. Combined with the sign-in log and registration details it is the standard way to diagnose "why am I being asked for this?"

### Scenario

Tom reports he is being asked to "set up more information" and cannot get to Teams.

### Steps

1. Entra → **Conditional Access → What If**.
2. Run it for **Tom**, **Rohan** and **SCS Emergency Access 01**.
3. Open the sign-in log for Tom, **Conditional access** tab.
4. Check Tom's registration under **Authentication methods → User registration details**.
5. Issue Tom a **Temporary Access Pass** (the value is never recorded or screenshotted in this repo).
6. Tom signs in, enters the TAP, and registers Microsoft Authenticator at `aka.ms/mysecurityinfo`.
7. Tom signs in again and the log is checked.

### Expected result

Tom and Rohan are targeted by the policy; the emergency account is not; Tom's next sign-in shows Success.

### What I observed

What If for **Tom**: 1 policy applies, `CA-SCS-Require-MFA-Pilot`, Require multifactor authentication, state On.

![What If: Tom](screenshots/8.5-what-if-tom.png)

What If for **Rohan**: the same single policy applies.

![What If: Rohan](screenshots/8.5-what-if-rohan.png)

What If for **SCS Emergency Access 01**: **0 policies**, confirming the exclusion works.

![What If: emergency account](screenshots/8.5-what-if-emergency-account.png)

Tom signs in using the Temporary Access Pass (value masked).

![Tom enter TAP](screenshots/8.5-tom-enter-tap.png)

After registering Authenticator, Tom's sign-in logs show `CA-SCS-Require-MFA-Pilot`, grant control MFA, result **Success**.

![Sign-in log: Tom success](screenshots/8.5-sign-in-log-tom-success.png)

### Ticket #SCS-009

| Field | Detail |
|---|---|
| Incident | Tom asked to "set up more information"; could not reach Teams |
| Investigation | What If, sign-in log Conditional access tab, registration details |
| Root cause | Tom was added to the pilot group before registering an MFA method |
| Resolution | Issued a TAP; Tom registered Microsoft Authenticator |
| Verification | Tom signed in with MFA; log shows Success |

### Knowledge check

**Order of troubleshooting?**
1. Read the sign-in log 
2. Conditional access tab first, 
3. then registration details, 
4. then group membership.

---

## Expected outcome

MFA enforced for a four-person pilot (Marcus, Priya, Rohan, Tom), with a tested rollback and no lockouts.

## Results summary

- 7 of the tenant's accounts were MFA capable before the rollout (3 of 20 staff, 2 admin accounts, 2 emergency accounts)
- Report-only gave the three expected outcomes: Success, User action required, Not applied
- Emergency access accounts are not affected by the policy (What If: 0 policies)
- The one real issue (#SCS-009) was a registration gap, fixed with a TAP

## Security considerations

- **Coverage gap:** only 4 of 20 staff are protected; 16 remain without CA-enforced MFA until the pilot widens.
- **Emergency accounts** are excluded and verified with What If; their credentials are stored in a password manager, not in this repo.
- **Report-only first** avoids surprise lockouts.
- **Never publish** TAP values, passwords, the Tenant ID or real UPNs. Screenshots in this folder should be checked and redacted before the repo is made public.

## Troubleshooting

| Symptom | Check |
|---|---|
| User sees "more information required" | Registration details: has the user registered a method? |
| Policy not applying | Sign-in log CA tab, then group membership |
| Unsure what applies to a user | Run What If |
| Policy causing problems | Roll back: set to Report-only or Off from an admin or emergency account |

## What I learned

- Audit registration before enforcing MFA
- Pilot with registered users and exclude emergency accounts
- Report-only shows what would happen without risk
- Add users to the pilot only after they have registered (or give them a TAP)
- What If plus the sign-in log answers most "why was I prompted?" questions
