# AI-Enabled Business Analyst Workflow

## Definition

The AI BA workflow is:

**Business problem → AI use case → requirements → solution → measurement**

You do not start at “we need a chatbot.” You start at a named process, a baseline metric, and a decision about **rules vs RPA vs GenAI vs RAG vs agent vs human**. Scoring detail lives in [08-ai-use-case-evaluation.md](08-ai-use-case-evaluation.md). Concepts live in [05-llm-rag-agents-business-language.md](05-llm-rag-agents-business-language.md).

This file is the **manager walkthrough**: how you actually run a week of work on a candidate use case.

## Why it matters

Newtuple-, Hackett-, Alstom-, and IIBA-style JDs all describe the same loop: identify AI opportunities, specify workflows, test them, talk to technical and non-technical stakeholders. If you only know ChatGPT, you cannot run that loop. If you only know BRDs, you will specify a deterministic form for a probabilistic model.

### Weak vs strong

| Weak | Strong |
|---|---|
| VP asked for AI, so we add a chatbot to every screen | AS-IS timestamps → one painful step → pattern choice → HITL → KPI |
| TO-BE is “AI does it” | Classify → retrieve → draft → **human approve** → system of record |
| Success = demo wow | Success = cycle time, quality, cost/query, escalation, residual risk |
| Automate the exception path | Automate extract/classify; humans keep coverage and refunds |

---

## The loop (what you do in order)

| Step | BA artefacts | Kill test |
|---|---|---|
| 1. Problem | One sentence, owner, baseline | “We should use AI” |
| 2. AS-IS | Swimlane, waits, volumes, systems | No timestamps, only opinions |
| 3. Root cause | 5 Whys / Pareto on the wait | Jump to a vendor |
| 4. Pattern choice | Rules / RPA / GenAI / RAG / agent / human | GenAI for a calculation |
| 5. Use-case one-pager | Eight gates from file `08` | No data, no KPI, high harm |
| 6. Requirements | BR, FR, NFR, AI-specific, eval, guardrails, fallback | Stories with no eval AC |
| 7. Thin slice | Happy path + two exceptions | Boil-the-ocean platform |
| 8. Measure | Golden set + workflow KPIs | Thumbs-up only |

---

## Worked use case 1 — ShopEase support email (flagship)

### Traditional (AS-IS)

Customer emails support → employee reads → categorizes issue → searches knowledge base → writes response → closes ticket.

**Pain (illustrative):** median first response 11 hours; 38% of mail is “where is my order?”; agents copy from four KBs; 12% of replies contradict the current SLA page.

**Root cause (5 Whys, compressed):** Why slow? Queue. Why long handle time? Search across four KBs. Why four KBs? No single source, stale articles. Why wrong SLA in replies? Article not the system of record.

### Where can AI help?

| Step | Pattern | Human? |
|---|---|---|
| Categorize intent | LLM classification (or rules if intents are few and stable) | Human if `other` or low confidence |
| Find the policy/SLA | **RAG** on the approved KB, not model memory | — |
| Write the reply | LLM draft | **Always** for refunds, abuse, legal |
| Close ticket | Existing API / RPA | Agent (human) confirms |

### TO-BE

**Email → LLM classification → RAG knowledge retrieval → draft response → human approval → customer**

```text
Inbound email
    → Classifier (intent, language, needs_human)
    → If where_is_order: tool/API for tracking (not the LLM)
    → If policy question: retriever → top chunks + citations
    → Draft in template (tone + citation IDs)
    → Confidence / missing-citation → escalate
    → Human edits and sends
    → Ticket close in CRM
```

**Not in v1:** auto-send, auto-refund, agent that “just handles it.”

### Requirements sketch

| ID | Type | Statement |
|---|---|---|
| BR-01 | Business | Reduce median first-response time on email without increasing refund leakage |
| FR-01 | Functional | System classifies inbound email into the agreed intent list |
| FR-02 | Functional | For policy intents, answer text is generated only from retrieved KB chunks |
| FR-03 | Functional | Draft is queued for a human; send is a human action |
| NFR-01 | NFR | p95 draft available within 30 seconds of classification (*illustrative — owner must confirm*) |
| AI-01 | AI-specific | If no chunk has cosine/keyword hit above threshold, do not answer; escalate with reason `no_grounding` |
| EV-01 | Evaluation | Golden set of 50 emails; intent accuracy ≥ agreed %; 0 invented SLA numbers on the set |
| GR-01 | Guardrail | Model must not output a refund amount not present in CRM |
| FB-01 | Fallback | Classifier failure or timeout → assign to human queue unchanged |

### Stories (two of several)

**US-01** As a ShopEase email agent, I want a grounded draft with citations so I edit instead of hunting four KBs.  
**AC:** Given a “return window” email and KB chunk “Size prepaid 7 days,” When the draft is generated, Then the draft quotes 7 days and shows the article ID. Given the KB is silent on innerwear, Then no draft SLA is shown and the ticket is `needs_human`.

**US-02** As a CX lead, I want auto-send **off** so refund language cannot ship unreviewed.  
**AC:** Given any draft containing refund/return/money, When the agent has not clicked Send, Then the customer is not emailed.

### Measurement

| KPI | Baseline (illustrative) | Target (illustrative) | Notes |
|---|---|---|---|
| Median first response | 11 h | 4 h | Includes HITL wait |
| Handle time | 9 min | 5 min | Edit time, not “AI time” |
| Hallucinated SLA in audit sample | unknown | 0 critical / week | Gold set + weekly sample |
| Escalation rate | — | Track, do not “minimize” blindly | High may mean a healthy refuse |
| Cost / resolved email | labour only | labour + tokens + review | TCO |

---

## Worked use case 2 — NovaBank KYC document pack

**Problem:** Completeness review is 45 minutes/file (*illustrative*); 12% bounce for missing ID pages.

**AI opportunity:** Document intelligence — classify pages, extract fields to JSON, **rules engine** checks completeness. LLM does not decide credit.

**TO-BE:** Upload → classify/extract → completeness rules → human sees missing-page list → officer confirms.

**Kill:** “AI underwriting.” Wrong risk tier. Different product.

---

## Worked use case 3 — ShieldSure FNOL intake

**Problem:** First notice of loss packets take 22 minutes to index (*illustrative*); 18% miss a required document.

**AI opportunity:** Extract incident type, date, missing docs. Coverage **question** uses RAG on policy wording. Coverage **decision** stays human.

**TO-BE:** Intake form + email → extraction JSON → RAG for “what does the wording say” with citations → handler decides.

---

## Worked use case 4 — MediCare+ appointment no-show (careful)

**Problem:** No-show 18% (*illustrative*). Unused slots cost money.

**AI vs rules:** Reminder SMS 24 hours before is **rules + suppression list** (psychiatry: no diagnosis in SMS). Predicting no-show may be tabular ML, not GenAI. A chatbot that “gives medical advice” is **no-go**.

**BA move:** Split “reduce no-shows” into (a) reminder compliance (rules), (b) waitlist fill (ops), (c) optional risk score (later, with privacy). Do not start with an LLM.

---

## Pattern choice card (say this in interviews)

> LLMs respond. RAG informs. Agents execute. Rules calculate. RPA clicks. Humans own harm.

| Need | Pattern |
|---|---|
| Draft, summarize, classify messy text | LLM |
| Answers must match **our** docs | RAG |
| Multi-step actions in systems | Agent **with** permissions, logs, HITL |
| Eligibility, EMI, FOIR, dosage | Rules |
| Stable screen/API hops | RPA |
| Refund, coverage, clinical advice | Human |

Default 2026 hybrid: **interpret with AI → validate with rules → execute with API/RPA → HITL on exceptions.**

---

## Mini one-pager template (steering)

Copy to Confluence. Replace illustrative numbers.

```text
Name: ShopEase email grounded draft
Owner: Head of CX (P&L) / BA (requirements)
Problem: Median first response 11h; 38% WISMO
AS-IS: 6 human steps, 4 KBs
TO-BE: classify → retrieve or API → draft → human send
Pattern: LLM + RAG + CRM API; no agent auto-send
Data: 90 days redacted tickets + current KB (legal basis: ops)
HITL: send is human; money language always reviewed
Eval: 50-email gold set; 0 invented SLAs
KPI: median first response, handle time, audit fails, cost/email
Go/no-go: no grounding → no answer; gold set miss → no production
Risks: stale KB, prompt injection via email, agent over-trust
Ask: 4-week pilot, N agents, weekly audit
```

---

## Real-world examples

1. **ShopEase.** Chatbot wish becomes auto-approve Size < ₹2,000 **without** AI — because the wait was seller confirmation, not language. AI BA who can say “no model required” is senior.
2. **NovaBank.** Dispute email classify → draft → human. Silent card-block agent is rejected.
3. **MediCare+.** Benefits FAQ with citations. Clinical advice refused in the system prompt **and** in the FR.

## Scenario / Use case: VP says “build us a chatbot” (first two weeks)

**Week 1.** Name the process and owner. Pull 50 tickets. AS-IS map. Pareto of intents. Baseline handle time. Data/legal check.

**Week 2.** Score three options: search UX fix, rules macros, grounded draft + HITL. Kill “ChatGPT on the website” if there is no KB owner. Write the one-pager and two stories, not an architecture for agents.

**Stakeholders.** VP, CX lead, KB owner, InfoSec, engineering, agents (silent users).

**What the BA should not do.** Book Azure OpenAI in week 1. Promise auto-send. Skip the baseline.

---

## Interview Q&A

**Q. How do you take a business problem to an AI solution?**  
**A:** Problem and baseline, AS-IS and root cause, pattern choice, eight-gate score, requirements including eval and fallback, thin slice, measure. ShopEase email is classify-retrieve-draft-approve, not a free chatbot.  
**Follow-up:** What if root cause is a missing API? — Fix the API. Do not wrap a broken tracker in an LLM.

**Q. Where can AI help in a process?**  
**A:** On unstructured language and documents. Not on deterministic calculations or high-harm decisions unless HITL is the product.

**Q. Write requirements for an AI app.**  
**A:** Business, functional, NFR, **AI-specific** (grounding, refuse, logging), **evaluation**, **guardrails**, **human fallback**. See FR-01…FB-01 above.

**Q. Fully automated or HITL?**  
**A:** I default HITL for customer-facing language and always for money, coverage, and clinical. I will automate tracking lookup via API, not via the model.

**Q. How will you know it worked?**  
**A:** Baseline vs after on workflow KPIs, plus gold-set quality, plus cost including review time. Demo quality is not a KPI.

**Q. Give a use case you would reject.**  
**A:** MediCare+ clinical advice chatbot; NovaBank silent card-block agent; ShopEase auto-refund from email text. Harm high, eval hard, accountability unclear.
