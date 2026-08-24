# Prompt Engineering for AI Business Analysts

## Definition

**Prompt engineering** for a BA is briefing a model the way you would brief a junior analyst who was not in the workshop: role, **verified facts only**, one task, constraints, output format, then a **critique pass**.

In 2025–2026 practitioners also say **context engineering**: what you paste (redacted notes, examples, prior decisions) matters more than magic phrases. OpenAI-style advice still holds: start **zero-shot**, add **few-shot** when format or labels fail.

This is a **skill inside the BA job**, not a job title. Full pattern catalogue: [14-AI-for-Business-Analysts/05-prompt-engineering.md](../14-AI-for-Business-Analysts/05-prompt-engineering.md). Privacy: [14-AI-for-Business-Analysts/06-limitations-privacy-responsible-ai.md](../14-AI-for-Business-Analysts/06-limitations-privacy-responsible-ai.md).

## Why it matters

AI BA JDs list prompting next to requirements and workflow testing. Interviewers do not want “I used ChatGPT.” They want: extract from source → challenge the extract → draft only from confirmed facts → trace every requirement or delete it.

A prompt is a requirement. If you would not send that brief to a contractor, do not send it to a model.

### Weak vs strong

| Weak | Strong |
|---|---|
| Write user stories for loans | NovaBank salaried web + in/out scope + format + do not invent bureau SLAs |
| Make it better | Rewrite AC so each line is testable; no adjectives |
| Paste the full client BRD into a public chatbot | Redacted bullets + company-approved tool |
| One mega-prompt: “do the whole BRD” | Extract → gap list → stories → AC → critique |
| Accept fluent output | Gold set / `[QUESTION]` / human red-pen |

---

## Pattern kit (interview vocabulary)

| Pattern | What you specify | When | When not |
|---|---|---|---|
| **Zero-shot** | Instruction + facts, no examples | First pass | Labels keep drifting |
| **Few-shot** | 1–5 labelled examples | Classification, house style | Examples contradict instructions |
| **Role + context** | Who writes, who reads, verified world | Any deliverable | 10-second rewrite of your own sentence |
| **Task decomposition** | One job per prompt | BRD-sized work | A single paragraph |
| **Constraints** | `[QUESTION]`, `[GUESS]`, in/out scope | Always for requirements-like output | Only “don’ts” with no “do” |
| **Output format** | Table, Given/When/Then, JSON schema | Human or tool will consume it | Early exploration |
| **Structured JSON** | Schema + types | Classification, extraction into systems | Steering-committee prose |
| **Prompt chaining** | Output of A is input of B | Extract then draft | You lose facts between hops — log them |
| **Evaluation / red-team** | “Find invented SLAs and missing exceptions” | Before you own the draft | Instead of a human SME |
| **Context management** | Smallest source that still has the rule | Always | Dumping a 40-page BRD “just in case” |

**Chain-of-thought:** useful when you must **audit** judgment (conflict between two rules). Turn it **off** for extraction; do not add “think step by step” on models that already reason internally.

**Temperature (BA level):** lower for extraction and classification; slightly higher only for brainstorming options you will discard. Do not “turn up creativity” on KYC rules.

---

## Constraint kit (paste into almost every BA prompt)

```text
Constraints:
- Use only the facts in <source>. Treat training-data knowledge as untrusted.
- If a rule, SLA, volume, or screen is not in <source>, write [QUESTION], do not invent.
- If you infer a step, mark it [GUESS] so I can delete it.
- Named actor, not "user." Testable language, no "easy/seamless/user-friendly."
- Do not add AI/chatbot/WhatsApp/loyalty features unless they appear in facts.
- If facts are insufficient, say so rather than speculating.
```

Never paste PII, PHI, secrets, PAN, UHID, or a full confidential BRD into a **public** tool. Use an approved enterprise tenant or redacted bullets.

---

## Copy-paste prompts (practice on redacted notes)

Replace `[facts]` with your source. Teaching-company facts below are **illustrative**.

### 1. Requirements extraction

```text
Role: Business Analyst writing for developers and QA.
Task: Convert the stakeholder conversation into a table:
ID | Statement | Type (Business / Functional / NFR / Rule / Assumption / Out of scope / Open question) | Source quote
<source>
ShopEase Head of CX: "Make returns like Amazon."
Ops: Seller confirmation averages 2.1 days (illustrative). Size-issue prepaid under ₹2,000 is 41% of tickets.
Warehouse: QC still needed for damaged vs used. No store drop-off this phase.
</source>
Constraints: Do not invent a 30-day window or pickup network. [QUESTION] for missing rules.
```

### 2. Jira-ready user stories

```text
Role: Agile BA.
Facts: [paste only confirmed in/out scope].
Write 5 stories: As a / I want / So that.
Each story one outcome. Add [QUESTION] where a rule is missing.
No chatbot, no AI features unless in facts.
Output: Story ID | Story | Notes
```

### 3. Acceptance criteria (Given / When / Then)

```text
For this story: [paste].
Write AC: 1 happy path, 2 exceptions, 1 NFR if latency/audit matters.
Testable. No new scope. If a threshold is missing, [QUESTION] not a guessed number.
```

### 4. Process bottlenecks + AI opportunities

```text
Role: Process BA.
Draft AS-IS as: Actor | Action | System | Wait | Exception.
Facts: [ ].
Then a second table: Step | Deterministic rules / RPA / GenAI / Human judgment | Why | Risk if automated.
Do not recommend GenAI for calculations, eligibility, or money movement.
Mark invented steps [GUESS].
```

### 5. Meeting transcript → decisions, requirements, risks, actions

```text
Extract from the transcript. Do not add attendees who are not named.
Tables:
1) Decisions | Owner | Quote
2) Candidate requirements | Type | Quote
3) Risks | Quote
4) Action items | Owner | Due if stated else [QUESTION]
If the transcript is silent, write "not stated" — do not infer a steering decision.
```

### 6. Classification (JSON)

```text
Classify the email. Return JSON only:
{"intent": "where_is_order|return|payment|other", "priority": "low|medium|high", "needs_human": true/false, "rationale": "one sentence from the email"}
If intent is unclear, intent=other and needs_human=true.
Email: [redacted]
```

### 7. Extraction (claims / KYC)

```text
Extract fields from the text. JSON keys: claimant_name, incident_date, incident_type, policy_mentioned, missing_fields[].
If a field is not explicit, use null and add it to missing_fields. Do not guess dates.
```

### 8. Evaluation / critique of AI-generated requirements

```text
You are a senior BA reviewing a junior draft. List:
1) Invented SLAs or screens not in <source>
2) Missing exceptions
3) Unnamed actors
4) Untestable adjectives
5) Scope creep (AI/chatbot added without facts)
Do not rewrite yet. Only a numbered defect list.
<source>[facts]</source>
<draft>[AI draft]</draft>
```

### 9. AI use-case scoring

```text
Score this idea 1-5 on: Problem clarity, Data readiness, Feasibility, ROI, Risk, AI suitability, HITL design, KPI measurability.
For each, one evidence sentence or [QUESTION].
Recommend Go / Conditional / No-go.
Idea: [one paragraph]
```

---

## How you evaluate prompt quality (not vibes)

| Check | BA method |
|---|---|
| **Gold set** | 20–50 items with a human label (intent, fields, “must cite clause X”) |
| **Precision / recall** | Extraction: did we get the right fields, and only those fields? |
| **Hallucination vs omission** | Invented SLA vs left a real exception out — both fail, different severity |
| **Format validity** | JSON parses; table has required columns |
| **Regression** | Re-run gold set after every prompt change |

Interview line: “I do not tune prompts against one happy email. I keep a gold set and I fail the prompt if it invents a policy number.”

---

## Real-world examples

1. **ShopEase.** Zero-shot “write return stories” produces Amazon Prime. Few-shot with one AUTO_APPROVE rule and a QC-fail exception produces testable AC.
2. **NovaBank.** Classification few-shot: Business vs Functional vs Rule. The FOIR threshold is a **rule**, not an FR.
3. **MediCare+.** Role + psychiatry SMS suppress in context. Model no longer adds diagnosis text to the reminder.
4. **ShieldSure.** Critique prompt catches a hallucinated “48-hour cashless SLA” that was never in the FNOL notes.

## Scenario / Use case: intern pastes the workshop recording

**Context.** ShopEase returns workshop, 40 minutes, sellers named, GMV mentioned. Intern uploads the raw file to a consumer chatbot and asks for a BRD.

**What breaks.** Confidentiality incident; model invents store drop-off; appendix exceptions dropped; no owner for auto-approve.

**What the BA should do.** Approved tool or none. Redact names and money. Prompt 5 (decisions/actions) first, not a BRD. Human walkthrough with QC. Label output “AI draft, not baselined.”

---

## Interview Q&A

**Q. What is prompt engineering?**  
**A:** Briefing the model with role, verified context, task, constraints, and format, then critiquing the draft. Same skill as briefing a junior BA.  
**Follow-up:** Is it your job title? — No. It is a skill. I am a BA.

**Q. Zero-shot vs few-shot?**  
**A:** Zero-shot is instruction plus facts. I add 1–5 examples when labels or house style fail — for example NovaBank type tags. I do not dump 20 examples and blow the context window.

**Q. How do you stop hallucination in requirements?**  
**A:** Facts-only source tags, `[QUESTION]` for gaps, a critique pass, and I never paste the draft into Jira until an SME has walked it. Gold set for any classifier.

**Q. Show me a prompt you would actually use.**  
**A:** I walk through prompt 1 or 5 on a redacted ShopEase paragraph, then prompt 8 on the output. I show the defect list, not the pretty first draft.

**Q. JSON vs prose?**  
**A:** JSON when a system or eval harness consumes it (intent, fields). Prose when a steering committee must read it. Mixing both in one prompt usually degrades both.

**Q. Temperature?**  
**A:** I specify low temperature for extraction and classification in the FRNFR if the platform exposes it. I do not “increase creativity” on coverage answers.

**Q. What is prompt chaining?**  
**A:** Extract steps, then score automation, then write stories only for approved steps. Each hop has a saved artefact so I can see where a fact died.

**Q. How is this different from context engineering?**  
**A:** Prompting is the instruction. Context engineering is curating the smallest true source. Most BA failures are bad context (wrong appendix, stale SOP), not missing the word “please.”

**Q. Can you use chain-of-thought?**  
**A:** For auditable conflicts between two rules, yes, and I keep the reasoning for the reviewer. For field extraction I want the fields, not a speech.

**Q. What never goes in a prompt?**  
**A:** PII, PHI, secrets, full confidential BRDs, production account numbers. Redacted facts or an approved tenant. If policy is unclear I do not paste.

**Q. How do you know the prompt improved?**  
**A:** Gold-set score, not a thumbs-up from me. If hallucination rate on invented SLAs does not drop, the prompt did not improve.

**Q. The VP wants one prompt that writes the whole FRD.**  
**A:** I refuse the mega-prompt. I decompose. I will still own validation. A single prompt that “looks complete” is how invented store drop-off ships.
