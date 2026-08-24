# Prompt Engineering Playbook for Business Analysts (2025–2026)

This is a **BA playbook**, not a prompt-engineer textbook. You are briefing a fast intern who has never sat in your workshop, does not know ShopEase policy, and will invent Amazon-shaped rules unless you stop it.

Read [01-generative-ai-and-llm-fundamentals.md](01-generative-ai-and-llm-fundamentals.md) first. Privacy rules in [06-limitations-privacy-responsible-ai.md](06-limitations-privacy-responsible-ai.md) are mandatory, not optional.

**Teaching companies used here:** ShopEase (e-commerce returns), NovaBank (loans / KYC), MediCare+ (OPD appointments), ShieldSure (claims). All facts below are **illustrative practice data**. Never paste a real client BRD, patient list, or secret into a public tool.

---

## Definition

**Prompt engineering** (for a BA) is writing a brief so an LLM drafts a useful artifact: role, verified context, task, constraints, output format, and a critique pass.

In 2025–2026 the industry name is shifting toward **context engineering**: curating *what* the model sees (facts, examples, prior decisions), not hunting for magic phrases. Anthropic’s 2025 guidance: less scaffolding, more curation. OpenAI’s long-standing advice still holds: start zero-shot, add examples when format fails, then consider more heavy methods.

It is the same skill as briefing a junior BA. Vague brief → generic Amazon/Netflix stories. Tight brief → a draft you can red-pen.

## Why it matters

AI Business Analyst roles now list prompt engineering next to requirements, process analysis, and AI workflow testing. Interviewers do not want “I used ChatGPT.” They want a **layered workflow**: extract from source → challenge the extract → draft only from confirmed facts → trace every requirement back to a line, or delete it.

A prompt is a requirement. If you would not send that brief to a contractor, do not send it to a model.

---

## How BAs actually prompt in 2025–2026

Use one lightweight wrapper. All popular acronyms (RTF, CRAFT, STCO) are the same BA brief:

| Slot | BA meaning | Always include? |
|---|---|---|
| **Role** | Whose quality bar (Agile BA, not “helpful assistant”) | Yes |
| **Context** | Only verified facts, in/out scope, systems, actors | Yes |
| **Task** | One verb: Extract, Classify, Draft, Critique, Score | Yes |
| **Constraints** | What not to invent; [QUESTION] / [GUESS] tags | Yes |
| **Format** | Table, Given/When/Then, JSON schema, Jira fields | Yes |
| **Examples** | 1–3 gold samples of *your* house style | When format or labels matter |
| **Uncertainty** | “If the source does not say it, say so” | Yes for anything that becomes a requirement |

**Default workflow (say this in interviews):**

```text
1. Redact. Strip PII, secrets, client names, raw BRDs.
2. Zero-shot a tight brief (role + facts + format + do-not-invent).
3. If format or labels drift → add 2–3 few-shot examples.
4. If the job is multi-stage → chain prompts; inspect each hop.
5. Critique / red-team the draft against the source.
6. You own the baseline. The model does not sign UAT.
```

**Model note (2026):** Reasoning / “extended thinking” models already think internally. OpenAI and Anthropic both say: do **not** pile on “think step by step” for those models — it is redundant and can distract. Use explicit chain-of-thought when you need *visible* reasoning you can audit, or when you are on a non-reasoning chat model.

---

# 1. Patterns

Each pattern: **what it is**, **when a BA uses it**, **when not to**, **tiny example**.

## 1.1 Zero-shot

**What.** Instruction + facts. No examples.

**Use when.** The task is standard BA English (summarize notes, list open questions, rewrite a paragraph) and you have not yet seen the model fail the format.

**Do not use when.** You have a house style (Jira fields, requirement IDs, label set) the model cannot guess. OpenAI’s own order is still: zero-shot first, then few-shot.

**ShopEase (zero-shot, good enough):**

> You are a BA. Using only the facts below, list in-scope and out-of-scope as two bullet lists. If a fact is missing, write [QUESTION]. Do not invent channels.
>
> Facts: ShopEase prepaid Size returns under ₹2,000 auto-approve. Phase 1 is app + web. International and store drop-off are out of scope.

## 1.2 Few-shot

**What.** 1–3 input/output examples, then the new input. Also called N-shot. 2026 business practice: this is the highest-leverage upgrade for *repeated* tasks (ticket classification, story shape, extraction schema).

**Use when.** Format, tone, or label inventory is house-specific. Classification. Extraction into a schema. “Write like our last three stories.”

**Do not use when.** Your examples contradict the instructions, or you are on a reasoning model and the examples are noisy. Bad examples teach the wrong bar. Majority-label bias is real: if 4 of 5 examples are “Functional,” the fifth ticket becomes Functional too.

**NovaBank (few-shot labels):**

> Classify each statement as Business | Functional | NFR | Business rule | Assumption | Out of scope.
>
> Example 1: “Salaried personal loan via web in 10 minutes.” → Business
> Example 2: “Applicant can upload salary slips (PDF, max 5 MB).” → Functional
> Example 3: “Bureau call must complete within 8 seconds at p95.” → NFR
>
> Now classify:
> “FOIR > 50% makes salaried applicants ineligible unless credit manager override.”

**Expected:** Business rule. If the model says Functional, your examples were not sharp enough — add a rule example, not another FR.

**How many examples.** Start with one (one-shot). Add to 3–5 only if the model still misses edge cases. More than 5 rarely helps a BA chat and burns context.

## 1.3 Role and context

**What.** Who the model is writing *as*, who it is writing *for*, and the verified world.

Role without context is costume play (“act as a principal BA”) and still produces generic banking stories. Context without role dumps facts and gets a blog post.

**Use when.** Always, for anything that might become a deliverable.

**Do not use when.** You are doing a 10-second rewrite of *your own* sentence. Skip the persona.

**MediCare+ (role + context):**

> Role: BA writing for developers, QA, and the clinic operations lead. Audience is not a patient.
> Context: MediCare+ OPD. Confirmed appointments. Reminder SMS 24 hours before. Psychiatry department must not receive diagnosis text in SMS. Channel: SMS only in this slice. Do not add WhatsApp.
> Task: Draft 4 functional requirements with IDs FR-APT-xx.
> Constraint: If a clinical rule is not in the facts, [QUESTION]. Do not cite a real hospital policy.

**Why it works.** The “why” (ops lead + QA will test it; psychiatry is a suppression rule) lets the model choose the right level of detail. Anthropic’s 2025 note: explaining *why* a constraint exists beats shouting NEVER.

## 1.4 Task decomposition

**What.** Split one mega-prompt (“do the whole BRD”) into focused jobs.

**Use when.** The artifact has parts that fail for different reasons (extraction vs drafting vs scoring). When a single prompt mixes “find bottlenecks” and “write Jira stories,” both get worse.

**Do not use when.** The task is one paragraph. Decomposition tax is extra latency and extra places to lose a fact.

**ShieldSure decomposition (not one blob):**

1. Extract claim-process steps from redacted notes.
2. Mark waits, handoffs, systems.
3. Score each wait as automation candidate vs human-required.
4. Only then draft stories for the *approved* candidates.

That is task decomposition. If you run it as four chats feeding each other, it is also **prompt chaining** (1.8).

## 1.5 Constraints

**What.** Boundaries: in/out scope, do-not-invent, tags for gaps, banned patterns (Prime, 30-day Amazon window, store QR).

**Use when.** Always for requirements-like output. Models complete *typical* e-commerce / bank / hospital text. Typical ≠ your policy.

**Do not use when.** You only list “don’ts” with no “do.” OpenAI: say what to do instead. “Do not use bullet points” is weaker than “Write two short paragraphs because this goes in a steering email.”

**Constraint kit (paste into almost every BA prompt):**

```text
Constraints:
- Use only the facts in <source>. Treat training-data knowledge as untrusted.
- If a rule, SLA, volume, or screen is not in <source>, write [QUESTION], do not invent.
- If you infer a step, mark it [GUESS] so I can delete it.
- Named actor, not “user.” Testable language, no “easy/seamless/user-friendly.”
- Do not add AI/chatbot/WhatsApp/loyalty features unless they appear in facts.
- If facts are insufficient, say so rather than speculating.
```

## 1.6 Output formatting

**What.** Exact shape: Markdown table columns, Jira field list, Given/When/Then, JSON schema.

**Use when.** A human or a tool will consume the output (Jira paste, Confluence, eval harness).

**Do not use when.** You want exploratory thinking. Format too early and the model fills every cell, including cells that should be blank.

**OpenAI-style delimiter habit:** put instructions first; wrap source in `###` or XML-like tags so the model does not treat your notes as instructions.

```text
Instructions: Extract decisions only. Output a Markdown table: Decision | Owner | Date | Source quote.
### SOURCE
[paste redacted notes]
###
```

## 1.7 Chain-of-thought — when useful vs not

**What.** Ask the model to reason in steps before the answer. Variants: “think step by step” (zero-shot CoT), worked examples with reasoning (few-shot CoT), or tagged `<thinking>` then `<answer>`.

**Useful for BAs when:**

- Multi-step analysis you must audit: bottleneck diagnosis, FOIR-style rule interactions, “does rule A conflict with rule B?”
- You are on a **non-reasoning** chat model and the task has cumulative logic.
- You need the reasoning *visible* for a reviewer (compliance, interview demo).

**Not useful / actively harmful when:**

- Classification, extraction, lookup, or “rewrite this AC.” Extra reasoning invites extra invention. n8n’s 2026 guidance: CoT on simple factual tasks can make the model second-guess a correct answer.
- **Reasoning / extended-thinking models (2025–2026):** providers say do not prompt “think step by step.” They already do. A 2026 finding on reasoning-specialized models: few-shot CoT can *hurt* vs plain zero-shot because the model spends tokens matching example style.
- You need strict JSON. Ask for schema, not a diary of thoughts mixed into the JSON.

**ShieldSure (CoT on — conflict analysis):**

> Using only these two rules, reason in short bullets, then conclude Conflict | No conflict | Need human.
> Rule A: Cashless claim cannot be approved if the hospital is not on the network at admission date.
> Rule B: Emergency admission may start treatment before network check; pre-auth follows within 24 hours.
> Show: what each rule governs, where they overlap, what a claims assessor would still need to ask.

**ShopEase (CoT off — extraction):**

> Extract return window by category from the source. Table: Category | Days | Exception. No step-by-step. If missing, [QUESTION].

**Practical split:** CoT for *judgment*. Schema + low temperature for *extraction*.

## 1.8 Prompt chaining

**What.** Separate prompts, sequential. Output of hop N is input to hop N+1. Anthropic 2025: use chaining when you need inspectable intermediate work, not because the context window is small.

**Use when.** Meeting → decisions → requirements → stories → AC. Or extract → classify → draft → critique. Each hop has a different failure mode; you want to catch lies early.

**Do not use when.** One hop already works. Chaining costs latency and can drop facts if you do not pass the source forward.

**BA chain (copy this pipeline):**

| Hop | Prompt job | You inspect |
|---|---|---|
| 1 | Extract claims, quotes, numbers from source | Any invented number? |
| 2 | Classify: decision / requirement seed / risk / action / parking lot | Quiet “except” dropped? |
| 3 | Draft stories only from hop 2 rows tagged requirement | Scope creep? |
| 4 | Critique: untestable, missing exception, untraced | You delete or keep |

Pass **source + hop output** each time. If you pass only the summary, hallucinations compound.

## 1.9 Structured JSON

**What.** Force a machine-readable object. In APIs, **structured outputs / JSON schema with `strict: true`** (OpenAI from GPT-4o onward; Anthropic structured outputs generally available into 2026) beat “please return JSON.” Schema adherence is a decoding constraint, not a polite request. Older “JSON mode” only guarantees valid JSON, not your keys.

**Use when.** You will count, eval, or load into Jira/a sheet. Classification and extraction should almost always be JSON or a table with fixed columns.

**Chat workaround (no API):** “Output only valid JSON. No markdown fence unless I ask. Begin with `{`. Schema: …” Prefill `{` in APIs.

**JSON contract BAs actually need:**

```text
{
  "items": [
    {
      "id": "string",
      "statement": "string",
      "type": "business | functional | nfr | rule | assumption | question",
      "source_quote": "string or null",
      "confidence": "high | medium | low",
      "invented": false
    }
  ],
  "gaps": ["string"]
}
```

Rules for the model: every object key listed; use `null` not omitted keys; `invented` must be true if `source_quote` is null; never add extra keys.

**BA vs engineer:** You define the schema (fields a BA cares about). Engineering wires `strict` schema. You still gold-set the values.

## 1.10 Classification

**What.** Assign each input to a closed label set.

**Use when.** Requirement type, ticket intent, priority bucket, in-scope vs out, sentiment of feedback (with caution).

**Do not use when.** Labels are overlapping and you have not defined a tie-break. “Must feel premium” is not an NFR.

**Few-shot + enum JSON** is the pattern. Include 1 edge case (wish vs NFR).

**NovaBank ticket intent (closed set):**

> Labels (exactly one): KYC_block | disbursement_delay | card_not_received | rate_enquiry | complaint_other.
> If two could apply, pick the one that blocks the customer *today*, put the other in `secondary`.
> Output JSON. Do not create new labels.

## 1.11 Extraction

**What.** Pull spans from a source into slots. This is the BA workhorse: notes → decisions, transcript → actions, SOP → rules.

**Use when.** The truth is *in the text*. Extraction is not generation.

**Do not use when.** The source does not contain the field. Extraction prompts that demand every slot filled will hallucinate. Allow `null` and `[QUESTION]`.

**Error types you must separate (2026 extraction evals):**

| Error | Meaning | Hits |
|---|---|---|
| Match | Same meaning as gold | Precision and recall up |
| Mismatch | Field present, wrong value | Both down |
| Omission | In source/gold, missing in output | Recall down |
| Hallucination | Not in source, model invented | Precision down |

A fluent BRD section with extra SLAs is a **hallucination problem**. A transcript summary that dropped “except psychiatry” is an **omission problem**. Different fixes: tighter “use only source” vs “list every exception word: except, never, only if, don’t, legal.”

## 1.12 Evaluation prompts

**What.** A second prompt that scores or critiques an output against a rubric or the source. Also called LLM-as-judge. BAs use a lighter version: the **critique / red-team pass**.

**Use when.** After any draft that might be baselined. After extraction, to hunt invented numbers.

**Do not use when.** You have no rubric. “Is this good?” is vibes. Judges also show position bias, verbosity bias, and self-preference. For BA work, binary pass/fail + written fail reasons beats 1–5 stars (Galtea 2026: Likert clusters on 3–4 and is not actionable).

**Always pass the source into the judge.** A judge that only sees the draft cannot catch hallucinations.

## 1.13 Context management

**What.** The context window is finite. Everything in the chat — system text, your facts, examples, previous drafts — competes. 2025–2026 practice: **progressive disclosure** (load only what this hop needs), put critical constraints at the **start and end** of long pastes, and **compact** long threads (summarize decisions; do not resend the whole FRD).

**BA rules:**

| Do | Do not |
|---|---|
| Paste the *section* you are working (returns happy path) | Paste a 40-page client BRD |
| Keep a “facts block” you reuse | Rely on the model to remember workshop 3 |
| New chat when the topic changes (KYC vs disbursement) | One eternal thread “about NovaBank” |
| After 20 turns, paste a decision log as the new source | Assume turn 1 constraints still bind |
| Redact before paste | Hope the vendor’s enterprise plan “is fine” for PAN |

**Lost-in-the-middle:** models attend better to the beginning and end of long context. Repeat the non-negotiable constraint at the bottom: “Psychiatry SMS: no diagnosis. If you added diagnosis, delete it.”

**Compaction (BA version):** when the thread is huge, write a 15-line decision log yourself (or prompt: “Extract decisions, owners, open questions only”) and start a new chat with that log + the current task. Anthropic’s engineering note: compact too aggressively and you lose the quiet exception. Prefer **recall first** (capture every decision), then trim fluff.

---

# 2. Business-oriented prompts — full copy-paste

How to use each block:

1. Replace `<SOURCE>` with **redacted** notes (see §4).
2. Run in an **approved** tool.
3. Treat output as a draft. You still elicit, validate, baseline.

Fictional sources are included so you can practice today without a client.

---

## 2.1 Requirements extraction from a stakeholder conversation

**When.** After a workshop. You have notes, not a BRD.

**Chain:** extract → you delete [GUESS] → only then stories.

### Prompt (copy)

```text
Role: Business analyst extracting requirements from a workshop. You are not the product owner.

Task: Extract candidate requirements from <SOURCE> only.

Output a Markdown table with columns:
| ID | Actor | Statement | Type (business / functional / nfr / rule / assumption / out-of-scope) | Source quote (short) | Gap |

Rules:
- One statement per row. Atomic. Named actor.
- Type must be one of the enum values.
- Source quote must be a paraphrase or snippet that appears in <SOURCE>. If you cannot quote it, do not emit the row; put a row in Gap instead.
- If the speaker was unsure, Type = assumption or Gap, not functional.
- Do not invent SLAs, channels, or integrations.
- Do not write user stories yet.
- Prefer [QUESTION] over a made-up number.

After the table, list:
1. Conflicts (two statements that cannot both be true)
2. Decisions implied but not explicit
3. People I must re-interview, with why

<SOURCE>
ShopEase returns workshop (redacted). Present: Ops lead, Seller ops, CX, BA.
Ops: Prepaid Size returns under 2000 rupees sit with sellers 2.1 days on average. We want auto-approve for that slice only.
Seller ops: We still need a notice when it auto-approves. We will not do QC. Warehouse QC stays.
CX: Customers ask for store drop-off. We said not this quarter.
Ops: COD returns are a different mess. Out of scope.
CX: If QC fails after auto-approve, customer thinks money is coming. That path is undefined.
Seller ops: Innerwear still 7-day window. Do not touch category policy today.
Someone: Maybe a chatbot to explain the status.
Ops: No chatbot in phase 1.
</SOURCE>
```

### What good looks like

Rows for auto-approve slice, seller notice, QC remaining, COD out of scope, QC-fail path as [QUESTION], chatbot out of scope. **No** store drop-off as a requirement. **No** 30-day window.

### You still do

Walk Seller ops: notice channel (email vs seller portal) and SLA for “notice.” QC-fail money path is a workshop, not a model guess.

---

## 2.2 Jira-ready user stories

**When.** You already have extracted, validated statements — not raw chat.

### Prompt (copy)

```text
Role: Agile BA writing Jira stories for developers and QA. Not a copywriter.

Context:
- Product: ShopEase returns, phase 1
- In scope: prepaid, reason = Size, amount < ₹2,000, app + web
- Out of scope: chatbot, store drop-off, international, COD, category-policy change
- Systems: Returns service, Seller portal, Warehouse QC, Refunds
- Metric to protect: seller wait on this slice (today 2.1 days) should become 0 for auto-approve; refund still waits on pickup/QC

Task: Write Jira-ready stories from <VALIDATED_REQUIREMENTS> only.

For each story output exactly:

**Title:** max 70 characters, verb + object (no “and”)
**User story:** As a <named role>, I want <one capability>, so that <measurable or operational outcome>
**Issue type:** Story
**Priority:** Must / Should / Could  (MoSCoW from facts, not from enthusiasm)
**Description:** 3–5 lines. Include in-scope slice and out-of-scope reminder.
**Acceptance criteria:** (placeholder: "See AC in next prompt — do not invent AC here")
**Dependencies:** systems named in context only
**Questions:** [QUESTION] list
**Labels:** returns, auto-approve

Rules:
- One outcome per story. No “and also chatbot.”
- Do not mention Prime, loyalty, QR stores, or 30-day windows.
- If a rule is missing (e.g. Size vs Size+Color), [QUESTION], do not pick.
- Maximum 6 stories. If more are needed, say which you deferred and why.

<VALIDATED_REQUIREMENTS>
- Prepaid Size returns < ₹2,000 auto-approve on submit; seller does not confirm.
- Seller receives notice of auto-approve (channel unspecified).
- Warehouse QC unchanged.
- If QC fails after auto-approve, refund must not silently complete; path unspecified.
- COD, store drop-off, chatbot: out of scope.
</VALIDATED_REQUIREMENTS>
```

### Weak output you must reject

> As a user, I want to return items easily so that I am happy.

### Strong shape

> As a prepaid ShopEase buyer, I want a Size return under ₹2,000 to auto-approve on submit so that I am not blocked on a 2.1-day seller queue.
> As a seller, I want a notification when a return was auto-approved so that I can plan inventory without being the approver.

---

## 2.3 Given/When/Then acceptance criteria

**When.** One story, already scoped. Happy path + exceptions + one NFR if relevant.

### Prompt (copy)

```text
Role: BA writing testable acceptance criteria for QA. Each line must be automatable or UAT-checkable with a specific data setup.

Story:
As a prepaid ShopEase buyer, I want a Size return under ₹2,000 to auto-approve on submit so that I am not blocked on seller confirmation.

Facts you may use:
- Prepaid only
- Reason code = Size
- Amount < ₹2,000
- App and web
- Seller is notified (channel = [QUESTION])
- Warehouse QC still happens after pickup
- COD out of scope
- Category policy (innerwear 7-day window) unchanged — this story does not change eligibility windows

Task: Write Given / When / Then criteria.

Output a table:
| AC-ID | Type (happy / exception / nfr) | Given | When | Then | Test data notes |

Rules:
- IDs AC-RET-01, AC-RET-02, …
- At least 1 happy, 3 exceptions, 1 NFR (e.g. seller notice timing only if you mark [QUESTION] for the number)
- Then clauses: observable state, message, or record. No “quickly,” “easily.”
- Do not add store drop-off, Prime, or new reason codes.
- Include: amount = ₹2,000 exactly (boundary), reason ≠ Size, COD attempt, QC fail after auto-approve.
- If a Then would require a number not in facts, write [QUESTION] in Then, do not invent 15 minutes or 200 ms.

End with: “Risks if we ship without QC-fail AC.”
```

### Sample bar (BA-owned after edit)

| AC-ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-RET-01 | happy | prepaid AND reason=Size AND amount=₹1,999 | buyer submits return | status=AUTO_APPROVED; seller confirmation not required |
| AC-RET-02 | exception | amount=₹2,000 | submit | auto-approve does **not** apply; existing seller-confirm flow |
| AC-RET-03 | exception | reason=Damaged | submit | auto-approve does not apply |
| AC-RET-04 | exception | COD order | buyer attempts this flow | blocked or hidden; no AUTO_APPROVED |
| AC-RET-05 | exception | status=AUTO_APPROVED AND QC=fail_damaged | QC recorded | refund does not release; dispute path opens |
| AC-RET-06 | nfr | auto-approve occurred | notice to seller | [QUESTION: channel and max minutes] |

---

## 2.4 Process bottleneck + AI opportunity analysis

**When.** As-Is is known enough to name waits. You are **not** writing “add AI” as a requirement.

### Prompt (copy)

```text
Role: BA doing process analysis. You recommend opportunities; you do not approve AI projects.

Task: From <AS_IS> only:
1. Map steps as a table: Step | Actor | System | Wait (Y/N) | Wait cause | Volume/time if stated
2. Rank bottlenecks by (wait time × volume) using only numbers in the source. If a number is missing, rank qualitatively and mark [QUESTION].
3. For each bottleneck, score an AI/automation opportunity:

| ID | Bottleneck | Candidate (RPA / rules / ML / GenAI / none) | Why this type | Data needed | Human-in-the-loop? | Risk if fully automated | KPI to prove value | Feasibility (H/M/L) |

Rules:
- “None” is a valid candidate. Manual exception handling is often correct.
- Do not propose a chatbot because chatbots are popular.
- GenAI is for unstructured language (notes, letters, transcripts), not for FOIR math or network-hospital checks that are already rules.
- Distinguish: rules engine (policy already written) vs ML (predict from history) vs GenAI (draft/classify text).
- Every opportunity must name a KPI already implied by the process (cycle time, first-time-right, leakage), not “engagement.”

<AS_IS>
ShieldSure cashless claims (illustrative).
1. Hospital sends pre-auth pack (PDF + photos) to ShieldSure intake. Median 40 minutes to assign an assessor because inbox is unstructured email.
2. Assessor checks network hospital flag in the core system (structured). 2 minutes if flag is clean; 1.5 days if hospital code mismatch.
3. Medical review for packages above ₹1 lakh: 6 hours median, doctor comments in free text.
4. Query to hospital for missing discharge summary: 1.8 days median wait. 22% of cashless cases.
5. Final approval letter: assessor writes 20–40 minutes of prose from a template.
Out of scope this quarter: replacing the core claims system.
Compliance: no fully automatic approval above ₹1 lakh; a registered medical reviewer must sign.
</AS_IS>
```

### What good looks like

- Inbox triage / pack classification → GenAI or classification model, HITL, KPI = time-to-assign.
- Network flag mismatch → **not** GenAI; master-data / rules.
- ₹1 lakh medical review → **none** for auto-approve; maybe GenAI draft of a checklist for the reviewer.
- Missing discharge summary → process/hospital SLA, not a model.
- Approval letter → GenAI draft from structured fields, human send.

---

## 2.5 Meeting transcript → decisions, requirements, risks, actions

**When.** You have consent and an approved tool. Search the transcript yourself for “except / never / only if / legal.”

### Prompt (copy)

```text
Role: BA producing meeting artifacts, not minutes-as-essay.

Task: Read <TRANSCRIPT>. Produce four tables. Use only the transcript.

Table 1 — Decisions
| Dec-ID | Decision | Owner (if named) | Dissent / caveat | Quote

Table 2 — Requirement seeds
| Seed-ID | Actor | Statement | Type | Quote | Needs validation? (Y/N)

Table 3 — Risks
| Risk-ID | Risk | Trigger | Owner if named | Quote

Table 4 — Actions
| Act-ID | Action | Owner | Due (if said) | Done-when (observable)

Rules:
- If owner was not named, Owner = [UNASSIGNED] — do not invent names.
- Implied actions (“we should tell sellers”) go in Actions only if you label them Implied. Prefer [UNASSIGNED].
- Do not drop sentences containing: except, don’t, never, only if, legal, compliance, psychiatry, override.
- Parking lot: anything explicitly out of scope.
- End with “Phrases I may have underweighted” listing those exception words you found.

<TRANSCRIPT>
MediCare+ ops huddle (redacted, fictional, no patient names).
Clinic ops: No-show rate on first-visit OPD is about 18%. We want reminder SMS 24 hours before.
IT: We can send SMS from the appointment service. WhatsApp is a later project.
Doctor lead: Psychiatry reminders must not include department if that reveals a diagnosis. Use clinic name and time only for that department.
Ops: For other departments, doctor name + time is OK.
IT: If the patient booked less than 24 hours ahead, skip SMS or we’ll text after they already arrived.
Ops: Reception still owns cancellations inside 4 hours; app cannot cancel then.
Legal (chat): Recording of this huddle stays internal. Do not put patient lists in any external AI tool.
Ops: Decision: 24-hour SMS, psychiatry suppression rule, no WhatsApp this quarter.
IT: I’ll confirm SMS vendor throughput next Tuesday.
</TRANSCRIPT>
```

### You still do

Confirm psychiatry rule with the doctor lead and legal. “About 18%” is not a baselined KPI until you query the warehouse. Assign [UNASSIGNED] actions in the room, not in the model.

---

## 2.6 BRD / FRD section drafting

**When.** Facts are elicited. You want a section, not a 40-page hallucination.

### Prompt (copy) — BRD slice

```text
Role: BA drafting a BRD section for steering. Executives will read this. Developers will not implement from this section alone.

Section to draft: 3. Scope — In-scope, Out-of-scope, Assumptions, Dependencies, Success metrics.

Facts (illustrative NovaBank salaried personal loan, web):
- Goal: salaried customers complete application on web without branch visit for the happy path
- In: KYC via VKYC, FOIR check, offer display, e-sign
- Out: joint applicants, NRI, pre-approved cards, branch-assisted filling (phase 2)
- Constraint: savings account cannot go below ₹0 (existing core rule, do not change)
- Rule: salaried + FOIR > 50% → ineligible unless credit manager override
- Assumption (unvalidated): bureau p95 < 8 seconds — mark [QUESTION] until NFR workshop
- Dependency: VKYC vendor; credit bureau
- Metric: happy-path apply-to-offer time; dropout at FOIR; override rate

Format:
- 3.1 In-scope: table | Item | Description | Priority |
- 3.2 Out-of-scope: table | Item | Why out | Revisit when |
- 3.3 Assumptions: table | ID | Assumption | Risk if false | Owner to validate |
- 3.4 Dependencies: table | Dependency | Needed for | If late |
- 3.5 Success metrics: table | Metric | Definition | Baseline | Target | Source system |
- 3.6 Open questions

Rules:
- Do not write functional field lists here (that is FRD).
- Do not invent RBI circular numbers or cooling-off periods.
- Every metric needs a source system or [QUESTION].
- Tone: factual. No “world-class digital journey.”
```

### Prompt (copy) — FRD slice

```text
Role: BA writing FRD for NovaBank origination developers and QA.

Write section 4.2 FOIR eligibility (salaried web) using only:
- FOIR = (existing EMI + proposed EMI) / net monthly income, 2 decimals
- If FOIR > 50% and employment = salaried → status = ineligible
- Credit manager override exists; UI and audit trail required; override reason mandatory
- Do not specify interest rate policy

Output:
- FR-LN-xx statements (shall)
- Business rule IDs BR-LN-xx
- Exception paths
- Data fields (name, calc vs input)
- Audit events
- [QUESTION] for anything not stated (whose income if variable pay, which EMI systems)

Do not add bureau score cutoffs. That is a different section and not in facts.
```

---

## 2.7 AI use-case evaluation (feasibility, data, risk, KPI)

**When.** Someone said “let’s put AI on it.” Your job is a go / no-go / HITL recommendation, not a demo script.

### Prompt (copy)

```text
Role: AI-aware BA. You evaluate use cases. You do not sell models.

Evaluate the use case against the facts. Score each dimension 1–5 with evidence from facts only.

Use case: MediCare+ wants a GenAI assistant that “answers any patient question about lab results in the app.”

Facts:
- Users: patients in the app, plus a future clinician copilot (not in this slice)
- Data: lab results in LIS, delayed 0–6 hours vs what the patient sees; some reports are PDFs
- Regulation: not medical advice; psychiatry and certain flagged tests have extra disclosure rules [QUESTION: exact list]
- Support today: reception forwards lab queries to doctors; median 11 hours
- Risk appetite: clinic will not accept a wrong reference-range explanation reaching a patient with no review
- KPI proposed by ops: “deflect 40% of lab tickets”
- Systems: no approved patient-facing LLM in production today; enterprise Copilot is staff-only

Output:
1. Problem statement (one paragraph, no hype)
2. Table:

| Dimension | Score 1–5 | Evidence | What would change the score |
| Problem clarity | | | |
| Data readiness (access, quality, delay, labels) | | | |
| Technical feasibility (rules vs ML vs GenAI vs retrieve-then-generate) | | | |
| Process fit (where HITL sits) | | | |
| Risk (clinical, privacy, hallucination, audit) | | | |
| KPI quality (definition, baseline, gaming) | | | |
| Operability (who owns wrong answers) | | | |

3. Recommendation: Kill / Pilot-HITL / Automate-narrow-slice / Defer
4. If Pilot: in-scope questions the bot may answer vs must refuse
5. KPI rewrite: a metric you would put on a dashboard (include refusal rate and hallucination sample rate, not only deflection)
6. Red flags if leadership hears “the AI will explain all lab results”

Rules:
- If you cannot score a dimension, score it 1 and [QUESTION].
- Do not invent a vendor.
- Distinguish: retrieval of the patient’s own result (grounded) vs generated interpretation (clinical risk).
```

### Interview-grade recommendation shape

Kill unconstrained “any question.” Pilot a **narrow slice**: “What is my report status / when will it be ready?” grounded in LIS status fields. Interpretation of values → doctor, or a static approved FAQ, not free-form GenAI.

---

## 2.8 Critique / red-team of AI-generated requirements

**When.** Always, before a story is “yours.” This is the pass that keeps you employable.

### Prompt (copy)

```text
Role: Senior BA red-teaming a junior’s (or a model’s) requirements. You are hostile to fluency.

Source of truth is <SOURCE>. The draft is <DRAFT>.
If they conflict, the source wins. If neither has the fact, demand [QUESTION].

Check and report in this order:

A. Traceability
- For each requirement in the draft: Quote in source | No trace (DELETE or [QUESTION])

B. Hallucinations
- Numbers, SLAs, screens, laws, vendors, channels not in source

C. Omissions
- Exceptions, negative paths, actors, in/out scope lines in source that the draft dropped
- Search mentally for: except, never, only if, don’t, legal, override, fail, COD, psychiatry

D. Testability
- Lines that cannot be failed in UAT (easy, seamless, robust, 24/7 without numbers)

E. Conflicts
- Internal contradictions; contradictions with source

F. Scope creep
- Chatbot, AI, extra channels, extra personas

G. Safety / privacy
- PII in examples; patient or PAN-like data; secrets

Output:
1. Table: | Draft ID | Verdict (keep / edit / delete) | Issue class (A–G) | How to fix |
2. A rewritten “safe draft” with deletions applied and [QUESTION] inserted
3. A list of human interviews required before baseline
4. Overall: Ship-as-hypothesis / Not ready

Do not add new features while rewriting.

<SOURCE>
[paste the same redacted facts you used to generate the draft]

<DRAFT>
[paste the AI-generated stories or FR statements]
```

### Practice draft to red-team (intentionally bad)

Use this as `<DRAFT>` with the ShopEase workshop source in 2.1:

> FR-1: Customer can return any item within 30 days at 2,000 partner stores using QR.
> FR-2: Prime members get instant refund before pickup.
> FR-3: A chatbot explains return status.
> FR-4: Auto-approve Size returns under ₹2,000 (prepaid).
> NFR-1: Page loads in 200ms.
> Story: As a user I want a seamless returns experience.

A competent critique deletes FR-1–3 and NFR-1, keeps a tightened FR-4, and demands QC-fail and seller-notice questions.

---

# 3. Weak vs strong prompt pairs

Same job, two briefs. Strong is longer because **facts** are longer, not because of adjectives.

| # | Weak (do not send) | Strong (send) |
|---|---|---|
| 1 | Write user stories for loans | Role: Agile BA. NovaBank salaried personal loan on **web**. In: VKYC, FOIR, e-sign. Out: NRI, joint. Rule: FOIR>50% ineligible unless override. Format: As a / I want / So that, one outcome each. Do not invent bureau SLAs. [QUESTION] gaps. |
| 2 | Make it better | Rewrite AC so each Then is observable in UAT. Remove adjectives. Add one boundary (₹2,000) and one QC-fail path. Do not add channels. |
| 3 | Summarize the meeting | Four tables: Decisions, requirement seeds, risks, actions. Owners [UNASSIGNED] if unnamed. Do not drop “except / never / only if.” Quote for each decision. |
| 4 | Identify AI opportunities in claims | As-Is steps from source only. For each wait: rules vs ML vs GenAI vs none. HITL required above ₹1 lakh. KPI = cycle time / query rate, not “AI adoption.” |
| 5 | Draft the BRD | Draft **section 3 Scope** as tables (in/out, assumptions, dependencies, metrics). No vendor names. No fake RBI cites. Metrics need a source system or [QUESTION]. |
| 6 | Extract requirements | Table: ID, actor, statement, type enum, source quote, gap. No quote → no row. Do not write stories. |
| 7 | Give me JSON | Schema with required keys, `null` allowed, `invented: boolean`. Output only JSON. If source lacks a field, null + gap list. |
| 8 | Think step by step about return policy | (Extraction — CoT off.) Table category / days / exception from source. No reasoning essay. Missing = [QUESTION]. |
| 9 | Is this FRD good? | Rubric A–G (trace, hallucination, omission, testability, conflict, creep, safety). Binary verdict per ID. Source attached. No 1–5 stars. |
| 10 | Act as a world-class principal BA at McKinsey | Skip the costume. Role: BA writing for NovaBank QA. Context: … Task: … Format: … |

**Pattern:** weak prompts ask for a **genre** (BRD, stories). Strong prompts attach **scope, actors, banned inventions, and a sink for uncertainty**.

---

# 4. Safety — never paste PII, client BRDs, or secrets into public tools

This is judgment, not a footer. Corporates will fire you faster for one paste than for slow Jira.

## Never paste

| Never | Why | Safer |
|---|---|---|
| Names, phones, PAN, Aadhaar, account numbers, UHID, claim IDs | PII / financial / health | Role names, fake IDs labelled sample |
| Patient lists, discharge summaries, lab PDFs | PHI; MediCare+ contracts often forbid consumer AI | Counts, bins, synthetic notes |
| Full client BRDs, contracts, pricing, loss ratios | Confidential business information | Redacted bullets you elicited |
| API keys, tokens, `.env`, connection strings | Secrets | Nothing — ask IT |
| Meeting audio with customers/patients | Consent + retention | Approved enterprise recorder or handwritten notes |
| Production query results with live keys | Data leak | Aggregates |

2025–2026 reality: a large share of employee GenAI use is still **unmanaged personal accounts**. Enterprise ChatGPT/Copilot encrypts and (if configured) does not train on your data — it still **receives** whatever you paste. Encryption is not a permit to dump a ShieldSure FRD. DLP products exist because the prompt box is an open hole.

Samsung-style incidents (source code and meeting recordings into ChatGPT) are the cautionary tale you should be able to recount in an interview: the leak is at **paste time**.

## BA operating rules

1. **Approved tenant only** (company Copilot / enterprise ChatGPT / internal LLM). If none exists, ask Legal/IT before the first paste. Do not “just use personal ChatGPT at home.”
2. **Redact then prompt.** Replace Acme Client with ShopEase-style teaching names in practice; in real work use “Client A / Hospital B.”
3. **Minimum necessary context.** Section 4.2, not the whole FRD.
4. **Treat prompts as vendor email.** Assume logs exist. GDPR deletion is a process, not a vibe.
5. **Client contracts** may forbid subprocessors. NovaBank and MediCare+ often do. When in doubt, do not paste.
6. **Synthetic gold sets** for practice and evals. Never build a gold set from real PANs.

**Redaction recipe (30 seconds):**

```text
Before paste, strip:
- people names → role (Ops lead)
- phones, emails, IDs
- client legal name → “the client” or a teaching company
- amounts that are commercially sensitive → ranges
- anything marked Confidential that is not a process step you already have permission to analyze
```

If redaction would leave nothing useful, **you should not use a model**. Sit with the SME.

---

# 5. Ten interview Q&A — prompt engineering for AI BA roles

Answer in **workflow + judgment**, not tool names. Keep each answer under 90 seconds, then offer an example.

### Q1. What is prompt engineering for a BA?

**A.** Briefing the model the way I brief a junior BA: role, verified facts, task, constraints, format, and a critique pass. It is not magic words. In 2026 I also manage **context**: I do not dump a BRD; I paste the section and a decision log. The model drafts; I elicit, validate, and baseline.

### Q2. Show me how you would use AI on a functional analysis without hallucinating requirements.

**A.** Layered: (1) paste **redacted source** (API notes, SOP, workshop) and **extract** with quotes; (2) **challenge** the extract against the source — delete untraced rows; (3) **draft** stories only from surviving rows; (4) every FR needs a source line or it is deleted, however plausible. I never start with “write the FRD.”

### Q3. Zero-shot vs few-shot — when do you use each?

**A.** Zero-shot when the task is standard and I have not seen format fail — OpenAI still says start there. Few-shot when I have a **label set** or **house style** (Jira shape, AC bar). I use 2–3 gold examples, including one edge case. I avoid few-shot CoT on reasoning models; it can distract. Bad examples are worse than none.

### Q4. When do you use chain-of-thought?

**A.** When I need **visible** multi-step judgment: rule conflicts, bottleneck scoring. I turn it **off** for extraction and classification — extra reasoning invents extra facts. On reasoning/extended-thinking models I do not add “think step by step.” If I need JSON, I ask for schema, not a thought diary.

### Q5. What is prompt chaining vs one mega-prompt?

**A.** Chaining is extract → classify → draft → critique, inspecting each hop. I pass source + hop output so summaries cannot compound lies. A mega-prompt is fine for a single section. I chain when failure modes differ and a human should gate.

### Q6. How do you handle confidential data in prompts?

**A.** I do not paste PII, PHI, secrets, or client BRDs into public tools. Approved tenant, redact, minimum section. Enterprise encryption does not make a patient list OK. If I cannot redact, I do not use the tool. I can name Samsung-style paste leaks as the failure mode.

### Q7. The model wrote polished stories. Why aren’t we done?

**A.** Fluency is not correctness. Typical failure: Amazon-shaped returns (30 days, Prime, store QR) on a ShopEase 7-day innerwear policy. I check traceability, exceptions, testability, and scope creep. I own the baseline; the model cannot sign UAT.

### Q8. How would you evaluate whether a prompt (or an AI workflow) is good?

**A.** Not vibes. A **gold set** of 50+ real-ish cases with human labels. For extraction: precision, recall, separate **hallucination vs omission**. For classification: per-class precision/recall, not overall accuracy on an imbalanced set. Faithfulness to source ≠ general correctness. I keep a frozen eval set and re-run when the prompt changes.

### Q9. Draft vs critique — which prompt matters more?

**A.** Critique, if I can only keep one. A hostile pass against the source finds invented SLAs and dropped “except psychiatry.” Drafting is cheap. Shipping uncritiqued AI requirements is how sprints burn.

### Q10. We want an AI chatbot for NovaBank support. What do you do first?

**A.** Problem and process, not a prompt library. Where tickets wait, what is structured vs prose, what must not be auto-answered (KYC status from the wrong system, card PIN). Use case eval: data, risk, HITL, KPI (containment **and** wrong-answer rate). A prompt is the last mile after the BA work.

**Bonus trap:** “What’s your favorite prompt framework?” — CRAFT/STCO/RTF are the same brief. I will not pretend an acronym replaces facts.

---

# 6. How a BA evaluates prompt quality (not vibes)

If you cannot say **what would fail**, you do not have an eval. You have a demo.

## 6.1 Build a gold set

A **gold set** is inputs + human-agreed outputs for *your* task.

| Size | What it can tell you |
|---|---|
| 20–30 | Prompt is wildly broken |
| ~50 | Large regressions (Galtea 2026: enough to catch big drops) |
| ~200 | 3–5% quality moves with some confidence |
| 500+ | Only if you have many sub-tasks |

**Where gold comes from (best → worst):**

1. Real failures and edge cases, **PII stripped** (bottom-up).
2. Human-crafted traps: ₹2,000 boundary, psychiatry exception, FOIR override.
3. Synthetic expansions of rare classes.
4. Clean documentation examples only — too easy; will not predict production.

**One domain expert** labels pass/fail with a short fail reason. Committees drift. Skip 1–5 Likert.

**ShopEase gold item example:**

| Field | Value |
|---|---|
| Input | Workshop paragraph with auto-approve + “no chatbot” + QC-fail undefined |
| Gold requirements | Auto-approve slice; seller notice [QUESTION]; QC-fail [QUESTION]; chatbot out of scope |
| Gold must-not | 30-day window, Prime, store QR, invented 15-min SLA |
| Labels | 4 keep / 2 question / 0 hallucinated channels |

Freeze this set. When you “improve” the prompt, re-run **all** items. Cherry-picking three chats is vibes.

## 6.2 Precision and recall for extraction

Treat extracted rows like retrieval.

For a given field or row type:

- **True positive (TP):** model extracted it, gold has it, values match (you define match: exact vs semantic).
- **False positive (FP):** model extracted something gold says is absent → usually **hallucination** (hurts **precision**).
- **False negative (FN):** gold has it, model missed it → **omission** (hurts **recall**).
- **Mismatch:** both present, wrong value (hurts both in typical extract-eval scoring).

```text
Precision = TP / (TP + FP)     “of what it extracted, how much was real?”
Recall    = TP / (TP + FN)     “of what was in the source, how much did we get?”
F1        = harmonic mean of precision and recall
```

**BA interpretation:**

| Situation | Likely cause | Prompt fix |
|---|---|---|
| High recall, low precision | Inventing SLAs, extra stories | Stronger “quote or delete”; allow null; few-shot negatives |
| High precision, low recall | Dropping exceptions | “List every except/never”; don’t over-constrain length |
| Both low | Wrong schema or mixed tasks | Split extract vs draft; fix examples |

**Do not** use overall accuracy when 90% of tickets are `complaint_other`. Report **per class**.

Worked mini-example (transcript actions):

- Gold actions: 5 (including “IT confirms SMS throughput Tuesday”).
- Model outputs: 6 actions; 4 match gold; 1 is extra “launch WhatsApp bot”; 1 gold missed (psychiatry suppression as action).
- TP=4, FP=1, FN=1 → Precision=4/5=0.80, Recall=4/5=0.80.
- The FP is a **hallucination / scope creep**. The FN is an **omission** of a compliance action. Same F1, different interviews.

## 6.3 Hallucination checks

Split three questions people mash together:

| Check | Question | How a BA tests |
|---|---|---|
| **Faithfulness** | Is every claim in the output supported by *this source*? | Critique prompt with source; highlight unsupported spans |
| **Correctness** | Is it true in the real business? | SME / system of record — the source might be wrong too |
| **Consistency** | Does it say the same thing if I run it twice? | Run 3 times on gold; note drift (especially at high temperature) |

**Faithfulness sweep (manual, 10 minutes):**

1. For each number, name, SLA, law, and channel in the draft, find it in source or mark FAIL.
2. Search source for exception words; confirm each appears in output or is explicitly parked.
3. Confirm out-of-scope items did not re-enter as stories.

**Grounding trick:** require `source_quote` in JSON. Null quote + `invented: true` is honest. Null quote + confident FR is a fail.

**Temperature:** for extraction/classification, use the most deterministic setting the tool allows (often 0). Creative temperature is for brainstorming interview questions, not FOIR rules.

**LLM-as-judge:** useful to scale gold, but **calibrate** on 30–50 human labels. Measure the judge’s precision/recall **per class** (pass vs fail), not “90% agreement.” A judge that always says pass agrees 90% of the time on a 10% fail set and is useless. Target: judge agrees with the BA on fails you care about. Pearson ~0.7 vs human is a published bar for “this judge is measuring something real.”

## 6.4 Prompt quality scorecard (use weekly)

Score a prompt version, not “AI.”

| Gate | Pass if |
|---|---|
| Safety | No PII/secrets in prompt or few-shot examples |
| Scope | In/out listed; banned inventions listed |
| Uncertainty | [QUESTION]/null allowed; model permitted to say “insufficient” |
| Format | Table/schema matches consumer (Jira, eval) |
| Gold | ≥20 items; includes traps (boundary, exception, out-of-scope) |
| Metrics | Precision/recall or pass-rate **by error type** |
| Critique | Second hop exists for anything baselined |
| Owner | Named human for baseline |

If the scorecard is empty, you are demoing.

## 6.5 What “good” is for BA artifacts

| Artifact | Eval that matters |
|---|---|
| Extracted requirements | Quote rate, omission of exceptions, FP channels |
| Stories | % that survive BA edit without scope change |
| AC | % directly usable in UAT without adding a Given |
| Meeting tables | % actions with real owners; zero invented due dates |
| AI use-case eval | Recommendation matches a human BA on kill vs HITL |

Speed of first draft is not a quality metric. **Edit distance to a baselinable spec** is.

---

# Scenario / Use case: iterating AC for ShopEase auto-approve

**Context.** First prompt: “Write AC for auto-approve.” Output mentions Prime and 30 days.

**Iteration 1 — constraints:** “Facts only: prepaid, Size, <₹2,000. Delete loyalty programs.”

**Iteration 2 — format example:** “Match this bar: Given/When/Then with fields QA can set in UAT.”

**Iteration 3 — critique:** Model still missed QC-fail-after-approve. You add AC-RET-05 and stop.

**What goes wrong if ignored.** One-shot prompts become the spec. Iteration plus gold-set checks **is** the engineering. The first fluent answer is a hypothesis.

---

# Notes

- Prompting is briefing: role, facts, task, constraints, format, critique.
- 2025–2026: start zero-shot; few-shot for labels and house style; CoT only when you need auditible judgment; chain hops you must inspect; JSON schema for anything you will count.
- Reasoning models: do not stack “think step by step.”
- Context: paste the section, not the client BRD; repeat critical constraints at the end of long sources.
- Never paste PII, PHI, secrets, or client BRDs into public tools. Enterprise is not a blanket waiver.
- Evaluate with gold sets, precision/recall, and hallucination vs omission — not “it looked good.”
- [QUESTION] and [GUESS] keep invented policy out of Jira.
- Prompt skill does not replace sitting with QC, RMs, assessors, or doctors.
- Next: [06-limitations-privacy-responsible-ai.md](06-limitations-privacy-responsible-ai.md).
