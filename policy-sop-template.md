# SOP: User Access Management & Quarterly Access Review

> **Simulated environment — fictional training data only.**
> Northside Family Clinic (fictional, 25 staff). Adapt before any real use.

| Field | Detail |
|---|---|
| Document ID | SOP-SEC-001 |
| Version | 1.0 — 30 December 2026 |
| Owner | Practice Manager (Security Official) |
| Approver | Clinic Owners |
| Applies to | Cloud EHR, Microsoft 365, billing system, patient portal admin, VPN, MSP remote access |
| Review cycle | Annually, or after an incident/org change |
| HIPAA references | 164.308(a)(3), 164.308(a)(4), 164.312(a)(1), 164.312(d) |

## 1. Purpose
Ensure only authorized staff can access ePHI, access matches each person's job
role (least privilege), accounts are removed promptly when staff leave, and
access is reviewed every quarter with documented sign-off.

## 2. Roles
- **Practice Manager:** approves access, owns this SOP, signs quarterly reviews.
- **Clinical Lead:** approves clinical EHR roles.
- **MSP IT Lead:** creates/changes/disables accounts, provides user reports.
- **All staff:** use only their own account, report suspected misuse immediately.

## 3. Account rules
1. Every user has a **unique ID** — shared logins are prohibited.
2. **MFA is required** for EHR, Microsoft 365, VPN, and remote access.
3. Access is **role-based**: Provider, RN/MA, Front Desk, Billing, Manager, IT Admin.
4. Administrator access is limited to the Practice Manager and MSP IT Lead,
   break-glass EHR access triggers an alert and next-day review.
5. Workstations auto-lock after 5 minutes, EHR auto-logoff after 10 minutes.

## 4. Joiner process (new staff)
1. Practice Manager submits access request (name, role, start date, systems).
2. MSP creates accounts with least-privilege role, MFA enrolled on day one.
3. New hire completes HIPAA/security training within 30 days.
4. Evidence: access request + training record filed in `GRC Evidence`.

## 5. Mover process (role change)
1. Manager notifies MSP before the change takes effect.
2. Old role permissions are removed the same day new ones are added.
3. Evidence: updated access request noting removed and added roles.

## 6. Leaver process (departures)
1. Manager notifies MSP **before or on the last working day**.
2. MSP disables EHR, Microsoft 365, billing, VPN, and portal access **within
   24 hours** of departure (immediately for involuntary termination).
3. Mailbox/OneDrive ownership transfers to the Practice Manager, devices and
   keys are collected and logged.
4. Evidence: signed leaver checklist + disabled-account confirmation.

## 7. Quarterly access review
1. MSP exports user lists for EHR, Microsoft 365, and billing each quarter.
2. Practice Manager and Clinical Lead verify each user: still employed, correct
   role, MFA enabled, no dormant accounts (90+ days unused = disable).
3. Discrepancies are corrected within 5 business days.
4. Reviewers sign and date the review, it is filed as audit evidence.

## 8. Exceptions and enforcement
Exceptions need written Practice Manager approval with an expiry date (max 30
days) and are logged. Violations (shared passwords, accessing records without a
work reason) follow the clinic's sanction policy, up to termination.

## 9. Related documents
Risk register (R-01, R-03, R-04) · Evidence checklist · Incident response plan ·
Vendor register / BAAs.
