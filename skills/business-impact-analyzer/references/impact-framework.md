# Business Impact Framework Reference

This reference contains the full framework used by the Business Impact Analyzer skill.
Read this file at the start of every assessment.

---

## Core Definition

> "Business impact is the measurement of how much an issue is harming the ability of a company to execute its daily business."
> — Leipnitz, 2017

---

## Priority Reference Table

| Priority | Business Impact Criteria |
|---|---|
| **Very High (P1)** | Critical business processes affected; crucial tasks cannot be performed; risk of business downtime; no workaround available. Requires immediate attention. Security-related cases are always P1. |
| **High (P2)** | Normal business processes seriously affected; necessary tasks cannot be performed; urgent but not necessarily Business Down. Issue is critical to business tasks and needs to be prioritized. |
| **Medium** | Business processes are noticeably impacted but essential operations continue. A workaround exists or the issue is not time-critical. |
| **Low** | Minor or cosmetic issue; workaround exists; no process blocked; no deadline at risk. |

---

## P1 / Very High — Validation Criteria

*Source: KBA 2155240 — Assessing Case Priority for SAP SuccessFactors | KBA 2155158 — Case Prioritization for SuccessFactors Platform/BizX*

### Qualifiers — a case is P1 when at least one applies:

1. The customer **cannot access the application at all**
2. The **production system is down** or severely restricted, preventing productive work
3. **Core business processes are suspended** with **no feasible workaround**
4. A **go-live or upgrade is endangered** (project milestone at risk)
5. The issue is causing or will cause **serious financial losses**
6. The issue produces **incorrect data that affects downstream processes** (e.g. payroll, legal compliance, financial reporting)
7. There are **severe security implications** (data breach, unauthorized access, compliance violation)
8. The business **cannot operate legally compliant** (legal or regulatory deadline at risk)

> Note from KBA 2155158: some SuccessFactors Platform/BizX component areas do NOT accept High or Very High priority at all. Verify the component before confirming P1.

### Disqualifiers — P1 should be challenged when any of these apply:

- A **workaround exists** and users can continue the process via an alternative path
- The **impact figure is an estimate** (e.g. monthly average hire volume), not a confirmed count of currently blocked users
- The **issue is sporadic** — the process completes on retry
- The **affected code is custom** — disabling custom enhancements resolves the issue
- The **component does not accept P1** per KBA 2155158
- The **financial loss is potential only** (not yet occurring)

---

## P2 / High — Validation Criteria

*Source: KBA 2155240 — Assessing Case Priority for SAP SuccessFactors | KBA 2155158 — Case Prioritization for SuccessFactors Platform/BizX*

### Qualifiers — a case is P2 when at least one applies (and P1 criteria are not met):

1. **Normal business processes are seriously affected** but the system is still operational (not Business Down)
2. **Necessary tasks cannot be performed** by a significant number of users, but business operations as a whole continue
3. A **workaround exists but is not feasible at scale** — it is too manual, too slow, or requires excessive effort to sustain
4. **Significant performance degradation** is materially impacting productivity without causing a full process blockage
5. **Incorrect data is being generated** and affects business operations, but has not yet corrupted downstream processes (e.g. payroll, legal)
6. A **go-live timeline is affected** but the go-live date is not immediately endangered
7. **Important deadlines are at risk** but they are not legally binding or not immediately approaching
8. A **meaningful subset of users is completely blocked** while other users can continue the process

> Note: If a P1 qualifier is met but a P1 disqualifier also applies (e.g. a workaround exists that reduces the blockage to partial), P2 is the appropriate floor priority — provided at least one P2 qualifier is also confirmed.

### Disqualifiers — P2 should be challenged when any of these apply:

- A **fully feasible workaround exists** and users can complete the process without significant operational burden
- Only a **small or non-critical subset of users** is affected
- The **affected process is peripheral** / not central to daily business operations
- The issue is **cosmetic** or has no measurable business consequence
- The case **qualifies as P1** — P1 always takes precedence over P2

### Business Impact Statement — Required Fields for P1 and P2

Per KBA 2155240 and SAP support guidelines, every High and Very High case must include a Business Impact Statement covering:

1. **System availability** — is the production system down or restricted?
2. **Affected business process** — which exact process is blocked?
3. **Number of users affected** — confirmed count vs. estimate
4. **Financial impact** — actual loss occurring now, or only potential?
5. **Deadlines at risk** — go-live date, payroll run, legal filing?
6. **Security implications** — any data breach or compliance risk?
7. **Workaround status** — does one exist? Is it feasible at scale?

---

## 7 Dimensions of Impact

Use these guiding questions when assessing each dimension.

### 1. URGENCY — Timing, deadlines, milestones

- Is the issue in production or in a project/go-live environment?
- What is the project timeline and current phase?
- What are the main milestones? What happens if the next one is missed?
- Will the customer proceed to the next phase with the issue still present?
- Does the customer have a legal, payroll, or regulatory deadline to complete the affected process?
- What is the effect of this issue over time — does it worsen?

### 2. HUMAN FACTOR — Users affected, their roles

- How many users are affected? (Confirmed count or estimate?)
- What are their roles in the process? Are they key users, all users, or a subset?
- Is every user in that role affected, or only some?
- How are users dealing with the process when they encounter the issue?
- Is there an alternative transaction or workaround available to them?

### 3. FINANCIAL — Quantifying the loss over time

- How does the issue affect the company financially?
- What process is being affected and what is the downstream financial consequence?
- Are there incorrect values being generated? How do they affect the outcome?
- Is a process not completing due to the issue?
- Is the financial loss already occurring, or is it only potential?
- How does the customer calculate the loss over a period of time? Is it a confirmed figure or a worst-case estimate?

### 4. ACCOUNTABILITY — Standard vs. custom code

- Is the affected code standard SAP SuccessFactors or customer-specific custom code?
- What happens when custom enhancements are disabled?
- Is there any custom code calling standard functions?
- Is the customer on the latest available release?
- Were there any software changes, upgrades, or configuration changes before the issue appeared?

### 5. COMPLEXITY — How to clarify the issue before solving it

- What exact behavior is the customer experiencing?
- Does the behavior prevent a process from finishing, or does it finish with incorrect results?
- If results are incorrect, do they cascade into other processes?
- Can the issue be replicated on demand, or is it sporadic?
- Does the issue involve an integration between multiple areas or products?
- If the issue is performance-related, does the customer have baseline metrics for comparison?

### 6. POLITICAL IMPACT — High-level management involvement

- Is higher management involved (C-level, CIO, VP)?
- Did management become involved since the last contact?
- Is the customer demanding extensive or frequent escalation calls?
- Is there reputational or relationship risk for SAP?

### 7. DATA INTEGRITY — Validating figures in the impact statement

- Are the numbers in the impact statement confirmed facts or estimates?
- How did the customer calculate the figures? (e.g. "2,000 users" may be a monthly hiring average, not 2,000 people currently blocked)
- Is the described impact a confirmed current blockage or a worst-case projection?
- If figures seem inflated, ask the customer to clarify the calculation method.

---

## Fundamental Information Checklist

### Live / Production Issue

| Question | Purpose |
|---|---|
| Is the production system affected? | Confirms P1 qualifier |
| Which exact business process is blocked? | Scopes the impact |
| Volume of transactions affected? | Quantifies scale |
| Number of end users affected? (confirmed or estimate) | Validates the human factor |
| Estimated financial impact? (actual or potential) | Validates financial dimension |
| Is a workaround feasible? | Key disqualifier check for P1; partial disqualifier for P2 |
| Are legal requirements being missed? | May trigger compliance urgency |
| Are there penalties for missed legal requirements? | Quantifies legal risk |

### Go-Live / Project Issue

| Question | Purpose |
|---|---|
| What product, functionality, or upgrade is at risk? | Scopes the go-live risk |
| What is the current project phase? | Urgency context |
| Is the project at a standstill? | Confirms blockage |
| How many consultants are idle? Estimated cost? | Financial dimension |
| What is the next milestone / Go/No-Go date? | Deadline urgency |
| What is the production go-live date? | Ultimate deadline |
| Financial loss if go-live is delayed or missed? | Quantifies risk |

---

## Communication Guidelines

When the analyst needs to communicate the assessment to the customer or escalation team:

- Get a full picture — both **technically and politically**, on SAP and customer sides
- Be transparent, but avoid exposing internal resource limitations
- Account for cultural differences without prejudice
- Handle escalated customers with patience; redirect toward resolution over emotion
- When challenging a priority, always offer a clear path to re-escalation: state exactly what information or evidence would justify a P1 or P2

---

## Reference KBAs

- KBA 2155240 — Assessing Case Priority for SAP SuccessFactors: https://me.sap.com/notes/2155240
- KBA 2155158 — Case Prioritization for SuccessFactors Platform/BizX: https://me.sap.com/notes/2155158

