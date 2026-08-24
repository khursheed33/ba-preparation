# BA Requirements Fundamentals for AI Interviews

## Definition

A **requirement** is a testable condition the solution must satisfy so the business gets the intended value. It is not a wish, not a screen, and not “make it like Amazon.”

For an AI Business Analyst interview, requirements still come first. Models, prompts, and RAG are solution patterns. If you cannot split **business / functional / non-functional**, name **BRD vs FRD vs PRD**, write **stories and Given/When/Then**, and track **rules, assumptions, constraints, and dependencies**, you will not survive a BA round — AI or not.

Deeper primers: [What are requirements](../02-Requirements-Engineering/01-what-are-requirements.md), [Requirement types](../02-Requirements-Engineering/03-requirement-types.md), [BRD](../03-BA-Documentation/01-brd.md), [FRD](../03-BA-Documentation/02-frd.md), [User stories](../04-User-Stories-Use-Cases-Process-Modeling/01-user-stories.md).

## Why it matters

Interviewers do not hire you to recite BABOK. They hire you to turn a vague stakeholder sentence into a baseline the business can approve and the team can build. On AI work the cost of a vague requirement is higher: the model will invent the missing policy.

The core question is:

> A stakeholder gives you a vague requirement. What do you do?

Answer spine (say it, then prove it with a practice case):

**Discovery → clarification → current-state analysis → requirements → validation → documentation → acceptance criteria.**

Do not skip to a chatbot. Do not skip to a 40-page BRD before you know the current wait time.

### Weak vs strong

| Weak | Strong |
|---|---|
| “Make returns like Amazon” as the requirement | Outcome, in/out scope, BR/FR/NFR IDs, rules, AC |
| One list mixing goals, screens, and “use GPT” | Layered: business → functional → NFR → transition |
| BRD copied into FRD with “the system shall” glued on | BRD = why/outcome; FRD = testable behaviour |
| AC: “user can return” | Given/When/Then plus exception and rule ID |
| Assumption left in a meeting chat | Named ASM with owner and date to confirm |
| “I would document everything” | Named artifact, named signer, named metric |

## Teaching companies

All figures below are **illustrative practice-case data**. Never claim employment at these firms.

| Company | Sector | Typical requirements work |
|---|---|---|
| **ShopEase** | E-commerce | Returns, checkout, support email, catalog |
| **NovaBank** | Retail bank | KYC, transfers, disputes, policy Q&A |
| **MediCare+** | Healthcare provider | Appointments, reminders, benefits lookup |
| **ShieldSure** | Insurance | FNOL, claims intake, cashless eligibility |

## Business vs functional vs non-functional

| Type | Answers | Who typically owns | ShopEase seed |
|---|---|---|---|
| **Business (BR)** | Why? What outcome? | Sponsor / PO | Cut return-to-refund cycle from 9 days to ≤ 4 days |
| **Stakeholder / user** | What does a role need? | Named class | Sellers see return reason before pickup closes |
| **Functional (FR)** | What must the system *do*? | BA + PO | Create RMA, auto-approve Size under ₹2,000, notify seller |
| **Non-functional (NFR)** | How well? | BA + architect + ops | Return submit p95 ≤ 2s; refund SMS within 60s of QC |
| **Transition** | How do we cut over? | Ops + BA | Migrate open RMAs; train 200 sellers |
| **Technical** | Real platform constraint | Architecture | Use logistics API v3; no new courier master |

**FR vs NFR.** FR is *what*. NFR is *how well* (performance, security, availability, usability, compliance). “Secure and fast” is not an NFR. “Session idle 15 minutes; p95 ≤ 2s at festival peak” is.

**Business vs FR.** “Buyers get refunds faster” is business. “System sets status AUTO_APPROVED and initiates refund to original instrument when rule BRULE-RET-SIZE fires” is functional.

NovaBank: BR = retail customers complete KYC without a branch visit. FR = system stores PAN image, liveness result, and decision. NFR = PII encrypted at rest; audit export for regulator.

MediCare+: BR = specialist no-show ≤ 12%. FR = hold slot 10 minutes until OTP. NFR = slot grid p95 ≤ 1.5s at 9 a.m.

ShieldSure: BR = first decision TAT. FR = complete-pack check before assign. NFR = FNOL submit 99.5% during catastrophe peak.

Full type table: [Requirement types](../02-Requirements-Engineering/03-requirement-types.md).

## BRD vs FRD vs PRD

| | **BRD** | **FRD** | **PRD** |
|---|---|---|---|
| Altitude | Why, outcome, scope, stakeholders | System behaviour, rules, validations, errors | Product intent for a feature or release |
| Typical owner | BA + sponsor | BA | PM / PO (BA often co-authors) |
| Audience | Steering, SMEs, vendors (scope) | Dev, QA, architects | Product, design, engineering |
| Contains | Problem, objectives, in/out, high-level BR, risks | FR IDs, UI notes, messages, traces to BR | Problem, personas, stories, success metrics, some FR |
| Does not contain | Every validation message | Strategy slides | Silent design-as-requirement (“use React”) |

A **BRD** is the funding / alignment baseline: problem, measurable objectives, scope fence, high-level requirements. See [BRD](../03-BA-Documentation/01-brd.md).

An **FRD** is the behaviour contract: actors, preconditions, FR statements, invoked rules, validations, error catalogue. See [FRD](../03-BA-Documentation/02-frd.md).

A **PRD** is the product-org cousin. In many SaaS teams the PRD *replaces* a heavy BRD+FRD pair. In banks and insurers you may still have a BRD for steering and stories/FR catalog for build. In interviews: say you write **the content the org needs**, not the template name.

Agile shops may not produce a Word FRD. They still need FR IDs, rules, and errors — often Confluence + stories. The name changes; the discipline does not.

**Trace:** BR-RET-01 (faster refunds) → FR-RET-12 (auto-approve Size) → story SE-104 → UAT-R3. If FR-RET-12 is missing, the BR is a slogan.

## User stories

Format: **As a** [role], **I want** [capability], **so that** [value].

A story is a reminder to have a conversation, not a mini-FRD. Detail lives in **acceptance criteria**, **business rules**, and examples. One actor, one job, one outcome. “As a user I want AI returns” is an epic disguised as a story.

| Weak story | Why it fails | Strong rewrite |
|---|---|---|
| As a user I want returns. | No actor, no job | As a ShopEase prepaid buyer, I want to request a Size return from Order Details so that I am not stuck in the seller queue. |
| As a buyer I want GenAI. | Solution, not need | As a ShopEase support agent, I want a draft reply grounded in the current returns policy so that I do not search four help articles. |
| Build the RMA API. | Task | As a warehouse operator, I want an RMA barcode on the inbound parcel so that refunds are not a Friday finance batch. |

Hierarchy: epic → feature → story → task. Stories stay **vertical** (demoable). Tasks are horizontal (API, UI, test data). See [Epic / feature / task](../04-User-Stories-Use-Cases-Process-Modeling/02-epic-feature-task-hierarchy.md).

## Acceptance criteria (Given / When / Then)

**AC** are conditions that must be true for the PO to accept the story. They describe behaviour, not implementation. If a tester cannot fail the story using AC, the AC are not testable.

```
Given a prepaid ShopEase order line with reason Size, category returnable,
      amount < ₹2,000, delivered within 14 days
When the buyer submits the return from Order Details
Then the system creates an RMA, sets status AUTO_APPROVED,
      notifies the seller, and initiates refund to the original instrument.
```

Always add an exception:

```
Given the same order but QC_FAIL or reason = Used
When the buyer submits
Then the system does not auto-approve; it routes to seller 48h dispute.
```

Do not paste 40 test steps into AC. Intent in AC; scripts in UAT. Team **Definition of Ready / Done**: [AC, DoR, DoD](../04-User-Stories-Use-Cases-Process-Modeling/03-acceptance-criteria-dor-dod.md). For AI slices, eval targets belong in AC (see [Agile for AI delivery](04-agile-for-ai-delivery.md)).

## Business rules

A **business rule** is true whether or not software exists. A **requirement** says how the solution enforces it.

| | Rule | Requirement |
|---|---|---|
| Exists without software? | Yes | No |
| Owner | Policy owner | Product / BA for the solution |
| ShopEase | Innerwear not returnable after 7 days from delivery | System rejects RMA with RET-WINDOW-EXPIRED |

Types: **constraint**, **inference**, **computation**, **action enabler**. Give each an ID, source, owner, exception, and related FR. Do not hide policy in a greyed-out button. See [Business rules](../02-Requirements-Engineering/04-business-rules.md).

AI note: if the rule is deterministic (window, FOIR cap, network hospital), put it in a **rules engine or config**, not in a prompt. The LLM drafts language; it does not own ShopEase category policy.

## Assumptions, constraints, dependencies

Taught together with scope in [Scope, constraints, assumptions, risks](../01-BA-Role-Business-Fundamentals/08-scope-constraints-assumptions-risks.md).

| Term | Question | Practice example |
|---|---|---|
| **Assumption (ASM)** | What are we treating as true, unconfirmed? | ASM-01: 90% of delivered ShopEase orders have a scannable tracking event |
| **Constraint (CON)** | What must we respect? | CON-01: Must use logistics API v3; no new courier this release |
| **Dependency (DEP)** | What are we waiting on? | DEP-01: Seller master `return_override` flag from seller-platform team by 15 Sep |
| **Risk** | What might go wrong? | Sellers dispute auto-approve; fraud GMV exceeds 1.2% |

Assumptions are debts. Convert them to facts or they become production incidents. Constraints are not optional. Dependencies need an owner and a date — “waiting on legal” is not a plan.

## The vague-requirement spine

Use this every time a stakeholder says “like Amazon / like ChatGPT / make it smart.”

| Step | What you actually do | What you refuse |
|---|---|---|
| **1. Discovery** | Who is hurt, volumes, systems, named owner, baseline metric | Starting a PoC because a VP saw a demo |
| **2. Clarification** | What “like Amazon” means: window, pickup, refund speed, auto-approve, chatbot — pick attributes | Treating the slogan as scope |
| **3. Current-state analysis** | As-Is steps, wait vs work, sample of real cases | Mapping the SOP PDF as truth |
| **4. Requirements** | Split BR / FR / NFR / rules; in and out of scope | One “AI returns” epic with no IDs |
| **5. Validation** | Walk scenarios with CX, sellers, warehouse, finance, legal | BA privately deciding policy |
| **6. Documentation** | BRD or lean brief + FR catalog / stories + rule register | Chat notes as the baseline |
| **7. Acceptance criteria** | GWT happy + exception; NFR measure; UAT trace | “Looks good in the demo” |

Lifecycle of a requirement after this: approve → implement → test → change → retire. See [Requirement lifecycle](../02-Requirements-Engineering/02-requirement-lifecycle.md). Elicitation toolbox: [Elicitation techniques](../02-Requirements-Engineering/06-elicitation-techniques.md).

## Worked example: ShopEase “make returns like Amazon”

**Illustrative.** Practice case only.

### Vague input

ShopEase CX VP: “Make returns like Amazon. Buyers hate waiting. Maybe a chatbot.”

### 1. Discovery

- Baseline (*illustrative*): return-to-refund **9 days**; **22%** of return-related contacts hit support; seller wait on Size requests **2.1 days**; fraud **0.9%** of return GMV (cap **1.2%**).
- Systems: OMS, seller portal, warehouse WMS, payments, Zendesk.
- Owner: Head of CX for outcome; Category Policy for windows; Finance for leakage.

### 2. Clarification

Workshop: “like Amazon” unpacks to six attributes. VP ranks: (1) no call to start a return, (2) prepaid Size auto-decision, (3) pickup, (4) refund speed, (5) status SMS, (6) chatbot. Chatbot is **out of scope** for this increment — it does not move the 2.1-day seller wait.

### 3. Current-state analysis

As-Is: buyer emails support → agent creates ticket → seller emailed → 2.1-day wait → warehouse sometimes gets a parcel with no case id → finance Friday batch refund.

Root issue is **no structured RMA + Size sitting in seller queue**, not “we lack GenAI.”

### 4. Requirements (selected)

| ID | Type | Statement |
|---|---|---|
| BR-RET-01 | Business | Reduce average return-to-refund from 9 days to ≤ 4 days within 2 quarters, fraud GMV ≤ 1.2%. |
| BR-RET-02 | Business | Deflect return-related support contacts by 30%. |
| ST-RET-01 | Stakeholder | Buyers initiate eligible returns without calling support. |
| ST-RET-02 | Stakeholder | Sellers see reason and evidence before reverse pickup closes. |
| FR-RET-10 | Functional | Logged-in buyer submits return from Order Details; system creates RMA and blocks a second RMA on the same line. |
| FR-RET-12 | Functional | If reason = Size AND prepaid AND line amount < ₹2,000 AND within window AND category returnable, status = AUTO_APPROVED and refund to original instrument is initiated. |
| FR-RET-13 | Functional | Otherwise seller has 48 hours to accept or dispute; then support override. |
| NFR-RET-P01 | NFR | Return submit p95 ≤ 2 seconds. |
| NFR-RET-N01 | NFR | Seller notify within 15 minutes of RMA create. |
| NFR-RET-S01 | NFR | Only the order’s buyer account can create the RMA. |
| TR-RET-01 | Transition | Migrate open RMAs; no unknown status. |
| TECH-RET-01 | Technical | Reverse pickup via logistics API v3 only. |

**Rules**

| ID | Type | Statement | Owner |
|---|---|---|---|
| BRULE-RET-SIZE | Action enabler | Prepaid Size, < ₹2,000, window OK, returnable category → auto-approve. | CX + Category Policy |
| BRULE-RET-007 | Constraint | Innerwear not returnable after 7 calendar days except DAMAGED_ON_DELIVERY. | Category Policy |

**ASM / CON / DEP**

- ASM-01: 90% of delivered orders have a scannable tracking event (confirm with logistics).
- CON-01: No new courier master this release.
- DEP-01: Payments refund API idempotency key from payments team.

**Out of scope:** guest returns, international, replacement-only, Amazon-style “no questions asked” on Used, chatbot auto-send.

### 5. Validation

Walk four scenarios with CX, a seller council, warehouse QC, finance, legal: auto-approve Size; QC_FAIL; innerwear day 8; seller dispute. PO signs auto-approve with seller notice and a **kill switch**.

### 6–7. Documentation and AC

Stories (not one mega story):

1. As a prepaid buyer, I want to request a Size return from Order Details so that I am not in the seller queue.
2. As a seller, I want notice of auto-approved Size RMAs so that I can flag fraud.
3. As a warehouse operator, I want an RMA barcode so scan-in matches the case.

**Story 1 AC**

```
Given prepaid, reason Size, amount ₹1,499, delivered day 6, category APPAREL
When the buyer submits
Then RMA created, AUTO_APPROVED, seller notified, refund initiated to original instrument.

Given amount ₹2,500 or reason Used
When the buyer submits
Then not AUTO_APPROVED; seller 48h clock starts.
```

AI may appear **later** as a support-email draft (see [Process analysis for AI](03-process-analysis-for-ai.md)). It is not the first requirement. The first requirement is the Size rule.

## Mini BRD / FRD excerpt (one page)

**Document:** BRD-RET-001 Easy Returns — *illustrative practice excerpt*  
**Version:** 1.0 baseline  
**Author:** BA (practice case)  
**Approvers:** Head of CX, Head of Category Policy, Finance controller, Logistics ops

**Problem.** Return-to-refund average 9 days. Buyers call support (22% of return-related contacts). Sellers cannot see return reason before reverse pickup closes. Fraud 0.9% of return GMV; easier flow must not exceed 1.2%.

**Objectives**

| ID | Metric | Target |
|---|---|---|
| OBJ-01 | Avg return-to-refund | ≤ 4 days, 2 quarters post go-live |
| OBJ-02 | Return-related contacts | −30% |
| OBJ-03 | Fraudulent return GMV | ≤ 1.2% |

**In-scope:** logged-in app + mobile web; reason codes; Size auto-approve < ₹2,000; seller notice; reverse pickup via API v3; refund to original instrument.  
**Out-of-scope:** guest returns, international, chatbot, replacement-only, new couriers.

**High-level BR:** BR-RET-01, BR-RET-02, ST-RET-01, ST-RET-02 (as above).  
**Assumptions / constraints / dependencies:** ASM-01, CON-01, DEP-01.  
**Success review:** CX ops dashboard 30/60/90 days.

---

**Document:** FRD-RET-12 Auto-approve Size — excerpt  
**Traces to:** BRD-RET-001, BR-RET-01

| ID | Statement |
|---|---|
| FR-RET-12 | System sets AUTO_APPROVED and initiates original-instrument refund when BRULE-RET-SIZE is true. |
| FR-RET-12a | System writes `rule_id`, `amount`, `reason`, `actor=SYSTEM` to the RMA audit log. |
| FR-RET-12b | Kill switch `auto_approve_size_enabled` (config) disables FR-RET-12 without a code release. |
| FR-RET-13 | If BRULE-RET-SIZE is false, seller 48h dispute clock starts. |

**Validations:** amount < 2000.00; reason enum includes Size; payment_type = PREPAID; days_since_delivery ≤ category window.  
**Errors:** RET-WINDOW-EXPIRED, RET-NOT-PREPAID, RET-AMOUNT-CAP, RET-CATEGORY-BLOCKED.  
**NFR pointer:** NFR-RET-P01, NFR-RET-N01.

This excerpt is the altitude difference: BRD states the 4-day outcome; FRD states when AUTO_APPROVED fires and how to kill it.

## Real-world examples

1. **NovaBank:** Stakeholder says “simplify KYC.” Clarification: fewer fields vs fewer branch visits. BR = complete KYC without branch for salaried retail. FR = PAN + selfie upload and completeness checklist. NFR = PII encryption and 7-year audit. Constraint: RBI video-KYC conditions. Assumption: customers have a usable camera. Do not write “AI KYC” as the BR.
2. **MediCare+:** “Online booking like other hospitals.” Current-state: Excel at reception, 22% no-show. BR = no-show ≤ 12%. FR = 10-minute slot hold + OTP. NFR = 9 a.m. performance. Transition = migrate T+14 Excel bookings. Chatbot for “what is my copay?” is a different epic.
3. **ShieldSure:** “Make FNOL digital.” Pain is a 4-day document-verification wait and WhatsApp side channel, not the claims theme colour. BR = time-to-complete-pack. FR = required-doc checklist + upload. NFR = FNOL p95. GenAI document classification is an opportunity *after* the pack definition exists.

## Scenario / Use case: ShopEase VP wants a returns chatbot this quarter

**Context.** Same VP who said “like Amazon” now wants a GenAI chatbot that “handles returns like Amazon’s.” Engineering has a vendor demo. Festival peak is in 10 weeks. No RMA exists. Size still waits 2.1 days on sellers.

**Stakeholders.** CX VP, PO, sellers, support, warehouse, finance, legal, payments, BA, architecture.

**What breaks.** If you take the demo as the requirement, the team ships a chatbot on the old ticket process. Buyers still wait 9 days. The model invents a 30-day window. Sellers never see reasons. Finance leakage rises. UAT has no AC except “the bot sounds helpful.”

**What the BA should do.** Run the spine. Discovery shows the bottleneck is seller wait on Size, not typing time. Clarify chatbot vs auto-approve vs status SMS. Current-state sample of 50 returns. Write BR/FR/NFR for Easy Returns; park chatbot as a later support-draft slice with HITL. Validate with seller council and finance. Document out-of-scope. AC for Size auto-approve and the kill switch. Recommend: **rules first, language model later.**

## Interview Q&A

Speak in **I**. Say **practice case**. Never “when I was BA at ShopEase.”

**Q1. A stakeholder gives you a vague requirement. What do you do?**  
**A:** I do not start coding or prompting. I run discovery, then clarification, then current-state analysis, then I write requirements, validate them with named owners, document the baseline, and finish with acceptance criteria. On a ShopEase practice case the input was “make returns like Amazon.” Discovery showed a 9-day refund and a 2.1-day seller wait. Clarification split Amazon into window, pickup, auto-approve, and chatbot. Current-state showed no RMA. I wrote BR-RET-01 for a 4-day refund, FR-RET-12 for Size auto-approve under ₹2,000, parked the chatbot, and put Given/When/Then on the Size story plus a kill switch.  
**Follow-up:** What if they insist on the chatbot this sprint? — I show the bottleneck metric, offer a HITL draft as a later slice, and record chatbot as out of scope in the decision log.

**Q2. Business vs functional vs non-functional?**  
**A:** Business is the outcome: ShopEase return-to-refund ≤ 4 days. Functional is what the system does: AUTO_APPROVED when BRULE-RET-SIZE is true. Non-functional is how well: submit p95 ≤ 2 seconds, seller notify within 15 minutes. I refuse one sentence that mixes all three.  
**Follow-up:** Give an NFR that is not performance. — NovaBank: PAN encrypted at rest; session idle 5 minutes on fund transfer.

**Q3. BRD vs FRD vs PRD?**  
**A:** BRD is why and what value — ShopEase Easy Returns objectives and scope fence. FRD is testable system behaviour — when AUTO_APPROVED fires and the error codes. PRD is the product-org cousin a PM might own for a release. In Agile I still write the same content as a lean brief plus stories; I do not worship the Word template.  
**Follow-up:** Which did you write in Scrum? — Stories, AC, a thin rules catalog, and a one-page BR for steering.

**Q4. What is a good requirement?**  
**A:** Clear, testable, owned, in scope. “Make returns easy” is not. “Prepaid Size under ₹2,000 goes AUTO_APPROVED and refunds to the original instrument” is. I can fail a test against it.  
**Follow-up:** Who signs it? — Named PO or policy owner, not “the steering committee” as a blob.

**Q5. How do you write user stories and AC?**  
**A:** As a prepaid buyer, I want to request a Size return from Order Details so that I skip the seller queue. AC in Given/When/Then: happy path auto-approve; exception Used or amount over the cap goes to 48h dispute. I do not write “as a user I want AI.”  
**Follow-up:** Story vs task? — “Create RMA table” is a task under the story, not a backlog story.

**Q6. Business rule vs requirement?**  
**A:** The 7-day innerwear window is a ShopEase policy rule even if the app dies. The requirement is that the system rejects the RMA with RET-WINDOW-EXPIRED. Owner is Category Policy, not the developer who greyed a button.  
**Follow-up:** Where do you put rules that apply to many stories? — A rule register with IDs; stories cite BRULE-RET-007.

**Q7. Assumptions, constraints, dependencies — difference?**  
**A:** Assumption: I treat 90% tracking scan coverage as true until logistics confirms. Constraint: I must use logistics API v3. Dependency: seller-platform must ship the override flag by a date. If ASM-01 is wrong, warehouse scan-in fails and refunds slip.  
**Follow-up:** What do you do with an assumption? — Owner, confirm-by date, convert to fact or change the design.

**Q8. How do you handle conflicting requirements?**  
**A:** I surface the conflict, options, and impact; a named owner decides. ShopEase practice case: CX wanted auto-approve; sellers wanted to confirm every return. Options: all seller-confirm, all auto, or Size under ₹2,000 with notice and kill switch. PO chose the third. I documented precedence so the SOP was not left fighting the rule.  
**Follow-up:** What if nobody will decide? — I do not silently pick. I escalate with a decision log and a date.

**Q9. How do you elicit if stakeholders have no time?**  
**A:** I do not wait for a two-hour workshop. I use a 20-minute process walk, sample 50 real ShopEase returns or NovaBank files, and async decision logs. Observation plus data beats another slogan in a meeting.  
**Follow-up:** Which techniques? — Interview, observation, document review, workshops, data — see elicitation notes. I pick by access, not by textbook completeness.

**Q10. Traceability?**  
**A:** I keep BR → FR → story → test → UAT. ShopEase BR-RET-01 traces to FR-RET-12 to SE-104 to UAT-R3. A production defect is then a failed requirement, not a “random bug.”  
**Follow-up:** Agile — is an RTM dead? — The matrix can be a spreadsheet or Jira links. The links are not optional.

**Q11. How do AI projects change requirements work?**  
**A:** They do not replace the spine. They add: which steps are rules vs GenAI vs human; eval metrics in AC; HITL as a functional requirement, not a slide. On ShopEase I would not write “the bot handles returns.” I would write FR: draft only; no send without agent_approval_id; no refund amount unless from OMS.  
**Follow-up:** Where must you *not* use an LLM? — Deterministic policy: FOIR cap, innerwear window, network-hospital flag.

**Q12. Give me a requirement you wrote.**  
**A:** On the ShopEase Easy Returns practice case: FR-RET-12 — when prepaid Size, line amount under ₹2,000, within window, category returnable, the system sets AUTO_APPROVED, notifies the seller, and initiates refund to the original instrument. AC in Given/When/Then; kill switch FR-RET-12b; exception for QC_FAIL. I will not fake a job there.  
**Follow-up:** What was out of scope? — Chatbot, guest returns, international, replacement-only.

## Notes

- Spine to memorise: Discovery → clarification → current-state → requirements → validation → documentation → AC.
- Practice case language only. ShopEase / NovaBank / MediCare+ / ShieldSure are teaching companies.
- Cross-links: [BA role](../01-BA-Role-Business-Fundamentals/01-what-is-business-analysis.md), [Requirements engineering](../02-Requirements-Engineering/01-what-are-requirements.md), [Documentation](../03-BA-Documentation/01-brd.md), [Stories and AC](../04-User-Stories-Use-Cases-Process-Modeling/01-user-stories.md), [Agile](../05-Agile-Scrum-Software-Delivery/03-scrum-and-kanban.md).
- Next in this pack: [Process analysis for AI](03-process-analysis-for-ai.md), [Agile for AI delivery](04-agile-for-ai-delivery.md).
- If the interviewer asks for Amazon-level features you did not baseline, that is a scope answer, not a prompt-engineering answer.
