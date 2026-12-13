# 03 · Incident Record: INC-2027-004

## 1. Incident details

| Field | Value |
|---|---|
| Incident ID | INC-2027-004 |
| Title | Qualified candidates unfairly rejected after a vendor update misread EU date formats |
| System | REC-01 AI Recruitment Assistant: CV parser (REC-01a), match scoring (REC-01b), shortlist and threshold (REC-01c) |
| Vendor | HireMatrix, release 4.2 |
| Type | Incident |
| Logged by | Talent Acquisition AI lead |
| Logged | Thu 18 March 2027, 16:00 |
| Exposure window | 1 March 2027 06:00 to 19 March 2027 13:40 (15 working days) |
| Severity | SEV-2 when logged; **raised to SEV-1** on 19 March 2027 at 09:30 |
| Incident lead | AI governance lead |
| Business owner | Head of Talent Acquisition |
| Executive accountable | Chief People Officer |
| Status | Monitoring (9 of 12 corrective actions complete) |

## 2. What happened

HireMatrix release 4.2 included a new date parser. It did not recognise dates in the formats `DD.MM.YYYY` and `MM-YYYY`, or the Dutch word *heden* ("present"). Those dates were treated as missing, so the work experience on affected CVs was counted as **zero months**. The parser still reported **high confidence**, so the parsing exception check (IP-02) was not triggered.

Affected candidates received low match scores. Many fell below 40 and went to the mandatory below-threshold review (IP-04). At the same time, a spring hiring campaign created a review backlog. Five temporary reviewers were added **without the required certification**. They reviewed quickly and confirmed most rejections.

No rejection was sent without a human review. **Human review existed but did not work.**

## 3. Timeline

| Date and time | Event |
|---|---|
| Mon 22 Feb 2027 | Change request CR-HM-042 for release 4.2 approved. Vendor test evidence: 200 UK CVs only |
| Mon 1 Mar, 06:00 | Release 4.2 goes live. Spring campaign starts (volume 40% above normal) |
| Mon 8 Mar | Below-threshold review backlog reaches 4 working days. Five agency reviewers added; certification deferred "until after the peak" |
| Thu 11 Mar | Weekly blind re-review agreement falls to **81%** (target 90%). Put down to new reviewers; not escalated *(missed signal)* |
| Thu 18 Mar, 10:00 | Quarterly seeded applications test: **6 of 30** CVs that should advance were rejected. Test fails |
| Thu 18 Mar, 14:30 | Human review request (IP-07) from a Rotterdam candidate with 12 years' HGV experience and a score of 22 |
| Thu 18 Mar, 16:00 | AI lead logs INC-2027-004 as SEV-2 and escalates to the business owner (L3) |
| Fri 19 Mar, 09:30 | HR Systems finds zero experience on CVs with EU date formats. More than 500 candidates likely affected. **Raised to SEV-1**; L4 and L5 informed |
| Fri 19 Mar, 11:00 | Business owner orders a **system stop (O5)** |
| Fri 19 Mar, 13:40 | All vacancies switched to manual review (2 h 40 m after the decision; limit 4 h). All pending rejections held |
| Fri 19 Mar, 15:00 | HireMatrix informed formally under the contract and EU AI Act Art. 26(5) |
| Mon 22 Mar | HireMatrix confirms the root cause in the date parser |
| Tue 23 Mar | Extraordinary AI Governance Committee meeting. Re-review and remedy plan approved |
| Wed 24 Mar to Fri 9 Apr | Re-review of all 1,253 rejected candidates by certified reviewers |
| Thu 1 Apr | Hotfix release 4.2.1 delivered |
| 2 to 5 Apr | Arcadia tests 4.2.1 with 400 CVs from the UK, Ireland, the Netherlands and the US. All dates parsed correctly |
| Tue 6 Apr | Restart approved by the business owner and the AI Governance Committee. Scoring re-enabled |
| Mon 12 Apr | All 788 wrongly rejected candidates contacted with an apology and a remedy |
| Wed 30 Jun | Post-incident review completed |

## 4. Detection

| Signal | Worked? | Comment |
|---|---|---|
| Parser confidence below 80% (IP-02) | ✘ | Silent failure: the parser reported high confidence |
| Weekly blind re-review agreement (OM-05) | Partly | Dropped to 81% on 11 March, but nobody escalated it |
| Advance rate at IP-04 (OM-03) | ✘ | Monthly measure; the March figure was not due until April |
| Quarterly seeded applications test | ✔ | Detected the problem |
| Candidate human review request (IP-07) | ✔ | Confirmed it on the same day |

**Time to detect:** 17 days. **Detection to containment:** 27 h 40 m (18 March 10:00 to 19 March 13:40), within 1 working day of the SEV-1 decision.

## 5. Containment

| Action | When | By |
|---|---|---|
| System stop (O5): all vacancies switched to manual review | 19 Mar, 13:40 | HR Systems Manager |
| All pending rejection emails held | 19 Mar | TA AI lead |
| Temporary reviewers removed from below-threshold review until certified | 19 Mar | TA AI lead |
| Vendor informed; release 4.2 frozen | 19 Mar | Head of Talent Acquisition |
| Affected candidate list extracted (all CVs with EU date formats scored since 1 March) | 22 Mar | HR Systems Manager |

<!-- nav -->
---

[← AI Incident Register](02-incident-register.md) · [Home](README.md) · [Impact Assessment →](04-impact-assessment.md)
<!-- /nav -->
