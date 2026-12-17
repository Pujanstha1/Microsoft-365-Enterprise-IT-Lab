# Architecture

Diagrams are written in Mermaid and render on GitHub. They show the environment as built so far; planned components are marked.

## 1. Identity lifecycle
```mermaid
flowchart TD
  HR[HR request] --> Create[Create user in Entra ID<br/>Department, Company name,<br/>Job title, Manager, Usage location]
  Create --> Dyn[Dynamic groups evaluate attributes<br/>SG-SCS-Dyn-AllStaff, Dyn-Finance, Dyn-Managers]
  Dyn --> Lic[Group-based licence<br/>Microsoft 365 E5]
  Create --> Assigned[Manual: assigned department group<br/>SG-SCS-Department]
  Lic --> Mailbox[Mailbox, Teams, OneDrive provisioned]
  Create --> TAP[Temporary Access Pass issued<br/>after identity check]
  TAP --> MFA[User registers Microsoft Authenticator]
  MFA --> SSPR[Self-service password reset available]
  Leaver[Leaver request] --> Cut[Disable account, revoke sessions,<br/>remove authentication methods]
  Cut --> Hand[Shared mailbox + OneDrive access<br/>handed to manager]
  Hand --> Release[Change Company name to Former Employee<br/>licence released, assigned groups removed]
```

## 2. Groups and licensing
```mermaid
flowchart LR
  Users[Staff accounts<br/>Company name = Southern Cross Solutions] --> All[SG-SCS-Dyn-AllStaff]
  Users --> Fin[SG-SCS-Dyn-Finance<br/>Department = Finance]
  Users --> Mgr[SG-SCS-Dyn-Managers<br/>Job title contains Manager]
  All --> E5[Microsoft 365 E5 licence]
  All --> TAPp[Temporary Access Pass policy target]
  All --> SSPRp[SSPR scope]
  Dept[SG-SCS-IT, HR, Finance, Sales,<br/>Marketing, Operations, CustomerSupport<br/>assigned manually] --> Future[Future: SharePoint and Teams permissions]
  Em[SG-SCS-Emergency-Access] --> Pk[Passkey policy target]
  Em --> Excl[Future: Conditional Access exclusion]
```

## 3. Administrative access model
```mermaid
flowchart TD
  GA[Global Administrators<br/>2 named accounts] --- BG[Emergency access accounts<br/>2 cloud-only, unlicensed]
  GA --> Priya[Priya Nair<br/>Helpdesk Administrator]
  Priya -->|can reset| Std[Standard user passwords]
  Priya -. blocked .-> Adm[Administrator accounts]
```

## 4. Security controls
```mermaid
flowchart LR
  Done[Implemented<br/>Emergency accounts, role model,<br/>TAP, SSPR, offboarding procedure] --> Next[Lab 08-09<br/>Conditional Access: MFA,<br/>legacy authentication block]
  Next --> Risk[Lab 10<br/>Identity Protection]
  Risk --> Dev[Labs 11-14<br/>Intune compliance and<br/>device-based access]
  Dev --> Sec[Labs 15-16<br/>Defender and Purview]
```

*Planned components are shown in the last diagram and in the emergency-group exclusion; they are not yet configured.*
