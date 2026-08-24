# AI BA Interview Q&A (Model Answers)

**Study notes for AI-enabled Business Analyst interviews (2026).**  
**Practice cases only:** ShopEase, NovaBank, MediCare+, ShieldSure. Never claim employment there.

**How to use:** First-person answers a junior AI BA can actually say. Memorize the **spine**. Each item has **Follow-up** and **Trap**.

**Positioning:** You are an **AI-fluent BA** — problem, process, requirements, evaluation, HITL. You are **not** a Prompt Engineer, ML engineer, or “agent architect.” One year analyst: SQL, Power BI, Excel, basic Python, Bloomberg/financial data. Target ₹4–5 LPA junior BA seats, including AI/automation workstreams.

**Numbers:** **Sourced** if a URL is given. **Illustrative** otherwise.

---

## Teaching companies

| Company | AI examples you can name |
|---|---|
| **ShopEase** | Returns status; requirements assistant; do **not** auto-refund from a chatbot |
| **NovaBank** | Policy Q&A; dispute email classify → draft → human; never silent card-block agent |
| **MediCare+** | Benefits FAQ with citations; no clinical advice; psychiatry SMS suppress is a **rule**, not an LLM |
| **ShieldSure** | FNOL intake draft; coverage answers only from retrieved wording |

---

## Table of contents

**Roadmap six (must be complete)**

1. [How would you identify whether a business problem requires AI?](#q1-how-would-you-identify-whether-a-business-problem-requires-ai)
2. [Explain RAG to a business stakeholder](#q2-explain-rag-to-a-business-stakeholder)
3. [LLM vs AI agent](#q3-what-is-the-difference-between-an-llm-and-an-ai-agent)
4. [How would you evaluate an AI chatbot?](#q4-how-would-you-evaluate-an-ai-chatbot)
5. [How would you write requirements for an AI application?](#q5-how-would-you-write-requirements-for-an-ai-application)
6. [What happens when GenAI gives an incorrect answer?](#q6-what-happens-when-genai-gives-an-incorrect-answer)

**Twelve more (2026-style)**

7. [Kill a bad use case](#q7-how-would-you-kill-a-bad-ai-use-case)
8. [HITL design](#q8-how-do-you-design-human-in-the-loop)
9. [Tokens and cost](#q9-why-should-a-ba-care-about-tokens-and-cost)
10. [Prompt as a requirement](#q10-is-a-prompt-a-requirement)
11. [Golden set as UAT](#q11-how-do-you-use-a-golden-set-in-uat)
12. [RPA vs GenAI](#q12-rpa-vs-genai--how-do-you-choose)
13. [Hallucination in a client deck](#q13-genai-put-a-wrong-number-in-a-client-deck)
14. [Permissions in RAG](#q14-how-do-you-handle-permissions-in-rag)
15. [When NOT to use agents](#q15-when-would-you-not-use-an-ai-agent)
16. [Vague VP: “build a chatbot” — first two weeks](#q16-a-vp-says-build-a-chatbot--what-do-you-do-in-the-first-two-weeks)
17. [RAG vs fine-tune vs bigger prompt](#q17-rag-vs-fine-tuning-vs-a-bigger-prompt)
18. [Sponsor wants 100% automation](#q18-the-sponsor-wants-the-bot-to-decide-without-humans)

**Close**

- [90-second positioning script](#90-second-positioning-script)
- [Weak vs strong (AI BA)](#weak-vs-strong-ai-ba)

---

## Weak vs strong (AI BA)

| Weak | Strong |
|---|---|
| “We should use GPT because everyone is” | Gate: problem → data → feasibility → ROI → risk → suitability → HITL → KPI |
| Explains softmax | Explains who is hurt when the model is wrong |
| “RAG stops hallucination” | RAG reduces *ungrounded* answers; wrong chunk → confidently wrong |
| Agent demo with write tools | Workflow first; agent only if step order cannot be known |
| Prompt Engineer title as identity | Prompts versioned as specs beside FR and eval |
| Fake NovaBank production RAG | ShopEase **practice** assistant; golden set of 10 |

---

## Q1. How would you identify whether a business problem requires AI?

**Spine:** Problem → data → feasibility → ROI → risk → AI suitability → human involvement → KPI.

**Answer.**  
I would not start with a model. I run a kill-chain.

**Problem.** Named process, owner, baseline metric, harm if we do nothing. ShopEase: prepaid return-to-refund is nine days (*illustrative practice*); 18% of tickets are status. “We need GenAI” is not a problem.

**Data.** Is there representative, lawful, accessible data — and a way to know if the answer was right? Status questions need order events from the system of record. If we only have PDFs with no owners, I stop.

**Feasibility.** Can we integrate into the workflow without replacing twelve systems? A draft in the agent desktop is feasible. A new “AI returns platform” is not a first slice.

**ROI.** Value at **production volume**, including review time and run cost, not a cheap PoC. If a rule (Size, prepaid, under ₹2,000) removes most wait, I do not fund an LLM to compute that rule.

**Risk.** What happens when the model is wrong? Wrong status is recoverable. Wrong auto-refund or invented coverage at ShieldSure is not. Residual risk needs controls.

**AI suitability.** Match the pain: deterministic rules/RPA for structured steps; classification/summarization for messy language; RAG for “answer from *our* docs”; agents only if we need a tool loop. Fashionable GenAI on a dropdown is a fail.

**Human involvement.** Draft vs decide. ShopEase status answer can be assisted. Refund execution stays HITL or straight rules — not a chatty model.

**KPI.** Time-to-refund, ticket deflection, hallucination incidents, escalation rate, cost per resolved question — plus kill criteria.

If any early gate hard-fails, I kill or reshape. I would still use SQL/Power BI for the baseline even when the answer is “no AI.”

**Follow-up.**  
*Give a yes and a no.* Yes: ShopEase requirements assistant that extracts a transcript and RAG-answers the signed policy, with `[QUESTION]` and HITL. No: NovaBank agent that silently blocks cards from an email. No: MediCare+ bot that gives clinical advice from forum-like training data.

**Trap.**  
“If the problem is complex, we use AI.” Complexity is not a criterion. Data, risk, and a metric are.

---

## Q2. Explain RAG to a business stakeholder

**Answer.**  
RAG means we do not ask the model to remember our policy. We **retrieve** the relevant ShopEase or ShieldSure pages at question time, **attach** them to the question, then **generate** an answer from those pages. I describe it as: a junior analyst who must put the clause on the desk before writing. Without RAG, the model answers like a fluent intern who never opened our binder. With RAG, we can demand citations — “policy v3.2, innerwear.” RAG does not make the system honest by magic: if we retrieve the wrong clause, the answer can be fluently wrong. So I also specify filters (product, year, ACL) and a refuse path: `[QUESTION]` if nothing relevant is found.

**Follow-up.**  
*Why not paste the whole handbook?* Cost, latency, and models skip the middle of long context. RAG is fetch-the-three-pages, not pile-every-binder.

**Trap.**  
“RAG is a vector database.” That is one component. The business story is retrieve → constrain → generate → cite.

---

## Q3. What is the difference between an LLM and an AI agent?

**Answer.**  
An LLM is the **text engine**: it predicts the next token. It does not, by itself, look up an order or file a ticket. A **chatbot** is a product that uses an LLM (and maybe RAG) to talk, usually one turn at a time. An **AI agent** is a **loop**: it pursues a goal, chooses tools, observes results, and continues until it is done, blocked, or stopped. The LLM is the engine; the agent is a driver who can also press buttons. ShopEase: LLM classifies “where is my order?”; chatbot answers from retrieved FAQ plus order-status **tool**; agent would be “resolve this return” — create RMA, call logistics, draft a reply. I do not start NovaBank with an agent that can block a card. I start with Q&A and drafts, then a **fixed workflow** (program chooses the steps), and only consider an agent if the step order cannot be known and tools are tightly scoped with a human on writes.

**Follow-up.**  
*Is a four-step LangChain graph an agent?* If the **program** always does classify → retrieve → draft → HITL, I call that a workflow. If the **model** chooses which tool and how often, that is agent-like, and I write stop conditions, tool allowlists, and audit.

**Trap.**  
“Agent means it has a nice chat UI” or “LLM and agent are the same.”

---

## Q4. How would you evaluate an AI chatbot?

**Answer.**  
I would not ship on a demo vibe. I split **quality**, **operations**, and **business outcome**, and I freeze a golden set.

| Lens | What I measure | ShopEase / NovaBank example |
|---|---|---|
| **Accuracy** | Correct vs a labeled expected answer or tool result | Order status matches OMS, not a guessed ETA |
| **Relevance** | Answers the question asked | Does not dump the whole returns policy on “where is my pickup” |
| **Hallucination** | Claims not in retrieved text / tools | Invented 24-hour refund SLA = hard fail |
| **Response time** | p50/p95 latency | CX will abandon if the bot is slower than searching the FAQ |
| **Cost** | Tokens and cost per resolved conversation | 10k emails/day × fat prompts is a budget, not a rounding error |
| **User satisfaction** | CSAT / thumbs, **sampled** with quality review | High thumbs can still mean polite wrong answers |
| **Task completion** | Did the user finish the job without a workaround | Status resolved in-bot vs user still called |
| **Escalation rate** | % to human, and **whether those were the right ones** | Too low = hidden failures; too high = unused bot |

I also split **retrieval quality** vs **generation quality** for RAG. A pretty wrong paragraph from the wrong PDF is a retrieval fail. I want a go-live gate, and I re-run the golden set when prompts, models, or docs change. Containment rate alone is a vanity metric.

**Follow-up.**  
*Who labels?* BA + SME. Finance labels SLA questions; CX labels status. I do not let the vendor grade their own demo.

**Trap.**  
“We look at CSAT and if it’s above 4 we launch.” CSAT misses invented SLAs.

---

## Q5. How would you write requirements for an AI application?

**Answer.**  
Same discipline as any product, plus AI-specific contracts.

**Business requirements.** Outcome and constraints. ShopEase: first-cut requirements pack in under a day of BA time; zero invented SLAs in published drafts; BA remains author of record.

**Functional requirements.** What the system does: paste transcript → JSON extract; ask against corpus → cited answer or `[QUESTION]`; Accept/Reject; show prompt_id.

**AI-specific.** Grounding source (transcript vs retrieved chunks); temperature intent; JSON schema; no web browse; corpus isolation; tool allowlist if any; behavior on conflict (surface both, do not pick a winner).

**Evaluation criteria.** Golden set with hard fails; fidelity rubric for extraction; latency/cost budgets; go-live score.

**Guardrails.** No invented SLAs; no PII in logs; citations required; ACL filters; jailbreak/prompt-injection tests on uploaded PDFs.

**Human fallback.** HITL checklist; SME can challenge; escalation to a human BA/CX; monitoring of refuse rate and incident tickets.

I write these as testable AC, not “the AI should be helpful.” I also write **out of scope**: unsupervised Jira writes, clinical advice, trade recommendations on the financial dashboard project.

**Follow-up.**  
*How is this different from a normal FRD?* The FRD must specify **probabilistic** behavior: abstain rules, eval, and what “wrong” costs. Deterministic refund caps stay as rules, not as LLM math.

**Trap.**  
A user story that only says “As a user I want ChatGPT in the portal.”

---

## Q6. What happens when GenAI gives an incorrect answer?

**Spine:** validation → confidence/evaluation → guardrails → human escalation → monitoring.

**Answer.**  
I assume it **will** be wrong sometimes. The product is the **response**, not the model’s confidence.

**Validation.** Prefer tool or retrieved clause over prose. ShopEase status: OMS is source of truth. ShieldSure coverage: retrieved wording. Financial dashboard: metric JSON only — if the number is not in JSON, the draft is invalid.

**Confidence / evaluation.** Model “confidence” is not a KPI I trust alone. I use groundedness checks (numbers must appear in sources), golden-set regression, and reviewer flags. If retrieval score is below the UAT threshold, we **do not** answer.

**Guardrails.** Output filters (no buy/sell language; no 24h SLA unless in corpus); schema validation; max tools; temperature low on policy.

**Human escalation.** HITL on high impact; one-click “this is wrong” that opens a ticket with the prompt, sources, and output. The human sees **evidence**, not a blind Approve.

**Monitoring.** Incident rate, sampled audits, zero-edit Accept rate (automation bias), cost, latency. After a Sev-1 invented number, we freeze prompt/model, rerun golden set, RCA whether retrieval, prompt, or process failed.

ShopEase Finance rejected a 24-hour SLA in the workshop; if the bot later states 24 hours, that is a **process incident**, not a curiosity.

**Follow-up.**  
*Customer already saw it.* Correct in the channel, log the utterance id, fix corpus or prompt, tell Compliance if it was a commitment. Do not silently edit history and hope.

**Trap.**  
“We would retrain the model” as the first move, or “we add please don’t hallucinate to the prompt” as the only move.

---

## Q7. How would you kill a bad AI use case?

**Answer.**  
I kill on **gates**, not on taste. Example: NovaBank sponsor wants an agent that reads complaint emails and **blocks the card automatically**. Problem is real (fraud delay), but **risk** fails: wrong block harms customers; email is an injection surface; audit needs a named officer. Data may be messy forwards. ROI looks good only if we ignore compensation and ops load. Suitability: a **rule** on confirmed fraud codes plus a human for ambiguous mail is enough. I write a one-page no-go: residual risk, cheaper alternative, and a thinner slice (classify + draft + HITL) if they still want language help.

ShopEase “chatbot instead of fixing seller wait” also dies: the nine-day problem is process, not FAQ.

**Follow-up.**  
*Sponsor insists.* I ask for a risk owner’s signature and a kill metric. I do not privately build the unsafe slice to be helpful.

**Trap.**  
“I would never say no to AI ideas.” That is not a BA.

---

## Q8. How do you design human-in-the-loop?

**Answer.**  
HITL is a **named person**, a **named step**, **evidence on screen**, an **SLA**, and a **quality metric**. It is not a checkbox. ShopEase insight draft: analyst sees the metric JSON, then Accept / Edit / Reject; copies to clients only after Accept. ShieldSure coverage: handler sees clause text, not only a green tick. I measure zero-edit Accept rate — if it is very high, we have automation bias, not oversight. Reviewers need time in their job description; if we only measure throughput, they will rubber-stamp. High-risk writes (refund, card block, clinical instruction) are human-or-rule, not “the model decided.”

**Follow-up.**  
*HITL vs HOTL?* In the loop = required before the action. On the loop = sample after. I use in-the-loop for commitments; on-the-loop sampling for low-risk drafts once quality is proven.

**Trap.**  
“A human can always override” with no UI, no evidence, no clock.

---

## Q9. Why should a BA care about tokens and cost?

**Answer.**  
Tokens are how we **pay**, how we hit **context limits**, and a driver of **latency**. Rough sourced rule of thumb from OpenAI’s help text: about 1,000 tokens ≈ 750 English words — it varies by language and tokenizer; I would not use OpenAI counts for another vendor. If ShopEase pastes a 40-page policy into every ticket, we multiply cost and still miss the middle. I put in requirements: max chunks, truncation, cost per interaction and per month, logging of prompt vs completion tokens. I compare **cost per completed outcome**, not demo invoices. Agent loops can use many times the tokens of a single chatbot turn — so I do not “just make it an agent” without a TCO line.

**Follow-up.**  
*Vendor says tokens will get cheaper.* Unit price can fall while **tokens per workflow** rise. I still model volume.

**Trap.**  
“That’s an engineering problem.” Finance will ask the BA why the copilot costs more than the FTE it replaced.

---

## Q10. Is a prompt a requirement?

**Answer.**  
The **intent** of the prompt is a requirement; the **string** is a versioned artifact like copy or a rule table. I specify: role, allowed sources, refuse behavior, output schema, temperature intent, and what must never appear (invented SLAs, PII, buy/sell). Engineers may tune wording, but they cannot drop `[QUESTION]` to raise CSAT. I store `prompt_id` with outputs so eval can regress. “Be helpful” is not a requirement. “If the 24-hour SLA is not in chunks, do not state an hour figure” is.

**Follow-up.**  
*Who owns prompt changes?* Change control like AC. Golden set must pass before production swap.

**Trap.**  
Either “prompts don’t belong in BA work” or “I am a Prompt Engineer because I wrote a system prompt.”

---

## Q11. How do you use a golden set in UAT?

**Answer.**  
A golden set is UAT for probabilistic systems: frozen questions, expected answers or refuse patterns, frozen corpus, versioned prompts. My ShopEase assistant has ten questions including a **hard fail** if the model invents a 24-hour refund SLA. We run it before go-live and on every prompt/model/doc change. Pass is not “sounds nice.” Pass is 0 hard fails and a threshold on the rest. Humans still UAT the workflow (HITL, logs, ACL). The golden set does not replace seller UAT of auto-approve — that is deterministic and should be rules-tested.

**Follow-up.**  
*How many items?* Enough to cover refuse, cite, conflict, and PII. Ten is a demo floor; a production policy bot needs more, owned by SMEs.

**Trap.**  
Five happy-path questions asked live in the interview as “our eval.”

---

## Q12. RPA vs GenAI — how do you choose?

**Answer.**  
RPA/rules: structured, stable, same click path, audit needs determinism — NovaBank “if checklist complete, move status.” GenAI: unstructured language, variation, drafts — classify a messy email, summarize a workshop. Hybrid is normal: RPA pulls the order; LLM drafts the sentence; human sends. ShopEase Size auto-approve is **not** an LLM decision; it is a rule. I kill GenAI when a `CASE` statement will do. I kill RPA when the input is free text with no stable screen.

**Follow-up.**  
*IDP / ML classification?* If we only need a reason-code from a form, classical ML or rules may beat a hosted LLM on cost and control. I say that without pretending I would train the model.

**Trap.**  
“RPA is old, so we replace all bots with agents.”

---

## Q13. GenAI put a wrong number in a client deck

**Answer.**  
I treat it as a **quality incident**, not a funny model story. On the financial intelligence **practice** project, the rule is: every figure in an AI paragraph must exist in the metric JSON; HITL before anything is client-ready. If a wrong P/E still got through, I: pull the deck, notify the RM, log as-of date and prompt_id, RCA (scraped a visual? model invented? stale extract?), add a golden-set case, and tighten the gate (block export without Accept). I would **not** claim this happened at a real bank. In a real role I would also tell Compliance if a client saw it.

**Follow-up.**  
*How do you prevent it?* Do not let the LLM compute returns. Grounding. HITL. No web browse for facts we own.

**Trap.**  
“I would ask ChatGPT to double-check itself.”

---

## Q14. How do you handle permissions in RAG?

**Answer.**  
Retrieval must respect **the same ACL as the document store**. Metadata filters are a requirement, not a nice-to-have. NovaBank: a branch clerk must not retrieve KYC packs they cannot open in the DMS. ShopEase vs NovaBank corpora stay in **separate collections** even in a laptop demo. I specify: user identity passed into retrieval; no “search all embeddings then filter the answer”; delete vectors when a doc is withdrawn; do not put two tenants in one unfiltered index. A correct answer shown to the wrong person is still a fail.

**Follow-up.**  
*What if the model memorizes?* Reduce sensitive text in prompts, no PII in traces, least-privilege tools. I do not claim I can prove a model forgot a secret.

**Trap.**  
“The chatbot login is enough; the index is just search.”

---

## Q15. When would you not use an AI agent?

**Answer.**  
When the path is known, when writes are high impact, when cost per loop is worse than a workflow, when audit needs a fixed procedure, or when tools cannot be allowlisted. NovaBank card block: **no** open-ended agent. MediCare+ clinical action: **no**. ShopEase refund execution: **rules + HITL**, not “agent, go fix returns.” I use an agent only if we truly cannot predefine the step order **and** we have stop conditions, budgets, and a human on irreversible tools. A chatbot plus workflow covers most BA-led 2026 slices.

**Follow-up.**  
*Vendor demoed a 20-tool agent.* I ask which tools write, what the max steps are, and the cost per successful case vs a four-step graph.

**Trap.**  
“Agents are the 2026 default so we should start there.”

---

## Q16. A VP says “build a chatbot.” What do you do in the first two weeks?

**Answer.**  
I do not open a model playground first.

**Week 1 — problem and AS-IS.** Which process, which users, which top intents, baseline (handle time, containment that is actually successful, CSAT). ShopEase: if 38% of mail is “where is my order?”, that is a status problem — maybe a tracking link plus a small Q&A, not a general chatbot. Stakeholder map. In/out: no refunds, no legal, no medical. Data: where does truth live (OMS, policy, FAQ). Risk workshop: wrong answer impact.

**Week 2 — slice and contract.** Rank intents by volume × risk. Propose a **thin slice** (one intent, RAG on a **named** corpus, HITL if needed). Write success KPIs and kill criteria. Sketch eval golden set (even 20 questions). Draft BR-level scope and NFRs (latency, ACL, logging). Options: rules/RPA vs FAQ search vs RAG chatbot vs “no bot, fix the email template.” Recommendation in writing. If data or owner is missing, I say **no-go** rather than a calendar of sprints.

I would mention I start applying this thinking on my portfolio (ShopEase assistant, financial insight pane) so they hear practice, not a fake VP job.

**Follow-up.**  
*VP wants a demo on Friday.* I demo **one intent** with a refuse on an out-of-scope question. I do not demo “ask anything.”

**Trap.**  
“I would gather chatbot requirements and pick GPT-4.” No process, no kill.

---

## Q17. RAG vs fine-tuning vs a bigger prompt?

**Answer.**  
**Bigger prompt / bigger window:** one document the user just uploaded; still quote, don’t invent. Bad as a knowledge base.  
**RAG:** policies that change, need citations, need ACL, many docs — ShopEase/ShieldSure default.  
**Fine-tune:** I would not recommend it as a junior BA’s first lever. It is for style or a stable task with lots of labeled examples; it does **not** replace up-to-date policy. If a vendor pushes fine-tune to “learn our 200-page circular,” I push RAG plus HITL instead.

**Follow-up.**  
*Embeddings vs fine-tune?* Embeddings are for retrieval. Fine-tune changes the model’s habits. Different problems.

**Trap.**  
“We’ll fine-tune so it never hallucinates.”

---

## Q18. The sponsor wants the bot to decide without humans

**Answer.**  
I map **harm**. If the action is reversible and low stakes (FAQ of store hours), automation can be high. If it commits money, credit, coverage, or health, I refuse 100% automation as the v1 design. I offer a **confidence/abstain** path: only auto-send when the answer is a tool result (order status) with a template; otherwise HITL. I show McKinsey-style point only if asked: high performers define when humans must validate — I would not fake a citation in the room unless I remember it. I ask who is the **accountable** human when the bot is wrong. If nobody signs, we do not fully automate.

ShopEase auto-approve Size under ₹2,000 is automation **by rule**, not by LLM. I keep that distinction sharp.

**Follow-up.**  
*They say competitors fully automated.* I ask for their incident rate, not their keynote.

**Trap.**  
“We’ll keep a human in phase 1 then remove them in phase 2” with no quality gate.

---

## 90-second positioning script

Say this almost verbatim, then stop. Do not add a certificate list.

> I have one year of analyst experience with SQL, Power BI, Excel, Python and financial-data exposure through Bloomberg. I’ve now specialized toward AI-enabled business analysis, where I can translate business problems into requirements, analyze processes, identify AI opportunities, design prompts and workflows, and use data to measure outcomes.  
>  
> On my portfolio I built two practice cases — not client work. One is a financial intelligence dashboard: public sample data, SQL and Python metrics, Power BI, and GenAI drafts that are not allowed to invent numbers and must pass a human before anything looks client-ready. The other is an AI requirements assistant: a ShopEase returns workshop goes to structured BR/FR/stories, then RAG over a small corpus with citations and a `[QUESTION]` refuse when an SLA was never agreed.  
>  
> I am looking for a Business Analyst seat — junior or associate, including AI or automation workstreams — where I can use that mix. I am not positioning as a Prompt Engineer. I care about evaluation, guardrails, and outcomes, not about demoing a chatbot.

**If they cut you off at 30 seconds**, use only paragraph one plus: “I have two portfolio projects that show dashboard-plus-guardrails and RAG-plus-HITL.”

**If they hear Bloomberg and assume trading:** “Bloomberg was a data tool in my analyst work. The GitHub project uses a Yahoo-style sample. It is not a production trading system.”

---

## Rapid-fire spines (print this)

| Question | Spine |
|---|---|
| Does this need AI? | Problem → data → feasibility → ROI → risk → suitability → HITL → KPI |
| RAG | Retrieve our pages → generate from those pages → cite or refuse |
| LLM vs agent | Engine vs product vs tool-loop |
| Eval chatbot | Accuracy, relevance, hallucination, latency, cost, CSAT, task completion, escalation quality |
| AI requirements | BR, FR, AI-specific, eval, guardrails, human fallback |
| Wrong answer | Validate → eval → guardrails → escalate → monitor |
| First two weeks | AS-IS + intents + risk → thin slice + golden set + written no-go option |

---

## Notes

- Complete model answers for the six roadmap AI BA questions.
- Twelve 2026 follow-ons: kill, HITL, tokens, prompt-as-spec, golden UAT, RPA vs GenAI, deck hallucination, RAG ACL, no-agents, VP chatbot, RAG vs fine-tune, no 100% automation.
- Positioning: AI-fluent BA, ₹4–5 LPA junior search, practice cases only.
