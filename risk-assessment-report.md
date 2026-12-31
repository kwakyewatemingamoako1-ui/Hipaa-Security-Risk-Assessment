# HIPAA Security Risk Assessment Report — Northside Family Clinic (Fictional)

> **Simulated environment — fictional training data only.** No real PHI.

**Date:** 30 December 2026 | **Assessor:** Kwakyewa Teming Amoako | **Version:** 1.0
**Reviewers (fictional roles):** Practice Manager, Clinical Lead, MSP IT Lead

## 1. Executive summary
This assessment reviewed how a fictional 25-staff outpatient clinic protects
electronic PHI (ePHI) in its cloud EHR, Microsoft 365, billing system, patient
portal, endpoints, backups, vendors, and office. Overall posture is **moderate
but fragile**: the cloud platforms provide strong baseline security, yet basic
controls — MFA for all users, timely account removal, tested backups, and audit
log review — are incomplete. Twelve risks were scored: **1 Critical, 9 High,
and 2 Medium**. The top three recommendations are (1) enforce MFA for every
remote, EHR, and Microsoft 365 account within 30 days, (2) implement a
joiner/mover/leaver checklist with quarterly access reviews, and (3) complete
and document a backup-restore test, then repeat it quarterly.

## 2. Scope and boundaries
- **In scope:** Cloud EHR and patient portal, Microsoft 365 email, SharePoint,
  OneDrive, and Teams, billing/revenue-cycle system, e-prescribing and lab
  interfaces, 22 workstations and 6 laptops, firewall, switches, and Wi-Fi,
  printer/scanner/fax, cloud backups, MSP remote-support tool, vendors handling
  ePHI, reception, exam rooms, records/storage room, and network closet.
- **Out of scope:** Clinical quality, paper-record retention law, payment-card
  processing (handled by a separate fictional processor), and the EHR vendor's
  internal data-center controls (relied on via its BAA and SOC 2 report).
- **ePHI locations:** EHR database and portal messages, scanned referrals and
  insurance cards in SharePoint, email attachments, billing claims, lab results,
  local downloads on workstations, backups, printed schedules and labels.

## 3. Asset inventory
| Asset / System | Owner (role) | ePHI? | Location / Cloud | Criticality |
|---|---|---|---|---|
| Cloud EHR + patient portal | Clinical Lead | Yes | Vendor cloud | High |
| Microsoft 365 (Exchange, SharePoint, OneDrive, Teams) | Practice Manager | Yes | Microsoft cloud | High |
| Billing / revenue-cycle system | Billing Lead | Yes | Vendor cloud | High |
| E-prescribing & lab interfaces | Clinical Lead | Yes | Vendor cloud | Medium |
| 22 workstations, 6 laptops | MSP IT Lead | Yes (cached/downloads) | Clinic / home | High |
| Firewall, switches, staff & guest Wi-Fi | MSP IT Lead | In transit | Clinic | High |
| Printer / scanner / e-fax | Office Administrator | Yes | Clinic | Medium |
| Cloud backup service | MSP IT Lead | Yes | Vendor cloud | High |
| MSP remote-support tool | MSP IT Lead | Possible access | Vendor cloud | High |
| Paper schedules, labels, scanned forms | Practice Manager | Yes (PHI) | Clinic | Medium |
## 4. Threats and vulnerabilities considered
Phishing and credential theft, ransomware/malware, lost or stolen laptops,
insider misuse and excessive privileges, stale and shared accounts, unpatched
systems, misdirected email, vendor breach or missing BAA, untested backups,
unreviewed audit logs, physical theft or unauthorized office access, improper
disposal of paper and media, and outage of cloud services.

## 5. Risk scoring method
Likelihood: 1=Rare, 2=Unlikely, 3=Possible, 4=Likely, 5=Almost certain.
Impact: 1=Minimal, 2=Minor, 3=Moderate, 4=Major (breach notification,
significant downtime), 5=Severe (large breach, regulatory penalty, prolonged
closure). **Risk = Likelihood × Impact** (1–4 Low, 5–9 Medium, 10–16 High,
17–25 Critical). Residual risk assumes the recommended control is implemented
and evidenced. See `risk-register.csv` for all 12 scored risks.

## 6. Findings summary
| ID | Finding | Score / Level | Recommendation |
|---|---|---|---|
| R-01 | MFA only for EHR admins, not all remote/M365 users | 20 Critical | Enforce MFA for all, 30 days |
| R-02 | Backups run daily but restore never tested | 15 High | Restore test + quarterly log |
| R-03 | Former-staff accounts active, no access review | 16 High | Leaver checklist, quarterly review |
| R-04 | Shared front-desk login used by 4 staff | 12 High | Unique accounts, auto-lock |
| R-05 | Patching inconsistent, 5 workstations 60+ days behind | 12 High | Monthly patch cycle + report |
| R-06 | ePHI emailed externally without encryption/DLP | 16 High | Secure messaging, DLP warning rule |
| R-07 | BAAs missing/expired for billing & shredding vendors | 12 High | Collect BAAs, vendor register |
| R-08 | Records room unlocked, no visitor sign-in | 9 Medium | Lock, badge log, visitor process |
| R-09 | 2 of 6 laptops lack confirmed disk encryption | 10 High | BitLocker on all, inventory proof |
| R-10 | EHR/M365 audit logs never reviewed | 12 High | Weekly review, alert on break-glass |
| R-11 | Incident response plan untested, contacts outdated | 15 High | Update plan, tabletop exercise |
| R-12 | Shred bin overflowing, disposal not logged | 6 Medium | Locked bins, certificates of destruction |

## 7. Safeguard evaluation
- **Administrative (164.308):** Partial. A Security Official is named and annual
  training occurs, but risk analysis was overdue, access authorization and
  termination procedures are informal, and contingency/incident plans are
  untested. Vendor BAAs are incomplete.
- **Physical (164.310):** Partial. The office locks after hours and the network
  closet is locked, but the records room is routinely unlocked, visitors are
  not logged, workstation screens face the waiting area, and media disposal is
  not documented.
- **Technical (164.312):** Partial. Unique EHR IDs, automatic logoff in the EHR,
  and encryption in transit are in place. Gaps: MFA coverage, shared workstation
  accounts, inconsistent disk encryption, and no audit-log review.
Detail is in `control-mapping.csv`.

## 8. Remediation roadmap
- **30 days (by 18 Jan 2027):** Enforce MFA (R-01), disable stale accounts and
  start leaver checklist (R-03), end shared login (R-04), encrypt laptops (R-09).
- **60 days (by 17 Feb 2027):** Backup-restore test (R-02), patch cycle (R-05),
  secure-email/DLP rule (R-06), collect BAAs (R-07), weekly log review (R-10).
- **90 days (by 19 Mar 2027):** Physical safeguards (R-08), incident-response
  tabletop (R-11), disposal process (R-12), approve policies, re-assess residual
  risk and set the next annual review date.
Owners, milestones, and evidence are tracked in `remediation-plan.csv`.

## 9. Residual risk and acceptance
After the 90-day plan, no Critical risks should remain, R-01, R-02, and R-11
reduce to Medium because phishing, ransomware, and incidents can never be
eliminated. The Practice Manager (fictional Security Official) accepts residual
Medium/Low risk, reviewed quarterly and after any incident, new system, or
vendor change. Any overdue High action is escalated to the clinic owners.

## 10. Appendices
Evidence index: see `evidence-checklist.md`. Fictional interview notes: Practice
Manager (access process), Clinical Lead (EHR use), Billing Lead (claims/email),
MSP IT Lead (patching, backups, MFA settings). References: HIPAA Security Rule,
45 CFR Part 164 Subpart C, NIST SP 800-66 Rev. 2, NIST Cybersecurity Framework 2.0.
