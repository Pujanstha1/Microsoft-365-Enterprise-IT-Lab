# Lab 03: Users and Groups

**Company:** Southern Cross Solutions (fictional) · **Role:** Junior IT Support Engineer · **Date:** 16 Dec 2026

## Overview
Users and groups are the foundation of Microsoft 365 administration. Licences, file access, Teams membership and security policies are usually granted to **groups**, so accounts need accurate attributes and groups need accurate members. This lab bulk-creates 20 employees from a CSV, builds assigned department groups and dynamic groups, then tests and troubleshoots them.

## Business scenario
HR sends 20 approved new-starter requests across seven departments. IT must create the accounts, organise them into groups for later licensing and access, and keep membership accurate when people change roles.

## Objectives
- Create users in bulk with PowerShell and Microsoft Graph, with consistent attributes.
- Create assigned security groups per department.
- Create dynamic groups with membership rules.
- Understand how data quality affects automated membership.
- Run a troubleshooting ticket end to end.

## Tools and prerequisites
- Microsoft Entra admin center (entra.microsoft.com) and Microsoft 365 admin center
- PowerShell with the Microsoft Graph PowerShell module, and a CSV file
- An admin account able to create users and groups
- Microsoft Entra ID P1 or P2 for dynamic groups (included in E5)

## Lab tasks

| Task | What it covers | Result |
|---|---|---|
| 3.1 | Prepare the roster and check for name clashes | No clashes |
| 3.2 | Create the 20 users and set managers | 20 created |
| 3.3 | Create department security groups | 7 groups |
| 3.4 | Create dynamic groups | 3 groups |
| 3.5 | Prove dynamic membership and troubleshoot | Ticket resolved |

---

## Task 3.1: Prepare the roster and check for collisions

### Concept
| Attribute | Meaning | Example |
|---|---|---|
| User principal name (UPN) | Sign-in name | priya.nair@yourtenant.onmicrosoft.com |
| Mail nickname (alias) | The part before the @ | priya.nair |
| Display name | What people see in Outlook and Teams | Priya Nair |

Two attributes drive automation later. **Department** powers dynamic groups, and **Usage location** is required before a licence can be assigned. If department text varies ("Finance", "Finance Dept"), a rule will not match, so the spelling must be identical.

### Scenario
HR sends the list of new starters. Before creating anything, check that none clashes with an existing account.

### Step 1: Create the CSV
Save this as `scs-users.csv` (UTF-8):

```csv
GivenName,Surname,DisplayName,Alias,Department,JobTitle,City,ManagerAlias
Daniel,Whitfield,Daniel Whitfield,daniel.whitfield,IT,IT Manager,Melbourne,
Priya,Nair,Priya Nair,priya.nair,IT,Service Desk Analyst,Melbourne,daniel.whitfield
Marcus,Chen,Marcus Chen,marcus.chen,IT,Security Analyst,Melbourne,daniel.whitfield
Sarah,Mitchell,Sarah Mitchell,sarah.mitchell,HR,HR Manager,Melbourne,
Olivia,Brandt,Olivia Brandt,olivia.brandt,HR,HR Coordinator,Melbourne,sarah.mitchell
Rohan,Mehta,Rohan Mehta,rohan.mehta,Finance,Finance Manager,Melbourne,
Emily,Tran,Emily Tran,emily.tran,Finance,Accountant,Melbourne,rohan.mehta
Jack,Donnelly,Jack Donnelly,jack.donnelly,Finance,Accounts Payable Officer,Melbourne,rohan.mehta
Hannah,Cooper,Hannah Cooper,hannah.cooper,Sales,Sales Manager,Melbourne,
Tom,Nguyen,Tom Nguyen,tom.nguyen,Sales,Account Executive,Melbourne,hannah.cooper
Aisha,Rahman,Aisha Rahman,aisha.rahman,Sales,Account Executive,Melbourne,hannah.cooper
Ben,Kowalski,Ben Kowalski,ben.kowalski,Sales,Sales Coordinator,Melbourne,hannah.cooper
Zoe,Papadopoulos,Zoe Papadopoulos,zoe.papadopoulos,Marketing,Marketing Manager,Melbourne,
Ethan,Lowe,Ethan Lowe,ethan.lowe,Marketing,Digital Marketing Specialist,Melbourne,zoe.papadopoulos
Michael,Sutherland,Michael Sutherland,michael.sutherland,Operations,Operations Manager,Melbourne,
Grace,Liu,Grace Liu,grace.liu,Operations,Logistics Coordinator,Melbourne,michael.sutherland
Harrison,Webb,Harrison Webb,harrison.webb,Operations,Project Coordinator,Melbourne,michael.sutherland
Chloe,Anderson,Chloe Anderson,chloe.anderson,Customer Support,Support Team Leader,Melbourne,
Nikhil,Sharma,Nikhil Sharma,nikhil.sharma,Customer Support,Support Officer,Melbourne,chloe.anderson
Mia,Fernandez,Mia Fernandez,mia.fernandez,Customer Support,Support Officer,Melbourne,chloe.anderson
```

![The 20-user roster in scs-users.csv](images/02-users-csv.png)

### Step 2: Confirm the row count
```powershell
(Import-Csv .\scs-users.csv).Count
```

### Step 3: Run a read-only collision check
```powershell
Connect-MgGraph -Scopes "User.Read.All","Organization.Read.All"

$csv      = Import-Csv .\scs-users.csv
$existing = Get-MgUser -All -Property DisplayName,UserPrincipalName,MailNickname
$found    = $false

foreach ($u in $csv) {
  $hit = $existing | Where-Object { $_.MailNickname -eq $u.Alias -or $_.DisplayName -eq $u.DisplayName }
  if ($hit) { "COLLISION: $($u.DisplayName)"; $found = $true }
}
if (-not $found) { "No collisions found" }

# Initial domain, used for every UPN in Task 3.2
(Get-MgOrganization).VerifiedDomains | Where-Object IsInitial | Select-Object Name
```

**Result:** 20 rows, no collisions, and the tenant's `.onmicrosoft.com` domain returned.

![PowerShell collision check returning no collisions](images/03-collision-check.png)

**Knowledge check:** *Why must Department spelling be identical?* <br>Dynamic rules compares the text, so a different spelling leaves the user out of the group. For example, if the department text varies ("Finance", "finance dept"), a dynamic group rule won't match, so the spelling has to be identical every time.

---

## Task 3.2: Create the 20 users

### Concept
`New-MgUser` creates one user per call, so the script loops over the CSV. Each account gets a random temporary password that must be changed at first sign-in. Managers are set in a second pass, because a manager must exist before anyone can report to them.

### Scenario
The new-starter requests are approved and the accounts are needed in bulk.

### Option A: One user at a time (admin center)
Suitable for one or two users: <br>**Microsoft 365 admin center → Users → Active users → Add a user**, enter the details, and assign a licence there if required.

![Adding a single user in the Microsoft 365 admin center](images/01-add-user-gui.png)

### Option B: Bulk creation with PowerShell (used for this lab)


#### Part A: Create the users
```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"

$domain = "<yourtenant>.onmicrosoft.com"
$csv    = Import-Csv .\scs-users.csv
$rng    = [Security.Cryptography.RandomNumberGenerator]::Create()

function New-TempPassword {
  # Example character set; the one used in the lab is masked
  $chars = 'the.temp.password.used.while.creating.users.was.placed.here'
  $bytes = New-Object byte[] 16
  $rng.GetBytes($bytes)
  'Aa1!' + (-join ($bytes | ForEach-Object { $chars[$_ % $chars.Length] }))
}

$results = foreach ($u in $csv) {
  $tempPass = New-TempPassword
  try {
    $new = New-MgUser -ErrorAction Stop `
      -AccountEnabled `
      -DisplayName $u.DisplayName -GivenName $u.GivenName -Surname $u.Surname `
      -MailNickname $u.Alias -UserPrincipalName "$($u.Alias)@$domain" `
      -Department $u.Department -JobTitle $u.JobTitle -City $u.City `
      -Country "Australia" -UsageLocation "AU" -CompanyName "Southern Cross Solutions" `
      -PasswordProfile @{ Password = $tempPass; ForceChangePasswordNextSignIn = $true }
    [pscustomobject]@{ UPN = $new.UserPrincipalName; TempPassword = $tempPass }
  } catch {
    Write-Warning "FAILED: $($u.DisplayName) - $($_.Exception.Message)"
  }
}

$results | Export-Csv "$HOME\scs-initial-passwords.csv"
"Created: $($results.Count)"
```

#### Part B: Set managers
```powershell
foreach ($u in ($csv | Where-Object ManagerAlias)) {
  $uid = (Get-MgUser -UserId "$($u.Alias)@$domain").Id
  $mid = (Get-MgUser -UserId "$($u.ManagerAlias)@$domain").Id
  Set-MgUserManagerByRef -UserId $uid -BodyParameter @{ '@odata.id' = "https://graph.microsoft.com/v1.0/users/$mid" }
}
```

#### Part C: Verify
```powershell
(Get-MgUser -All).Count

Get-MgUser -All -Property DisplayName,Department,CompanyName |
  Where-Object CompanyName -eq 'Southern Cross Solutions' |
  Group-Object Department | Select-Object Name, Count
```

**Result:** 20 users created. The tenant has **74 users** (52 existing, 2 emergency accounts, 20 new).

| Department | Users |
|---|---|
| IT | 3 |
| HR | 2 |
| Finance | 3 |
| Sales | 4 |
| Marketing | 2 |
| Operations | 3 |
| Customer Support | 3 |

![Bulk creation output: 20 users created, with counts by department](images/04-bulk-create-output.png)

Then, in **Entra ID → Users → Priya Nair**, confirm that **Manager** shows `Daniel Whitfield`.

![Priya Nair showing Daniel Whitfield as manager](images/05-manager-check.png)

**Knowledge check:** *Why force a password change at first sign-in?* <br>So that only the user knows the password; the generated one has been seen by an admin and stored in a file.

---

## Task 3.3: Create department security groups

### Concept
An **assigned** group has a member list that an administrator maintains by hand.

### Scenario
Each department needs a group for later licensing and access.

### Steps
1. Go to **Entra ID → Groups → All groups → New group**.
2. **Group type:** Security.
3. **Group name:** `SG-SCS-<Department>`, for example `SG-SCS-Finance`.
4. **Group description:** for example "Southern Cross Solutions - Finance department".
5. **Membership type:** Assigned.
6. Under **Members**, select that department's users, then select **Create**.

![Creating the assigned group SG-SCS-Finance](images/06-new-assigned-group.png)

7. Repeat for the other departments.

| Group | Members |
|---|---|
| `SG-SCS-IT` | Daniel, Priya, Marcus |
| `SG-SCS-HR` | Sarah, Olivia |
| `SG-SCS-Finance` | Rohan, Emily, Jack |
| `SG-SCS-Sales` | Hannah, Tom, Aisha, Ben |
| `SG-SCS-Marketing` | Zoe, Ethan |
| `SG-SCS-Operations` | Michael, Grace, Harrison |
| `SG-SCS-CustomerSupport` | Chloe, Nikhil, Mia |

**Result:** seven department groups. With `SG-SCS-Emergency-Access` from `Lab 02`, there are 8 `SG-SCS` groups.

![The eight assigned SG-SCS groups](images/07-assigned-groups.png)

8. Verify: open **SG-SCS-Finance → Members** and check it contains Rohan, Emily and Jack.

![SG-SCS-Finance members](images/08-finance-members.png)

---

## Task 3.4: Create dynamic groups

### Concept
A dynamic group has no hand-maintained list. You write a **rule**, and Entra evaluates it against user attributes. <br>Common operators are 
  - `-eq`, 
  - `-contains`, 
  - `and` and `or`. 

Each member is meant to hold a licence that includes Entra ID P1, which is covered in Lab 04.

### Scenario
The manager says: "I don't want to maintain lists by hand. Give me groups that update themselves."

### Steps
1. Go to **Entra ID → Groups → All groups → New group**.
2. **Group type:** Security. **Group name:** `SG-SCS-Dyn-AllStaff`.
3. **Membership type:** change from Assigned to **Dynamic User**.

![Creating the dynamic group SG-SCS-Dyn-AllStaff](images/09-new-dynamic-group.png)

4. Select **Add dynamic query**, open **Rule syntax** and select **Edit**.
5. Paste the rule, select **OK**, then **Save** and **Create**.
6. Repeat for the other two groups.

| Group | Rule | Members |
|---|---|---|
| `SG-SCS-Dyn-AllStaff` | `(user.companyName -eq "Southern Cross Solutions")` | 20 |
| `SG-SCS-Dyn-Finance` | `(user.department -eq "Finance") and (user.companyName -eq "Southern Cross Solutions")` | 3 |
| `SG-SCS-Dyn-Managers` | `(user.jobTitle -contains "Manager") and (user.companyName -eq "Southern Cross Solutions")` | 6 |

The six managers are Daniel, Sarah, Rohan, Hannah, Zoe and Michael. Chloe is a *Support Team Leader*, so the rule does not include her. Rules match attribute text, not reporting lines.

![The three dynamic groups](images/10-dynamic-groups.png)

### Verify
1. Wait up to about 10 minutes.
2. On each group's **Overview**, check **Membership processing** shows **Update complete**.
3. Open **Members** and compare with the expected count.

**Result:** AllStaff 20, Finance 3, Managers 6. Total groups in the tenant: **37**.

![SG-SCS-Dyn-Finance members](images/11-dyn-finance-members.png)

---

## Task 3.5: Prove dynamic membership, then troubleshoot

### Scenario A: Department move
HR moves Emily Tran from Finance to Sales.

1. Go to **Entra ID → Users → Emily Tran → Edit properties → Job Information**.
2. Change **Department** to `Sales` and select **Save**.

![Changing Emily Tran's Department to Sales](images/12-emily-department-change.png)

3. Wait a few minutes, then check the member list of each group.

| Group | Type | After the move |
|---|---|---|
| `SG-SCS-Dyn-Finance` | Dynamic | Emily removed automatically (2 members) |
| `SG-SCS-Finance` | Assigned | Emily still a member |
| `SG-SCS-Sales` | Assigned | Emily not added |

4. Change **Department** back to `Finance` and save. The dynamic group returns to 3 members.

<!-- Add screenshot here: SG-SCS-Dyn-Finance with 2 members -->

**Takeaway:** only the dynamic group follows the attribute. Assigned groups need a manual change, otherwise a user keeps access from their old role.

### Scenario B: Ticket #SCS-003
> "Jack Donnelly can't open the Finance shared resources. He was fine yesterday."

#### Reproduce the fault
On **Jack Donnelly → Edit properties → Job Information**, set **Department** to `Finanace` (a deliberate typo), save, and wait a few minutes.

#### Investigate
| Step | Check | What it tells you |
|---|---|---|
| 1 | `SG-SCS-Dyn-Finance` → Members | Whether Jack is still in the group |
| 2 | Jack's profile → Groups | Which groups he currently belongs to |
| 3 | Dynamic membership rules → Validate Rules → add Jack | Whether he satisfies the rule |
| 4 | Jack's profile → Properties → Department | The value the rule is reading |

#### Resolve and verify
1. Set **Department** back to `Finance` and save.
2. Wait a few minutes.
3. Confirm Jack reappears in `SG-SCS-Dyn-Finance` (3 members).

<!-- Add screenshots here: the typo, the Validate Rules result, and the restored member list -->

#### Ticket record
| Field | Entry |
|---|---|
| Incident | Jack Donnelly lost access to Finance resources |
| Investigation | Checked dynamic group membership, his group list, his Department attribute, and ran Validate Rules |
| Root cause | Department set to `Finanace`, so the dynamic rule no longer matched |
| Resolution | Corrected the attribute to `Finance` |
| Verification | Jack reappeared in `SG-SCS-Dyn-Finance` (3 members) |
| Status | Resolved |

---

## Assigned vs dynamic groups
| | Assigned | Dynamic |
|---|---|---|
| Membership | Added and removed by an admin | Calculated from a rule |
| Role change | Manual update | Automatic, after processing |
| Main risk | Stale access | Wrong attribute data |
| Licensing | No P1 needed | Entra ID P1 or P2 |

## Troubleshooting guide
| Symptom | Check |
|---|---|
| User missing from a dynamic group | Attribute spelling, then Validate Rules |
| Group is empty or slow to update | Membership processing status, and the property names in the rule (`user.department`) |
| Script reports `FAILED` for a user | The warning message, and whether the UPN already exists |
| Licence cannot be assigned | Usage location is set |

## Outcome
20 correctly attributed users, seven department groups and three self-maintaining dynamic groups, ready for group-based licensing in Lab 04.

## Security considerations
- Temporary passwords are random, forced to change at first sign-in, and kept out of source control.
- Dynamic rules include a `companyName` condition so existing accounts are not captured by accident.
- Access is granted to groups, not individuals, so offboarding and role changes are a membership change.
- Users are unlicensed at this stage, so no mailboxes or services exist yet.

## What I learned
- Bulk user creation with Microsoft Graph PowerShell, and why attribute consistency matters.
- The difference between assigned and dynamic membership, and the admin effort each involves.
- How a single-character data error can remove a user's access, and how to diagnose it with Validate Rules.
- Why `UsageLocation` is set at creation (needed for licensing).
