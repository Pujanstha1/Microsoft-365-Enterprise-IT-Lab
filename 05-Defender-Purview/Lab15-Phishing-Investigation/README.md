# Lab 15: Defender for Office 365 and Phishing Investigation

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 21 Dec 2026 · **Ticket:** #SCS-016 (scenario simulated) · **Tenant:** Pujans Directory

## Overview
I toured the Microsoft Defender email protection, sent a harmless phishing-style test to a pilot user, investigated it as an analyst from the user's report, then built a pilot anti-phishing policy and tested it. The phish reached the Inbox, Microsoft's analysis of the user report marked it **Threats found**, and the pilot policy did not stop any of my three re-tests.

## Business scenario
An employee (Rohan Mehta) reports a "verify your password" email. The IT Manager wants to know what protection exists, why the email got through and what to improve.

## Objectives
- Review the existing email protection (read-only).
- Report and investigate a suspicious message.
- Pilot stronger anti-phishing settings and test them honestly.

## Tools
Microsoft Defender portal (Incidents, Alerts, Threat policies, Submissions, Threat Explorer) · Outlook on the web · Exchange Online PowerShell (read-only `Get-AntiPhishPolicy`)

## Lab at a glance

| Task | What I did | Result | Evidence |
|---|---|---|---|
| 15.1 | Reviewed incidents, alerts, preset policies, default anti-phishing policy, Threat Explorer | 0 incidents, 0 alerts (default filters); Standard and Strict off; default policy threshold 1, user impersonation off; Explorer "No data" | Screenshots |
| 15.2 | Sent a display-name phish to Rohan; Rohan reported it | Delivered to Inbox, no banner; Submissions > User reported: **Threats found** | Screenshots |
| 15.3 | Investigated headers, submission and Explorer | True positive (simulated); display-name impersonation, not spoofing | Submission screenshot; headers from my notes |
| 15.4 | Created `AP-SCS-Pilot-Impersonation` and re-tested | Policy created (threshold 2, user impersonation on); all re-tests still reached the Inbox | Wizard and PowerShell screenshots; tests from my notes |
| 15.5 | Wrote ticket #SCS-016 | Open, mitigated in part | Ticket table |


---

## Task 15.1: Portal review 

**Concept.** Exchange Online Protection (EOP) gives every tenant baseline filtering (anti-spam, anti-malware, basic anti-phishing). Defender for Office 365 Plan 1 adds Safe Links, Safe Attachments and richer anti-phishing; Plan 2 adds Threat Explorer, investigation and automated response. Preset security policies (Built-in, Standard, Strict) apply recommended settings in bulk. An **alert** is a single detection; an **incident** groups related alerts into one story for an analyst.

**Scenario.** Before anyone reports anything, I want to know what protection is already in place.

**Steps**
1. Open the Defender portal and go to **Incidents & alerts**; note incidents and alerts.
2. Go to **Email & collaboration > Policies & rules > Threat policies**.
3. Open **Preset security policies** and note Built-in, Standard and Strict.
4. Open **Anti-phishing** and review the default policy.
5. Open **Explorer** (Threat Explorer) and note whether it opens and whether it shows data.

**Expected result.** Few or no incidents, a default anti-phishing policy present, and Threat Explorer available.

### What I observed

![Defender home with Incidents & alerts highlighted](screenshots/15.1-defender-home-incidents-alerts-nav.png)

![Incident cases: 0 items](screenshots/15.1-incidents-cases-zero-items.png)

![Alerts: 0 alerts](screenshots/15.1-alerts-zero.png)

- **Incidents: 0** ("No incident cases found") and **alerts: 0**. Both pages had default filters on (incidents: *Priority score 15–100*; alerts: *Status New, In progress*), so resolved or lower-priority items would not appear. I did not clear the filters, so "nothing from earlier labs" is true only for what those filters show.

![Threat policies page](screenshots/15.1-threat-policies-page.png)

![Preset security policies](screenshots/15.1-preset-security-policies.png)

- **Standard protection: off. Strict protection: off.** Built-in protection shows no on/off status; the page says it is enabled only for paid Email & collaboration security tenants.

![Default anti-phishing policy flyout](screenshots/15.1-anti-phishing-default-policy.png)

- Default policy **Office365 AntiPhish Default**: always on, lowest priority. Phishing threshold **1 – Standard**; user impersonation **Off** (0 senders); domain impersonation **Off** for owned domains; trusted senders Off; mailbox intelligence **On**; mailbox intelligence for impersonations Off; spoof intelligence **On**; "0 impersonated domain(s) and user(s) over the past 7 days".

![Threat Explorer with no data](screenshots/15.1-threat-explorer-no-data.png)

- Threat Explorer opens (All email, 20–21 Dec 2026) and shows **"No data to show"**.


### Knowledge check
**What's the difference between an alert and an incident?** <br> An alert is one detection from one source (for example, one suspicious message). An incident correlates related alerts, users and devices into one case so an analyst triages the whole attack once instead of many separate alerts.

---

## Task 15.2: Test email and user report

**Concept.** Display-name impersonation puts a trusted name in the From display field while the real address is somewhere else. Because the sender really owns the address, SPF, DKIM and DMARC can all pass.

**Scenario.** Ticket #SCS-016: "Rohan Mehta received a strange email asking him to verify his password. He's reported it." I simulate both the email and the report.

**Steps**
1. From a personal Gmail account, set the display name to "Southern Cross IT Support" and send Rohan a short "verify your password" message containing a link to the reserved domain `example.com` (no real phishing site).
2. Sign in to Outlook on the web as Rohan and find the message. Note the folder and any banner.
3. As Rohan, choose **Report > Report phishing** and confirm.
4. In Defender, open **Submissions > User reported** and wait for the report.
5. If nothing appears, open **Settings > Email & collaboration > User reported settings** and note where reports go (do not change it).

**Expected result.** The message arrives, Rohan reports it, and the report appears in Submissions.

### What I observed

![Phish delivered to Rohan's Inbox](screenshots/15.2-outlook-phish-in-inbox.png)

- Delivered to Rohan's **Inbox** on Mon 21/12/2026 **10:28 AM**, subject "Action required: verify your Microsoft 365 password today", from display name "Southern Cross IT Support". The body links to `http://example.com/verify-account` and is signed "IT Support Team". No warning banner or tag is visible. (The personal sender address is redacted.)

![Report phishing dialog](screenshots/15.2-outlook-report-phishing.png)

![Submissions, User reported](screenshots/15.2-submissions-user-reported.png)

- Submissions > User reported (last 7 days): **Threats 2**, Spam 0, No threats 0, Simulations 0. **Two** items from the same sender, reported by Rohan at **10:33 AM** and **11:02 AM** (the 11:02 AM one is opened in 15.3). My draft mentioned one report. I did not record which report was the one that took "more than 20 minutes" to appear, or why a second report exists.


### Knowledge check
**The email passes SPF, DKIM and DMARC. Does that mean it's safe?** *(my notes said only "The email arrived in inbox"; answer written during documentation)* No. Those checks prove the sending domain (here a real Gmail account) was not forged. They say nothing about intent, so a genuine account can still send a phish.

---

## Task 15.3: Investigation

**Concept.** An analyst answers, in order: What was reported and what did Microsoft decide? What do the headers say (authentication, SCL, From, Return-Path, Reply-To)? How many people received it (blast radius)? What is the verdict? What changes?

**Scenario.** Ticket #SCS-016: investigate Rohan's report and decide.

**Steps**
1. Open the user-reported submission and read the result and details.
2. Read the message headers (authentication, SCL, From, Return-Path, Reply-To).
3. Check Threat Explorer for other recipients.
4. State the verdict and the evidence behind it.

**Expected result.** A verdict supported by evidence, plus a statement of what could not be determined.

### What I observed

![Submission flyout: Threats found](screenshots/15.3-submission-result-threats-found.png)

- Submission: **Result: Threats found**. Reason for reporting **Phish**; phish simulation **No**; **2 links**. The flyout shows an **Item ID** (a GUID, not copied here) and recommends *Block via Tenant Allow Block List* and *View this message in Explorer*. This fills my draft's "Submission ID not shown": the portal shows an Item ID, not a separate submission number.

- **Recipient count: not determined.** Threat Explorer returned "No data to show" (see 15.1), so I could not prove who else received it. This was a test to one mailbox, so the real count is expected to be 1, but that is my knowledge of the test, not Explorer evidence.
- **Verdict: true positive (simulated).** Evidence: display name does not match a free Gmail address (my notes) and Microsoft's **Threats found** result (screenshot).
- Passing authentication shows the domain was not forged, not that the message is safe. This was **display-name impersonation, not spoofing**.

### Knowledge check
**Why did a phish with SPF/DKIM/DMARC pass still end up marked "Threats found"?** <br> Baseline filtering scored it clean (SCL 1) because it authenticated, but the user report triggered Microsoft's analysis, which looks at the content and links and reached a different verdict.

---

## Task 15.4: Pilot hardening

**Concept.** A custom anti-phishing policy applies to the recipients you scope it to and takes priority over the default. **User impersonation** protects named people from lookalike senders; **domain impersonation** protects your domains from lookalikes; **mailbox intelligence** learns who each user normally corresponds with. The phishing threshold goes from 1 (Standard) to 4 (Most aggressive).

**Scenario.** Try a stronger setting on one pilot user and test it. The lab itself warns it will probably not catch this message, because the sender is neither a protected user nor a lookalike domain. The point is to learn what the policy does and does not catch.

**Steps**
1. Defender > Threat policies > Anti-phishing > **Create**; name it `AP-SCS-Pilot-Impersonation`.
2. Users: include **Rohan Mehta** only.
3. Phishing threshold: **2 – Aggressive**. Enable users to protect: add **Daniel Whitfield** and **Sarah Mitchell**. Leave domains unticked. Keep mailbox and spoof intelligence on.
4. Actions: user impersonation → Quarantine; mailbox intelligence protection on, action NoAction.
5. Review and submit.
6. Verify in Exchange Online PowerShell:
```powershell
Connect-ExchangeOnline
Get-AntiPhishPolicy | Select-Object Name, PhishThresholdLevel, EnableTargetedUserProtection, EnableOrganizationDomainsProtection
```
7. Re-send the test messages to Rohan and check Inbox, Junk and Quarantine.

**Expected result.** The new policy exists with threshold 2 and impersonation on. The re-sent message likely still reaches the Inbox.

### What I observed

![Anti-phishing list before creation](screenshots/15.4-anti-phishing-policy-list.png)

![Users scoped to Rohan](screenshots/15.4-pilot-policy-users-rohan.png)

- Before creation the list held 1 policy (the default). **Rohan Mehta** was the only included user; no groups or domains; Exclude unticked.

![Add protected users](screenshots/15.4-protected-users-add.png)

![Threshold and impersonation settings](screenshots/15.4-threshold-and-impersonation-settings.png)

- Threshold **2 – Aggressive**. **Enable users to protect (2/350)** ticked, 2 senders managed (Sarah Mitchell and Daniel Whitfield were listed in the picker). **Enable domains to protect (0)** left unticked. Mailbox intelligence, intelligence for impersonation protection and spoof intelligence ticked. "0 impersonation email(s) detected in the last 7 days". (The tenant ID in the browser URL is redacted.)
- **Domain impersonation was not enabled** (the lab says to enable it "if offered"; I left it off, and the screenshot confirms it unticked).

![Get-AntiPhishPolicy output](screenshots/15.4-get-antiphishpolicy-powershell.png)

| Name | PhishThresholdLevel | EnableTargetedUserProtection | EnableOrganizationDomainsProtection |
|---|---|---|---|
| Office365 AntiPhish Default | 1 | False | False |
| AP-SCS-Pilot-Impersonation | 2 | True | False |

This shows the default policy was left unchanged. The output is from Exchange Online PowerShell run from macOS `pwsh` (not Graph PowerShell, as my draft said).

![Policy created](screenshots/15.4-pilot-policy-created.png)

- "New anti-phishing policy created": the policy "will go into effect immediately"; all five wizard steps ticked (Policy name, Users, Phishing threshold & protection, Actions, Review). 

- **Cause of the miss: not determined.** Possible explanations I can name but did not test: the Daniel Whitfield display name was not matched to the stored protected-user entry (impersonation matching compares both display name and address of the protected user); the policy may not have been in effect for the tests; or the first two tests used a name that is not a protected user at all (expected). I did not test any of these.

### Knowledge check
**Why can't this policy catch a Gmail sender with the display name "Southern Cross IT Support"? Which setting would help, and what's its downside?** <br> "Southern Cross IT Support" is not a protected user, and a Gmail address is not a lookalike of our domain, so neither impersonation rule applies. Adding a shared "IT Support" name as a protected user, or a transport rule that flags external mail using internal display names, would help, but both risk false positives on legitimate mail. Raising the threshold has the same downside.

---

## Task 15.5: Ticket #SCS-016 (scenario simulated, message self-sent)

| Field | Entry |
|---|---|
| Incident | Rohan Mehta reported an email titled "Action required: verify your Microsoft 365 password today", sent with the display name "Southern Cross IT Support". |
| Investigation | 1) Submissions > User reported: **Threats found**; delivered to the Inbox with no banner; Item ID shown in the submission flyout. 2) Headers (from my notes): SPF, DKIM, DMARC, compauth pass; SCL 1; real address is a free Gmail account (redacted); Return-Path same as From; no Reply-To. 3) Threat Explorer: no data, so recipient count **not determined** (expected 1 from the test design). 4) Hardening test: `AP-SCS-Pilot-Impersonation` (Rohan only, threshold 2, user impersonation Quarantine). Re-tests at 12:39 pm and 12:59 pm and a "Daniel Whitfield" display name at 1:39 pm all reached the Inbox (from my notes). Junk and Quarantine empty. |
| Root cause | Display-name impersonation from a real Gmail account. It authenticated, so baseline filtering scored it clean. The pilot policy did not act on the protected-name test; cause not determined. |
| Resolution | No remediation performed on the original message. A pilot policy was created and tested but did not block the message. |
| Verification | Three tests, all delivered to the Inbox. Policy effectiveness against this attack: not shown. |
| Status | **Open, mitigated in part.** Detected through a user report and Microsoft analysis; not prevented. |

## Expected outcome
A documented phishing investigation and an honest test of one hardening control.

## Results summary

| Item | Result |
|---|---|
| Incidents / alerts | 0 / 0 under default filters |
| Preset policies | Standard off, Strict off |
| Default anti-phishing | Threshold 1, user impersonation off |
| Test email | Delivered to Inbox, no banner |
| User report | Threats found (2 submissions listed) |
| Pilot policy | Created, threshold 2, user impersonation on |
| Re-tests | 3 of 3 reached Inbox (from my notes) |
| Ticket | Open, mitigated in part |

![mailbox](screenshots/15.9Mailbox.png)

## Security considerations
- The test used a reserved `example.com` link, my own mailbox and a single pilot recipient.
- Tenant ID, personal address and message headers were kept out of the repo; screenshots were redacted accordingly.
- Authentication passing does not mean a message is safe.
- Controls must be tested, not assumed; a policy that is enabled but untested proves nothing.
- Impersonation policies scoped to one user limit the blast radius of a bad setting.

## Troubleshooting
Check the submission result, then the headers (authentication, SCL, From, Return-Path, Reply-To), then Explorer for blast radius. If Explorer has no data (as here), use message trace as a fallback (Lab 17). If a report does not appear in Submissions, check User reported settings for where reports are sent, and allow time for processing.

## What I learned
- Display-name impersonation passes SPF, DKIM and DMARC.
- A policy protects only what it is configured for, and it still needs testing.
- A user report plus Microsoft analysis caught a message that baseline filtering missed.
- Unexplained results are recorded as "not determined", not guessed.
