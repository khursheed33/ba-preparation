# Process Analysis for AI

## Definition

**Process analysis** maps how work actually runs, finds delay and rework, names the cause, and designs a To-Be path. For an AI BA the extra job is to label each step as **deterministic (rules / RPA)**, **probabilistic (ML / GenAI)**, or **human judgment** — then attach an expected business outcome.

Sequence you should be able to draw on a whiteboard:

**AS-IS → pain points → root cause → TO-BE → automation / AI opportunities → expected business outcome.**

This is not “find a place to put an LLM.” Software that automates a bad process makes the mess faster. Primers: [Process analysis](../04-User-Stories-Use-Cases-Process-Modeling/07-process-analysis.md), [As-Is / To-Be / gap / RCA](../04-User-Stories-Use-Cases-Process-Modeling/08-as-is-to-be-gap-root-cause.md).

## Why it matters

AI interviews fail when the candidate jumps from a pain story to “we’ll use GPT.” Interviewers want to see that you measured wait vs work, that you know which step is a checklist vs a judgment call, and that you can say *no* to GenAI when a rule or RPA step is enough.

If you cannot explain AS-IS wait time, you cannot write a To-Be SLA. If you cannot name the root cause, you will buy a chatbot that still waits four days on documents.

### Weak vs strong

| Weak | Strong |
|---|---|
| Map the SOP PDF as if it were truth | Map observed work; sample real cases |
| “The process is slow; we need AI” | Bottleneck step + volume + wait vs work |
| To-Be = more screens | To-Be = new handoffs, rules, data, and owners |
| Every step labelled “GenAI” | Rules / RPA vs GenAI vs human, per step |
| Outcome = “better experience” | Cycle time, first-time-complete, leakage, CSAT with a baseline |
| 5 Whys that blame a team | 5 Whys to a preventable process/data cause |

## Teaching companies

All figures are **illustrative**. Practice-case language only.

| Company | Sector | Process you will analyse |
|---|---|---|
| **ShopEase** | E-commerce | Support email, returns, “where is my order” |
| **NovaBank** | Retail bank | KYC pack review, document chase |
| **MediCare+** | Healthcare | Appointment reminders, benefits Q&A |
| **ShieldSure** | Insurance | FNOL, claims document pack, cashless |

## The process spine (BA meaning)

| Stage | Question | Output |
|---|---|---|
| **AS-IS** | What really happens, including waits and side channels? | Step table with actor, system, wait vs work |
| **Pain points** | Where do customers, staff, or risk hurt? | Named pains with volume or time |
| **Root cause** | Why does that pain exist? | 5 Whys / fishbone / Pareto — evidence |
| **TO-BE** | What is the designed path, including exceptions? | To-Be steps, owners, SLAs |
| **Automation / AI opportunities** | Which steps should be rules, RPA, ML, GenAI, or left human? | Overlay table (below) |
| **Expected business outcome** | How will we know it worked? | Baseline → target metric, owner, review date |

**Gap analysis** sits between AS-IS and TO-BE: people, process, tech, data, policy. Do not write the gap as “need AI.” Write “no complete-pack definition” or “WhatsApp is the real intake.”

## Tools (use them; do not collect them)

| Tool | When a BA uses it | ShopEase / others |
|---|---|---|
| **Flowchart** | Simple sequence, decisions, one happy path | Support: email in → tag → reply |
| **Swimlane** | Handoffs between roles | Buyer / seller / warehouse on returns |
| **BPMN** | Events, XOR vs AND, timers, messages | Timer: seller 48h; XOR: auto-approve vs dispute. [BPMN notes](../04-User-Stories-Use-Cases-Process-Modeling/10-bpmn-dfd-context-diagrams.md) |
| **Process mapping** | As-Is workshop: steps, systems, artefacts | Sit with a NovaBank KYC analyst for 5 live files |
| **Gap analysis** | People / process / tech / data / policy | ShieldSure: policy exists; WhatsApp is the intake |
| **Root-cause (5 Whys, fishbone)** | After the pain is quantified | 5 Whys on delayed refunds, not on “AI quality” |
| **Pareto** | Which few causes drive most volume | ShopEase: 30% of emails are “where is my order” |
| **SIPOC lite** | Bound the process before 40 boxes | FNOL → pay or reject |

Flowcharts vs BPMN: [Flowcharts and swimlanes](../04-User-Stories-Use-Cases-Process-Modeling/09-flowcharts-swimlanes-decision-trees.md). Lean wastes: [Lean / Six Sigma basics](../04-User-Stories-Use-Cases-Process-Modeling/12-lean-six-sigma-basics.md).

**Pareto (illustrative ShopEase support mix):** 30% order-status, 18% return window, 15% damaged, 12% refund status, rest long tail. First AI slice should attack the fat bar (order-status + policy FAQ), not “all email.”

**5 Whys (illustrative ShieldSure):** Time-to-first-decision is 9 days. Why? Document verify waits 4 days. Why? Pack is incomplete. Why? Customers send photos on WhatsApp. Why? Portal does not list required docs. Why? There is no complete-pack definition in the process. **Act on pack definition + intake**, not “slow adjusters.”

## AI overlay: deterministic vs probabilistic vs human

After To-Be is sketched, tag **each step**. This is the AI BA differentiator. Same idea as hybrid design in the [AI use-case playbook](08-ai-use-case-evaluation.md).

| Kind | Fit | Typical tech | Fail mode if you use GenAI anyway |
|---|---|---|---|
| **Deterministic** | Same input → same output; policy, checklist, calculation | Business rules, RPA, config, API | Model invents a window or a FOIR |
| **Probabilistic** | Unstructured language or images; “good enough” with eval | Classifier, extraction, RAG, draft LLM | You skip eval and HITL |
| **Human judgment** | Irreversible money, clinical, credit, coverage, edge cases | Queue, evidence, SLA, quality metric | Rubber-stamp UI; automation bias |

**Decision rule you can say aloud:** If a senior ops person can write an if/then that never needs “it depends on tone,” it is a **rule**. If the input is messy language or a PDF and the output is a *suggestion*, it is **probabilistic**. If someone can be harmed and the action cannot be undone cheaply, a **human** remains accountable.

Examples:

- ShopEase return *window* (7 vs 14 days by category) → **rule**, not a prompt.
- ShopEase inbound email *intent* → **LLM classify** (probabilistic) + enum.
- ShopEase *refund amount* → **OMS API** (deterministic), never generated.
- NovaBank PAN format / completeness checklist → **rule**.
- NovaBank “is this selfie a live person” → **ML** + human on low confidence.
- NovaBank “open this account / file STR” → **human**.
- ShieldSure network-hospital flag on admission date → **rule**.
- ShieldSure “what is this PDF” → **classifier**.
- ShieldSure “approve cashless” → **human** (or rules engine + human).

## Worked case: ShopEase support email

**Illustrative volumes:** 4,000 emails/week; average handle time 8 minutes; 30% “where is my order”; 15% damaged in transit. Aligns with the pattern in [LLM / RAG notes](05-llm-rag-agents-business-language.md) §10.

### AS-IS

```
Email inbox
    → Employee reads
    → Categorizes (tags in Zendesk)
    → Searches knowledge base / looks up order in OMS
    → Writes response
    → Closes / sends
```

| Step | Actor | Work / wait | System |
|---|---|---|---|
| 1 Arrive | Customer | — | Mail / Zendesk |
| 2 Read | Agent | 1–2 min work | Zendesk |
| 3 Categorize | Agent | 1 min; inconsistent tags | Zendesk |
| 4 Search KB + OMS | Agent | 3–4 min; 4 help sources | Help center, OMS |
| 5 Write | Agent | 2–3 min; tone drift; goodwill refunds | Zendesk |
| 6 Send & close | Agent | — | Mail |

### Pain points

- After-hours queue; first response measured in hours, not minutes.
- Same question, four different policy sentences (policy drift).
- Agents copy refund amounts from memory; leakage.
- 30% of volume is deterministic order-status — expensive humans doing lookup.

### Root cause (5 Whys on handle time)

1. Why 8 minutes? Agent searches and writes from scratch.
2. Why search? Policy is in four places; OMS is a separate tab.
3. Why four places? No owned article version on the ticket.
4. Why write from scratch? No grounded draft; macros are stale.
5. Why stale macros? No process owner for knowledge refresh.

**Root cause to act on:** Unstructured intake + ungrounded compose + no system-of-record lookup in the ticket — not “agents are slow.”

**Pareto:** Fix order-status (30%) with **OMS tool**, not with a general chatbot. Fix policy questions with **RAG on current articles**. Keep refunds as **rules + human**.

### TO-BE

```
Email
    → PII mask
    → LLM classification (JSON intent)
    → Branch: OMS tool and/or RAG retrieve
    → LLM draft (grounded)
    → Human approval in Zendesk
    → Send via existing mail (not the LLM)
    → Log for eval
```

Phase 1: **AI never sends.** Human sends. Phase 2 (only if metrics hold): auto-send for `order_status` when tracking is unambiguous and the email has no complaint language.

### Automation / AI overlay

| To-Be step | Kind | Why |
|---|---|---|
| PII mask / routing VIP | Deterministic | Regex, lists, rules |
| Classify intent | Probabilistic | Unstructured email; temperature 0; enum |
| OMS get_order | Deterministic | System of record |
| RAG retrieve policy | Probabilistic retrieve + **deterministic filter** (locale, policy version) | |
| Draft reply | Probabilistic | Language; no amounts except from OMS/policy table |
| Approve & send | Human | Customer commitment |
| Auto-send order-status (phase 2) | Deterministic gate on a probabilistic classify | Only if golden-set and complaint detector pass |

### Expected business outcome (*illustrative*)

| Metric | Baseline | Phase 1 target |
|---|---|---|
| Handle time | 8 min | Draft edit ~90s; AHT ~3–4 min on in-scope intents |
| Classification accuracy | n/a | ≥ 90% on golden set n=150 |
| Hallucinated amounts | Unknown | 0 on golden set |
| Draft accept or minor edit | n/a | ≥ 70% after 4 weeks |
| CSAT / leakage | Hold | Must not worsen |

If AHT falls but leakage rises, the case has failed. Outcome is **capacity + quality**, not “we launched GenAI.”

## NovaBank KYC (short worked)

**AS-IS:** Applicant uploads a pack (or emails scans) → KYC analyst reads → checks completeness against a mental checklist → chases missing pages → re-reads → decision. *Illustrative:* 45 min/file; 12% bounce for missing ID pages; 34% of digital apps stall in DOCUMENTS_PENDING > 48 hours.

**Pain:** Cycle time, drop-off, inconsistent completeness.

**Root cause:** Completeness is not a system checklist; images are unstructured; chase is email.

**TO-BE:** Upload → document-type classify → field extract → **rules** completeness (PAN present, matching name policy) → low-confidence or high-risk → analyst queue with evidence → decision in core.

| Step | Kind |
|---|---|
| File type allowed, page count | Deterministic |
| “Is this a PAN vs Aadhaar vs selfie” | Probabilistic |
| PAN checksum / mandatory field list | Deterministic |
| Liveness / match score | Probabilistic + threshold |
| Approve KYC / send to branch / file STR | Human (policy + risk) |

**Outcome (*illustrative*):** First-time-complete +10 pp; analyst minutes on STP-eligible salaried packs −50%; **no** unsupervised auto-approve for high-risk bands. Constraint: RBI / video-KYC conditions are not a prompt.

## ShieldSure claims (short worked)

**AS-IS:** FNOL by call or email → register → customer WhatsApps bills and photos → document team waits (4 days *illustrative*) → adjuster assesses → decide / pay. Average time to first decision 9 days. Side channel never hits the case file.

**Pain:** Verification bottleneck; incomplete packs; leakage if adjuster works from a ZIP in email.

**Root cause:** No complete-pack definition; unstructured intake; queue design — same pattern as [ShieldSure in process analysis](../04-User-Stories-Use-Cases-Process-Modeling/07-process-analysis.md).

**TO-BE:** FNOL in app → required-doc checklist → classify each upload → extract fields into FNOL → complete-pack gate → adjuster sees pack + citations → human decision. Cashless eligibility = **network table on admission date** (rule), not an LLM.

| Step | Kind |
|---|---|
| Required docs by claim type | Deterministic |
| “This PDF is a discharge summary vs bill” | Probabilistic |
| Sum insured remaining, network hospital | Deterministic (policy admin) |
| Draft deficiency letter | Probabilistic + HITL |
| Adjudicate / pay | Human + policy engine |

**Outcome (*illustrative*):** Verification wait 4 days → 1 business day on first-time-complete packs; % complete pack at first pass as the leading indicator. Do not promise “LLM adjudicates claims.”

## Real-world examples

1. **ShopEase:** Pareto shows 30% order-status. Tool call to OMS is the opportunity. GenAI draft is secondary. Auto-refund in the chatbot is a no-go without payment controls.
2. **NovaBank:** Digital KYC epic stalls on missing pages. Gap is checklist + chase, not a brand-new core. Extract + rules first; video KYC is a separate feasibility (legal lens).
3. **MediCare+:** No-show 18–22% (*illustrative*). Fishbone: wrong phone number, SMS fail, no 24h confirm, no late-cancel fee. A “predictive AI for the hospital” slide does not fix the phone field. Reminder rules + data quality beat a model until the process is clean.
4. **ShieldSure:** Motor FNOL photos on WhatsApp. To-Be portal with required-doc list. Classifier is useful *after* the pack exists.

## Scenario / Use case: leadership wants “AI for operations”

**Context.** ShopEase COO sees a vendor demo: “AI handles support email end to end.” They want auto-send by festival. Current process is the AS-IS above. No golden set. Refunds are already leaking from goodwill macros.

**Stakeholders.** COO, CX PO, support lead, knowledge owner, payments, legal, BA, engineering, agents who will be measured on items/hour.

**What breaks.** Auto-send without classification quality, OMS grounding, or HITL. The model invents a 30-day window. A chargeback-threat email is tagged `order_status`. Agents are scored on throughput and rubber-stamp drafts. Leakage and regulator-facing promises hit CX. The AS-IS 8-minute compose problem is replaced by a 9-day complaint problem.

**What the BA should do.**

1. Map AS-IS with wait/work and a 50-email sample (intents, not opinions).
2. Pareto the intents; 5 Whys on handle time and on one leakage incident.
3. Draft To-Be **with HITL**; tag each step deterministic / probabilistic / human.
4. Write outcome metrics (AHT, hallucination on amounts, leakage, CSAT) before vendor choice.
5. Recommend Phase 1: classify + RAG + draft + approve. Refuse auto-refund. Park auto-send until golden-set gates pass.
6. Put knowledge-owner and kill switch in the process, not in a slide.

## Interview Q&A

**Q1. Walk me through how you analyse a process.**  
**A:** I map AS-IS as it runs, not the SOP. I mark pain with volumes and wait vs work. I push to root cause with 5 Whys or Pareto, then design To-Be, then I only then mark automation or AI opportunities, then I name the business outcome. On a ShopEase support practice case the AS-IS was email → read → tag → search KB → write → close. The fat pain was 8-minute handle time and policy drift. Root cause was ungrounded compose plus OMS in another tab. To-Be was classify → retrieve → draft → human approve. Outcome was AHT and zero invented refund amounts — not “launch a bot.”  
**Follow-up:** What if they already bought a vendor? — I still baseline AS-IS and outcomes; otherwise we automate the wrong step.

**Q2. As-Is vs To-Be?**  
**A:** As-Is is observed work including waits and WhatsApp side channels. To-Be is the designed path with owners and exceptions. ShopEase As-Is waited 2.1 days on the seller for Size; To-Be skips seller only when the Size rule matches. I do not draw To-Be as “add a chatbot box” on the same broken flow.  
**Follow-up:** How do you validate As-Is? — Sample cases and timestamps, not a workshop vote.

**Q3. How do you find the bottleneck?**  
**A:** I look where the queue grows: wait time × volume, not who looks busy. ShieldSure practice case: first decision 9 days; four of those days sat in document verify. Adjusters were idle then burst. The bottleneck was incomplete packs, not “slow assessors.”  
**Follow-up:** Tool? — Step table with wait on the arrows; Pareto of missing-doc reasons.

**Q4. 5 Whys vs Pareto vs fishbone?**  
**A:** Pareto tells me *which* volume to attack first — ShopEase 30% order-status. 5 Whys drills one problem to an actionable cause — no RMA id linking parcel to refund. Fishbone is for many contributing causes — MediCare+ no-shows (phone, SMS, policy, distance). I do not 5-Why a person.  
**Follow-up:** When do you stop 5 Whys? — When a process or data change would prevent recurrence.

**Q5. Gap analysis — what dimensions?**  
**A:** People, process, tech, data, policy. NovaBank digital KYC: policy (is video KYC allowed?) is a gap before any app story. ShopEase returns: data gap is free-text reasons; process gap is no RMA. “Need GPT” is not a dimension.  
**Follow-up:** Example people gap? — ShieldSure verification team has no SLA and works in batches.

**Q6. When is GenAI the wrong automation?**  
**A:** When the step is deterministic. ShopEase innerwear 7-day window, NovaBank FOIR cap, ShieldSure network-hospital on admission date — those are rules. I use RPA or a rules engine. GenAI on those steps invents policy. I use GenAI for unstructured classify, extract, retrieve, draft — with HITL where the output is a customer or regulatory commitment.  
**Follow-up:** RPA vs GenAI? — RPA clicks stable screens; GenAI reads messy language. Different jobs.

**Q7. How would you improve this support-email process with AI?**  
**A:** I would not start with auto-send. Classify at temperature 0 into an enum, fetch order via OMS for status intents, RAG the current returns article, draft a reply that cannot invent amounts, human approve, then measure. That is the ShopEase practice flow: email → LLM classification → RAG retrieval → draft → human approval → customer.  
**Follow-up:** Why classify first? — Cheap routing: OMS vs RAG vs specialist; keeps the model from drafting a legal-threat email.

**Q8. What is the expected business outcome you would put in the brief?**  
**A:** A baseline and a target the process owner signs. ShopEase: AHT 8 min to ~3–4 min on in-scope intents; classification ≥90% on a 150-mail golden set; hallucinated amounts 0; CSAT and leakage must not worsen. I do not accept “AI adoption %” as the outcome.  
**Follow-up:** Soft savings? — I ask who reuses the minutes (peak capacity vs headcount). Hours that nobody redirects are not a case.

**Q9. BPMN vs flowchart — do you need both?**  
**A:** Flowchart is enough for a linear BA interview sketch. I switch to BPMN when I need XOR vs AND, a timer (seller 48h), or a message across pools. I can narrate ShopEase returns with a timer event on seller dispute without drawing every symbol perfectly. I will not pretend I am a full-time process architect.  
**Follow-up:** XOR vs AND? — XOR = one path (payment fail vs success). AND = parallel (notify seller AND create RMA).

**Q10. Give an example where AI sits in the process but a human stays accountable.**  
**A:** ShieldSure: classifier labels the upload; RAG drafts a deficiency letter; the adjuster still decides cashless. NovaBank: extract PAN fields; the KYC officer still approves. ShopEase Phase 1: the agent’s `approval_id` is what sends the mail. HITL is a process step with evidence and an SLA, not a checkbox.  
**Follow-up:** What if reviewers only get items/hour as a KPI? — Then they rubber-stamp. I want edit rate, override rate, and quality sampling in the To-Be.

## Notes

- Spine: AS-IS → pain → root cause → TO-BE → automation/AI overlay → outcome.
- Overlay: deterministic / probabilistic / human — every step, not a slogan at the end.
- Cross-links: [Process analysis](../04-User-Stories-Use-Cases-Process-Modeling/07-process-analysis.md), [As-Is To-Be](../04-User-Stories-Use-Cases-Process-Modeling/08-as-is-to-be-gap-root-cause.md), [BPMN](../04-User-Stories-Use-Cases-Process-Modeling/10-bpmn-dfd-context-diagrams.md), [Requirements](02-ba-requirements-fundamentals.md), [Agile for AI](04-agile-for-ai-delivery.md).
- Requirements still apply: HITL, no invented amounts, and eval metrics are FRs/NFRs — [requirements notes](02-ba-requirements-fundamentals.md).
