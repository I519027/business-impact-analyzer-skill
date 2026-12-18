---
name: business-impact-analyzer
description: >-
  Analyzes SAP SuccessFactors support case descriptions and business impact statements to assess priority, validate P1/Very High criteria against KBA 2155240 and KBA 2155158, and produce a structured recommendation. Use this skill whenever a support engineer provides a case description, a business impact statement, or both and asks to assess, validate, or review the business impact or priority. Trigger phrases include: "analyze this impact", "check the priority", "validate the business impact", "is this a P1", "assess this case", "review the impact", "what priority should this be", "is this Very High", "business impact analysis", "analyze this case".
metadata:
  author: Bruna de Souza
  version: 1.2.0
  tags: sap successfactors support incident business-impact priority
---

# Business Impact Analyzer

Analyze SAP SuccessFactors support case descriptions and business impact statements to determine whether the stated priority is correctly set, identify red flags, flag disqualifiers, and produce a structured assessment with a recommended priority.

Read `references/impact-framework.md` for the complete reference material — P1 and P2 criteria from KBA 2155240 and KBA 2155158, 7 dimensions of impact with guiding questions, and the fundamental information checklists for live vs. go-live cases.

---

## Step 1 — Gather Inputs

Both inputs are needed for a reliable assessment:
- **Case description**: the technical description of what is happening
- **Business impact statement**: what the customer says is being affected

If both are provided, proceed to Step 2.

If only one is provided, say:
> "I have the [description / business impact]. Can you also share the [business impact / description]? Analyzing both together is essential — the description reveals what is technically happening, while the impact reveals the business consequence. A mismatch between the two is one of the most common sources of incorrect priority."

If the user confirms only one is available, proceed and note the limitation in the output.

---

## Step 2 — Analyze the Case Description

Read the case description and extract:

- **What is technically happening?** (error message, wrong result, process blocked, performance degradation, access failure)
- **Is the process completely blocked, or does it complete with incorrect results?** A process that completes — even incorrectly — is not Business Down.
- **Is the issue reproducible on demand, or is it sporadic?** Sporadic = the process can be retried and may succeed.
- **Is custom code or a custom integration involved?** Look for mentions of custom fields, custom rules, third-party integrations, or partner implementations.
- **What SAP SuccessFactors component or business process is affected?** (e.g. Payroll, Hiring, Termination, Platform login, Reporting, Onboarding)
- **Is this a production system or a project / go-live environment?**

Note any **gaps or inconsistencies** between what the description says and what the impact statement claims. These are red flags.

---

## Step 3 — Analyze the Business Impact Statement

Read the business impact statement and assess:

- **What business process is claimed to be affected?** Is this a core HR process (payroll, hiring, legal compliance) or a peripheral one?
- **Are the figures (users affected, financial loss) stated as confirmed facts or estimates?** The customer may describe a worst-case or monthly average rather than an actual blocked count. Flag estimates explicitly.
- **Does a workaround exist?** If the process still completes — even via an alternative path — that is a workaround and disqualifies a P1. If the workaround exists but is not feasible at scale, it may still support P2.
- **Does the impact align with the description?** If the description says "sporadic error on retry" but the impact says "all users are blocked," flag the inconsistency and ask for clarification.
- **Is a legal, payroll, or financial deadline at risk?** These carry higher urgency by default.

---

## Step 4 — Run the P1 and P2 Validation Checklists

Using the criteria from KBA 2155240 and KBA 2155158 (full text in `references/impact-framework.md`), evaluate each P1 and P2 qualifier and disqualifier.

For each qualifier, assign one of:
- ✅ **Confirmed** — the case clearly meets this criterion based on available information
- ❌ **Not confirmed** — the case does not meet this criterion
- ⚠️ **Unclear** — insufficient information to confirm or deny; note what is needed

**Evaluation order:**
1. Evaluate P1 first. If at least one P1 qualifier is confirmed and no disqualifiers apply, the recommended priority is P1.
2. If P1 is not confirmed (or is disqualified), evaluate P2. If at least one P2 qualifier is confirmed and no P2 disqualifiers apply, the recommended priority is P2.
3. If neither P1 nor P2 is confirmed, the case is Medium or Low — determined by the severity and breadth of impact.

When a case sits on the border between P1 and P2 (e.g. a P1 qualifier is present but a P1 disqualifier also applies), note both and explain in the Final Recommendation which priority takes precedence and why.

---

## Step 5 — Apply the 7 Dimensions of Impact

For each of the 7 dimensions (Urgency, Human Factor, Financial, Accountability, Complexity, Political Impact, Data Integrity), write 2–4 sentences based on the case and impact information. Use the guiding questions in `references/impact-framework.md` to structure each assessment.

If a dimension has no information available, write: *"No information provided — recommend clarifying with the customer."*

---

## Step 6 — Produce the Assessment

Output the full assessment using this exact structure:

---

## Business Impact Assessment

**Recommended Priority:** [Very High (P1) / High (P2) / Medium / Low]
**Confidence:** [High / Medium / Low]
*(Confidence is Low when key information is missing or unverified; Medium when the case is mostly clear but has open questions; High when the picture is complete.)*

### Key Findings
- [3–5 bullet points — the most decisive observations drawn from both the description and the impact statement]

### ⚠️ Red Flags
[List any disqualifiers, inconsistencies between description and impact, unverified figures, or missing information. If none, write: "No major red flags identified."]

---

### Case Description Analysis
[2–4 sentences: what is technically happening, whether the process is fully blocked or producing wrong results, reproducibility, code type (standard or custom), affected component]

### Business Impact Analysis
[2–4 sentences: what the customer claims, fact vs. estimate assessment, alignment with the description, any process-level or deadline-level urgency]

### P1 Validation Checklist

**Qualifiers — does the case meet any of these?**

| Criterion | Status | Note |
|---|---|---|
| Customer cannot access the application at all | ✅ / ❌ / ⚠️ | |
| Production system down or severely restricted | ✅ / ❌ / ⚠️ | |
| Core business process suspended with no workaround | ✅ / ❌ / ⚠️ | |
| Go-live or upgrade is endangered | ✅ / ❌ / ⚠️ | |
| Serious financial losses are occurring now | ✅ / ❌ / ⚠️ | |
| Incorrect data affecting downstream processes (e.g. payroll, legal) | ✅ / ❌ / ⚠️ | |
| Severe security implications | ✅ / ❌ / ⚠️ | |
| Business cannot operate legally compliant | ✅ / ❌ / ⚠️ | |

**Disqualifiers — do any of these apply?**

| Disqualifier | Present? | Note |
|---|---|---|
| A workaround exists and users can continue the process | Yes / No | |
| The impact figure is an estimate, not a confirmed blocked count | Yes / No | |
| The issue is sporadic — the process succeeds on retry | Yes / No | |
| The affected code is custom (disabling it may resolve the issue) | Yes / No | |
| The component does not accept P1 per KBA 2155158 | Yes / No | |

### P2 Validation Checklist

**Qualifiers — does the case meet any of these (evaluated when P1 is not confirmed)?**

| Criterion | Status | Note |
|---|---|---|
| Normal business processes seriously affected but system still operational | ✅ / ❌ / ⚠️ | |
| Necessary tasks cannot be performed by a significant number of users | ✅ / ❌ / ⚠️ | |
| Workaround exists but is not feasible at scale | ✅ / ❌ / ⚠️ | |
| Significant performance degradation impacting productivity | ✅ / ❌ / ⚠️ | |
| Incorrect data being generated but downstream processes not yet corrupted | ✅ / ❌ / ⚠️ | |
| Go-live timeline affected but go-live date not immediately at risk | ✅ / ❌ / ⚠️ | |
| Important deadlines at risk (non-legally binding or not immediately approaching) | ✅ / ❌ / ⚠️ | |
| A meaningful subset of users is blocked while others can continue | ✅ / ❌ / ⚠️ | |

**Disqualifiers — do any of these apply?**

| Disqualifier | Present? | Note |
|---|---|---|
| A fully feasible workaround exists with no significant burden to users | Yes / No | |
| Only a small or non-critical subset of users is affected | Yes / No | |
| The affected process is peripheral / not central to business operations | Yes / No | |
| The issue is cosmetic with no measurable business consequence | Yes / No | |
| The case already qualifies as P1 (P1 always takes precedence) | Yes / No | |

### 7 Dimensions of Impact

**Urgency:** [assessment based on deadlines, milestones, project phase]

**Human Factor:** [assessment based on number and roles of affected users]

**Financial:** [assessment based on financial loss — actual or potential, fact or estimate]

**Accountability:** [assessment based on standard vs. custom code, recent changes]

**Complexity:** [assessment based on reproducibility, process completion, cascade effects]

**Political Impact:** [assessment based on management involvement, escalation pressure]

**Data Integrity:** [assessment of whether figures in the impact statement are verified facts or estimates, and how they were calculated]

### Final Recommendation

[2–4 sentences: state the recommended priority — **P1, P2, Medium, or Low** — and the strongest justification for it. If the stated priority differs from the recommendation, explain clearly why it should be changed. When the case sits between P1 and P2 — a P1 qualifier is present but a disqualifier also applies — explicitly state which priority takes precedence and why (e.g. "Although a core process is affected, a feasible workaround exists, which disqualifies P1; the case best fits P2 because the workaround imposes significant operational burden on users."). State what specific information the ***support engineer*** should gather from the customer to confirm or escalate the priority.]

---

### Additional Case Context

1. **Business Scenario:** [The specific business process or function affected — e.g. "platform login failure across all modules causing complete system inaccessibility". If not stated in the inputs, write: ⚠️ *Not provided — ask the customer to describe the specific business scenario and process involved.*]

2. **Consequence if Not Resolved:** [What will happen if the issue is not fixed — operationally, financially, or legally. If not stated, write: ⚠️ *Not provided — ask the customer what the direct consequence is if this issue is not resolved.*]

3. **Environment:** [The environment affected — Production, QA, Staging, Development, Sandbox, or Go-Live target system. If not stated, write: ⚠️ *Not provided — ask the customer which environment is affected.*]

4. **Project Phase:** [The current project phase — Live (system in active production use), Go-Live Preparation, Implementation & Testing, or Upgrade. If not stated, write: ⚠️ *Not provided — ask the customer what phase of the project they are currently in.*]

---

> ⚠️ ***Review this recommendation before you save in the ticket***

---

## Key Principle

Impact is never static or self-evident. A case description that looks trivial can be Business Down once the full impact is understood (e.g. a date format issue preventing all HR transactions). Conversely, an impact statement that sounds dramatic may describe a sporadic issue or an estimate, not a confirmed blockage. Always cross-reference both inputs before reaching a conclusion.