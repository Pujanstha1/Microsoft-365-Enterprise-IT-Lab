# Lab 05: Employee Onboarding with Temporary Access Pass

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 17 Dec 2026

## Overview
Onboarding is a repeatable process: create an accurate identity, let automation grant groups and licences, and give the user a secure way to sign in for the first time. This lab replaces the generated temporary passwords of Lab 03 with a **Temporary Access Pass (TAP)**, a time-limited code an admin issues so the user can sign in without a password and register a permanent MFA method.

## Business scenario
HR requests an account for Lucy Harper, an Accountant in Finance starting Monday and reporting to Rohan Mehta. <br>She must be able to sign in securely on day one without anyone sharing a password. Lucy is `employee #21` and is reused in Lab 07 as the leaver.

## Objectives
- Enable and configure the TAP authentication method for all staff.
- Create a new starter with correct attributes.
- Confirm automatic group and licence assignment, and handle the manual group.
- Issue a TAP and complete a first sign-in and MFA registration.
- Troubleshoot a rejected TAP (ticket #SCS-005).

## Tools
Microsoft Entra admin center · Microsoft 365 admin center (licence counts) · Sign-in logs · Microsoft Authenticator

## Lab at a glance
| Task | Manager's question / scenario | What was done | Result |
|---|---|---|---|
| 5.1 | "From now on, new starters get a TAP on day one, not a password in a spreadsheet." | Enabled the TAP policy, targeted at `SG-SCS-Dyn-AllStaff` | TAP enabled, 1 target group |
| 5.2 | "Lucy Harper starts Monday as an Accountant in Finance, reporting to Rohan Mehta." | Created the user with exact attributes, checked groups and licence | 2 dynamic groups + licence automatic, `SG-SCS-Finance` added manually, licences 22 of 25 |
| 5.3 | "It's Lucy's first morning. She has no password." | Issued a TAP, Lucy signed in and registered Authenticator (and a passkey) | Sign-in log shows the sign-in succeeded |
| 5.4 | "Lucy tried the code you sent and it didn't work." | Issued a TAP with a delayed start, reproduced and diagnosed the failure | Root cause: TAP not yet valid |

---

## Workflow and findings

### Task 5.1: Enable Temporary Access Pass

**Concept.** A TAP is safer than a generated password because:
- it expires (minutes to hours),
- it can be restricted to one use,
- it counts as **strong authentication**, so it satisfies the MFA requirement,
- no long-lived password exists to leak.

The roles that can issue a TAP for standard users are **Authentication Administrator** and **Global Administrator**.

**Scenario.** The manager says: *"From now on, new starters get a TAP on day one, not a password in a spreadsheet."*

**Steps (Entra admin center)**
1. Go to **Entra ID → Authentication methods → Policies**.
2. Select **Temporary Access Pass**.
3. Switch **Enable** to **On**.
4. Under **Target**, choose **Select groups**, add `SG-SCS-Dyn-AllStaff`, and keep the target type as **Group**.
5. On the **Configure** tab set:
   - Minimum lifetime: **60 minutes**
   - Maximum lifetime: **480 minutes**
   - Default lifetime: **60 minutes**
   - One-time use: **Yes**
   - Length: **8**
6. Select **Save**.

**Expected result.** The Temporary Access Pass row shows **Enabled**, targeted at 1 group (`SG-SCS-Dyn-AllStaff`), with the settings above.

![Authentication methods policies: selecting Temporary Access Pass](screenshots/5.1-tap-policy-select.png)

![TAP policy enabled and targeted at SG-SCS-Dyn-AllStaff](screenshots/5.1-tap-policy-target.png)

![TAP configuration: lifetimes, one-time use, length](screenshots/5.1-tap-policy-configure.png)

**Knowledge check: Give two reasons a TAP is safer than emailing or writing down a temporary password.**
<br>It expires automatically after the configured time and can be limited to a single use. It also counts as strong authentication (satisfying MFA), and no long-lived secret exists that someone could leak.

---

### Task 5.2: Create the new starter (GUI)

**Concept.** Onboarding is a repeatable checklist, not a single click. The identity is created with accurate attributes, because the dynamic groups and licensing read them. Then the automatic results are confirmed and the manual items handled. The password the portal asks for at creation is a throwaway that is never handed to anyone, because a TAP replaces it in Task 5.3.

**Scenario.** HR sends a request: *"Lucy Harper starts Monday as an Accountant in Finance, reporting to Rohan Mehta."*

**Steps (Entra admin center)**
1. Go to **Entra ID → Users → New user → Create new user**.
2. On **Basics**:
   - User principal name: `lucy.harper` on the tenant's `.onmicrosoft.com` domain
   - Display name: Lucy Harper
   - Password: leave **Auto-generate password** ticked and don't copy it anywhere
   - Account enabled: ticked
3. On **Properties**:
   - First name: Lucy, Last name: Harper
   - Job title: **Accountant**, Department: **Finance** (spelled exactly)
   - Company name: **Southern Cross Solutions** (exactly)
   - Manager: Rohan Mehta
   - City: Melbourne, Country: Australia, **Usage location: Australia**
4. Skip Assignments, then **Review + create → Create**.
5. Wait 5 to 10 minutes, then open Lucy Harper:
   - **Groups** should show `SG-SCS-Dyn-AllStaff` and `SG-SCS-Dyn-Finance`.
   - **Licenses** should show Microsoft 365 E5 as inherited.
6. Add her to the assigned group the dynamic rules don't cover: **Groups → `SG-SCS-Finance` → Members → Add members → Lucy Harper**.

**Expected result.** Lucy is in 2 dynamic groups automatically and in `SG-SCS-Finance` after the manual add. Licences consumed: 22, free: 3. She is not in `SG-SCS-Dyn-Managers`.

![Creating the user Lucy Harper](screenshots/5.2-create-user-lucy-harper.png)

Lucy appears in `SG-SCS-Dyn-Finance` automatically (4 members: Emily Tran, Jack Donnelly, Lucy Harper, Rohan Mehta):

![Lucy in SG-SCS-Dyn-Finance](screenshots/5.2-lucy-in-dynamic-finance-group.png)

She was then added manually to the assigned group `SG-SCS-Finance` (also 4 members):

![Lucy added to SG-SCS-Finance](screenshots/5.2-lucy-added-to-sg-scs-finance.png)

The Microsoft 365 admin center shows E5 at **22/25 assigned**:

![E5 licences 22 of 25](screenshots/5.2-e5-licences-22-of-25.png)

**Knowledge check: which of Lucy's group memberships happened automatically, and which one required you? Why?**
`SG-SCS-Dyn-AllStaff` and `SG-SCS-Dyn-Finance` were automatic, because their rules read her company name and department. `SG-SCS-Finance` is an assigned group with no rule, so membership has to be added by hand.

---

### Task 5.3: Issue a TAP and complete Lucy's first sign-in

**Concept.** The TAP is created in the user's **Authentication methods**, and the portal shows the code **once**, so it must be passed to the user straight away. In real life that means a phone call, an SMS or a message to the manager, never email. With one-time use enabled the code works for exactly one sign-in, and the user registers a permanent method during it.

**Scenario.** It's Lucy's first morning. She has no password, so a TAP is issued and she signs in and sets up MFA.

**Part A: issue the TAP (admin)**
1. Go to **Entra ID → Users → Lucy Harper → Authentication methods**.
2. Select **Add authentication method** and choose **Temporary Access Pass**.
3. Leave **Delayed start time** off and the lifetime at the default (1 hour), then select **Add**.
4. Copy the pass. It appears only once and is never pasted into notes, the repo or a screenshot.

![Add authentication method: Temporary Access Pass (delayed start off, 1 hour)](screenshots/5.3-add-tap-dialog.png)

The TAP details panel was valid from 10:32:35 to 11:32:35 on 17/12/2026 (60 minutes). The pass value is blacked out in this copy of the screenshot.

![TAP details (value redacted)](screenshots/5.3-tap-details-redacted.png)

> Note: in the dialog above the **One-time use** radio shows **No**, whereas the policy in 5.1 is set to Yes. `[confirm which value was used when the TAP was created]`

**Part B: first sign-in (as Lucy)**
1. In an **InPrivate/Incognito** window go to `https://aka.ms/mysecurityinfo`.
2. Enter Lucy's UPN. When asked for a password, choose **Use a Temporary Access Pass** and enter the TAP.
3. Follow the prompts to register **Microsoft Authenticator** on the same phone app as before.
4. Close the window.

The sign-in page asked for the Temporary Access Pass:

![Enter Temporary Access Pass](screenshots/5.3-enter-tap-at-sign-in.png)

At first login Microsoft prompted "To maintain access to your account, add a sign-in method":

![Add a sign-in method prompt](screenshots/5.3-add-sign-in-method-prompt.png)

The sign-in method chosen was the Microsoft Authenticator app:

![Registering Authenticator, step 1](screenshots/5.3-register-authenticator-1.png)
![Registering Authenticator, step 2](screenshots/5.3-register-authenticator-2.png)
![Authenticator added](screenshots/5.3-authenticator-added.png)

The sign-in flow then also navigated to creating a **passkey**:

![Passkey prompt](screenshots/5.3-passkey-prompt.png)
![Passkey created](screenshots/5.3-passkey-created.png)

**Part C: test the one-time-use limit**
1. Open a new InPrivate window and try to sign in as Lucy again with the **same TAP**.
2. It should fail with a message that the TAP is invalid or already used.

Result: `[describe what happened on the second attempt with the same TAP]`

**Part D: verify (admin)**
1. **Lucy Harper → Authentication methods** now lists **Microsoft Authenticator** (default sign-in method: Microsoft Authenticator notification) and a **Passkey** (Authenticator: Default Profile). The TAP no longer appears among the usable methods.

![Lucy's authentication methods: Authenticator and Passkey](screenshots/5.3-lucy-auth-methods.png)

2. **Monitoring & health → Sign-in logs**, filtered to Lucy, shows the sign-ins on 16 Dec 2026 (UTC): successful *My Signins* entries, *Interrupted* entries (MFA registration prompts), one *Failure* at 23:45:42Z, and a final *Success* via Microsoft Authentication Broker at 23:48:40Z. `[open the Failure and the first Success and note the Authentication details, ideally "Temporary Access Pass"]`

![Sign-in logs for Lucy](screenshots/5.3-sign-in-logs-lucy.png)

**Knowledge check: the TAP is shown only once, so how should you give it to Lucy, and what should you never do with it?**
Give it to her directly over a separate channel from the username (a phone call to the number HR holds, or via her manager). Never email it, paste it into a ticket, notes, the repo or a screenshot.

---

### Task 5.4: Troubleshoot a failed first sign-in (ticket #SCS-005)

**Concept.** "My TAP doesn't work" has a short list of causes: already used, expired, not yet active (delayed start time), typed wrongly, or the user isn't covered by the TAP policy. The sign-in log tells you which, so you read evidence instead of guessing.

**Scenario.** HR calls: *"Lucy tried to sign in with the code you sent, and it didn't work."*

**Steps**
1. **Inject the fault.** Issue Lucy a new TAP set to start in the future:
   - **Entra ID → Users → Lucy Harper → Authentication methods → Add authentication method → Temporary Access Pass**
   - Turn on **Delayed start time** and set it about 2 hours ahead (set here to 17/12/2026 13:12, Australia/Melbourne, UTC+11:00), with one-time use Yes and 1 hour duration.
   - Select **Add** and copy the pass.

   ![TAP with a delayed start time](screenshots/5.4-delayed-start-tap.png)

2. **Reproduce.** In a new InPrivate window, go to `https://aka.ms/mysecurityinfo`, enter Lucy's username, choose the Temporary Access Pass option and paste the code. It should fail. 
3. **Investigate, in this order:**
   - **Sign-in logs, filtered to Lucy:** open the failed entry and read the **Status**, **Failure reason** and **Authentication details**.
   - **Lucy's Authentication methods:** check the TAP's start and end times.
   - Confirm she is in `SG-SCS-Dyn-AllStaff` (the TAP target group).
   
 ![TAP with a delayed start time](screenshots/signin_logs.png)
4. **Resolve.** Delete the delayed TAP (select it in her Authentication methods and delete), issue a new one with the delay off, and test sign-in again.
5. **Verify.** The sign-in succeeds, and the log shows a successful entry using Temporary Access Pass.

**Ticket #SCS-005**

| Field | Entry |
|---|---|
| Incident | New starter's Temporary Access Pass was rejected at first sign-in |
| Investigation | Read the failed entry in the sign-in log (status and failure reason), checked the TAP's start and end times in Lucy's authentication methods, and confirmed she was in the TAP target group `SG-SCS-Dyn-AllStaff` |
| Root cause | The TAP had a delayed start time, so it wasn't valid yet. Log failure reason: `[exact text from the log]` |
| Resolution | Deleted the delayed TAP and issued a new one with no delay |
| Verification | Lucy signed in with the new TAP, and the log showed Temporary Access Pass as the method |
| Status | Resolved |

---

## Reusable onboarding checklist
1. Verify the request comes from HR or the manager.
2. Create the user with exact Department, Company name, Job title, Manager and Usage location.
3. Confirm dynamic group membership and the inherited licence.
4. Add to assigned groups that dynamic rules don't cover.
5. Verify the employee's identity (call the number HR holds), then issue a one-time TAP.
6. Send the TAP via a separate channel from the username. Never email it or log it in a ticket.
7. Confirm first sign-in and MFA registration in the sign-in log.

## Expected outcome
A new starter who signs in securely on day one, with no password ever shared.

## Results summary
| Check | Before | After |
|---|---|---|
| TAP policy | Not enabled | Enabled, 1 target group (`SG-SCS-Dyn-AllStaff`) |
| Staff in all-staff / Finance dynamic groups | 20 / 3 | 21 / 4 |
| E5 licences consumed | 21 of 25 | 22 of 25 |
| Lucy's methods | None | Microsoft Authenticator + Passkey |
| Password shared with Lucy | n/a | None |

## Security considerations
- A TAP is time-limited, can be one-time and counts as strong authentication.
- If a TAP is intercepted and used first, an attacker could register their own MFA method, so identity verification before issuing a TAP matters.
- The TAP value is not recorded in this repository; the one screenshot that showed it has the value blacked out.
- Only the Authentication Administrator or Global Administrator can issue a TAP for standard users.

## Troubleshooting
See ticket #SCS-005. Other causes of TAP failure to check: already used, expired, mistyped, or the user not in the TAP target group.

## What I learned
- Why a TAP is safer than temporary passwords.
- How onboarding mixes automated steps (dynamic groups, licences) with manual ones (assigned groups).
- Reading the sign-in log to diagnose authentication failures.
