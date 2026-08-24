# AI Use-Case Evaluation (BA Manager Playbook)

**Pack:** [19-BA-AI-Preparation](README.md) · Week 3 · Read after [07-ai-enabled-ba-workflow.md](07-ai-enabled-ba-workflow.md)

**Audience:** BAs who must take a use case from idea to steering committee, then into an FRD with human-in-the-loop (HITL), guardrails, and measurable KPIs.

**How to use this document:** Run every candidate through the eight-dimension gate (Problem → Data → Feasibility → ROI → Risk → AI suitability → Human involvement → KPI). Kill or reshape the case as soon as a red flag is material. Do not start with “we need GenAI.”

**Numbers:** Figures tagged **sourced** come from the cited URL. Figures tagged **illustrative** are planning placeholders a BA should replace with local baselines.

---

## 1. What organizations actually do in 2025–2026

Enterprise practice has shifted from “pilot everything” to **use-case discipline**. The pattern across McKinsey, Gartner, Microsoft, Google Cloud, IBM, and IIBA is consistent:

1. Start from a **measurable business problem**, not a model.
2. Prove **data and process readiness** before architecture.
3. Score **value vs complexity / risk**, then fund a thin slice.
4. Require **human oversight** proportional to harm, not as a rubber stamp.
5. Measure **workflow KPIs and unit economics**, not demo quality.
6. Prefer **hybrid** designs: rules/RPA for deterministic steps; ML/GenAI for unstructured interpretation; humans for exceptions and accountability.

### Evidence that evaluation—not more pilots—is the bottleneck

| Finding | Implication for BAs | Source |
|---|---|---|
| ~88% of orgs use AI in at least one function; ~2/3 have not begun scaling; only **39%** report any EBIT impact, usually **<5%** of EBIT | Demand a workflow KPI and a P&L owner, not “AI adoption %” | [McKinsey State of AI 2025](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) |
| High performers (~**6%**) redesign workflows, set growth/innovation goals, and define **when humans must validate model output** | Write HITL into the process, not as an afterthought | Same |
| **51%** of AI-using orgs report at least one negative consequence; **~1/3** report inaccuracy | Accuracy, groundedness, and fallback are first-class requirements | Same |
| ~80% use gen AI; ~80% see **no significant bottom-line impact**; **<10%** of use cases get past pilot | Vertical, process-embedded cases beat horizontal copilots for P&L | [McKinsey, Seizing the agentic AI advantage (June 2025 PDF)](https://www.mckinsey.com/~/media/mckinsey/business%20functions/quantumblack/our-insights/seizing%20the%20agentic%20ai%20advantage/seizing-the-agentic-ai-advantage-june-2025.pdf) |
| AI run-cost can **exceed initial build**; traditional IT run-cost is ~10–20% of build | Model TCO at scale, not PoC token bills | Same PDF |
| **≥30%** of GenAI projects abandoned after PoC by end-2025 (poor data, weak risk controls, cost, unclear value); typical deployment **$5M–$20M** | Kill criteria at PoC; do not treat $200k PoC as the cost of production | [Gartner, 29 Jul 2024](https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025) |
| **63%** of orgs lack or are unsure they have the right data practices for AI; **60%** of AI projects **unsupported by AI-ready data** predicted abandoned through 2026 | Data readiness is a go/no-go, not a later sprint | [Gartner, 26 Feb 2025](https://www.gartner.com/en/newsroom/press-releases/2025-02-26-lack-of-ai-ready-data-puts-ai-projects-at-risk) |
| Inference cost **per agentic workflow** predicted to rise **>5× through 2028** even as token unit prices fall (~**95%** by 2030); agents use **5–30×** more tokens than a chatbot | Score agent vs chatbot vs rules on **cost per completed outcome** | [Gartner, 17 Aug 2026](https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028) |
| Google: work **backward from measurable goals**; ROI = financial + operational + CX; privacy/security often the top LLM concern | Write success metrics before model choice | [Google Cloud: evaluate/define GenAI use case](https://cloud.google.com/docs/ai-ml/generative-ai/evaluate-define-generative-ai-use-case) |
| IBM: **risk tier determines architecture**; HITL without explainability is “liability laundering” | Specify evidence the reviewer sees, not just a checkbox | [IBM: Risk should determine your AI architecture](https://www.ibm.com/think/insights/risk-should-determine-your-ai-architecture) |
| Microsoft RAI Standard v2: Impact Assessment **before development**; Goal A5 human oversight (understand, override, interrupt, automation bias) | BA owns intended use, stakeholders, and oversight UX | [Microsoft Responsible AI Standard v2](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf) |
| IIBA: BAs must **drive the business case**, write AI-specific requirements, and design HITL; distinguish **deterministic vs probabilistic** process steps | This playbook is the BA job, not a data-science side task | [IIBA: Are you an AI-ready BA?](https://www.iiba.org/business-analysis-blogs/are-you-an-ai-ready-business-analyst/); [IIBA BA4AI](https://www.iiba.org/iiba-the-corner/business-analysis-for-artificial-intelligence/); [IIBA agentic AI research preview](https://www.iiba.org/globalassets/business-analysis-resources/iiba-global-research/files/the-evolving-role-of-business-analysis-in-the-age-of-enterprise-agentic-ai-preview-edition.pdf) |
| EU AI Act **Art. 14** human oversight applies to high-risk systems from **2 Aug 2026** | Oversight, stop button, override, and competence of reviewers are legal requirements in scope | [EU AI Act Article 14](https://artificialintelligenceact.eu/article/14/) |
| NIST AI RMF: document human oversight (GOVERN 1.5 / MAP 3.5) and measure whether it works (MEASURE 2.8) | HITL must be testable | [NIST AI RMF 1.0 PDF](https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf) |

**BA takeaway:** Steering committees in 2026 fund **narrow, owned, measurable, hybrid** cases. They do not fund “an LLM for operations.”

---

## 2. The evaluation framework (gate sequence)

Use this sequence as a **kill chain**. Later gates cannot rescue a failed earlier gate.

```
Problem  →  Data  →  Feasibility  →  ROI  →  Risk
    →  AI suitability  →  Human involvement  →  KPI
```

| Gate | Pass means | Fail means |
|---|---|---|
| 1. Problem | Named process, owner, baseline metric, customer/employee harm | “We should use AI” / no owner / no AS-IS |
| 2. Data | Representative, lawful, accessible, labeled enough to evaluate | Siloed PDFs, no ground truth, no legal basis |
| 3. Feasibility | Integrable into systems of record; latency/volume OK | Needs 12 system replacements first |
| 4. ROI | Positive at **production volume** including review + run cost | Only PoC looks cheap; no time-release |
| 5. Risk | Residual risk accepted with controls | High harm + no override + no audit trail |
| 6. AI suitability | Right tool (rules / RPA / ML / GenAI / hybrid) | GenAI used because it is fashionable |
| 7. Human involvement | Meaningful HITL/HOTL/HOOTL with evidence, SLA, quality metric | Checkbox reviewer measured only on throughput |
| 8. KPI | Leading + lagging metrics, golden set, kill criteria | Containment-only or “accuracy TBD” |

**Scoring (illustrative 1–5 each; weight by org risk appetite):**

| Dimension | Weight (typical) |
|---|---|
| Problem clarity & value | 20% |
| Data readiness | 15% |
| Technical/process feasibility | 10% |
| ROI / TCO at scale | 20% |
| Risk & compliance | 15% |
| AI suitability (fit-to-task) | 5% |
| HITL design quality | 10% |
| KPI measurability | 5% |

**Decision rule (illustrative):**  
- **Go (pilot):** weighted ≥3.5, no hard-fail on Risk or Data.  
- **Conditional:** 3.0–3.4 with a time-boxed data/HITL remediation.  
- **No-go:** any hard-fail, or ROI negative after honest TCO.

---

## 3. Dimension-by-dimension BA questions, red flags, examples

For each dimension: questions a BA asks, red flags, and one example in **support / claims / lending / healthcare**.

---

### 3.1 Problem

**What “good” looks like:** A specific process step, a named business owner, a baseline, and a customer or employee outcome—not a technology theme.

**Questions a BA asks**
- What decision or handoff fails today, how often, and who pays?
- What is the AS-IS path (systems, roles, SLAs, exception rates)?
- If we did nothing, what happens in 12 months (volume, cost, NPS, regulatory exposure)?
- Is the pain **variability of unstructured input**, **labor at scale**, **latency**, **inconsistency**, or **insight**? (Different pains need different tools.)
- Who owns the P&L if this works *and* if it fails in production?

**Red flags**
- Sponsor cannot name the process owner or the current metric.
- Success is “launch a chatbot / Copilot.”
- The process is undocumented and tribal; exceptions are the real process.
- Multiple conflicting problems bundled into one “AI platform.”
- No customer/employee journey map; only an IT architecture slide.

**Examples**
| Domain | Strong problem statement | Weak statement |
|---|---|---|
| **Support** | 38% of inbound email is “where is my order?”; median first response 11 hours; agents copy from 4 knowledge bases | “Customers want a GPT assistant” |
| **Claims** | FNOL packets take 22 min to index; 18% miss a required document, delaying cycle time | “GenAI for claims” |
| **Lending** | KYC pack review is 45 min/file; 12% of files bounce for missing ID pages | “AI underwriting” (too broad; may be high-risk) |
| **Healthcare** | Clinic no-show rate 18%; unused slots cost ~$200 each (**illustrative**) | “Predictive AI for the hospital” |

---

### 3.2 Data

Gartner: AI-ready data is **use-case-specific**, representative (including errors and outliers), and governed—not “we have a data lake.” Through 2026, projects **without** AI-ready data are predicted to be abandoned at high rates. ([Gartner 26 Feb 2025](https://www.gartner.com/en/newsroom/press-releases/2025-02-26-lack-of-ai-ready-data-puts-ai-projects-at-risk); [Gartner AI-ready data](https://www.gartner.com/en/articles/ai-ready-data))

**Questions a BA asks**
- What is the **system of record** vs copies, screenshots, and email attachments?
- Do we have **ground truth** (labeled tickets, adjudicated claims, verified KYC fields, attended vs no-show)?
- Is the data **representative** of production (languages, scan quality, rare products, fraud patterns)?
- Legal basis: consent, contract, legitimate interest, DPIA, residency, retention, training vs inference prohibition?
- Can we retrieve **only** authorized snippets (RAG ACL), or will the model see another customer’s claim?
- How stale is knowledge (policy PDFs last updated when)?
- For documents: image quality, handwriting, stamps, multi-page, mixed languages?

**Red flags**
- “We’ll use whatever is in SharePoint.”
- No labeled golden set of ≥200–500 real cases for evaluation.
- PII/PHI would enter a public model; no DLP or tenant isolation.
- Training on data you are not licensed to use (vendor contracts, customer agreements).
- Knowledge base contradicts itself; no owner of source of truth.
- Class imbalance ignored (fraud 0.3%; model “99.7% accurate”).

**Examples**
| Domain | Data that makes the case viable | Data that kills it |
|---|---|---|
| **Support** | 24 months tickets with disposition, macros, policy version IDs | Chat logs with no resolution label; macros outdated |
| **Claims** | Labeled FNOL fields + document types + leakage outcomes | Unscanned paper; no taxonomy of “complete pack” |
| **Lending** | Field-level gold labels on ID/address/income docs | Photos of IDs from WhatsApp, no quality bar, no consent trail |
| **Healthcare** | Appointment + reminder + attendance + reason codes, de-identified | EHR dump with no data-use agreement; model would see other patients’ notes |

---

### 3.3 Feasibility

**Questions a BA asks**
- Which **write-back** systems must change (CRM, claims, core banking, EHR)? APIs or screen scrape?
- Latency: interactive (<3s), near-real-time (<30s), or batch overnight?
- Volume and peak (Black Friday, catastrophe weather, month-end)?
- Can we **sandbox** without production side effects?
- Change management: will agents/adjusters actually use the queue UI?
- Skills: who maintains prompts, retrieval index, rules, and evaluation harness after go-live?
- Vendor lock-in vs private model vs rules engine already licensed?

**Red flags**
- Success requires a core-system replacement “in the same program.”
- No test environment with production-like documents.
- UI is a chatbot bolted on; work actually happens in a 1998 green screen.
- Security review starts after the demo.
- No owner for knowledge refresh (RAG rot).

**Examples**
| Domain | Feasible slice | Not feasible (yet) |
|---|---|---|
| **Support** | Draft reply in ticketing tool; agent sends | Autonomously refund from chatbot with no payment API controls |
| **Claims** | Classify docs + extract fields into FNOL; adjuster confirms | Auto-pay complex liability without policy engine |
| **Lending** | Extract ID fields to KYC case; four-eye on low confidence | Straight-through onboarding for all risk bands |
| **Healthcare** | Score no-show risk + suggest overbook/reminder; staff confirms | Auto-cancel other patients’ appointments |

---

### 3.4 ROI

Google Cloud: define **how** success is measured—direct financial, operational speed, CX—**before** solutioning. ([Google Cloud use-case eval](https://cloud.google.com/docs/ai-ml/generative-ai/evaluate-define-generative-ai-use-case))

McKinsey: high performers treat AI as **workflow redesign**, not a sidecar copilot. ([State of AI 2025](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai))

Gartner: GenAI TCO at scale is often **$5M–$20M** and poorly predicted from PoC. ([Gartner Jul 2024](https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025))

**Questions a BA asks**
- What is **cost per completed outcome today** vs with AI (include HITL minutes)?
- Time-to-value: 90-day pilot metric vs 12-month run-rate?
- Benefit type: FTE capacity, cycle time, leakage, conversion, risk reduction, CX? Which is **cashable** vs “hours saved that nobody fires”?
- Sensitivity: if volume ×3 or token price ×5, does ROI hold? (Agentic inference paradox: [Gartner Aug 2026](https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028))
- Displacement vs augmentation: are we buying **capacity at peak** or cutting headcount (labor/IR issues)?
- Attribution: A/B or stepped rollout vs “NPS went up in the same quarter as a price cut.”

**Simple ROI model (illustrative)**

```
Annual benefit = (volume × minutes saved × fully loaded minute cost × adoption × quality_factor)
               + leakage/avoided_loss + revenue_lift
Annual cost    = build_amortized + inference + retrieval/index + human_review
               + infra/observability + change_mgmt + incident_reserve
ROI            = (benefit − cost) / cost
```

Quality_factor < 1 if rework, hallucinations, or extra escalations eat the savings.

**Red flags**
- Business case uses 100% automation and 0% review time.
- Token price from a vendor promo; no peak-volume scenario.
- “Soft” productivity with no capacity plan (hours saved vanish).
- Comparing AI to *no process*, not to **rules/RPA/macros already possible**.
- Ignoring cost of wrong answers (chargebacks, complaints, regulatory).

**Examples**
| Domain | Credible ROI story | Inflated story |
|---|---|---|
| **Support** | 25% of emails auto-drafted; agents edit 90s vs 8 min compose; CSAT held | 80% fully autonomous, no review, CSAT ignored |
| **Claims** | Straight-through **complete-pack** check saves 8 min/file × 200k files | “LLM adjudicates claims, save 200 adjusters” |
| **Lending** | Extraction F1 ≥0.95 on high-confidence fields; STP 30% of low-risk KYC | “AI replaces KYC analysts” |
| **Healthcare** | 2 pp no-show reduction on 50k visits × $200 slot (**illustrative**) | “AI fills the clinic automatically” |

---

### 3.5 Risk

IBM: map **risk tier → architecture** (deterministic vs probabilistic vs hybrid) **before** vendor choice. Human review of a score without evidence is not governance. ([IBM](https://www.ibm.com/think/insights/risk-should-determine-your-ai-architecture))

Microsoft: complete an **Impact Assessment** when defining vision/requirements, not after the demo. ([RAI Standard v2](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf))

EU AI Act: credit scoring, some HR, medical devices, and other Annex III uses may be **high-risk**; Art. 14 oversight is mandatory. ([Art. 14](https://artificialintelligenceact.eu/article/14/))

**Questions a BA asks**
- Who can be harmed (customer, patient, employee, market integrity)? How reversible?
- Failure modes: hallucination, bias, data leak, prompt injection, wrong tool call, automation bias?
- Regulatory class: GDPR/HIPAA/GLBA, model risk (e.g. Fed SR 11-7 for banks), EU AI Act, sector conduct rules?
- Can we **prove** what the model saw (citations, retrieved chunks, rules fired)?
- Logging, retention, subject-access / deletion, model change control?
- Security: jailbreak, RAG poisoning, excessive agency (refunds, prescriptions, credit)?
- Dual control for irreversible actions?

**Red flags**
- “It’s only a recommendation” but the UI defaults to Accept All.
- No abuse cases in the threat model.
- Vendor trains on your prompts/documents by default.
- No rollback / previous policy version.
- Reviewers measured only on items/hour.
- High-risk use (lending decision, clinical) treated like a marketing summarizer.

**Examples**
| Domain | Material risk | Control the BA should require |
|---|---|---|
| **Support** | Invented warranty terms; PII in prompt logs | Grounded answers only; refuse if no citation; DLP; no legal advice |
| **Claims** | Under-capture of injury → leakage or unfair denial | Extract + completeness only; **no** coverage decision by LLM |
| **Lending** | Discriminatory KYC friction; ID misread → false reject | Field confidence + human four-eye; adverse-action process unchanged |
| **Healthcare** | PHI leak; no-show model disadvantaging certain groups | De-identify; fairness slice; human books the slot |

---

### 3.6 AI suitability (when *not* to use GenAI)

IIBA: BAs must separate **deterministic** vs **probabilistic** steps and write requirements accordingly. ([IIBA agentic preview](https://www.iiba.org/globalassets/business-analysis-resources/iiba-global-research/files/the-evolving-role-of-business-analysis-in-the-age-of-enterprise-agentic-ai-preview-edition.pdf))

IBM: do not use probabilistic systems where the risk tier demands reproducible, explainable outcomes unless hybrid controls make oversight real. ([IBM](https://www.ibm.com/think/insights/risk-should-determine-your-ai-architecture))

**Questions a BA asks**
- Is the mapping **input → output** expressible as rules, calculations, or a stable UI path?
- Must auditors replay **the same answer** from the same evidence?
- Is the hard problem **understanding messy language/images**, or **executing a known procedure**?
- What is the **cost of a fluent wrong answer** vs a silent miss?
- Can a smaller classifier / Document AI / rules engine hit the KPI cheaper?

**Red flags**
- Using an LLM to add 7+3 or to apply a published fee table.
- Using an agent to click through a stable, high-volume back-office screen (RPA is cheaper and more reliable).
- “We’ll prompt the model to be compliant” instead of a policy engine.
- GenAI selected before a 2-week rules/RPA spike was even estimated.

**Fit matrix (BA version)**

| Task character | Prefer | GenAI role |
|---|---|---|
| Stable screens, same fields, high volume | **RPA** | None, or exception summarization |
| Explicit policy, calculations, eligibility | **Rules / decision engine** | Draft explanation *after* the rule result |
| Structured docs, known schema | **Document AI / IDP + rules** | Fallback on low confidence / weird layouts |
| Unstructured intent, messy email, narrative | **GenAI + grounding** | Classification, draft, extract-to-schema |
| High-stakes irreversible decision | **Human + rules** | Prep a packet; never decide alone |

**Examples**
| Domain | Rules/RPA wins | GenAI wins |
|---|---|---|
| **Support** | Password reset via authenticated flow; SLA clock rules | Triage free-text email; draft grounded reply |
| **Claims** | Deductible math; “if glass + comprehensive then …” | Read FNOL narrative; classify attachments |
| **Lending** | DTI calculation; list of required docs by product | Extract fields from messy PDFs/photos |
| **Healthcare** | Slot duration rules; eligibility tables | Predict no-show from notes + history; draft reminder SMS |

See **§4** for a fuller “rules/RPA beat GenAI” checklist.

---

### 3.7 Human involvement (HITL / HOTL / HOOTL)

Microsoft Goal A5: identify who oversees the system; they must understand intended use and limits, know **when/how to override or interrupt**, and be warned about **automation bias**. Evaluate this in realistic conditions. ([RAI Standard v2](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf); [Impact Assessment Guide](https://aka.ms/RAI/ImpactAssessment/Guide))

EU Art. 14: understand limits, monitor, avoid automation bias, interpret output, **disregard/override**, **stop button**; some ID systems need **two-person** verification. ([Art. 14](https://artificialintelligenceact.eu/article/14/))

IBM: if the reviewer only sees a number, they are not in the loop. Measure oversight **quality**, not only throughput. ([IBM](https://www.ibm.com/think/insights/risk-should-determine-your-ai-architecture))

McKinsey high performers define **when outputs need human validation**. ([State of AI 2025](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai))

**Questions a BA asks**
- Human-**in**-the-loop (approve every action), **on**-the-loop (monitor + sample + exception queue), or **over**-the-loop (policy, audit, kill switch)?
- What **evidence** is shown: source chunk, confidence, similar cases, rule trace?
- SLA for the human queue so HITL does not recreate the bottleneck?
- Sampling rate, disagreement protocol, gold-set refresh?
- Training and dual control for high-risk actions?
- What happens when the human is wrong (feedback into evaluation, not only “override”)?

**Red flags**
- Accept-all button, no snippet, no confidence.
- HITL staffed by juniors with no domain skill.
- No stop-the-line authority.
- 100% review forever with no path to sampled review (ROI dies) *or* 0% review from day one on customer-facing facts.
- Overrides not logged.

**Examples**
| Domain | HITL pattern | What the human must see |
|---|---|---|
| **Support** | Agent-in-the-loop on send; auto-send only FAQ intents with citation + CSAT guard | Draft + policy paragraph + “do not send if…” |
| **Claims** | Adjuster confirms extracted fields; completeness auto; coverage **never** auto | Highlighted spans on the PDF |
| **Lending** | Four-eye below confidence threshold or any mismatch vs customer-entered data | Field, image crop, confidence, mismatch reason |
| **Healthcare** | Coordinator confirms outreach list; model never cancels | Risk score + top factors + fairness note |

---

### 3.8 KPI

Google Cloud: clarify measurement of goals up front (financial, operational, CX). ([use-case eval](https://cloud.google.com/docs/ai-ml/generative-ai/evaluate-define-generative-ai-use-case))

Gartner: define value metrics so success is visible and tied to enterprise results. ([Scaling AI](https://www.gartner.com/en/articles/scaling-ai))

**Questions a BA asks**
- What is the **baseline** (4–8 weeks pre-pilot) and the **counterfactual** (control group)?
- Which metrics can be **gamed** (containment, “resolved”)? What quality pair do we bind to them?
- Golden-set cadence (weekly regression)?
- Kill criteria (hallucination rate, fairness gap, cost per resolution)?
- Leading vs lagging (groundedness this week vs EBIT next year)?

**Red flags**
- Only “number of AI interactions.”
- Containment without CSAT, recontact, and hallucination audit.
- No field-level F1 for extraction—only “the demo looked good.”
- No owner of the dashboard.
- Success = model win-rate on a vendor’s public benchmark.

**Examples** — see **§6** for chatbot vs document AI metric packs.

| Domain | Pair that prevents gaming |
|---|---|
| **Support** | Containment **and** CSAT **and** groundedness **and** recontact 7-day |
| **Claims** | STP completeness **and** leakage/complaint rate **and** cycle time |
| **Lending** | Field F1 **and** false-reject **and** STP **and** audit exceptions |
| **Healthcare** | No-show rate **and** access/fairness **and** patient complaint |

---

## 4. When rules, RPA, and classical ML beat GenAI

Use GenAI only where **language or messy perception** is the bottleneck. Otherwise you pay token, latency, and hallucination tax for a worse audit story.

**Prefer rules / decision engine when**
- Policy is written as if-then, tables, or calculations (premium, interest, deductible, eligibility).
- Output must be **identical** for identical inputs (audit, close, tax).
- Explainability must be line-by-line (“rule R-142 fired”).
- Change control is a business-analyst-owned decision table, not a prompt.

**Prefer RPA (or API integration) when**
- Systems are **stable** (≥12 months between major UI/API change).
- Path is deterministic: copy field A from system 1 to system 2.
- Volume is high and **cost per execution** matters (RPA is often an order of magnitude cheaper than an agent loop).
- You need 99%+ reliability on a known happy path.

**Prefer classical ML / specialized Document AI when**
- Labels exist (fraud, no-show, document type, NER).
- You need calibrated probabilities and a threshold, not a paragraph.
- Layouts are semi-structured (invoices, IDs, ACORD forms).

**Prefer GenAI (usually + RAG + schema) when**
- Input is free text, mixed documents, or multi-turn conversation.
- The task is draft, summarize, classify with long tail, or extract into a schema **with human confirm**.
- Policies live in prose and change often—but **decisions** still go through rules after extraction.

**Hybrid pattern (default for 2026 production)**  
`GenAI interprets → JSON schema → deterministic validation → rules/RPA execute → HITL on exceptions.`

**BA test (two days, cheap):** Estimate a rules/RPA spike. If it covers ≥70% of volume with known exception queues, **do that first**. Use GenAI only on the remainder.

---

## 5. Cost drivers a BA must put in the business case

Visible API invoices are not TCO. EY and others call this **Agent FinOps**: tokens are the meter, not the whole factory. ([EY: Agentic AI token costs](https://www.ey.com/en_us/insights/ai/agentic-ai-token-costs))

| Driver | What it is | BA questions | Typical mistake |
|---|---|---|---|
| **Tokens / inference** | Prompt + completion + retries + tool calls + “LLM-as-judge” | Tokens per **completed case**, not per chat; routing to cheap vs reasoning models | Using a frontier reasoning model for FAQ |
| **Retrieval (RAG)** | Embedding, vector DB, re-rank, chunk refresh, ACL filters | How often is the index rebuilt? Who owns stale docs? | Indexing every SharePoint site including drafts |
| **Human review** | Minutes × loaded cost × volume × % routed to HITL | Reviewer quality KPI; sampling plan after hypercare | Assuming HITL → 0 in month 2 |
| **Infrastructure** | GPU/endpoint, gateways, logging, eval harness, content safety | Observability often rivals model spend at scale | Logging full prompts with PII to a cheap SIEM forever |
| **Integration** | APIs, RPA, IAM, DLP, tenant isolation | Core-system change is usually the long pole | “We’ll just put a chatbot in front” |
| **Evaluation & red team** | Golden sets, regression, jailbreak tests | Recurring OpEx, not a one-off UAT | No budget after go-live |
| **Change & knowledge** | Training, prompt/policy ops, vendor management | Knowledge owner FTE | Policy PDF updated; RAG not |
| **Incident reserve** | Wrong payouts, leaks, outages | Probability × impact | Zero line item |
| **Agent loops** | Plan-act-observe retries | Gartner: agentic workflows **5×+** inference vs chatbot; **5–30×** tokens | Treating agent TCO like ChatGPT seats |

**Illustrative unit economics (replace with vendor quotes)**

| Pattern | Cost per completed task (**illustrative**) | Notes |
|---|---|---|
| Rules / RPA | $0.01–$0.10 | License amortized; high reliability |
| Document AI extract | $0.05–$0.40 / page | Plus HITL on low confidence |
| Grounded FAQ chatbot | $0.02–$0.15 / conversation | Cheap model + retrieval |
| Agentic multi-tool | $0.50–$5+ / workflow | Retries and judges dominate |

Stanford HAI has documented large **drops in inference cost for a fixed quality bar** even as **usage intensity** rises—do not assume next year’s bill is last year’s unit price × same volume. ([Stanford AI Index](https://hai.stanford.edu/ai-index/2025-ai-index-report))

**FRD cost requirement (language):**  
*The solution shall report cost per completed business outcome (not per token), broken down by model, retrieval, tool calls, and human-review minutes, with weekly FinOps alerts when unit cost exceeds [X] or when a single case exceeds [Y] tokens.*

---

## 6. Evaluation metrics

### 6.1 Chatbots / virtual agents / agent-assist

Do **not** optimize containment alone. Pair operational KPIs with LLM quality metrics. ([CloneDesk 2026 eval framing](https://clonedesk.ai/blog/ai-customer-support-evaluation-framework); [Kommunicate: groundedness](https://www.kommunicate.io/blog/hallucinations-in-customer-support-prevention/))

**Operational (business)**

| Metric | Definition | Why it matters | Illustrative target |
|---|---|---|---|
| Containment / deflection | Resolved without human ÷ conversations | Efficiency | Set **with** CSAT, not alone |
| Escalation quality | % of escalations that were necessary and well-packaged | Bad bots escalate too late or too often | Track false-stay vs false-escalate |
| FCR / resolution | Issue actually solved | Containment can hide wrong answers | Tie to 7-day recontact |
| CSAT / CES | Post-contact survey | Quality of experience | No CSAT drop vs baseline |
| Handle time (agent-assist) | Seconds to send a grounded draft | Copilot value | Reduction vs compose-from-scratch |
| Cost per resolution | Full TCO ÷ resolved contacts | FinOps | Below human-only baseline |
| Latency | p50/p95 time to first useful token | Abandonment | e.g. p95 < 5s interactive |

**LLM quality (must sample weekly)**

| Metric | Definition | How |
|---|---|---|
| Groundedness / faithfulness | Claims supported by retrieved policy/CRM | RAGAS-style or human rubric on 200+ cases |
| Hallucination / unsupported claim rate | Material invented facts | Human + LLM-as-judge with bias controls |
| Citation coverage | High-risk intents (refund, legal, medical) have sources | Policy |
| Tool-use accuracy | Right API, right arguments, honest reporting of tool output | Trace logs |
| Policy compliance | No forbidden advice; correct escalation | Red team + production sample |
| Safety / jailbreak robustness | Injection, prompt leak | Pre-release + periodic |
| Multi-turn retention | Does not drop context or contradict itself | Scenario tests |

**Illustrative quality bars (not universal SLAs):** FAQ hallucination **<2%**; technical troubleshooting **<5%** on sampled set; customer-facing unsupported claims **<3%** in some vendor write-ups. **Set your own bar with Legal/Risk.**

**Golden set:** ≥200 real queries with verified answers; run in CI; block release if groundedness or safety regresses.

### 6.2 Document AI / extraction / IDP

Google Document AI reports **precision, recall, F1** at entity and document level, with confidence thresholds (higher threshold → higher precision, more false negatives below threshold). ([Google Cloud Document AI evaluate](https://docs.cloud.google.com/document-ai/docs/evaluate))

| Metric | Definition | BA use |
|---|---|---|
| Precision | TP / (TP+FP) | Wrong field in KYC/claims is expensive |
| Recall | TP / (TP+FN) | Missed injury or missed ID page is expensive |
| **F1** | Harmonic mean | Tune threshold; do not chase only precision |
| Field-level vs document-level | Per entity vs “whole pack complete” | Completeness is a **business** rule on top of extraction |
| Confidence calibration | Do 0.90 scores really mean ~90%? | Route HITL below threshold |
| Character / word error (OCR) | CER/WER on raw text | Bad scans need capture SLA, not a bigger LLM |
| Straight-through rate (STP) | % needing no human field edit | The ROI metric |
| Correction minutes | HITL effort | If STP is 80% but corrections are slow, ROI fails |
| Agreement with second human | Label quality | Gold set hygiene |

**Threshold policy (write in FRD):**  
*Fields with confidence ≥ T_high auto-commit; T_low–T_high HITL; < T_low reject to manual. T is set to maximize F1 subject to precision ≥ [P] on critical fields (name, ID number, DOB, claim amount).*

---

## 7. Guardrails and fallback — FRD language a BA can paste

Adapt brackets. This is **requirements language**, not legal advice. Align with Privacy, InfoSec, Legal, Model Risk, and (if in scope) EU AI Act Art. 14 / NIST AI RMF.

### 7.1 Intended use and out of scope

**FR-USE-01 Intended use.** The system shall be used only for [task] by [role] in [channel/system], for [customer segment]. Intended uses shall be listed in the AI Impact Assessment and updated before any new use is enabled ([Microsoft RAI A1](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf)).

**FR-USE-02 Prohibited uses.** The system shall not [make credit/coverage/clinical decisions / execute payments above $X / provide legal or medical advice]. Attempts shall be refused, logged, and routed to [queue].

### 7.2 Grounding and refusal

**FR-GND-01 Grounded generation.** For factual statements about products, policy, pricing, or customer account state, the system shall generate answers **only** from [approved knowledge corpus / system of record]. If retrieval returns no sufficient evidence, the system shall **refuse** and escalate rather than guess.

**FR-GND-02 Citations.** High-risk intents [list] shall display the source title, version/date, and snippet used.

**FR-GND-03 Schema validation.** Extracted data shall be emitted as JSON conforming to schema [ID]. Outputs that fail schema, range, checksum, or cross-field rules shall not be written to systems of record.

### 7.3 Human oversight (HITL)

**FR-HITL-01 Oversight mode.** [In-the-loop | on-the-loop] applies to [actions]. The following actions are **never** auto-executed: [list].

**FR-HITL-02 Evidence for reviewers.** The reviewer UI shall show: model output, confidence, retrieved evidence or image crops, validation errors, and a clear **Accept / Edit / Reject / Escalate** control. Throughput KPIs shall be paired with **quality-of-oversight** KPIs (disagreement rate, post-audit error). (IBM: review without evidence is not oversight.)

**FR-HITL-03 Automation bias.** Training and UI copy shall state that outputs can be wrong. Default shall not be “Accept all.” Mandatory fields for [high-risk] shall require explicit confirmation.

**FR-HITL-04 Override and stop.** Authorized users shall **disregard, override, or reverse** outputs. A **stop / disable** control shall halt new inferences and switch to [manual procedure] without corrupting in-flight cases. ([EU AI Act Art. 14](https://artificialintelligenceact.eu/article/14/))

**FR-HITL-05 Competence.** Oversight shall be performed only by roles [X] with training [Y], refreshed [cadence]. Dual control for [irreversible actions].

### 7.4 Fallback and degradation

**FR-FB-01 Channel fallback.** If the AI service is unavailable, times out (> [N]s), or safety filters trip, the user shall be routed to [human queue / IVR / web form] with no dead end. The customer shall not be told a false fact.

**FR-FB-02 Confidence fallback.** If confidence < [T] or groundedness check fails, the system shall not auto-send / auto-file; it shall create a HITL task with the partial draft.

**FR-FB-03 Knowledge fallback.** If policy version in the index is older than [N] days vs CMS, the system shall disable auto-send for that intent and alert [knowledge owner].

**FR-FB-04 Circuit breaker.** If hallucination rate, safety incidents, or unit cost exceed [kill thresholds] over [window], the product owner shall disable autonomous actions within [SLA] while HITL-only mode remains.

### 7.5 Safety, privacy, security

**FR-SEC-01 Data minimization.** Prompts and logs shall exclude [secrets, full PAN, unnecessary PHI]. Masking/tokenization as per [standard]. Retention [N] days.

**FR-SEC-02 Isolation.** Customer A data shall not be retrievable for customer B queries (ACL on RAG). No training on customer content unless contractually allowed and documented.

**FR-SEC-03 Injection.** The system shall treat retrieved documents and user text as **untrusted**. Tool calls that [pay, change address, prescribe] require HITL regardless of model text.

**FR-SEC-04 Content safety.** Inputs/outputs shall be screened for [hate, self-harm, jailbreak, PII leak] using [service]; block + log + sample review.

### 7.6 Observability and change control

**FR-OBS-01 Trace.** Each output shall have a trace ID linking prompt template version, model ID, retrieval IDs, tool calls, and reviewer action.

**FR-OBS-02 Evaluation gate.** Release to production requires golden-set scores ≥ [thresholds] for [groundedness, F1, safety]. Weekly regression thereafter.

**FR-CHG-01 Model/prompt change.** Changes follow [CAB / model risk] process; A/B or shadow mode before 100% traffic.

### 7.7 Accountability

**FR-ACC-01 Human accountability.** Legal accountability for [decision type] remains with [role]. The AI is a **decision-support / draft** component, not the decision-maker, unless [explicit STP policy approved by Risk].

---

## 8. Six worked use cases

Volumes, minutes, and dollars are **illustrative** unless cited. Replace with local baselines.

---

### Use case 1 — Customer support email (agent-assist, grounded drafts)

**Domain:** Contact center / B2C support  
**AI pattern:** Classification + RAG draft + agent HITL  
**Why not full GenAI autonomy:** Fluent wrong warranty/refund terms create legal and CX risk; McKinsey notes inaccuracy is a commonly experienced AI harm.

#### AS-IS
- Email/web form → shared mailbox → agent reads, searches 3–4 knowledge sources, drafts, sends.
- Median handle time **8 min**; **15%** reopened in 7 days; CSAT **3.6/5** (**illustrative**).
- Macros exist for ~20 intents but long-tail (~40% of volume) is free-text.

#### Pain
- Slow first response; inconsistent policy quotes; new agents take months to ramp; peak overflow.

#### AI opportunity
- Classify intent; retrieve current policy; draft reply **with citations**; agent edits and sends.
- Auto-send **only** a small FAQ set after hypercare if groundedness + CSAT hold.

#### TO-BE with HITL
1. Ingest email → PII scan.  
2. Classifier + RAG over **published** help center + CRM order status API.  
3. Draft in ticketing UI; agent must see citations.  
4. **Send** is human for all non-FAQ; FAQ auto-send behind circuit breaker.  
5. Fallback: if no retrieval hit or safety flag → “needs human” with no draft, or draft labeled ungrounded.  
6. Weekly 200-case groundedness audit.

#### KPIs
| KPI | Baseline (illust.) | Target (illust.) |
|---|---|---|
| Agent compose time | 8 min | 2.5 min |
| First response time | 11 h | 4 h |
| 7-day recontact | 15% | ≤12% |
| CSAT | 3.6 | ≥3.6 (no drop) |
| Groundedness (sample) | n/a | ≥95% |
| Unsupported claims | n/a | <2% FAQ / <3% overall |
| Cost per resolved email | $4.20 | ≤$3.40 including tokens + review |

#### Risks
Hallucinated policy; prompt injection via customer email; stale RAG; agents rubber-stamping.

#### Sample user stories + AC

**US-1** As a support agent, I want a grounded draft in my ticket so I can respond faster without inventing policy.

- **AC1** Given a ticket, when retrieval confidence is high, the draft shows ≥1 citation with policy version date.  
- **AC2** If no source is found, the UI shows “No grounded draft” and blocks auto-send.  
- **AC3** Agent edits are stored; original draft retained for audit.  
- **AC4** Auto-send is off unless intent ∈ FAQ allow-list AND groundedness check pass AND circuit breaker closed.

**US-2** As a knowledge owner, I want stale articles to disable auto-send.

- **AC1** Articles without update in [90] days flag the intent.  
- **AC2** Dashboard lists intents disabled for staleness.

---

### Use case 2 — Insurance claims intake (FNOL document pack)

**Domain:** P&C claims  
**AI pattern:** Document classification + extraction + completeness rules (LLM optional for narrative)  
**Why rules beat GenAI for the decision:** Coverage, deductible, and fraud referral stay in the **policy/rules engine**. GenAI/IDP fills the form; it does not pay the claim.

#### AS-IS
- Customer uploads photos/PDFs; clerk classifies, keys FNOL fields, chases missing docs.
- **22 min** indexing; **18%** incomplete packs; cycle time inflated before adjuster even starts (**illustrative**).

#### Pain
- Leakage from missing documents discovered late; adjuster idle time; catastrophe surge.

#### AI opportunity
- Classify first notice documents (ID, estimate, photos, police report); extract fields; **rules** decide “pack complete”; LLM summarizes narrative for the adjuster **after** extraction.

#### TO-BE with HITL
1. Capture → virus/malware scan.  
2. Document AI: type + fields + confidence.  
3. Rules: required docs by claim type (glass vs injury vs auto collision).  
4. Adjuster reviews **highlighted PDF spans** for fields below T or for injury/total-loss.  
5. Completeness letter auto-drafted from **rules** (not free-form LLM legal language) then HITL.  
6. Coverage determination remains existing core process.

#### KPIs
| KPI | Baseline | Target |
|---|---|---|
| Indexing time | 22 min | 8 min elapsed / 4 min staff |
| Incomplete at first pass | 18% | ≤8% |
| Field F1 (critical) | n/a | ≥0.95 name/policy#; ≥0.90 dates/amounts |
| STP (no field edit) | ~0 | 40% simple glass |
| Complaint / leakage (watch) | baseline | no adverse move |
| Cycle time FNOL-to-assigned | 2.1 d | 1.2 d |

#### Risks
Missed injury mention in narrative; wrong document type; automation bias on estimates; catastrophe photo quality.

#### Sample user stories + AC

**US-1** As an intake clerk, I want extracted FNOL fields with source highlights so I confirm rather than retype.

- **AC1** Each field links to page/bounding box.  
- **AC2** Confidence < T_high requires confirmation before core write-back.  
- **AC3** Amounts must pass currency/range validation or cannot save.

**US-2** As a claims manager, I want completeness determined by rules, not by a chatbot.

- **AC1** Completeness outcome is `COMPLETE | MISSING[list] | HITL` from decision table versioned in [repo].  
- **AC2** LLM text cannot change required-doc list.

---

### Use case 3 — Bank KYC document extraction

**Domain:** Retail / SME onboarding  
**AI pattern:** Specialized IDP + validation rules + four-eye  
**Why not “AI KYC decision”:** Customer due diligence and credit are high-stakes; EU AI Act / model-risk regimes may treat scoring as high-risk. Extraction is the right AI slice.

#### AS-IS
- Analyst opens ID, proof of address, sometimes income PDF; types into KYC case; 10–15% fail QC (**illustrative**).
- Handle time **45 min**; dropout while customer re-uploads.

#### Pain
- Capacity; inconsistency; false fails on glare/crop; fair-lending/access issues if some groups’ docs fail OCR more.

#### AI opportunity
- Extract MRZ/ID fields, address lines, document dates; cross-check vs customer-entered data; flag tamper/quality.

#### TO-BE with HITL
1. Quality gate (blur, glare) **before** model—ask re-upload (rules).  
2. Extract + checksums (ID algorithms where applicable).  
3. Mismatch vs application → HITL always.  
4. Confidence < T or unsupported country/ID type → manual.  
5. Four-eye on first [N] weeks and always on high-risk countries/products.  
6. Fairness monitoring: fail/re-upload rates by document type and channel, not by prohibited characteristics where law forbids—work with Compliance on allowed slices.

#### KPIs
| KPI | Baseline | Target |
|---|---|---|
| Analyst minutes / file | 45 | 18 |
| STP low-risk standard IDs | 0 | 30–50% |
| False reject (good doc failed) | unknown | ≤2% sampled |
| Critical field F1 | n/a | ≥0.98 ID number/name/DOB |
| QC fail after AI | 12% | ≤5% |
| Dropout in onboarding | 9% | ≤7% |

#### Risks
Misread ID → onboarding wrong person; bias via capture quality; storing biometrics/images too long; vendor training on bank data.

#### Sample user stories + AC

**US-1** As a KYC analyst, I want side-by-side crop vs extracted value.

- **AC1** Name, DOB, document#, expiry displayed with image crop.  
- **AC2** Any mismatch with application data blocks STP and opens HITL.  
- **AC3** No write to core until analyst (or STP policy) confirms.

**US-2** As Compliance, I want traces for audit.

- **AC1** Trace includes model version, confidence, reviewer ID, timestamp.  
- **AC2** Images retained per retention schedule only.

---

### Use case 4 — Healthcare appointment no-show

**Domain:** Outpatient clinics  
**AI pattern:** Classical ML (gradient boosting / similar) **plus** GenAI only for message drafting  
**Why not GenAI for the score:** Tabular history beats an LLM for calibrated probability; cheaper and more auditable. GenAI can draft reminder copy from a **template + slots**.

#### AS-IS
- Reminders are generic SMS 48h prior; no-show **18%**; overbook is informal and unfair (**illustrative**).
- Staff cannot prioritize outreach.

#### Pain
- Lost clinical capacity; longer waits; wasted prep.

#### AI opportunity
- Predict no-show probability from lead time, prior no-shows, channel, appointment type, weather (optional), reminder history.  
- Operations policy: extra reminder, rideshare voucher, or controlled overbook **rules**.  
- GenAI: personalized reminder **from approved templates**, no clinical advice.

#### TO-BE with HITL
1. Nightly batch scores tomorrow’s roster.  
2. Rules: if p > T and slot is scarce → outreach list.  
3. Coordinator **confirms** list (ethics: do not systematically overbook vulnerable clinics without policy).  
4. Messages from template library; LLM fill of name/time only; pharmacist/nurse review if any clinical content.  
5. Fairness: monitor no-show intervention rates across clinics/languages; Privacy DPIA.

#### KPIs
| KPI | Baseline | Target |
|---|---|---|
| No-show rate | 18% | 16% (2 pp) **illustrative** |
| Slot utilization | 82% | 86% |
| Outreach minutes | 0 structured | 20 min/clinic/day |
| Message clinical-safety incidents | 0 | 0 |
| Fairness gap (max–min clinic no-show after control) | unknown | no widening |
| AUC / calibration (model) | n/a | monitored; recalibrate quarterly |

#### Risks
PHI in prompts; stigmatizing patients; illegal use of protected attributes; overbook causing crowding; hallucinated prep instructions (“fast after midnight” for wrong procedure).

#### Sample user stories + AC

**US-1** As a clinic coordinator, I want a ranked outreach list I can edit.

- **AC1** List shows probability, last no-show date, appointment type—not race/ethnicity unless legally approved as a fairness monitor in a separate dashboard.  
- **AC2** Sending a message requires coordinator action or pre-approved template auto-send with opt-out.  
- **AC3** System never cancels another patient’s appointment autonomously.

**US-2** As Privacy, I want PHI out of third-party LLMs.

- **AC1** Score features stay in the hospital cloud.  
- **AC2** If GenAI is used, only first name + time + location leave the boundary, or a private endpoint is used.

---

### Use case 5 — Finance earnings commentary (IR / FP&A assist)

**Domain:** Public-company investor relations / FP&A  
**AI pattern:** RAG over **internal** filings + spreadsheet-derived facts; LLM drafts narrative; **no** autonomous publish  
**Why rules/SQL beat GenAI for numbers:** RAG is weak at reliable arithmetic. Numbers come from the close system / Excel model; the LLM writes prose around **injected facts**. ([FP&A Trends on agentic failure vs deterministic calc](https://fpa-trends.com/article/agentic-ai-projects-fail-2027-how-fpa-succeeds))

#### AS-IS
- After earnings, FP&A and IR stitch commentary from decks; 1–2 late nights; risk of number mismatch vs 8-K.

#### Pain
- Speed vs accuracy; version hell; junior staff inventing “color” that is not in the pack.

#### AI opportunity
- Fact table (revenue, EPS, guidance, YoY) **locked** from the reporting system.  
- LLM drafts MD&A-style bullets **only** using those facts + retrieved prior-year language.  
- Human IR/Legal review before anything external.

#### TO-BE with HITL
1. Close freeze → certified fact JSON.  
2. Retrieval limited to prior filings and approved board pack.  
3. Draft with **inline fact IDs**; if a number is not in the JSON, it cannot appear (constrained decoding / post-check).  
4. IR editor + Legal.  
5. External publish remains existing CMS workflow (no bot posting to wire).

#### KPIs
| KPI | Baseline | Target |
|---|---|---|
| Hours to first internal draft | 10 h | 3 h |
| Number mismatches vs 8-K | rare but severe | **0** in sampled drafts |
| Legal rewrite rate | 40% of paragraphs | ≤25% |
| Groundedness of qualitative claims | n/a | 100% cite internal source |
| Time-to-internal-Q&A-pack | 2 d | 1 d |

#### Risks
Selective disclosure; MNPI leak into a vendor model; hallucinated “CEO said”; market-moving error.

#### Sample user stories + AC

**US-1** As IR, I want a draft where every numeral traces to the fact table.

- **AC1** Any number in the draft matches fact JSON within rounding rules or the sentence is blocked.  
- **AC2** Export includes fact-ID footnotes for reviewers.  
- **AC3** No tool is connected to email/wire APIs.

**US-2** As Legal, I want MNPI controls.

- **AC1** Corpus excludes unreleased material unless labeled and access-controlled.  
- **AC2** Prompts/logs retained per insider-list policy.

---

### Use case 6 — Meeting-to-requirements assistant (BA productivity)

**Domain:** Internal BA / delivery (IIBA AI4BA)  
**AI pattern:** Transcript → structured requirements **draft**; BA owns the baseline  
**Why HITL is non-negotiable:** Invented requirements become scope defects. IIBA: use AI for elicitation analysis and artifact first drafts, with critical thinking. ([IIBA AI-ready BA](https://www.iiba.org/business-analysis-blogs/are-you-an-ai-ready-business-analyst/))

#### AS-IS
- BA writes notes, then stories; misses action items; stakeholders dispute “what we agreed.”

#### Pain
- Cycle time; lost decisions; weak traceability.

#### AI opportunity
- Transcribe (with consent); extract decisions, open questions, candidate stories, risks; map to process steps.  
- **Does not** auto-commit to Jira without BA confirmation.

#### TO-BE with HITL
1. Consent banner; recording policy; no customers’ PII if possible.  
2. Transcript in tenant.  
3. Structured output: Decisions / Assumptions / Questions / Story candidates / verbatim quotes.  
4. BA accepts line by line; quotes retained for dispute.  
5. Optional: generate Gherkin **stubs** the BA edits.  
6. Fallback: if audio quality poor, return “unusable transcript” not a confident spec.

#### KPIs
| KPI | Baseline | Target |
|---|---|---|
| BA hours notes→stories | 4 h / workshop | 1.5 h |
| Stakeholder “that’s not what we said” incidents | 2 / 10 workshops | ≤0.5 |
| % stories with linked quote | ~0 | ≥70% of AI-proposed |
| Hallucinated commitment rate (audit) | n/a | 0 critical / <5% minor on sample |
| Time to approved BRD section | 5 d | 3 d |

#### Risks
Recording without consent; secret customer data in transcript; fake “sponsor approved”; over-trust.

#### Sample user stories + AC

**US-1** As a BA, I want candidate user stories with quotes.

- **AC1** Each candidate story links to transcript timestamp/quote.  
- **AC2** Items without a quote are labeled `INFERRED` and cannot be marked `AGREED`.  
- **AC3** Jira create is explicit click per story, not bulk silent sync.

**US-2** As a stakeholder, I want a decision log I can correct.

- **AC1** Decision list is editable; edits stored as the source of truth.  
- **AC2** Email recap sent only after BA approval.

---

## 9. Fifteen interview Q&A (model answers)

Use these as BA-manager interview prep or as a coaching pack for the team. Keep answers process-first.

**Q1. A VP says “we need a GenAI copilot for operations.” What do you do first?**  
**A:** I translate it into a problem statement: which process, which KPI, which owner, what baseline. I map AS-IS and only then ask whether rules, RPA, ML, or GenAI fits. IIBA’s point is BA4AI—shape adoption—not buy a model because peers did. ([IIBA BA4AI](https://www.iiba.org/iiba-the-corner/business-analysis-for-artificial-intelligence/))

**Q2. How do you decide if a use case is AI-suitable?**  
**A:** If the logic is stable and auditable, I prefer rules/RPA. If the bottleneck is unstructured language or documents, I consider IDP/GenAI with a schema and HITL. High-stakes decisions stay human + deterministic engines. IBM: risk tier first, architecture second.

**Q3. What is AI-ready data?**  
**A:** Data representative of the **specific** use case—including errors and outliers—available, lawful, and governable. Gartner: you cannot make data “AI-ready in general”; 63% of orgs are unsure they have the practices, and unsupported projects are predicted to be abandoned at high rates through 2026.

**Q4. How do you build an AI business case?**  
**A:** Benefit = volume × time saved × loaded cost × adoption × quality factor, plus leakage/revenue, minus TCO (inference, RAG, HITL, infra, change, incidents). I scenario-test 3× volume and 5× agentic token use (Gartner inference paradox). I do not use PoC token bills as production cost.

**Q5. Why do so many GenAI pilots fail to scale?**  
**A:** McKinsey: copilots scale horizontally but P&L impact is diffuse; vertical process cases stay in pilot. Gartner: poor data, weak risk controls, cost, unclear value—≥30% abandoned after PoC by end-2025. Also run-cost can exceed build.

**Q6. Containment is 70%. Is the chatbot a success?**  
**A:** Unknown until CSAT, 7-day recontact, groundedness, and hallucination rate are attached. High containment with wrong answers is a liability. I would sample 200 conversations.

**Q7. What KPIs for document extraction?**  
**A:** Field precision/recall/F1, confidence threshold policy, STP rate, correction minutes, and business completeness (pack complete). Google Document AI’s native metrics are precision, recall, F1.

**Q8. What do you write for HITL in an FRD?**  
**A:** Who reviews, what evidence they see, which actions cannot auto-execute, override/stop, competence, and quality-of-oversight metrics—not a checkbox. Microsoft A5 and EU Art. 14 are the bar for high-risk.

**Q9. How is HITL different from a rubber stamp?**  
**A:** IBM: if reviewers only see a score and are measured on throughput, you laundered liability. Show spans, citations, allow reject, log overrides, sample for quality.

**Q10. When would you refuse GenAI?**  
**A:** Fee tables, interest math, coverage determination, screen-scraping a stable core, or any case where identical replay is mandatory and a decision table already exists. Also when there is no legal basis for the data.

**Q11. What are the main AI cost drivers?**  
**A:** Tokens (especially agent loops and judges), retrieval, human review (often the largest), integration, observability, evaluation, and incidents. EY: tokens are visible, not complete TCO.

**Q12. How do you handle hallucination in requirements?**  
**A:** Grounding, refusal, schema validation, citations, HITL on send/file, circuit breakers, golden-set gates. For BA assistants: inferred items cannot be marked agreed without a quote.

**Q13. What is the BA’s role vs data science?**  
**A:** BA: problem, process, requirements, HITL UX, KPIs, risk language, UAT, change. DS/ML: model choice, training, calibration. IIBA: BAs need enough literacy to judge fit and risk, not to train foundation models.

**Q14. How do you evaluate an agent vs a chatbot?**  
**A:** Agents plan and call tools; cost and failure modes (wrong tool, loops) are higher—Gartner 5–30× tokens. I require cost per **completed workflow**, tool-use accuracy, and stricter HITL on side effects.

**Q15. What does a steering-committee one-pager contain?**  
**A:** Problem and baseline; proposed slice (not the platform); data/legal readiness; tool choice (rules vs AI); HITL; 12-month TCO vs benefit; risks and kill criteria; ask (money, decisions, owners). See template in §10.

---

## 10. Sample AI use-case one-pager (steering committee)

Copy into PowerPoint (one slide + appendix) or a single A4. All numbers **illustrative** until replaced.

---

### AI use-case one-pager: [Name]

| | |
|---|---|
| **Date / version** | 24 Aug 2026 / v0.9 |
| **Sponsor / process owner** | [VP Service] / [Head of Claims Ops] |
| **BA lead** | [Name] |
| **Decision requested** | Approve **[90-day pilot / $X]** and **[named integrations]** |
| **Recommendation** | **GO / CONDITIONAL / NO-GO** |

**1. Problem (one sentence)**  
[Process] currently [fails metric] at [baseline], causing [customer/employee/regulatory harm].

**2. In-scope slice (what we will actually ship)**  
[e.g. Grounded email draft in Service Cloud for 6 intents; agent must send.]  
**Out of scope:** [autonomous refunds / coverage decision / …]

**3. Why this tool (suitability)**  
| Step | Tool | Reason |
|---|---|---|
| [Interpret email] | GenAI + RAG | Unstructured |
| [Apply fee table] | Rules | Deterministic |
| [Update CRM] | API/RPA | Stable system of record |

**4. Data & legal readiness**  
- System of record: [ ]  Ground truth n= [ ]  DPIA/legal: [green/amber]  
- RAG ACL: [yes/no]  Training on customer data: [no]

**5. Human involvement**  
- Mode: [HITL on send]  Reviewer: [role]  Evidence shown: [citations/crops]  
- Stop button / fallback: [manual queue]

**6. Economics (12-month run-rate, illustrative)**  

| | Year 1 |
|---|---|
| Benefit (capacity + CX) | $[A] |
| Cost (build amort. + inference + retrieval + HITL + infra + change) | $[B] |
| Net | $[A−B] |
| Cost per completed case today vs TO-BE | $[x] → $[y] |
| Sensitivity | If agentic tokens ×5, net = $[ ] |

**7. KPIs (pilot success = all must hold)**  
- Business: [cycle time, CSAT, STP]  
- Quality: [groundedness / field F1 / hallucination]  
- Risk: [zero P1 leaks; fairness watch]  
- **Kill:** hallucination >[ ]% or unit cost >$[ ] or CSAT −0.2

**8. Top risks and controls**  
1. [Hallucination] → grounding + HITL + audit sample  
2. [Data leak] → DLP, tenant isolation, retention  
3. [Rubber-stamp HITL] → evidence UI + quality KPI  

**9. 90-day plan**  
Wk1–2 discovery & golden set · Wk3–6 thin slice · Wk7–8 HITL UAT · Wk9–12 limited production + eval gate

**10. Ask**  
- $[amount]  - [IT / Security / Legal] named FTE  - Decision: **approve pilot / defer / stop**

**Appendix (not on the slide):** AS-IS/TO-BE, FR-HITL/FR-FB extracts, metric definitions, vendor vs build, EU AI Act / NIST screening.

---

## 11. Operating cadence for a BA manager

| Cadence | What the BA team does |
|---|---|
| Intake (weekly) | New ideas scored on the 8 gates; many **no-go** |
| Discovery (2–3 wks) | AS-IS, data sample, legal, thin-slice FRD |
| PoC (4–8 wks) | Golden set, HITL prototype, **TCO at scale** model |
| Go-live | Eval gate, circuit breakers, owner of knowledge |
| Quarterly | Kill/scale; refresh gold set; fairness and cost review |

**Portfolio rule:** fund few **vertical** workflow cases with owners. Treat horizontal copilots as productivity tools with lighter governance—but still groundedness and data rules.

---

## 12. Source list (URLs)

### Strategy, ROI, scaling
- McKinsey — *The State of AI in 2025*: https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai  
- McKinsey QuantumBlack — *Seizing the agentic AI advantage* (June 2025 PDF): https://www.mckinsey.com/~/media/mckinsey/business%20functions/quantumblack/our%20insights/seizing%20the%20agentic%20ai%20advantage/seizing-the-agentic-ai-advantage-june-2025.pdf  
- Gartner — 30% of GenAI projects abandoned after PoC by end-2025 (29 Jul 2024): https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025  
- Gartner — Lack of AI-ready data (26 Feb 2025): https://www.gartner.com/en/newsroom/press-releases/2025-02-26-lack-of-ai-ready-data-puts-ai-projects-at-risk  
- Gartner — AI-ready data article: https://www.gartner.com/en/articles/ai-ready-data  
- Gartner — Scaling AI: https://www.gartner.com/en/articles/scaling-ai  
- Gartner — AI Use Case Insights (value vs complexity): https://www.gartner.com/en/products/ai-use-case-insights  
- Gartner — Inference costs per agentic workflow (17 Aug 2026): https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028  
- Google Cloud — Evaluate and define your generative AI business use case: https://cloud.google.com/docs/ai-ml/generative-ai/evaluate-define-generative-ai-use-case  
- Google Cloud — AI Adoption Framework (PDF): https://services.google.com/fh/files/misc/ai_adoption_framework_whitepaper.pdf  
- Google Cloud — ROI of AI / agents study (4 Sep 2025): https://www.googlecloudpresscorner.com/2025-09-04-Google-Cloud-Study-Reveals-52-of-Executives-Say-Their-Organizations-Have-Deployed-AI-Agents,-Unlocking-a-New-Wave-of-Business-Value,1  

### Risk, HITL, requirements
- IBM — Risk should determine your AI architecture: https://www.ibm.com/think/insights/risk-should-determine-your-ai-architecture  
- IBM — watsonx.governance: https://www.ibm.com/products/watsonx-governance  
- IBM — What is AI governance?: https://www.ibm.com/think/topics/ai-governance  
- Microsoft Responsible AI Standard v2 (PDF): https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf  
- Microsoft RAI Impact Assessment Guide: https://aka.ms/RAI/ImpactAssessment/Guide  
- Microsoft Azure Responsible AI: https://azure.microsoft.com/en-us/solutions/ai/responsible-ai-with-azure  
- EU AI Act Article 14 (Human oversight; applicable 2 Aug 2026): https://artificialintelligenceact.eu/article/14/  
- NIST AI RMF 1.0: https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf  

### BA profession
- IIBA — Business Analysis for Artificial Intelligence (BA4AI): https://www.iiba.org/iiba-the-corner/business-analysis-for-artificial-intelligence/  
- IIBA — Are you an AI-ready business analyst?: https://www.iiba.org/business-analysis-blogs/are-you-an-ai-ready-business-analyst/  
- IIBA — The evolving role of BA in the age of enterprise agentic AI (preview PDF): https://www.iiba.org/globalassets/business-analysis-resources/iiba-global-research/files/the-evolving-role-of-business-analysis-in-the-age-of-enterprise-agentic-ai-preview-edition.pdf  

### Cost, metrics, rules vs GenAI
- EY — Agentic AI enterprise token cost: https://www.ey.com/en_us/insights/ai/agentic-ai-token-costs  
- Computerworld summary of Gartner tokenomics: https://www.computerworld.com/article/4210786/ai-inference-is-getting-cheaper-but-your-agents-are-getting-more-expensive.html  
- Google Cloud Document AI — Evaluate performance: https://docs.cloud.google.com/document-ai/docs/evaluate  
- Stanford HAI AI Index 2025: https://hai.stanford.edu/ai-index/2025-ai-index-report  
- Kommunicate — Hallucinations in customer support (groundedness metrics): https://www.kommunicate.io/blog/hallucinations-in-customer-support-prevention/  
- LogicDrop — Rules vs LLMs for document automation (2025): https://logicdrop.com/insights/2025-12-08-rules-vs-llm-document-automation/  
- FP&A Trends — Why deterministic calc should not be left to LLMs: https://fpa-trends.com/article/agentic-ai-projects-fail-2027-how-fpa-succeeds  

---

*End of playbook. Replace illustrative numbers with local baselines before a live steering committee.*
