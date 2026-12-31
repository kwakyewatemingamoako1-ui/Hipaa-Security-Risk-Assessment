# Project 1 — HIPAA Security Risk Assessment — Simulated Clinic

> **Simulated environment — fictional training data only.**
> Northside Family Clinic, its staff, systems, vendors, and findings are invented
> for training. No real protected health information (PHI) is used anywhere.

## Project Overview
A HIPAA Security Risk Assessment for **Northside Family Clinic**, a fictional
25-staff outpatient clinic (4 physicians, 3 advanced practice providers, 3 RNs,
6 medical assistants, 4 front-desk staff, 2 billing staff, 1 referral
coordinator, 1 office administrator, and 1 practice manager). The clinic uses a
cloud EHR and Microsoft 365, supported by an outsourced IT provider (MSP).

**Assessment period:** 1–30 December 2026 (fictional)

**Assessor:** Kwakyewa Teming Amoako

**Scope:** Cloud EHR, Microsoft 365 (Exchange, SharePoint, OneDrive, Teams),
billing system, patient portal, workstations/laptops, network and Wi-Fi,
printer/scanner/fax, backups, remote access, vendors, and the physical office.

## Objectives
1. Inventory systems that create, receive, maintain, or transmit ePHI.
2. Identify threats/vulnerabilities and score inherent risk (likelihood × impact).
3. Evaluate administrative, physical, and technical safeguards.
4. Recommend controls with owners, due dates, and evidence of completion.

## Method
1. **Asset & data-flow inventory** — systems, owners, and ePHI involved.
2. **Threat/vulnerability review** — phishing, ransomware, lost devices,
   excessive access, weak backups, vendor incidents, physical access.
3. **Risk scoring** — Likelihood (1–5) × Impact (1–5) = Risk Score (1–25):
   1–4 Low · 5–9 Medium · 10–16 High · 17–25 Critical.
4. **Control mapping** — HIPAA 45 CFR 164.308 / 164.310 / 164.312, with
   NIST CSF 2.0 functions for reference.
5. **Remediation plan** — owner, priority, due date, status, evidence required.

## Deliverables
| File | Purpose |
|---|---|
| `risk-register.csv` | 12 scored risks, controls, residual risk, owners, due dates |
| `risk-assessment-report.md` | Full report: scope, inventory, findings, roadmap |
| `control-mapping.csv` | HIPAA safeguard → control → status → evidence |
| `remediation-plan.csv` | POA&M-style action tracker (12 actions) |
| `evidence-checklist.md` | Audit evidence to collect for each safeguard |
| `policy-sop-template.md` | Completed User Access Management SOP |

## Key findings
- **1 Critical, 9 High, 2 Medium** risks identified.
- **R-01 (Critical, 20):** MFA is enforced only for EHR administrators, not for
  all remote EHR or Microsoft 365 users — phishing could expose ePHI.
- **R-02 (High, 15):** Daily backups run, but a restore has never been tested.
- **R-03 (High, 16):** Two fictional former-staff accounts remained active,
  there is no leaver checklist or quarterly access review.
- **R-06 (High, 16):** Staff email ePHI externally with no encryption/DLP rule
  or misdirected-email safeguard.

## 30 / 60 / 90-day priorities
- **30 days:** Enforce MFA everywhere, disable stale accounts, end shared logins.
- **60 days:** Test backup restore, collect missing BAAs, start log review.
- **90 days:** Approve policies, run an incident-response tabletop, re-assess.

## Skills demonstrated
HIPAA Security Rule · risk scoring · control mapping · POA&M tracking ·
audit evidence · policy writing · stakeholder-ready reporting
