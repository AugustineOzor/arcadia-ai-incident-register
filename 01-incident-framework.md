# 01 · AI Incident Management Framework

| Field | Value |
|---|---|
| Document ID | ARC-AIR-REC-01 |
| Systems in scope | REC-01 AI Recruitment Assistant (HireMatrix), REC-04 aptitude test scoring (Cognify) |
| Register owner | AI governance lead |
| Executive accountable | Chief People Officer |
| Register date | 30 June 2027 |
| Framework | NIST AI RMF **MANAGE** function, with EU AI Act, GDPR and ISO/IEC 42001 |

**Series:** [Step 1 · Inventory](https://github.com/AugustineOzor/arcadia-ai-recruitment-governance) → [Step 2 · Impact assessment](https://github.com/AugustineOzor/arcadia-ai-recruitment-impact-assessment) → [Step 3 · Governance policy](https://github.com/AugustineOzor/arcadia-ai-governance-policy) → [Step 4 · Human oversight plan](https://github.com/AugustineOzor/arcadia-ai-human-oversight-plan) → **Step 5 · Incident register**

## 1. What counts as an AI incident

An **AI incident** is an event where an AI system's development, use or failure **caused or could have caused** harm to people, breached a legal duty or a policy rule, or stopped a control from working.

| Type | Meaning | Example |
|---|---|---|
| **Incident** | Harm or a breach happened | Qualified candidates rejected because of a scoring error |
| **Near miss** | Harm was possible but did not happen | A vendor feature switched on, but no candidate was scored with it |
| **Control failure** | A safeguard did not work, even if no harm was found | Review backlog over 3 working days |

## 2. Severity

**Severity score = Harm × Reach**

| Score | Harm (to the people affected) | Reach (people affected) |
|---|---|---|
| 1 | Minimal: inconvenience or delay | 1 person |
| 2 | Minor: small, easily reversed effect | 2–20 |
| 3 | Moderate: lost opportunity or a missed adjustment, reversible | 21–100 |
| 4 | Major: lost job opportunity at scale, possible discrimination | 101–500 |
| 5 | Severe: lasting harm, clear unlawful discrimination | More than 500 |

| Severity | Score | Response | First escalation level ([escalation paths](https://github.com/AugustineOzor/arcadia-ai-human-oversight-plan/blob/main/05-escalation-paths.md)) |
|---|---|---|---|
| **SEV-1 Critical** | 16–25 | Contain within 1 working day; consider system stop | L5 (Chief People Officer, AI Governance Committee) |
| **SEV-2 High** | 10–15 | Contain within 2 working days | L4 (AI governance lead, DPO, Legal) |
| **SEV-3 Medium** | 5–9 | Fix within 10 working days | L3 (business owner) |
| **SEV-4 Low** | 1–4 | Fix in normal work | L2 (AI lead) |

Severity is set when the incident is logged and **re-assessed as facts emerge**. A near miss is scored on actual harm and also given a **potential severity**.

## 3. Lifecycle

```
1 Detect ─► 2 Log ─► 3 Triage and assign severity ─► 4 Contain ─► 5 Assess impact ─► 6 Find root cause
                                                                                            │
          10 Close ◄─ 9 Verify actions work ◄─ 8 Notify and remedy ◄─ 7 Corrective actions ◄─┘
```

| Stage | Time limit | Owner |
|---|---|---|
| Log | Same working day as detection | Whoever detects it (anyone can log) |
| Triage | 1 working day | AI lead |
| Containment | SEV-1: 1 working day; SEV-2: 2 working days | Business owner |
| Impact assessment | SEV-1/2: 10 working days | AI governance lead |
| Root cause analysis | SEV-1/2: 20 working days | AI governance lead, with HR Systems and vendor |
| Closure | When all actions are verified effective | AI governance lead; SEV-1/2 closure approved by the AI Governance Committee |

## 4. Notification checks

Every SEV-1 and SEV-2 incident has these checks recorded, even when the answer is "not required".

| Check | Rule | Decided by |
|---|---|---|
| Vendor (provider) | Inform the provider of a high-risk system of risks and serious incidents (EU AI Act Art. 26(5)); contract change-notice clause | Business owner |
| Market surveillance authority | Serious incidents (EU AI Act Art. 73) are reported by the provider; deployer informs the provider first. Annex III obligations apply from 2 Dec 2027; Arcadia follows them now as policy | AI governance lead, Employment Counsel |
| Personal data breach | GDPR / UK GDPR Art. 33–34: supervisory authority within 72 hours if a breach is likely to risk people's rights | DPO |
| Affected people | Arcadia policy: people harmed are told what happened, what was done and how to ask for a review | Business owner |
| US candidates | NYC Local Law 144 bias audit and notice duties; Title VII exposure | Employment Counsel |
| Board | SEV-1 reported to the Board Risk Committee | Chief Risk Officer |

## 5. NIST AI RMF MANAGE mapping

| Subcategory | How this register meets it |
|---|---|
| MANAGE 1.3 | Responses (contain, remedy, correct) planned for each high-priority incident |
| MANAGE 2.3 | Procedures to respond to and recover from previously unknown risks (the main incident was a new failure) |
| MANAGE 2.4 | System stop (O5) used to disengage REC-01 |
| MANAGE 3.1 | Third-party (vendor) risks tracked through incidents INC-2027-004 and INC-2027-005 |
| MANAGE 4.1 | Post-deployment monitoring (seeded applications, fairness monitoring) detected incidents |
| MANAGE 4.3 | Incidents and errors communicated to affected candidates, the vendor and governance bodies; tracking and recovery documented |

<!-- nav -->
---

[Home](README.md) · [AI Incident Register →](02-incident-register.md)
<!-- /nav -->
