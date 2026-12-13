# 06 · Corrective Actions: INC-2027-004

Status at **30 June 2027**: 12 actions; **9 complete**, 3 in progress; none overdue.

## Action tracker

| ID | Action | Fixes | Type | Owner | Due | Status | Evidence of completion |
|---|---|---|---|---|---|---|---|
| CA-01 | Re-review all 1,253 rejected candidates using certified reviewers | Harm | Remedy | TA AI lead | 9 Apr 2027 | ✔ Complete | Re-review log: 788 qualified |
| CA-02 | Contact all 788 candidates with an apology, reinstatement or fast-track | Harm | Remedy | Head of Talent Acquisition | 12 Apr 2027 | ✔ Complete | Contact log; 693 continued |
| CA-03 | Install hotfix 4.2.1 and test with 400 CVs from all 4 countries | RC-A | Corrective | HR Systems Manager | 5 Apr 2027 | ✔ Complete | Test report: 400 of 400 parsed correctly |
| CA-04 | New output check: flag any CV with zero experience but more than one page of employment history for manual review (IP-02) | RC-A | Preventive | HR Systems Manager | 30 Apr 2027 | ✔ Complete | Rule live; 41 flags in May, all checked |
| CA-05 | Change control: vendor releases must be tested on Arcadia's multi-country test set (800 CVs, 4 countries, 6 date formats, 3 languages) before approval | RC-B | Preventive | AI governance lead | 30 Apr 2027 | ✔ Complete | Policy procedure update v1.1; test set in place |
| CA-06 | Contract change: vendor must give detailed release notes and test evidence for all supported countries 15 working days before release | CF-3 | Preventive | Head of Procurement | 30 Jul 2027 | ◐ In progress | Contract amendment with vendor legal |
| CA-07 | Rule in the ATS: only certified reviewers can confirm a below-threshold rejection (system enforced) | RC-C | Preventive | HR Systems Manager | 30 Apr 2027 | ✔ Complete | Access control test passed |
| CA-08 | Certified reserve pool of 8 trained agency reviewers, retrained each quarter | RC-C, CF-4 | Preventive | TA AI lead | 31 May 2027 | ✔ Complete | 8 of 8 certified |
| CA-09 | Daily, not monthly, monitoring of advance rate by reviewer, with an automatic alert below 5% | CF-1 | Preventive | TA AI lead | 15 May 2027 | ✔ Complete | Dashboard alert live |
| CA-10 | Any weekly agreement result below 90% escalates automatically to L3 (E-04) | CF-2 | Preventive | Head of Talent Acquisition | 15 May 2027 | ✔ Complete | Escalation rule in the oversight plan v1.1 |
| CA-11 | Seeded applications test moved from quarterly to monthly, with EU date formats added | Detection | Preventive | AI governance lead | 30 Jun 2027 | ◐ In progress | 2 of 3 monthly runs done; all passed |
| CA-12 | Capacity plan updated for spring and autumn peaks; backlog over 2 days triggers the reserve pool | CF-4 | Preventive | Head of Talent Acquisition | 31 Jul 2027 | ◐ In progress | Draft with the Chief People Officer |

## Actions by root cause

| Cause | Actions | Complete |
|---|---|---|
| Harm to candidates | CA-01, CA-02 | 2 of 2 |
| RC-A silent parser failure | CA-03, CA-04 | 2 of 2 |
| RC-B UK-only test evidence | CA-05 | 1 of 1 |
| RC-C uncertified reviewers | CA-07, CA-08 | 2 of 2 |
| CF-1 slow monitoring | CA-09 | 1 of 1 |
| CF-2 missed signal | CA-10 | 1 of 1 |
| CF-3 vague release notes | CA-06 | 0 of 1 |
| CF-4 capacity | CA-12 (CA-08 also helps) | 0 of 1 |
| Detection | CA-11 | 0 of 1 |

## Checking actions work

An action is not closed when it is done, but when there is evidence it worked.

| Check | Method | Result so far |
|---|---|---|
| Parser handles all formats | Monthly seeded applications test | May and June: 30 of 30 correct |
| Review quality | Daily advance rate and weekly agreement | Advance rate 11% to 19% by reviewer; agreement 92% to 95% |
| Fairness | Overseas-qualified impact ratio | Q2 2027: 0.86 |
| Change control | Next vendor release (4.3) | Tested on the multi-country set; 2 defects found and fixed before release |

<!-- nav -->
---

[← Root Cause Analysis](05-root-cause-analysis.md) · [Home](README.md) · [Closure, Reporting and Sign-off →](07-closure-and-reporting.md)
<!-- /nav -->
