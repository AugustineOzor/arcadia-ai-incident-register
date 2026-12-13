# 07 · Closure, Reporting and Sign-off

## 1. Closure criteria for INC-2027-004

| Criterion | Status |
|---|---|
| All affected candidates found and contacted | ✔ 788 of 788 |
| Root causes confirmed and agreed with the vendor | ✔ |
| All corrective actions complete | ◐ 9 of 12 |
| Actions verified effective for 3 months (seeded tests, review quality, fairness) | ◐ 2 of 3 months |
| Human oversight plan and governance policy updated | ✔ Oversight plan v1.1; change control procedure v1.1 |
| Closure approved by the AI Governance Committee | Planned for 30 Sep 2027 |

## 2. Changes to governance documents

| Document | Change |
|---|---|
| [Human oversight plan](https://github.com/AugustineOzor/arcadia-ai-human-oversight-plan) | ATS-enforced certification at IP-04; daily advance-rate alert; agreement below 90% escalates to L3; reserve reviewer pool |
| [Governance policy](https://github.com/AugustineOzor/arcadia-ai-governance-policy) change control | Multi-country test set required for vendor releases |
| [Impact assessment](https://github.com/AugustineOzor/arcadia-ai-recruitment-impact-assessment) | New risk added: silent parsing failure affecting non-UK candidates; reassessed for REC-01 |
| Vendor contract | Release notice and test evidence clause (CA-06) |

## 3. Register measures

| Measure | Feb–Jun 2027 | Target |
|---|---|---|
| Incidents logged on the day of detection | 8 of 8 | 100% |
| SEV-1/2 contained within time limit | 2 of 2 | 100% |
| Incidents detected by Arcadia's own controls | 7 of 8 | ≥ 80% |
| Corrective actions overdue | 0 | 0 |
| Average days to close (SEV-3/4) | 32 ✘ | ≤ 30 |

Days to close: INC-2027-001 21, -002 25, -003 63, -005 42, -007 28, -008 13 (average 32). The target was missed because INC-2027-003 needed a vendor contract change.

## 4. Reporting

| Report | Audience | Frequency |
|---|---|---|
| Incident register | AI Governance Committee | Monthly |
| SEV-1 and SEV-2 summary | Board Risk Committee | Quarterly, and within 1 month of any SEV-1 |
| Incident trends with fairness monitoring | Chief People Officer | Quarterly |
| Lessons learned | All recruiters and reviewers | After every SEV-1/2 |

## 5. RACI

R = Responsible, **A = Accountable** (one per row), C = Consulted, I = Informed

| Activity | TA AI lead | Head of TA (business owner) | AI governance lead | HR Systems Manager | DPO | Employment Counsel | Head of Procurement | Chief People Officer |
|---|---|---|---|---|---|---|---|---|
| Log and triage incidents | **A** | I | C | C | – | – | – | – |
| Containment and system stop | R | **A** | C | R | I | I | – | I |
| Impact assessment | C | C | **A** | C | C | C | – | I |
| Root cause analysis | C | C | **A** | R | – | – | C | I |
| Notification decisions | – | R | R | – | C | **A** | – | I |
| Candidate remedy | R | **A** | C | – | C | C | – | I |
| Vendor actions | – | C | C | C | – | C | **A** | – |
| Closure of SEV-1/2 | C | R | R | – | C | C | – | **A** |

## 6. Sign-off

| Role | Decision | Date |
|---|---|---|
| AI governance lead | Register and INC-2027-004 record complete and accurate | 30 Jun 2027 |
| Head of Talent Acquisition | Accepts corrective actions and owners | 30 Jun 2027 |
| Group DPO | Notification decisions confirmed | 30 Jun 2027 |
| **Chief People Officer** | **Accepts the register and the post-incident review** | **2 Jul 2027** |

<!-- nav -->
---

[← Corrective Actions](06-corrective-actions.md) · [Home](README.md)
<!-- /nav -->
