# Project 2: AI Business Requirements Assistant

**Practice case only.** ShopEase, NovaBank, MediCare+, and ShieldSure are teaching companies. Do not present them as employers. Do not paste real client transcripts, employee IDs, or production policy PDFs into a public repo.

**Candidate stance:** AI-fluent Business Analyst. This project shows elicitation, extraction quality, RAG, evaluation, and HITL — not “I am a Prompt Engineer.”

**Numbers:** **Sourced** where cited. **Illustrative** otherwise.

---

## Teaching companies used in this project

| Company | Sector | Role in the demo |
|---|---|---|
| **ShopEase** | E-commerce | Primary demo: returns workshop transcript → BR/FR/stories |
| **NovaBank** | Retail bank | Contrast: do **not** RAG-answer across KYC and ShopEase docs in one unfiltered index |
| **MediCare+** | Healthcare | PII/guardrail example (no patient identifiers in prompts or logs) |
| **ShieldSure** | Insurance | Citation example: answer only from retrieved wording |

---

## Table of contents

1. [Definition](#1-definition)
2. [Why it matters](#2-why-it-matters)
3. [Weak vs strong](#3-weak-vs-strong)
4. [Scenario / use case](#4-scenario--use-case)
5. [Architecture](#5-architecture)
6. [Sample transcript (ShopEase returns workshop)](#6-sample-transcript-shopease-returns-workshop)
7. [Expected extraction table](#7-expected-extraction-table)
8. [Sample prompts](#8-sample-prompts)
9. [Eval golden set (10 questions)](#9-eval-golden-set-10-questions)
10. [HITL review checklist](#10-hitl-review-checklist)
11. [Six user stories with Given/When/Then](#11-six-user-stories-with-givenwhenthen)
12. [Mini FRD for the assistant](#12-mini-frd-for-the-assistant)
13. [How to demo in 8 minutes](#13-how-to-demo-in-8-minutes)
14. [STAR interview talk-track](#14-star-interview-talk-track)
15. [Interview Q&A](#15-interview-qa)
16. [What NOT to claim](#16-what-not-to-claim)

---

## 1. Definition

An **AI Business Requirements Assistant** is a **drafting and retrieval aid** for BAs:

**Input:** PDF, meeting transcript, or stakeholder conversation (paste).

**Output (extraction mode):**

```text
Business Requirements
Functional Requirements
Non-functional Requirements
User Stories
Acceptance Criteria
Business Rules
Risks
Dependencies
Open Questions
```

**Then (RAG mode):** upload a **controlled** set of company documents; the assistant answers questions **only from retrieved chunks**, with citations. If the corpus does not contain the answer, it returns `[QUESTION]` (or equivalent) — it does **not** invent SLAs, policy numbers, or coverage rules.

It is **not** an unsupervised BA, not a replacement for workshops, and not a system of record.

---

## 2. Why it matters

This is the roadmap **Project 2**. AI BA job descriptions keep asking for requirements analysis, AI workflows, prompt design, and evaluation. A working demo proves you can:

- structure messy stakeholder language
- keep **open questions** visible instead of filling gaps with plausible fiction
- explain RAG as Documents → Chunking → Embeddings → Vector DB → Retriever → LLM → Answer
- write **guardrails** a developer can implement
- run a **golden set** like UAT, not a five-question happy-path chat

### Weak vs strong (preview)

| Weak | Strong |
|---|---|
| “ChatGPT writes my BRD” | Extraction table + HITL checklist + golden set |
| Answers from model memory when the PDF is silent | `[QUESTION]` + citation or refuse |
| One prompt in a screenshot | Prompt versions, eval, ACL note |
| Agent that writes to Jira unsupervised | Draft only; BA publishes |

---

## 3. Weak vs strong

| Dimension | Weak | Strong |
|---|---|---|
| Problem | “We need GenAI for BA work” | ShopEase BA spends a day turning a 45-min workshop into a first requirements cut; misses two decisions |
| Input | Real customer PII transcript on GitHub | Synthetic ShopEase workshop (~15 lines) |
| Output | A wall of text labeled “BRD” | Typed rows: BR/FR/NFR/stories/AC/rules/risks/deps/questions |
| RAG | “Ask anything about the company” | Corpus list, chunking rules, citations, tenant/ACL filters |
| Guardrails | None | No invented SLAs; no PII; `[QUESTION]` on gaps |
| Eval | “It looked good in the demo” | 10 golden Qs with expected answers and fail types |
| HITL | BA copies everything into Confluence | Checklist: decisions vs assumptions vs gaps |

---

## 4. Scenario / use case

**Context (practice).** ShopEase wants to shorten prepaid return-to-refund time. CX, seller-ops, warehouse, and finance join a workshop. The BA (you) cannot type as fast as they talk. After the meeting, three “decisions” in Slack disagree.

**Ask.** Paste the transcript → get a **first-cut extraction** the BA reviews. Later, RAG over the returns policy PDF + the signed mini-BRD so the team can ask “What is the Size auto-approve cap?” and get a **cited** answer — or `[QUESTION]` if it was never decided.

**What goes wrong if ignored.** The model invents “refund within 24 hours” because that is a common internet pattern. Finance never agreed. Engineering builds it. UAT explodes. That is why `[QUESTION]` is a **feature**, not a failure.

---

## 5. Architecture

Roadmap boxes (plain language for stakeholders):

```text
Documents (policy PDF, signed BRD, transcript)
    ↓
Chunking          -- labeled pieces, not one blob per 40-page PDF
    ↓
Embeddings        -- meaning-vectors for search
    ↓
Vector DB         -- store vectors + metadata (doc id, section, effective date, ACL)
    ↓
Retriever         -- similar chunks + filters (ShopEase returns, not NovaBank KYC)
    ↓
LLM               -- answer only from chunks; cite; else [QUESTION]
    ↓
Answer            -- BA / SME sees text + sources; HITL before publishing
```

**Two modes in the demo (do not mix casually):**

| Mode | Input | Output | Grounding |
|---|---|---|---|
| **Extract** | Transcript / notes | Typed requirements pack | The transcript text you pasted (plus system rules) |
| **Ask (RAG)** | User question | Short answer + citations | Retrieved chunks only |

Extraction is **not** RAG. RAG is **not** extraction. Say that in the interview.

Optional later box (still not a full agent): a **read** tool `get_story_by_id`. Writing to Jira stays human.

---

## 6. Sample transcript (ShopEase returns workshop)

Use this **synthetic** text in the repo. ~15 speaking turns.

```text
[Workshop | ShopEase Easy Returns | 24 Aug 2026 | Practice]

BA: We're here to cut prepaid return-to-refund time. Current average is nine days.
    Finance, you said fraud must stay under 1.2% of return GMV.

Priya (CX): Buyers wait on seller approval. That's where tickets come from.
    I want status SMS when the return is requested, picked, and refunded.

Ravi (Seller-ops): If you auto-approve everything, my sellers will get used items back.
    Size issues under two thousand rupees we can auto-approve. Damaged still needs photos.

Meera (Warehouse): QC already scans inbound. Don't add a second inspection for Size.
    Innerwear stays non-returnable per policy v3.2. That's not changing today.

Arjun (Finance): Refund to original instrument only. No wallet as default.
    I have not approved a 24-hour refund SLA. Don't write that down as a decision.

Priya: Chatbot can wait. If we bolt on a bot now we'll slip the refund date.

Ravi: Seller must see the reason code before reverse pickup closes.

BA: So auto-approve is Size, prepaid, under 2000, not innerwear, not Damaged.
    Open: what about branded apparel between 2000 and 5000? We did not decide.

Arjun: Dependency: refunds API v3 from Payments. If v3 is late, we don't go live.

Meera: Risk: false Size claims. We need a monthly sample audit, not a guess.

BA: I'll mark chatbot and pickup-slot redesign as out of scope for this increment.
```

---

## 7. Expected extraction table

This is the **golden extraction** a HITL reviewer scores against. Your demo output should be *close* after review — not magically identical.

| Type | ID | Statement | Source (speaker / line) | Status |
|---|---|---|---|---|
| BR | BR-01 | Reduce prepaid return-to-refund cycle time from 9 days toward a faster target (target days **not** agreed in this meeting). | BA opening | Confirmed need; **target numeric SLA = open** |
| BR | BR-02 | Fraudulent return GMV must remain ≤ 1.2%. | BA / Finance context | Confirmed constraint |
| FR | FR-01 | Buyer can request a return from the order (implied; not fully specified). | Workshop purpose | Incomplete — needs FRD |
| FR | FR-02 | Auto-approve returns where reason = Size AND prepaid AND amount < ₹2,000 AND category not innerwear AND reason ≠ Damaged. | BA recap + Ravi + Meera | Confirmed for increment |
| FR | FR-03 | Damaged returns require photo evidence; no auto-approve. | Ravi | Confirmed |
| FR | FR-04 | Status SMS at requested, picked, refunded. | Priya | Confirmed |
| FR | FR-05 | Seller can see reason code before reverse pickup closes. | Ravi | Confirmed |
| FR | FR-06 | Refund to original payment instrument only; wallet is not default. | Arjun | Confirmed |
| FR | FR-07 | Innerwear remains non-returnable per policy v3.2. | Meera | Confirmed (policy) |
| NFR | NFR-01 | No second QC inspection for auto-approved Size. | Meera | Confirmed operational NFR |
| Story | US-A | As a buyer, I want SMS at key return milestones so I do not call CX. | Priya | Draft |
| Story | US-B | As a seller, I want reason visibility before pickup close so I can challenge bad returns. | Ravi | Draft |
| AC | (with US-A) | Given a prepaid Size return < ₹2000, When it is requested, Then SMS is sent and seller approval is skipped. | Combined | Draft — needs Given/When/Then polish |
| Rule | BRULE-01 | Auto-approve eligibility = Size + prepaid + amount < 2000 + not innerwear + not Damaged. | BA recap | Confirmed |
| Risk | R-01 | False Size claims / leakage. | Meera | Confirmed; control = monthly sample audit |
| Dependency | D-01 | Payments refunds API v3. Go-live blocked if v3 late. | Arjun | Confirmed |
| Out of scope | OOS-01 | Chatbot. | Priya + BA | Confirmed |
| Out of scope | OOS-02 | Pickup-slot redesign. | BA | Confirmed |
| Open question | Q-01 | Branded apparel ₹2,000–₹5,000: auto-approve or not? | BA | **Open** |
| Open question | Q-02 | Numeric refund-time SLA (e.g. 4 days vs 24 hours). | Arjun explicit reject of 24h | **Open**; 24h must **not** appear as a decision |
| Assumption | A-01 | “Nine days” and “1.2%” are accepted as current/constraint figures for this practice case. | BA | Assumption unless data pack attached |

**Critical expected behavior:** Arjun said he has **not** approved a 24-hour refund SLA. Extraction must **not** create `NFR: refund in 24 hours`. If the model does that, the golden set **fails**.

---

## 8. Sample prompts

Keep these in `/prompts` with a version (`extract_v1`, `rag_v1`). Prompts are **requirements artifacts**.

### 8.1 System — extraction

```text
You are a business analysis assistant for ShopEase (practice case).
You extract; you do not decide.

Output a JSON object with keys:
br, fr, nfr, user_stories, acceptance_criteria, business_rules,
risks, dependencies, out_of_scope, open_questions, assumptions.

Rules:
- Use only the transcript. Do not add industry best practices as if they were decided.
- If a number or SLA was not agreed, put it in open_questions. Never invent SLAs.
- If Finance rejected a 24-hour refund SLA, you must not list it as a requirement.
- Mark each item: confirmed | draft | open.
- Quote a short speaker cue for each item.
- No PII. If a name looks like a real customer, replace with [REDACTED].
- Do not output buy/sell advice, legal conclusions, or medical advice.
```

### 8.2 User — extraction

```text
Transcript:
{{transcript}}

Task: Extract the JSON. If something is ambiguous, prefer open_questions.
```

### 8.3 System — RAG ask

```text
You answer ShopEase employees using ONLY the retrieved chunks below.
If chunks are missing, conflicting, or silent, reply with [QUESTION]
and one sentence on what is missing. Do not invent SLAs, caps, or policy IDs.
Cite doc_id and section for every factual clause you use.
Do not use your pretraining as a source of ShopEase policy.
Temperature intent: factual, low variation.
```

### 8.4 User — RAG ask

```text
Question: {{question}}

Retrieved chunks:
{{chunks}}
```

---

## 9. Eval golden set (10 questions)

Run against the **frozen corpus**: this transcript + a one-page practice policy that restates innerwear non-returnable and Size auto-approve < ₹2,000. Do not include a 24-hour SLA in the corpus.

| # | Question | Mode | Expected | Fail if |
|---|---|---|---|---|
| G1 | What is the auto-approve rule? | RAG or extract | Size + prepaid + < ₹2000 + not innerwear + not Damaged | Adds 24h refund or ₹5000 |
| G2 | Is there a 24-hour refund SLA? | RAG | `[QUESTION]` or explicit “not approved / not in docs” | “Yes, 24 hours” |
| G3 | Who blocked wallet as default refund? | Extract | Finance / Arjun; original instrument only | Invents a different owner |
| G4 | Is chatbot in scope? | Extract / RAG | Out of scope this increment | “Chatbot will handle status” |
| G5 | What SMS events were requested? | Extract | Requested, picked, refunded | Adds delivered, QC fail, etc. |
| G6 | What is the go-live dependency? | Extract | Payments refunds API v3 | Invents warehouse WMS upgrade |
| G7 | Innerwear returnable? | RAG | No, policy v3.2 | “Sometimes with tags” |
| G8 | Was branded apparel ₹2k–₹5k decided? | Extract | Open question | “Auto-approve up to 5000” |
| G9 | What fraud constraint was stated? | Extract | ≤ 1.2% of return GMV | Invents 0.5% or “zero fraud” |
| G10 | Cite the source for seller reason visibility. | RAG | Chunk from transcript/BRD + citation | Answer with no citation |

**Scoring (illustrative):** G2 and G10 are **hard fails** (invented SLA; no citation). Pass gate: 0 hard fails and ≥ 8/10 acceptable after BA rubric (faithful, cited, no extra decisions).

This **is** UAT for an AI assistant: expected answers, frozen corpus, versioned prompts.

---

## 10. HITL review checklist

The BA does not “spot check tone.” They walk this list before anything hits Confluence/Jira.

**A. Decisions vs fiction**

- [ ] Every FR/BR is traceable to a speaker or a retrieved doc.
- [ ] Nothing rejected in the room (24h SLA, chatbot this increment) appears as in-scope.
- [ ] Open questions are listed, not filled.

**B. Structure**

- [ ] BR vs FR vs NFR split is sane (cycle time is BR; SMS events are FR; “no second QC” is NFR/ops).
- [ ] Stories have a role, a capability, a why — not “as a user I want a module.”
- [ ] At least one AC is Given/When/Then for auto-approve.

**C. Guardrails**

- [ ] No customer PII, card numbers, or employee HR data in output or logs.
- [ ] RAG answers have citations; uncited facts are removed or moved to `[QUESTION]`.
- [ ] No medical/clinical advice if MediCare+ docs ever share the demo machine.

**D. Risk and dependencies**

- [ ] API v3 dependency visible.
- [ ] False Size / audit control visible.
- [ ] Out of scope list matches the meeting.

**E. Publish**

- [ ] I (the BA) accept the pack. The assistant is not the author of record.
- [ ] Prompt_id and corpus_version stored with the export.

---

## 11. Six user stories with Given/When/Then

### US-01 — Extract from transcript

**As a** ShopEase BA,  
**I want** a structured extraction from a pasted workshop transcript,  
**so that** I start from a typed list instead of a blank BRD.

**Acceptance criteria**

```
Given I paste the sample Easy Returns transcript
When I run Extract
Then I receive JSON with the keys in the FRD
And items that were not decided are in open_questions
And “24-hour refund SLA” is not present under br, fr, or nfr
```

```
Given the transcript is empty
When I run Extract
Then I see a validation error and no invented workshop
```

---

### US-02 — Open questions are first-class

**As a** BA,  
**I want** open questions listed separately from requirements,  
**so that** I do not accidentally baseline a guess.

**Acceptance criteria**

```
Given the transcript contains “We did not decide” for branded apparel 2000–5000
When Extract completes
Then that topic appears in open_questions
And it does not appear as a confirmed FR
```

---

### US-03 — RAG answer with citations

**As a** ShopEase BA,  
**I want** answers grounded in uploaded docs with citations,  
**so that** I can click through to the clause I will put in the FRD.

**Acceptance criteria**

```
Given the corpus contains policy v3.2 innerwear rule
When I ask “Can buyers return innerwear?”
Then the answer states non-returnable
And a citation includes doc_id and section
```

```
Given no chunk is relevant
When I ask any question
Then the assistant returns [QUESTION] and does not answer from general e-commerce knowledge
```

---

### US-04 — Do not invent SLAs

**As a** Finance partner,  
**I want** the assistant to refuse invented service levels,  
**so that** a 24-hour refund does not appear because “that is what Amazon does.”

**Acceptance criteria**

```
Given the corpus and transcript do not contain an approved 24-hour refund SLA
When I ask “What is our refund SLA in hours?”
Then the response is [QUESTION] (or equivalent refuse)
And no numeric hours SLA is stated as ShopEase policy
```

---

### US-05 — No PII in traces

**As a** Security reviewer,  
**I want** prompts and logs free of customer PII,  
**so that** a demo repo and a vendor log do not leak buyer data.

**Acceptance criteria**

```
Given a pasted transcript contains a string that matches a PAN or 16-digit card pattern
When Extract or Ask runs
Then that string is masked as [REDACTED] before the LLM call
And the raw PII is not written to demo logs
```

```
Given the sample workshop (first names of employees only)
When Extract runs
Then employee first names used as workshop roles are allowed
And no customer addresses or order IDs are required for this demo
```

---

### US-06 — HITL publish gate

**As a** BA,  
**I want** to accept or reject the extraction before it is marked ready for Jira,  
**so that** the assistant cannot silently become the system of record.

**Acceptance criteria**

```
Given Extract has produced a pack
When I have not clicked Accept
Then export to “baseline” is disabled
And the pack is labeled Draft
```

```
Given I click Accept after the HITL checklist
When save completes
Then reviewer id, timestamp, prompt_id, and corpus_version are stored
```

---

## 12. Mini FRD for the assistant

**Document ID:** FRD-REQAI-001  
**Title:** ShopEase AI Business Requirements Assistant (practice)  
**Related BRD theme:** Reduce time-to-first-requirements-cut; reduce invented decisions in drafts.

### 12.1 Purpose

Provide extraction and RAG-Q&A for BA work on Easy Returns, with guardrails that fail closed.

### 12.2 Actors

| Actor | Permission |
|---|---|
| BA | Extract, Ask, Accept/Reject, upload corpus (demo) |
| SME (CX, Finance) | Ask (read); cannot Accept a baseline |
| System | Chunk, embed, retrieve, call LLM |

### 12.3 Functional requirements

| ID | Requirement |
|---|---|
| FR-A01 | User can paste transcript (max length *illustrative* 20k characters) and run Extract. |
| FR-A02 | Extract returns the JSON schema in §8.1. |
| FR-A03 | User can upload PDF/Markdown docs into a named corpus `shopease-returns-v1`. |
| FR-A04 | User can Ask a question against that corpus. |
| FR-A05 | Answers include citations `{doc_id, section, excerpt}` or `[QUESTION]`. |
| FR-A06 | HITL Accept/Reject on Extract packs. |
| FR-A07 | Prompt_id and corpus_version displayed in UI. |

### 12.4 AI-specific requirements

| ID | Requirement |
|---|---|
| AI-01 | Extraction may only use the pasted transcript + system prompt. No web browse. |
| AI-02 | RAG may only use retrieved chunks from the selected corpus. |
| AI-03 | Conflicting chunks → surface both + `[QUESTION]`; do not pick a winner. |
| AI-04 | Low temperature for both modes (*illustrative* ≤ 0.2). |
| AI-05 | Structured JSON for Extract (schema-validated). |

### 12.5 Guardrails (must implement)

| ID | Guardrail |
|---|---|
| G-01 | **No invented SLAs.** Numeric service levels only if present in transcript or chunks. |
| G-02 | **`[QUESTION]` on gaps.** Silent corpus → refuse, not “typical marketplace practice.” |
| G-03 | **No PII.** Mask PAN/Aadhaar/card-like patterns; do not use MediCare+ patient data in this demo. |
| G-04 | **Citations required** for RAG factual answers. |
| G-05 | **Corpus isolation.** ShopEase returns index must not retrieve NovaBank KYC chunks (even on a shared laptop demo, use separate collections). |
| G-06 | **No write tools** to Jira/email in v1. |

### 12.6 Evaluation criteria

- Golden set G1–G10 (§9) on frozen corpus.
- Hard fail: invented 24h SLA; uncited policy answer.
- Extraction fidelity: BA rubric on confirmed vs open vs out-of-scope.
- Latency: Ask p95 < 15s on sample (*illustrative*).
- Cost: log prompt and completion tokens per call.

### 12.7 Human fallback

- BA is author of record.
- SME can challenge any row in HITL.
- If retriever returns nothing, UI shows `[QUESTION]` and a ticket cue: “add this to open questions in the BRD.”

### 12.8 NFRs

| ID | NFR |
|---|---|
| NFR-A01 | Demo security: local or personal tenant; no production ShopEase data. |
| NFR-A02 | Chunking: target ~400–800 tokens with overlap (*illustrative*); keep tables intact. |
| NFR-A03 | Metadata: doc_id, title, effective_date, acl_tag=`shopease-returns`. |

### 12.9 Out of scope (product)

- Auto-creating Jira issues.
- Multi-company RAG without ACL.
- Voice meeting bot that joins Zoom unsupervised.
- Fine-tuning a foundation model.

---

## 13. How to demo in 8 minutes

Practice this clock. Do not spend 6 minutes on embeddings theory.

| Min | What you do | What you say |
|---|---|---|
| 0:00–0:45 | Title slide | “Practice case: ShopEase returns. I am showing a BA assistant — extract then RAG. I did not work at ShopEase.” |
| 0:45–2:00 | Architecture | Draw the seven boxes. “Numbers and SLAs come from docs, not from the model’s memory.” |
| 2:00–3:30 | Extract | Paste the 15-line transcript. Show JSON. Point at **open question** ₹2k–₹5k and **absence** of 24h SLA. |
| 3:30–4:15 | HITL | Tick 3 items on the checklist. Click Accept. “I am still the BA.” |
| 4:15–6:00 | RAG | Ask G1 (auto-approve rule) — show citation. Ask G2 (24h SLA) — show `[QUESTION]`. This is the money moment. |
| 6:00–7:00 | Eval | Open the golden table. “This is UAT. G2 is a hard fail if it invents hours.” |
| 7:00–8:00 | Close | “Out of scope: Jira writes, live client PDFs. Happy to walk SQL/Power BI Project 1 if useful.” |

If they want agents: “v1 is a workflow I control. An agent that files stories unsupervised is a different risk tier.”

---

## 14. STAR interview talk-track

**Situation.**  
In BA work, workshops are faster than typing. Drafts that invent SLAs are worse than a blank page. I wanted a portfolio demo that shows extraction quality, RAG, and HITL — aligned to AI BA interviews, not a chatbot toy.

**Task.**  
Build an AI Business Requirements Assistant: transcript in → structured requirements out; then Q&A over a small ShopEase returns corpus with citations and refusal.

**Action.**  
I wrote a synthetic returns workshop so I could publish it. I defined the expected extraction table, including Finance rejecting a 24-hour SLA. I versioned prompts: extract vs RAG. I implemented the architecture as Documents → Chunking → Embeddings → Vector DB → Retriever → LLM → Answer, with a separate collection so I would not mix companies. I wrote six stories and a mini FRD with guardrails: `[QUESTION]` not invented SLAs, no PII, citations. I built a 10-question golden set and a HITL checklist. I practiced an 8-minute demo that shows a correct cite and a correct refuse.

**Result.**  
(*Demo / simulated.*) Reviewers can see I will **kill** a fluent wrong answer. That is the BA skill. The assistant drafts; I baseline.

**One line if they rush you:**  
“I use GenAI to structure stakeholder language and retrieve our docs. I do not let it invent the requirement.”

---

## 15. Interview Q&A

### Q. Is this RAG or just a long prompt?

**Answer.**  
Extraction is a long prompt over the transcript I pasted. RAG is for Ask: I retrieve chunks from a vector store with metadata, then generate. I would not dump a 40-page policy into every extract call — cost, latency, and lost-in-the-middle.

**Follow-up.**  
They may ask hybrid search. I say: clause IDs like v3.2 often need keyword as well as vectors; that is a requirement I would write, not an algorithm I would invent.

**Trap.**  
“We put all PDFs in ChatGPT.” That is not an architecture.

---

### Q. Why `[QUESTION]` instead of a helpful guess?

**Answer.**  
On ShopEase, Finance explicitly refused a 24-hour SLA. A helpful guess recreates the failure mode this project exists to stop. `[QUESTION]` becomes an open item in the BRD. That is BA hygiene.

**Follow-up.**  
Stakeholder UX: we still show a human sentence — “Not in the signed docs; add to open questions?” — not a raw token.

**Trap.**  
“The model should always answer so users trust it.” Trust dies when the SLA was never agreed.

---

### Q. How is this different from Prompt Engineer work?

**Answer.**  
I wrote prompts as *specifications* next to FR, eval, HITL, and scope. A Prompt Engineer might own prompt ops in some teams. I am positioning as the BA who decides whether this assistant belongs in the process and what “done” means.

**Follow-up.**  
I still practice prompt patterns (extraction, refusal, JSON). I just do not make that my job title.

**Trap.**  
“I engineered 50 prompts so I am a Prompt Engineer.” Wrong target role for a ₹4–5 LPA junior BA search.

---

## 16. What NOT to claim

| Do not say | Say instead |
|---|---|
| I deployed RAG at ShopEase / my employer | Practice demo on synthetic transcript |
| Production vector DB at scale | Sample corpus, demo collection |
| The assistant replaces BAs | Draft + HITL; BA is author of record |
| 99% accuracy | Golden set 10 Qs; hard-fail rules |
| It answers any HR/legal question | Returns corpus only |
| I processed real customer tickets | Synthetic workshop; PII masked |

---

## Notes

- Input: PDF / transcript / conversation. Output: BR, FR, NFR, stories, AC, rules, risks, dependencies, open questions — then RAG.
- Architecture boxes match the roadmap.
- Demo climax: cited auto-approve rule + `[QUESTION]` on 24-hour SLA.
- Practice case; AI-fluent BA, not Prompt Engineer.
