# 02 · AI Incident Register

Register as at **30 June 2027**. Download as CSV: [ai-incident-register.csv](register/ai-incident-register.csv)

## Summary

| Measure | Value |
|---|---|
| Incidents logged (Feb–Jun 2027) | 8 |
| SEV-1 / SEV-2 / SEV-3 / SEV-4 | 1 / 1 / 3 / 3 |
| Near misses | 1 |
| Open | 2 (INC-2027-004 monitoring actions; INC-2027-006 investigation) |
| Detected by Arcadia's own controls | 7 of 8 |
| Also reported by a candidate | 2 of 8 (INC-2027-003, INC-2027-004) |

## Register

| ID | Date logged | System | Type | Title | Harm | Reach | Score | Severity | Detected by | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| INC-2027-001 | 4 Feb 2027 | REC-01d chatbot | Incident | Chatbot did not flag 12 adjustment requests written in Dutch | 3 | 2 | 6 | SEV-3 | Weekly QA sample (IP-09) | Closed |
| INC-2027-002 | 15 Feb 2027 | REC-01c | Control failure | Below-threshold review backlog reached 4 working days | 1 | 4 | 4 | SEV-4 | Oversight dashboard (OM-02) | Closed |
| INC-2027-003 | 26 Feb 2027 | REC-04 | Incident | New aptitude question type unreadable by screen readers; 7 candidates affected | 3 | 2 | 6 | SEV-3 | Candidate complaint and IP-05 | Closed |
| **INC-2027-004** | **18 Mar 2027** | **REC-01a/b/c** | **Incident** | **Vendor update parsed EU date formats as zero experience; 788 qualified candidates rejected** | **4** | **5** | **20** | **SEV-1** | **Seeded applications test (IP-09) and a candidate review request (IP-07)** | **Monitoring** |
| INC-2027-005 | 9 Apr 2027 | REC-01b | Near miss | Vendor switched on a "culture fit" score without approval; no candidate scored | 1 | 1 | 1 | SEV-4 (potential SEV-2) | Release notes review (IP-10) | Closed |
| INC-2027-006 | 28 Apr 2027 | REC-01b | Incident | Q1 impact ratio 0.77 for women in driving roles (below 0.80) | 3 | 4 | 12 | SEV-2 | Quarterly fairness monitoring (OM-10) | Open: investigating |
| INC-2027-007 | 13 May 2027 | REC-01 reports | Incident | Shortlist export sent to 3 hiring managers included adjustment flags for 34 candidates | 3 | 3 | 9 | SEV-3 | Hiring manager report | Closed |
| INC-2027-008 | 2 Jun 2027 | REC-01a | Incident | Dutch "rijbewijs C" licences not mapped; 9 candidates affected, all advanced by reviewers | 2 | 2 | 4 | SEV-4 | Override pattern (E-02) | Closed |

## Incident details (short form)

| ID | Root cause | Containment | Corrective action | Owner | Closed |
|---|---|---|---|---|---|
| INC-2027-001 | Adjustment keywords in English only | 12 candidates contacted within 1 day | Keywords added in Dutch, Irish and Spanish; monthly multilingual test | Head of HR Systems | 25 Feb 2027 |
| INC-2027-002 | January volume higher than the capacity plan | Rejections held; 3 reviewers added | Peak capacity plan updated with a January surge | TA AI lead | 12 Mar 2027 |
| INC-2027-003 | Vendor released a new question format without accessibility testing | Affected candidates retested with adjustments | Accessibility test required in contract and change control | Head of Procurement | 30 Apr 2027 |
| INC-2027-004 | See [root cause analysis](05-root-cause-analysis.md) | System stop within 2h 40m | 12 actions; see [corrective actions](06-corrective-actions.md) | Head of Talent Acquisition | Open |
| INC-2027-005 | Vendor default setting; change-notice clause breached | Feature switched off the same day | Vendor admin settings locked; contract breach raised | Head of Talent Acquisition | 21 May 2027 |
| INC-2027-006 | Under investigation: suspected job template wording for driving roles | Recruiters told to review all female applicants in driving roles at IP-03 | Due 28 Jul 2027 | AI governance lead | – |
| INC-2027-007 | Export template included a restricted field | Recipients deleted the file; DPO assessed as low risk, no regulator notification | Restricted fields removed from all exports; access review | Group DPO | 10 Jun 2027 |
| INC-2027-008 | Licence field mapping limited to UK and Irish licences | Vacancy paused (O4); 2 more Dutch vacancies checked | Licence table extended to all EU categories | Head of HR Systems | 15 Jun 2027 |

The main incident, **INC-2027-004**, is worked through in full in the next four documents.

<!-- nav -->
---

[← AI Incident Management Framework](01-incident-framework.md) · [Home](README.md) · [Incident Record →](03-incident-record.md)
<!-- /nav -->
