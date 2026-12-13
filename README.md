<p align="center">
  <img src="assets/arcadia-ai-incident-register-banner.jpg" alt="Arcadia Freight Group: AI incident register for the AI Recruitment Assistant" width="100%">
</p>

# Arcadia Freight Group · AI Incident Register

**Scenario:** an organisation deploys an AI Recruitment Assistant that screens CVs and shortlists candidates. A vendor update misreads EU date formats, counts years of experience as zero, and **788 qualified candidates are unfairly rejected**. Human review was in place but failed under pressure. This repo simulates the incident from start to finish and keeps the register that tracks it, using the **NIST AI RMF MANAGE** function.

![NIST AI RMF](https://img.shields.io/badge/NIST%20AI%20RMF-MANAGE%201.3%20%C2%B7%202.4%20%C2%B7%204.3-1f3a5f)
![EU AI Act](https://img.shields.io/badge/EU%20AI%20Act-Art.%2026(5)%20%C2%B7%2073-003399)
![GDPR](https://img.shields.io/badge/GDPR-Art.%205%20%C2%B7%2022%20%C2%B7%2033-444)
![ISO 42001](https://img.shields.io/badge/ISO%2FIEC-42001%20Cl.%2010-555)

> **Fictional case study.** Arcadia Freight Group, its people, vendors, systems and figures are invented. Laws and frameworks are real. Nothing here is legal advice.

**Series:** [Step 1 · Inventory](https://github.com/AugustineOzor/arcadia-ai-recruitment-governance) → [Step 2 · Impact assessment](https://github.com/AugustineOzor/arcadia-ai-recruitment-impact-assessment) → [Step 3 · Governance policy](https://github.com/AugustineOzor/arcadia-ai-governance-policy) → [Step 4 · Human oversight plan](https://github.com/AugustineOzor/arcadia-ai-human-oversight-plan) → **Step 5 · Incident register**

---

## What was delivered

| Task | Document | Result |
|---|---|---|
| Set the rules | [Incident framework](01-incident-framework.md) | Definition, severity (harm × reach), 10-stage lifecycle, notification checks, NIST MANAGE mapping |
| **The deliverable** | [AI incident register](02-incident-register.md) · [CSV](register/ai-incident-register.csv) | 8 incidents over 5 months: 1 SEV-1, 1 SEV-2, 3 SEV-3, 3 SEV-4, including 1 near miss |
| **Record incident details** | [Incident record INC-2027-004](03-incident-record.md) | Full timeline, detection signals and containment |
| **Assess potential impact** | [Impact assessment](04-impact-assessment.md) | 2,310 applications affected, 788 qualified candidates wrongly rejected; impact ratio fell to 0.54; notification decisions; remedy |
| **Identify root causes** | [Root cause analysis](05-root-cause-analysis.md) | 5 Whys; 3 root causes and 4 contributing factors; what worked |
| **Track corrective actions** | [Corrective actions](06-corrective-actions.md) | 12 actions with owners, due dates, status and evidence; 9 complete |
| Close and report | [Closure and reporting](07-closure-and-reporting.md) | Closure criteria, register measures, RACI, sign-off |

## The incident in one table

| | |
|---|---|
| What failed | HireMatrix release 4.2 parsed `DD.MM.YYYY` dates as missing, but still reported high confidence |
| Why people did not catch it | 5 uncertified temporary reviewers cleared a backlog at 38 seconds per CV and confirmed 95% of rejections |
| Who was harmed | 788 qualified candidates, 64% with overseas qualifications, 52% applying in the Netherlands |
| How it was found | Seeded test CVs failed, and a Rotterdam driver with 12 years' experience asked for a human review |
| Containment | System stop: all vacancies on manual review 2 h 40 m after the decision |
| Remedy | All 788 contacted; 742 reinstated, 46 fast-tracked; 61 hired by 30 June |
| Key lesson | A human in the loop is only a control if the human is trained, has time and has reason to doubt the score |

## Skills demonstrated

- AI incident classification and severity scoring
- Incident response: detection, containment, system stop and recovery
- Impact assessment, including fairness effects and legal notification decisions (EU AI Act, GDPR, NYC LL144)
- Root cause analysis that covers technology, vendor, process and people
- Corrective action tracking with evidence that actions work
- Feeding lessons back into policy, oversight and vendor contracts

## Author

**Augustine Ozor** · AI Governance and GRC
[LinkedIn](https://www.linkedin.com/in/augustinetettehozor/) · [Portfolio](https://augustineozor.github.io)
