# 04 · Impact Assessment: INC-2027-004

## 1. How many people were affected

| Stage | Number |
|---|---|
| Applications scored in the exposure window | 8,240 |
| Applications with EU date formats (scores affected by the parser error) | 2,310 |
| Of these, scored above 40 (reached recruiter review, but ranked too low) | 845 |
| Of these, scored below 40 (went to mandatory below-threshold review) | 1,465 |
| Advanced by reviewers | 212 |
| Rejection confirmed by reviewers | 1,253 |
| **Rejected but met all essential criteria (found in re-review)** | **788** |
| Rejected and did not meet essential criteria (decision stands) | 465 |

## 2. Why human review failed

| Reviewer group | Reviewed | Advanced | Rejection confirmed | Advance rate | Average time per review |
|---|---|---|---|---|---|
| Certified reviewers | 763 | 178 | 585 | 23.3% | 1 min 34 s |
| Temporary reviewers (not certified) | 702 | 34 | 668 | 4.8% | 38 s |
| **Total** | **1,465** | **212** | **1,253** | **14.5%** | – |

The temporary reviewers' advance rate (4.8%) was below the 5% rubber-stamping warning level in the [override procedures](https://github.com/AugustineOzor/arcadia-ai-human-oversight-plan/blob/main/04-override-procedures.md). They made 53% of the confirmed rejections.

## 3. Who was affected

The 788 qualified candidates who were wrongly rejected:

| By country of application | Number | Share |
|---|---|---|
| Netherlands | 412 | 52% |
| Ireland | 251 | 32% |
| United Kingdom | 97 | 12% |
| United States | 28 | 4% |
| **Total** | **788** | **100%** |

| By group (a candidate can be in more than one group) | Number | Share of 788 |
|---|---|---|
| Overseas or non-UK qualifications | 503 | 64% |
| Aged 50 or over | 219 | 28% |
| Applying for driving roles | 344 | 44% |

**Fairness effect.** The impact ratio for candidates with overseas qualifications fell from **0.88** (February monitoring, after step 2 controls) to **0.54** during the exposure window. The failure did not use any protected characteristic directly, but it fell mostly on people educated or employed outside the UK. This creates a risk of **indirect discrimination** related to national origin.

## 4. Harm assessment

| Harm | Who | Level | Explanation |
|---|---|---|---|
| Lost job opportunity | 788 candidates | Major | 46 of the vacancies had been filled before the remedy |
| Unequal treatment | Overseas-qualified candidates | Major | Impact ratio 0.54; possible indirect discrimination |
| Delay and distress | 788 candidates; 845 lower-ranked candidates | Moderate | Rejection, then contact about a remedy several weeks later |
| Operational | Talent Acquisition | Moderate | 12 working days of manual screening; vacancies filled later |
| Reputational | Arcadia as an employer | Moderate | Complaints on social media in the Netherlands; local trade union enquiry |
| Legal | Arcadia | Major | Equality Act 2010 and Dutch equal treatment law exposure; GDPR Art. 22 safeguards challenged |

**Final severity:** Harm 4 × Reach 5 = **20 → SEV-1**

## 5. Notification decisions

| Check | Decision | Reason | Decided by | Date |
|---|---|---|---|---|
| Vendor (provider) | **Notified** | Contract and EU AI Act Art. 26(5) | Head of Talent Acquisition | 19 Mar 2027 |
| Market surveillance authority | **Not notified**; reviewed with the vendor | Annex III obligations not yet in force; vendor agreed to record it as a serious incident in its own post-market monitoring. Decision recorded for audit | Employment Counsel, AI governance lead | 26 Mar 2027 |
| Personal data breach (GDPR Art. 33) | **Not a breach** | No loss of confidentiality, integrity or availability of the data itself; the error was in processing. Handled as a fairness and accuracy failure under Art. 5(1)(a) and (d) | Group DPO | 22 Mar 2027 |
| Affected candidates | **Notified** | Arcadia policy; candidates harmed have a right to know and to a review | Head of Talent Acquisition | 12 Apr 2027 |
| US candidates (28) | Notified with all others; included in the next NYC LL144 bias audit | None of the 28 were in NYC roles | Employment Counsel | 12 Apr 2027 |
| Board Risk Committee | **Reported** | SEV-1 | Chief Risk Officer | 20 Apr 2027 |

## 6. Remedy for candidates

| Group | Number | Remedy |
|---|---|---|
| Vacancy still open | 742 | Application reinstated and reviewed by a certified recruiter |
| Vacancy already filled | 46 | Fast-tracked to the next matching vacancy |
| **Total contacted** | **788** | Personal apology, explanation of what went wrong and a named contact |

**Outcome by 30 June 2027:** 693 of the 742 continued with their applications, 214 were interviewed and **61 were hired**.

<!-- nav -->
---

[← Incident Record](03-incident-record.md) · [Home](README.md) · [Root Cause Analysis →](05-root-cause-analysis.md)
<!-- /nav -->
