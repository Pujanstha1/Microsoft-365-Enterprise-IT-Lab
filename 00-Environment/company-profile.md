# Company Profile: Southern Cross Solutions

## Scenario
Southern Cross Solutions is a fictional Melbourne-based company of 20 employees. It has no on-premises directory: identity, email, collaboration and (in later labs) device management all run in a single Microsoft 365 tenant. I joined as the Junior IT Support Engineer, and every lab is written as a real ticket or project from that role.

## Departments
| Department | Headcount | Manager / lead | Roles |
|---|---|---|---|
| IT | 3 | Daniel Whitfield (IT Manager) | Service Desk Analyst, Security Analyst |
| HR | 2 | Sarah Mitchell (HR Manager) | HR Coordinator |
| Finance | 3 | Rohan Mehta (Finance Manager) | Accountant, Accounts Payable Officer |
| Sales | 4 | Hannah Cooper (Sales Manager) | Account Executives, Sales Coordinator |
| Marketing | 2 | Zoe Papadopoulos (Marketing Manager) | Digital Marketing Specialist |
| Operations | 3 | Michael Sutherland (Operations Manager) | Logistics Coordinator, Project Coordinator |
| Customer Support | 3 | Chloe Anderson (Support Team Leader) | Support Officers |

Total: 20 employees, of whom 6 hold a "Manager" job title (the rule behind the dynamic group `SG-SCS-Dyn-Managers`).

## Reporting lines
```mermaid
flowchart TD
  D[Daniel Whitfield<br/>IT Manager] --> P[Priya Nair<br/>Service Desk Analyst]
  D --> M[Marcus Chen<br/>Security Analyst]
  S[Sarah Mitchell<br/>HR Manager] --> O[Olivia Brandt<br/>HR Coordinator]
  R[Rohan Mehta<br/>Finance Manager] --> E[Emily Tran<br/>Accountant]
  R --> J[Jack Donnelly<br/>Accounts Payable Officer]
  R --> L[Lucy Harper<br/>Accountant - leaver, Lab 07]
  H[Hannah Cooper<br/>Sales Manager] --> T[Tom Nguyen]
  H --> A[Aisha Rahman]
  H --> B[Ben Kowalski]
  Z[Zoe Papadopoulos<br/>Marketing Manager] --> Et[Ethan Lowe]
  Mi[Michael Sutherland<br/>Operations Manager] --> G[Grace Liu]
  Mi --> Ha[Harrison Webb]
  C[Chloe Anderson<br/>Support Team Leader] --> N[Nikhil Sharma]
  C --> F[Mia Fernandez]
```

## IT function and administrative access
| Person or account | Role in the lab | Entra role |
|---|---|---|
| Two named admin accounts | Tenant owners | Global Administrator (2) |
| Two emergency access accounts | Break-glass recovery | Global Administrator (permanent, cloud-only, unlicensed) |
| Priya Nair | Service desk analyst | Helpdesk Administrator |
| Marcus Chen | Security analyst (reviews sign-ins) | None yet. Planned: Security Reader |
| Daniel Whitfield | IT manager | None yet. Planned: User Administrator |

## People used in lab scenarios
| Person | Used for |
|---|---|
| Priya Nair | First sign-in test (Lab 04), delegated password reset (Lab 06) |
| Marcus Chen | Password reset and self-service reset (Lab 06), message recipient |
| Emily Tran and Jack Donnelly | Dynamic-group behaviour test and attribute-typo ticket (Lab 03) |
| Lucy Harper | Onboarded with a Temporary Access Pass (Lab 05), offboarded (Lab 07) |
| Rohan Mehta | Manager who receives the leaver's mailbox and OneDrive (Lab 07) |
| Ben Kowalski | Disabled-account ticket (Lab 06) |
