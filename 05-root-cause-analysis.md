# 05 · Root Cause Analysis: INC-2027-004

Method: timeline review, 5 Whys and a cause-category review. Run by the AI governance lead with HR Systems, Talent Acquisition, Procurement and HireMatrix. Completed 16 April 2027.

## 1. Five Whys

| Why? | Answer |
|---|---|
| Why were qualified candidates rejected? | Their scores were wrongly low, and reviewers confirmed the rejections |
| Why were their scores low? | Their work experience was counted as zero months |
| Why was experience counted as zero? | Release 4.2's date parser did not read EU date formats, and did not flag that it had failed |
| Why did this reach live use? | Change control accepted vendor tests on UK CVs only. Arcadia's own test set had no EU formats |
| Why did reviewers not catch it? | Uncertified temporary reviewers were rushing to clear a backlog and trusted the scores; the warning signs were not escalated |

## 2. Root causes and contributing factors

| ID | Category | Cause | Type | Evidence |
|---|---|---|---|---|
| **RC-A** | Technology | Date parser failed silently on EU date formats; confidence score stayed high | Root cause | Vendor defect report HM-4471 |
| **RC-B** | Change control | Approval accepted vendor tests on 200 UK CVs; no requirement for tests matching Arcadia's applicant mix across 4 countries | Root cause | CR-HM-042 |
| **RC-C** | People and process | 5 uncertified temporary reviewers used in breach of the human oversight plan; average 38 s per review | Root cause | Reviewer logs; plan section 2 |
| CF-1 | Monitoring | Advance rate (OM-03) measured monthly, too slow to detect a 2-week failure | Contributing factor | Oversight dashboard |
| CF-2 | Escalation | Blind re-review agreement of 81% on 11 March was noted but not escalated | Contributing factor | QA log |
| CF-3 | Vendor management | Release notes said "improved date handling" without detail; contract does not require test evidence for non-UK formats | Contributing factor | Release notes 4.2; contract schedule 3 |
| CF-4 | Capacity | Spring campaign 40% above normal; capacity plan did not cover a spring peak | Contributing factor | Capacity plan |

## 3. Cause map

```
                       Technology                     Change control
                  RC-A silent parser failure    RC-B UK-only test evidence
                              \                          /
                               ▼                        ▼
      Monitoring  CF-1 ───►  788 QUALIFIED CANDIDATES WRONGLY REJECTED  ◄─── CF-3 vague release notes   Vendor
      Escalation  CF-2 ───►            (INC-2027-004)                    ◄─── CF-4 spring peak          Capacity
                               ▲
                     RC-C uncertified reviewers, automation bias
                              People and process
```

## 4. What worked

| Control | Result |
|---|---|
| No rejection without a reviewer ID (IP-04, OM-01) | No rejection was fully automated; every decision can be traced |
| Seeded applications test | Detected the failure |
| Candidate human review route (IP-07) | Confirmed the failure on the same day |
| System stop (O5) | Done in 2 h 40 m (limit 4 h) |
| Override and review logs | Showed exactly who was affected, so all 788 could be found |

## 5. Lessons

1. **A human in the loop is only a control if the human is trained, has time and has reason to doubt the score.** Backlog pressure turned review into rubber-stamping.
2. **Silent failures beat confidence-based checks.** Checks must test outputs (for example, "zero experience but a long CV"), not just the model's own confidence.
3. **Test data must match the people the system serves.** 4 countries, 4 date conventions.
4. **Weak signals need owners.** The 81% agreement result was the first warning, a week before detection.

<!-- nav -->
---

[← Impact Assessment](04-impact-assessment.md) · [Home](README.md) · [Corrective Actions →](06-corrective-actions.md)
<!-- /nav -->
