# Lab 16: Microsoft Purview Audit, Retention and Data Loss Prevention

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 21 Dec 2026 · **Ticket:** #SCS-017 (scenario simulated) · **Tenant:** Pujans Directory

## Overview
Microsoft Purview records what people did (**audit**), preserves content (**retention**) and detects sensitive data leaving the organisation (**data loss prevention, DLP**). In this lab I searched the audit log, created a retain-only retention policy, checked that the hold reached the mailboxes, and built and tested a DLP policy in simulation mode using a published fake card number.

## Business scenario
The IT Manager needs to know who changed things and when, Finance needs email kept for record-keeping, and the business wants to know whether card numbers could be emailed out by accident.

## Objectives
- Answer a "who did this?" question from the right log.
- Create a retention policy without any deletion.
- Build and test a DLP policy safely in simulation mode.

## Tools
Microsoft Purview portal (Audit, Data lifecycle management, Data loss prevention) · Entra audit logs · Exchange Online and Security & Compliance PowerShell · Outlook on the web

## Lab at a glance

| Task | What I did | Result | Evidence |
|---|---|---|---|
| 16.1 | Checked auditing is on; searched the audit log for password resets | Ingestion `True`; my search job shown as **Queued, 0 results**; the answer to "who reset Marcus's password?" came from Entra (from my notes) | Screenshots + notes |
| 16.2 | Created `RET-SCS-Finance-Mail-7y` | Static, 3 Exchange mailboxes, 7 years from creation, do nothing at end, no preservation lock; status **Enabled (Pending)** | Screenshots |
| 16.3 | Checked whether the hold had landed | `InPlaceHolds = 1` on all three mailboxes; distribution still **Pending** | Screenshots |
| 16.4 | Created `DLP-SCS-AU-Financial-Email` | Australia Financial Data template, Exchange email only, simulation mode `TestWithoutNotifications` | Screenshots |
| 16.5 | Sent a fake card number externally; reviewed the simulation | 1 match on the low-volume rule; message delivered (to the recipient's spam folder); ticket written | Screenshots |


---

## Task 16.1: Search the audit log

**Concept.** The unified audit log records activity across Microsoft 365: admin changes, mailbox access, file sharing. It is different from the sign-in log: the sign-in log says who *authenticated*; the audit log says what they *did* afterwards. Retention of audit records depends on licence, so check Microsoft's current documentation before quoting a figure.

**Scenario.** Daniel Whitfield (IT Manager) asks: "Who reset Marcus Chen's password on 17 December, and from where?" I answer from evidence.

**Steps**
1. Confirm auditing is on (read-only):
```powershell
Connect-ExchangeOnline
Get-AdminAuditLogConfig | Format-List UnifiedAuditLogIngestionEnabled
```
2. Open purview.microsoft.com > **Solutions > Audit**. (If a banner says auditing must be turned on, stop and report; do not turn it on.)
3. Create a search: start date 15 Dec, end date today, activity **Reset user password**, users empty. Select **Search**.
4. Wait for results, then open Marcus's reset entry and note date/time, actor, target, IP address and operation.
5. Search for the Lab 7 offboarding mailbox-permission change and note who and when.

**Expected result.** An entry showing Priya as the actor who reset Marcus's password on 17 Dec, and an entry for the mailbox permission change.

### What I observed

![PowerShell: UnifiedAuditLogIngestionEnabled True](screenshots/16.1-powershell-audit-ingestion-enabled.png)

- `UnifiedAuditLogIngestionEnabled : True`, so auditing was on.

![Purview Solutions menu with Audit](screenshots/16.1-purview-solutions-menu-audit.png)

![Audit search form and job list](screenshots/16.1-audit-search-reset-password.png)

- The search form shows activity **Reset user password**, Users empty, End date Dec 21 2026 00:00 (UTC). The job list shows one job named **"Dec 15 - Dec 21 reset user password."**, created 21 Dec 2026 3:21 (the rest of the time is cut off), with status **Queued**, search time 4s and **Total results 0**. (The account that ran the search is redacted.)
- **Discrepancy:** the Start date box in this screenshot reads **Dec 16 2026**, while the job name says Dec 15. The job name is what I typed; the form was captured after I changed the date. I did not record which start date the job actually used.
- **Discrepancy:** the job status is **Queued**, not Completed, so this screenshot proves the search was submitted, not that it finished with zero results. Any later "0 results" comes from my notes.



### Knowledge check
**What's the difference between the audit log and the sign-in log?** 
- The sign-in log records authentication (who signed in, from where, how). 
- The audit log records activity (what users and admins did, such as resetting a password). Each log also has its own start date and retention, so check when it begins before relying on it.

---

## Task 16.2: Create a retention policy

**Concept.** A retention policy keeps content for a set time (retain), removes it after a set time (delete), or both. Retain-only means users cannot permanently delete records and nothing is lost irreversibly. A **preservation lock** makes a policy impossible to loosen or remove, so it must not be used in a lab.

**Scenario.** Finance needs email kept for record-keeping. I create a retain-only policy for three Finance mailboxes.

**Steps (Purview > Data lifecycle management > Policies > Retention policies)**
1. **New retention policy**; name `RET-SCS-Finance-Mail-7y`; description "Retain Finance mailbox content for 7 years. No deletion."
2. Type: **Static**.
3. Locations: **Exchange mailboxes** only, choose Rohan Mehta, Emily Tran, Jack Donnelly; all other locations off.
4. Settings: retain items for **7 years**, based on **when items were created**, at the end **Do nothing**.
5. Review and **Submit**. Allow up to a week for full application.
6. Verify in PowerShell:
```powershell
Connect-IPPSSession
Get-RetentionCompliancePolicy -Identity "RET-SCS-Finance-Mail-7y" -DistributionDetail | Format-List Name, Enabled, Mode, DistributionStatus, ExchangeLocation
```

**Expected result.** The policy exists in Enforce mode, retain-only, for 3 mailboxes, with status Pending until distribution completes.

### What I observed

![Retention policies page: 0 items](screenshots/16.2-retention-policies-empty.png)

- Before creation: **0 items** ("No data available").

![Type: Static](screenshots/16.2-retention-type-static.png)

![Locations: Exchange mailboxes, 3 mailboxes](screenshots/16.2-retention-locations-exchange.png)

- **Static** type. **Exchange mailboxes: On, 3 mailboxes included, Excluded None**; SharePoint, OneDrive and Microsoft 365 Group locations are Off.

![Retention settings: 7 years, created, do nothing](screenshots/16.2-retention-settings-7-years.png)

- **Retain items for a specific period: 7 years**, starting **when items were created**, at the end **Do nothing** (not "Delete items automatically").

![Review and finish](screenshots/16.2-retention-review-submitting.png)

![Policy created](screenshots/16.2-retention-policy-created.png)

- Review page: "It will take up to a week to apply this policy to the locations you selected"; Exchange mailboxes (3 Recipients); "Don't delete items at end of retention period". The success page says "Allow up to a week for the retention policy to be enforced."

![Get-RetentionCompliancePolicy output](screenshots/16.2-get-retentioncompliancepolicy-powershell.png)

| Property | Value |
|---|---|
| Name | RET-SCS-Finance-Mail-7y |
| Enabled | True |
| Mode | Enforce |
| DistributionStatus | **Pending** |
| ExchangeLocation | Rohan Mehta, Emily Tran, Jack Donnelly |

![Retention policy details flyout](screenshots/16.2-retention-policy-details.png)

- Flyout: Status **Enabled (Pending)**; Admin units **Full directory**; location Exchange mailboxes; retention period "Keep content for 7 years"; **Preservation lock: No**.
- The **7-year period is a lab figure**; the real period should be confirmed with the company's accountant. Behaviour (an item surviving deletion) was **not tested**.

### Knowledge check
**Why choose retain-only instead of delete?** <br>Retain-only protects records and is reversible: nothing is destroyed automatically. A delete action at the end of the period cannot be undone once the content is gone, so it should be added only when the business has confirmed it.

---

## Task 16.3: Check whether the hold has landed

**Concept.** A retention policy is applied by a background process, not instantly. A mailbox the policy has reached shows an entry in `InPlaceHolds`. Checking now gives a "before" reading; checking again later gives the "after".

**Steps (read-only)**
```powershell
Connect-ExchangeOnline
foreach ($u in "rohan.mehta","emily.tran","jack.donnelly") {
  Get-Mailbox "$u@<tenant domain>" |
    Select-Object UserPrincipalName, @{n='InPlaceHolds';e={$_.InPlaceHolds.Count}}, LitigationHoldEnabled
}
Connect-IPPSSession
Get-RetentionCompliancePolicy -Identity "RET-SCS-Finance-Mail-7y" -DistributionDetail | Format-List DistributionStatus
```

**Expected result.** `InPlaceHolds` 0 or 1 per mailbox, `LitigationHoldEnabled` False, status Pending or Success.

### What I observed

![InPlaceHolds for the three mailboxes](screenshots/16.3-mailbox-inplaceholds-powershell.png)

| Mailbox | InPlaceHolds | LitigationHoldEnabled |
|---|---|---|
| Rohan Mehta | 1 | False |
| Emily Tran | 1 | False |
| Jack Donnelly | 1 | False |

- `DistributionStatus : Pending`. A hold entry is present on each mailbox even though the policy still reports Pending, which is consistent with the hold having been applied. Litigation hold is separate and is off.
- I did not record the time of this check, and I did not do the "after" check (the lab suggests before 14 Jan), so the move from Pending to Success is **not shown**.

---

## Task 16.4: Create a DLP policy in simulation mode

**Concept.** DLP scans content for sensitive information types (for example credit-card numbers, validated with the Luhn check so random digits do not match) and can tip the sender, block or report. **Simulation mode** evaluates and reports what *would* happen without affecting delivery, the DLP version of report-only.

**Scenario.** Rohan says: "I don't want a Finance clerk to email card numbers out by accident, and I don't want a policy that jams everyone's email either."

**Steps (Purview > Data loss prevention > Policies > Create policy)**
1. Category **Financial**, template **Australia Financial Data**.
2. Name `DLP-SCS-AU-Financial-Email`; description "Detect credit card, TFN and bank account numbers in email. Simulation first."
3. Locations: **Exchange email only**; SharePoint, OneDrive, Teams, Devices, Instances and on-premises off. Scope All.
4. Policy settings: review and customise defaults; keep both default rules (low and high volume).
5. Mode: **Run the policy in simulation mode**; leave policy tips off; untick "turn on after fifteen days".
6. Review and submit.
7. Verify:
```powershell
Connect-IPPSSession
Get-DlpCompliancePolicy -Identity "DLP-SCS-AU-Financial-Email" | Format-List Name, Mode, ExchangeLocation
```

**Expected result.** The policy exists in simulation mode, scoped to email only. Results can take about an hour.

### What I observed

![Template: Australia Financial Data](screenshots/16.4-dlp-template-australia-financial.png)

- Category **Financial**, regulation **Australia Financial Data**: protects SWIFT Code, Australia Tax File Number, Australia Bank Account Number and Credit Card Number.

![Policy name and description](screenshots/16.4-dlp-name-description.png)

![Locations: Exchange email only](screenshots/16.4-dlp-locations-exchange-only.png)

- **Exchange email** ticked, scope **All groups**; SharePoint, OneDrive, Teams, Devices, Instances and On-premises repositories unticked.

![Policy mode: simulation](screenshots/16.4-dlp-policy-mode-simulation.png)

- **Run the policy in simulation mode** selected; "Show policy tips" and "Turn the policy on if it's not edited within fifteen days" both **unticked**.

![New policy created](screenshots/16.4-dlp-policy-created.png)

![Get-DlpCompliancePolicy output](screenshots/16.4-get-dlpcompliancepolicy-powershell.png)

- `Name: DLP-SCS-AU-Financial-Email`, `Mode: TestWithoutNotifications`, `ExchangeLocation: {All}` (all mailboxes).
- The Policy settings page (keeping both default rules) was not captured on its own; the two rules appear in the policy details in Task 16.5.

### Knowledge check
**Why do we start a DLP policy in simulation mode before turning it on?** <br> Simulation shows what the policy would match without blocking anyone's mail, so false positives and noisy rules can be found and tuned before enforcement disrupts real work.

---

## Task 16.5: Test the DLP policy and write ticket #SCS-017

**Concept.** DLP scans email at send time. I use a well-known fake card number that card networks publish for testing, so no real data is involved. Real card, TFN or bank numbers must never be used in a test.

**Scenario.** Daniel asks: "If a Finance person emailed a customer's card details to an outside address, would our DLP policy have caught it?"

**Steps**
1. In an InPrivate window, sign in to Outlook on the web as Rohan and send an email to a personal external address with subject "Customer payment details - test" and body: "Please process this payment today. Credit card number: 4111 1111 1111 1111. Expiry: 12/29".
2. Wait; DLP can take around an hour. Do not resend.
3. In Purview > Data loss prevention, open the policy and look at the simulation view, Items for review, and Activity explorer.
4. Check the personal inbox to confirm nothing was blocked.

**Expected result.** The message arrives and a simulation entry records a match on the credit-card type.

### What I observed

![Composing the test email in Outlook](screenshots/16.5-outlook-compose-test-email.png)

- Rohan's draft (saved 5:09 PM) with the subject and body above. The recipient is an external Gmail address (redacted). Outlook showed two prompts: "Send this email during your work hours" and "Your organization recommends that you change the Sensitivity to Confidential\Anyone (unrestricted)". I sent the message without changing the sensitivity.
- Rohan's Inbox in the same screenshot still shows the Lab 15 test messages (12:39 PM, 12:59 PM, 1:36 PM, 1:37 PM and the "Daniel Whitfield" message at 1:39 PM). The 1:36 PM and 1:37 PM messages are extra tests that my Lab 15 notes do not mention.

![Test email received in Gmail, marked Spam](screenshots/16.5-gmail-test-email-in-spam.png)

- The message arrived at the external address at **5:10 PM** in the **Spam** folder, with Gmail's own banner: "This message is similar to messages that were identified as spam in the past." So the junk placement came from **Gmail's filtering**, not from Microsoft or DLP. The message body was delivered intact, which fits simulation mode not blocking it.

![DLP policy list](screenshots/16.5-dlp-policy-list-simulation.png)

- Policy list: `DLP-SCS-AU-Financial-Email`, priority 3, mode **In simulation without notifications**, sync **Sync in progress**, last modified **21 Dec 2026 4:51 PM**. The three default policies (Default DLP policy for Copilot in simulation with notifications; Default policy for Teams: On; Default policy for devices: On) were last modified 15 Dec 2026 4:37 PM and I did not change them.

![DLP policy details: 1 match found](screenshots/16.5-dlp-policy-details-1-match.png)

- Details flyout: rules **Low volume of content detected** and **High volume of content detected**; location **Exchange email - All accounts**; email notifications **Off**; mode **In simulation (Searching for matches)**; simulation progress **1 match found**.

![Simulation overview](screenshots/16.5-dlp-simulation-overview.png)

- Simulation overview: status **In progress**, **1 match found**, location Exchange (scanning "Real-time").

![Items for review with match summary](screenshots/16.5-dlp-items-for-review-match-summary.png)

- Items for review (21/12/2026, Exchange emails): one item, "Subject: Customer payment details - test.eml", rule **Low volume of content detected**, location Exchange. Match summary: "matches **1 of 2** policy rules"; **Credit Card Number: 1 high confidence, 1 medium confidence**. My draft said "1 instance"; the screenshot shows a count in both the high and medium confidence columns, which I have not explained (it may be one match counted at both levels, or two).
- The "Sensitive info details" section says the role **Data Classification Content Viewer** is required to view them. Global Administrator does not have it by default, which is separation of duties; I did not grant it.

![Activity explorer](screenshots/16.5-dlp-activity-explorer.png)

- Activity explorer (20-21 Dec, chart time zone UTC+11): 8 items loaded; the chart shows 1 **DLP rule matched** and several **Sensitivity label recommended for file** events. Visible rows: **Label applied** (Exchange, 5:10 PM), **DLP rule matched** (Message Body, Exchange, 5:10 PM), and two **Sensitivity label recommended** events (Endpoint devices, 5:09 PM), all for rohan.mehta. The DLP match is stamped **5:10 PM**, about a minute after the draft was saved.
- The endpoint-device label events and the **Label applied** event are not part of this DLP policy. I did not investigate which label was applied or why.

### Timing
My draft says the simulation showed the match "after about 30 minutes". The screenshots show the match event at 5:10 PM; the policy list shows the policy created at 4:51 PM; and the time I opened the simulation view was not captured. So "about 30 minutes" is from my notes.

### Knowledge check
**If a Finance clerk emailed card details outside, would this policy catch it?** *(added during documentation)* Yes for detection: the template matched a valid card number in the message body. In simulation nothing is blocked. What enforcement would do depends on the rule actions, which I did not review (see the gaps table).

### Ticket #SCS-017 (scenario simulated)

| Field | Entry |
|---|---|
| Incident | The IT Manager asked whether DLP would catch card details emailed to an outside address by a Finance user. |
| Investigation | Sent a test email with a published fake card number from Rohan Mehta to an external personal address. The simulation recorded **1 match**: rule "Low volume of content detected", information type Credit Card Number, location Exchange, matched in the message body, event at 5:10 PM (screenshots). Matching delay of about 30 minutes is from my notes. |
| Root cause / answer | **Yes, the policy detects card numbers in outbound email.** In simulation it took no action, so the message was delivered (to the recipient's spam folder, per Gmail's own filter). Enforcement behaviour depends on the rule actions, which I **did not review**. |
| Resolution | Before enforcing: review the rule actions; run simulation against real mail for a period to find false positives; scope to the intended users; start with policy tips before blocking; keep the "Data Classification Content Viewer" role separate from policy administration. |
| Verification | Match recorded; delivery unchanged. A negative test (a number that fails the card check) was **not done**. |
| Status | Simulation resolved; enforcement off. |

## Expected outcome
An evidenced audit answer, a safe retention hold, and a DLP policy that detects card numbers without affecting delivery.

## Results summary

| Item | Result |
|---|---|
| Auditing | `UnifiedAuditLogIngestionEnabled = True` |
| Audit search | Submitted; screenshot shows Queued, 0 results; later results from my notes |
| Retention policy | Created; Enforce; Enabled (Pending); no deletion; no preservation lock |
| Holds | InPlaceHolds = 1 on 3 of 3 mailboxes |
| DLP policy | Created; simulation without notifications; Exchange only |
| DLP test | 1 match, low-volume rule, Credit Card Number; delivery unchanged |

## Security considerations
- Never use real card, TFN or bank numbers in tests; use published fake numbers.
- The fake number appears in the screenshots on purpose (it is a published test value).
- Preservation lock is irreversible and was not used.
- Seeing flagged content is a separate role from administering the policy.
- Retaining data increases storage and what can be searched in a legal matter.
- Tenant and mailbox identifiers, IP addresses and personal addresses were kept out of the repo; the personal address was redacted in two screenshots.

## Troubleshooting
When a search returns nothing, run a control search, then check when the log starts and whether the job actually completed. If DLP shows nothing, allow about an hour, then check scope and rule conditions. If a test email lands in the recipient's spam folder, check the recipient provider's own banner before suspecting the policy.


## What I learned
- Which log answers which question, and why start dates matter.
- A search that is still Queued has not answered anything yet.
- Retain versus delete, and why retain-only is the safe default.
- Simulation mode shows detection without disruption.
- The recipient's mail provider can still send a message to spam, so a delivery location is not evidence about DLP.
- Why enforcement needs tuning first.
