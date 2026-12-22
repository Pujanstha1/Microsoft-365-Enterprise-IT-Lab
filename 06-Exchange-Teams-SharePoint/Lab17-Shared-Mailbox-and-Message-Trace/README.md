# Lab 17: Exchange Online Mailboxes, Shared Mailbox, Distribution Lists and Message Trace

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 21–22 Dec 2026 · **Tickets:** #SCS-018, #SCS-019 (simulated) · **Tenant:** lab tenant (name withheld)

## Overview
Exchange Online treats mailboxes, shared mailboxes, groups and lists as different recipient types, and the type decides what you can do with each. This lab inventories the recipients, builds an HR shared mailbox and a restricted distribution list, reads message traces, and works two mail tickets.

## Business scenario
HR needs a shared enquiries inbox and an announcements address only HR can send to. The IT Manager wants to know what already exists before anything is created, and staff need to know why some emails bounce or go missing.

## Objectives
- Identify recipient types and what each needs (licence, mailbox, permissions).
- Create a shared mailbox and delegate it with Full Access and Send As.
- Build a distribution list that only specified senders can use.
- Use a message trace to explain delivered and failed mail.
- Troubleshoot two mail tickets and state what was and was not confirmed.

## Tools
Exchange admin center (EAC) · Microsoft 365 admin center · Microsoft Entra admin center · Outlook on the web · Exchange Online PowerShell (`Get-Mailbox`, `Get-UnifiedGroup`, `Get-DistributionGroup`, `Get-MessageTraceV2`)

## Lab at a glance

| Task | Topic | Main result | 
|---|---|---|
| 17.1 | Recipient inventory | 22 mailboxes listed (21 user + 1 shared), 12 Microsoft 365 groups | 
| 17.2 | HR shared mailbox | `hr@` created, 2 delegates, sign-in blocked, send-as-HR works, Rohan refused | 
| 17.3 | Distribution list | `all-staff@` restricted to Sarah and Olivia; Rohan and outsider blocked | 
| 17.4 | Message trace | 3 traces: Delivered/Expanded, 5.7.124, outside sender failed | 
| 17.5 | Tickets | Alias added to HR; all-staff ticket pending |



---

## Task 17.1: Inventory the mailboxes and recipient types (read-only)

**Concept.** Exchange has several recipient types: 
- user mailbox (one person, own sign-in), 
- shared mailbox (opened by delegates), 
- discovery mailbox (system, for eDiscovery), 
- Microsoft 365 group (shared mailbox, 
- calendar, 
- Teams/SharePoint) and 
- distribution list (broadcasts to member inboxes, stores nothing).

**Scenario.** Before building HR's shared mailbox, the manager asks: "Tell me what's already in Exchange so we don't create a duplicate or break a naming pattern."

**Steps** 
<br>EAC: ***(Exchang Admin Center)***
1. EAC > **Recipients > Mailboxes**. Read the **Recipient type** column.
2. EAC > **Recipients > Groups**. Check the Microsoft 365, Distribution list, Mail-enabled security and Security tabs.
3. Check organisation auditing and Sarah Mitchell's mailbox in PowerShell:
   ```powershell
   Get-OrganizationConfig | Format-List AuditDisabled
   Get-Mailbox sarah.mitchell@<domain> | Format-List PrimarySmtpAddress, EmailAddresses, AuditEnabled, ArchiveStatus
   ```
4. Search all recipient types for "HR" to make sure `hr@` is free.

**Expected result.** A clear count per type and confirmation that `hr@` is unused.

**What I observed**

![Mailboxes list](screenshots/17.1-eac-mailboxes-22-items.png)
*Screenshot: EAC Mailboxes shows 22 items with the Recipient type column. One is a shared mailbox (the existing "Lucy Harper").*

![Microsoft 365 groups](screenshots/17.1-eac-groups-microsoft-365-12.png)
*Screenshot: Groups, Microsoft 365 tab, 12 items.*

| Item | Result | Evidence |
|---|---|---|
| User mailboxes | 21 | 22 listed, minus 1 shared |
| Shared mailboxes | 1 | Existing shared mailbox, before HR |
| Discovery mailbox (system) | 1 | Not in the EAC list |
| Distribution lists / mail-enabled security groups | 0 | - |
| Microsoft 365 groups | 12 | - |
| Organisation auditing | On (`AuditDisabled : False`) | - |

- Sarah Mitchell: `PrimarySmtpAddress` `sarah.mitchell@<domain>`, `AuditEnabled True`, `ArchiveStatus None`, no aliases. The `SIP:` entry is for Teams, not email. 
- A search for "HR" found only the Microsoft 365 group `M365-HR`, so `hr@` was free. 

**Knowledge check: <br>User mailbox versus shared mailbox, and why a shared mailbox can be unlicensed.**<br>
A `user mailbox` belongs to one person with their own sign-in. <br>A `shared mailbox` is opened by several licensed users through delegation and has no sign-in of its own. It needs no licence while it stays under 50 GB and has no extras such as an archive or litigation hold. 

---

## Task 17.2: Create the HR shared mailbox

**Concept.** A shared mailbox is reached through delegation. **Full Access** lets a user open it. **Send As** lets them send with its address in From. **Send on behalf** shows "on behalf of" in the message. They are separate permissions.

**Scenario.** HR needs one shared enquiries inbox, used by the HR Manager (Sarah Mitchell) and HR Coordinator (Olivia Brandt), without a shared password.

**Steps**
1. EAC > **Recipients > Mailboxes > Add a shared mailbox**. Name `HR`, email `hr@<domain>`.
2. Open HR > **Delegation**. Add Sarah and Olivia to **Full Access** and **Send as**. Leave **Send on behalf** empty.
3. Microsoft 365 admin center > **Teams & groups > Shared mailboxes > HR > Manage sent items**. Tick both "Copy items sent as this mailbox" and "…on behalf of this mailbox".
4. Entra admin center > **Users > HR > Properties > Settings**. Untick **Account enabled** so nobody can sign in directly.
5. From an outside Gmail account, send "Test mail" to `hr@`.
6. As Olivia, add the shared mailbox in Outlook on the web (**Add shared email account**), open the message, and reply with `hr@` in From. Repeat the sign-in view as Sarah.
7. As Rohan Mehta (no permission), open `outlook.cloud.microsoft/mail/hr@<domain>` in an incognito window.

**Expected result.** Delegates can read and reply as HR; the reply is copied to HR's Sent Items; Rohan is refused; HR itself cannot sign in.

**What I observed**

![Add shared mailbox](screenshots/17.2-add-shared-mailbox-hr.png)
*Add a shared mailbox, display name HR, `hr@`.*

<img src="screenshots/17.2-hr-delegation-before-0.png" alt="Delegation empty" width="500">

<img src="screenshots/17.2-hr-delegation-after-2-2.png" alt="Delegation counts" width="500">

*Delegation before (Send as 0, Full Access 0) and after (Send as 2, Full Access 2).*

![Manage sent items](screenshots/17.2-hr-manage-sent-items.png)
*Both "Copy items sent as" and "on behalf" are ticked.*

![Entra account enabled unticked](screenshots/17.2-entra-hr-account-enabled-unticked.png)
![Sign-in blocked](screenshots/17.2-m365-hr-sign-in-blocked.png)
*Entra shows **Account enabled** unticked; Microsoft 365 Active users shows HR as "Sign-in blocked". These show the blocked status, not an attempted sign-in.*

<img src="screenshots/17.2-gmail-test-mail-to-hr.png" alt="Gmail Test Mail" width="500">
*"Test mail" sent from the outside Gmail account to `hr@` (address masked by Gmail).*

![Olivia adds shared account](screenshots/17.2-olivia-add-shared-account.png)
![Olivia account added](screenshots/17.2-olivia-shared-account-added.png)
![Olivia HR inbox](screenshots/17.2-olivia-hr-inbox-test-mail.png)
*Olivia adds `hr@`, the mailbox appears, and "Test mail" is in HR's Inbox. Personal address redacted.*

![Olivia reply from HR](screenshots/17.2-olivia-reply-from-hr.png)
![Gmail reply received](screenshots/17.2-gmail-reply-from-hr.png)
![HR Sent Items](screenshots/17.2-hr-sent-items-reply.png)
*Olivia's reply draft has **From: `hr@`** (draft saved 20:43). Gmail receives the reply from "HR".*

![Sarah account added](screenshots/17.2-sarah-shared-account-added.png)
![Sarah HR inbox](screenshots/17.2-sarah-hr-inbox-test-mail.png)
*Sarah also opens the HR mailbox and sees the same message.*

![Rohan denied](screenshots/17.2-rohan-hr-access-denied.png)
*Rohan gets "Something went wrong", `BootResult: accessDenied` and `AccessDeniedException` (UTC 2026-12-21 10:15 = 21:15 Melbourne). Client, session and request IDs redacted.*

| Test | Result |
|---|---|
| Email from an outside account to `hr@` | Arrived in the HR mailbox | 
| Sarah and Olivia open the mailbox | Both can open it |
| Reply sent with `hr@` in From | Sent as HR; copy in HR's Sent Items | 
| Rohan Mehta opens the mailbox link | Refused | 
| HR account sign-in | Blocked | 

**Knowledge check: <br>A user can open `hr@` but gets an error when sending from it. Which permission is missing?**<br>
**Send As** (or Send on behalf). Full Access only opens the mailbox. *(Answer written during documentation; the original was left blank.)*

---

## Task 17.3: Build a restricted distribution list

**Concept.** A distribution list broadcasts one message to every member's inbox. Delivery management controls who may send to it.

**Scenario.** HR wants an all-staff announcements address that only HR can send to.

**Steps**
1. EAC > **Groups > Add a group**. Group type **Distribution**.
2. Owner: Sarah Mitchell. Members: Sarah, Olivia, Rohan Mehta, Emily Tran.
3. Name `All Staff Announcements`, email `all-staff@<domain>`. Joining and leaving: **Closed**.
4. Open the group > **Settings > Delivery management**. Choose **Only allow messages from people inside my organization**, then **Specified senders**: Sarah and Olivia.
5. Send test mail as Sarah, as Rohan, and from the outside Gmail account.

**Expected result.** Only Sarah and Olivia can send; everyone else gets a non-delivery report.

**What I observed**

![Group type](screenshots/17.3-dl-group-type-distribution.png)
![Owner](screenshots/17.3-dl-owner-sarah.png)
![Members](screenshots/17.3-dl-members.png)
![Review](screenshots/17.3-dl-review.png)
*Screenshots: type Distribution, owner Sarah, four members, review page showing `all-staff@`*

![Delivery management](screenshots/17.3-dl-delivery-management.png)
*"Only allow messages from people inside my organization" with specified senders Sarah Mitchell and Olivia Brandt.*

![Sarah composes](screenshots/17.3-sarah-compose-to-all-staff.png)
![Rohan receives](screenshots/17.3-rohan-inbox-sarah-message.png)
*Sarah's message "Test mail to all-staff Distribution Group" arrives in Rohan's inbox at 10:38 PM, addressed to All Staff Announcements.*

![Rohan blocked](screenshots/17.3-rohan-no-permission-error.png)
![Rohan NDR](screenshots/17.3-rohan-ndr-sender-not-allowed.png)
*Rohan's compose shows "You don't have permission to send to `all-staff@`". A later test ("Test Message", 22/12/2026 9:58 AM) produced an "Undeliverable" report: "Sender not allowed".*

<img src="screenshots/17.3-gmail-compose-outsider.png" alt="Outsider compose" width="500">

<img src="screenshots/17.3-gmail-ndr-sender-not-allowed.png" alt="Outsider NDR" width="500">

*The outside sender writes to `all-staff@` and receives an NDR from `postmaster@<tenant>`*

| Sender | Result | 
|---|---|
| Sarah | Delivered to all members | 
| Rohan | Blocked: Outlook refused the send; a later test gave an NDR | 
| Outside account | Blocked: NDR from `postmaster@` |

**Knowledge check: when would you use a shared mailbox instead of a distribution list?**
When a team needs one collaborative inbox with shared reply history (HR enquiries). Use a distribution list to broadcast one message to many inboxes; it stores nothing at the list address. *(Answer written during documentation; the original was left blank.)*

---

## Task 17.4: Run a message trace

**Concept.** A message trace follows a message through Exchange Online: received, processed, expanded, delivered or failed. It shows hand-off to the mailbox, not whether anyone saw the message.

**Scenario.** A staff member asks, "Did my announcement go out, and why did the other one bounce?"

**Steps**
1. EAC > **Mail flow > Message trace > Start a trace**. Search by recipient `all-staff@` for the last few days.
2. Open each result to read the events and the error text.
3. Confirm in PowerShell (output is in UTC):
   ```powershell
   Get-MessageTraceV2 -RecipientAddress all-staff@<domain> | Format-Table Received, SenderAddress, Status, Subject
   Get-MessageTraceV2 -SenderAddress sarah.mitchell@<domain> | Format-Table Received, RecipientAddress, Status
   ```

**Expected result.** Sarah's message expanded and delivered; Rohan's and the outsider's failed with different reasons.

**What I observed**

![Trace results](screenshots/17.4-message-trace-results.png)
*3 items: Rohan Failed, Sarah Expanded, outside sender Failed.*

![Trace details](screenshots/17.4-message-trace-details.png)
*Sarah: Received, Processed, Delivered, with Receive/Submit/Expand DL events. Rohan: Not delivered, **550 5.7.124 RESOLVER.RST.RestrictedToGroupPermission**, NDR sent. Outside sender: Not delivered, "doesn't allow messages from external senders". The outside sender's Fail "Reason"*

![PowerShell trace](screenshots/17.4-get-messagetracev2-powershell.png)
![Per recipient](screenshots/17.4-trace-per-recipient-delivered.png)
*`Get-MessageTraceV2` summary, and the per-recipient view: `all-staff` Expanded, then emily.tran, olivia.brandt, rohan.mehta and sarah.mitchell each Delivered.*

| Sender | Status | Reason | 
|---|---|---|
| Sarah (21 Dec) | Delivered (list expanded) | Allowed sender; 4 members each Delivered |
| Rohan (22 Dec local) | Not delivered | `550 5.7.124 RESOLVER.RST.RestrictedToGroupPermission`: only specified senders |
| Outside sender (21 Dec) | Not delivered | External senders not allowed. Code `550 5.7.133 RESOLVER.RST.SenderNotAuthenticatedForGroup` | 

- A trace proves hand-off, not visibility. It does not show message bodies.
- Traces go back 10 days.

**Knowledge check: <br>a trace says Delivered, but the user can't find the email. Name two places or causes to check.**<br>
Junk Email and Quarantine; also Deleted Items, Archive, or an inbox/forwarding rule that moved it. *(Answer written during documentation; the original was left blank.)*

---

## Task 17.5: Troubleshoot two tickets

**Concept.** Use what the inventory, permissions and traces showed to find the cause, fix it safely, and say what was and was not verified.

### Ticket #SCS-018: "Email to HR bounced."

![HR no alias](screenshots/17.5-hr-shared-mailbox-no-alias.png)
*HR in the Shared mailboxes flyout: Aliases **None**, primary `hr@`; sent items copied; members Olivia and Sarah; Read and manage 2, Send as 2, Send on behalf 0.*

![Alias added](screenshots/17.5-hr-alias-added.png)
*Edit email addresses: primary `hr@`, alias `human.resources@<domain>` added.*

![Alias test mail](screenshots/17.5-sarah-alias-test-received.png)
*In Sarah's Outlook, "test mail to human.resources" from Rohan Mehta (To: HR, 11:13) and "test mail to alias".*

![Get-Mailbox](screenshots/17.5-get-mailbox-alias-powershell.png)
`Get-Mailbox hr@<domain> | Format-List PrimarySmtpAddress, EmailAddresses` returns `{smtp:human.resources@<domain>, SMTP:hr@<domain>}`. Capital `SMTP:` is the primary, lowercase `smtp:` the alias.

| Field | Entry |
|---|---|
| Incident | Email to `human.resources@` bounced |
| Investigation | Test to `human.resources@` returned a non-delivery report (recipient not found). *(From my notes; the bounce was not screenshotted.)* The "Aliases: None" screenshot shows no such address existed |
| Root cause | The address did not exist. HR's only address was `hr@` |
| Resolution | Told staff to use `hr@`; added `human.resources@` as an alias on the HR shared mailbox, `hr@` kept as primary |
| Verification | Test mail to the alias arrived (screenshot); `Get-Mailbox` shows `hr@` primary and the alias |
| Status | Resolved. Alias **kept** (as of the screenshots) |

**Two fixes:** (1) add an alias: one inbox, no new address to manage (done); (2) tell staff to use `hr@` and add nothing.

**Knowledge check:<br>Why is an alias better than a second shared mailbox for `human.resources@`?**<br>
It gives one inbox, one set of permissions and one reply history. A second mailbox would split the mail and double the delegation to maintain.

### Ticket #SCS-019: "I sent an email to all-staff last week and some people say they never got it."

| Field | Entry |
|---|---|
| Incident | Mail sent to `all-staff@` reportedly not received by some members |
| Investigation order | 1) Confirm which recipients are affected and that they were members at send time. 2) Trace by sender and subject within the 10-day window: list expanded, each member Delivered. 3) Ask recipients to search all folders by sender and subject; check Junk, Deleted, Archive, Quarantine. 4) Check inbox and forwarding rules per affected user |
| Root cause (probable) | No transport failure; mail reached each mailbox. Likely filtered, moved by a rule, or overlooked on the recipient side. **Not confirmed** |
| Resolution | Recipients asked to search all folders and check Outlook on the web. **Outcome: not determined; no recipient report in my notes** |
| Verification | Trace of Sarah's message shows Delivered to all 4 mailboxes (screenshot). Visibility to each recipient not confirmed. No screenshot for the ticket itself |
| Status | Pending user confirmation |

If the message is in no folder, quarantine or rule, escalate with the trace evidence rather than guessing.

---

## Expected outcome
A documented recipient inventory, an HR shared mailbox that only delegates can use, a distribution list that only HR can send to, traces that explain each delivery outcome, and two tickets written up with their limits stated.

## Results summary

| Item | Result |
|---|---|
| Recipient inventory | 22 mailboxes, 12 M365 groups (screenshots); other counts from notes |
| HR shared mailbox | Created; 2 delegates; sign-in blocked; Rohan refused |
| Send as HR | Shown for Olivia's reply |
| `all-staff@` | Sarah delivered; Rohan and outsider blocked |
| Trace | 3 traces explained; 5.7.124 shown; 5.7.133|
| #SCS-018 | Resolved with alias |
| #SCS-019 | Pending user confirmation |

## Security considerations
- Shared mailbox sign-in is blocked, so access is only through delegation, which is easy to review and remove.
- Full Access and Send As are separate permissions and were granted deliberately to two named users.
- The distribution list is restricted to named senders and rejects external mail, so it cannot be used to spoof staff announcements.
- A shared mailbox that needs an archive or litigation hold (likely for HR records) needs a licence.
- Message traces show senders, recipients and subjects, but not message bodies.
- Leftover members in older groups (such as `M365-HR`) are an access-review finding worth checking.
- Mail sent to internal recipients is auto-labelled **General\All Employees (unrestricted)**; this appears in the screenshots but was not part of the lab.
- Tenant name, personal email addresses, message IDs, trace IDs and IP addresses are kept out of this repository. Screenshots have the personal address and browser diagnostic IDs redacted.

## Troubleshooting
For a bounce, read the error code in the non-delivery report first (`5.7.124` and `5.7.133` are sender restrictions on a group). For "delivered but missing", check Junk, Quarantine, other folders and rules. If a trace returns nothing, check the date range (10 days at most) and the time zone, then wait a few minutes for new messages. New permissions and groups can take up to an hour to apply. A user without permission sees `accessDenied` when opening a shared mailbox.


## What I learned
- Recipient types differ in licensing and capability: user, shared, discovery, group and list.
- Full Access and Send As are separate permissions, and both are usually needed.
- A distribution list can be restricted to named senders, and the error codes show which restriction fired.
- A trace proves hand-off to the mailbox, not that the user saw the message.
- Portal, PowerShell and Outlook can show different clocks for the same event.
- An alias gives a second address without a second mailbox.

