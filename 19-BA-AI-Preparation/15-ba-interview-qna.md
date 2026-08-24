# BA Interview Q&A (Model Answers)

**Study notes for a junior / associate BA interview.**  
**Practice cases only:** ShopEase, NovaBank, MediCare+, ShieldSure are teaching companies. Never say you were employed there.

**How to use:** Speak in first person. Memorize the **spine**, not a paragraph. After each answer, they often ask a follow-up — prepare that too. The **trap** is what a weak candidate sounds like; do not use it.

**Your profile in the room:** 1 year analyst (SQL, Power BI, Excel, basic Python, Bloomberg/financial data), currently job-searching, targeting ~₹4–5 LPA. You are a **Business Analyst who can use AI**, not a Prompt Engineer. If they only want classic BA, these answers still work — leave GenAI in the pocket unless they ask.

---

## Teaching companies (quick recall)

| Company | Problem you practiced | Useful artifacts |
|---|---|---|
| **ShopEase** | Prepaid returns too slow; seller wait; Size auto-approve | BRD, stories, AC, out-of-scope chatbot |
| **NovaBank** | Personal loan files stall on documents; gold loans out of scope | Rules, completeness, SMS, hybrid delivery |
| **MediCare+** | Appointment reminders; specialty suppress (e.g. psychiatry) | NFR, missed requirement, UAT |
| **ShieldSure** | FNOL / policy wording | Citations, do not invent coverage |

---

## Table of contents

**Roadmap ten**

1. [What is requirement elicitation?](#q1-what-is-requirement-elicitation)
2. [BRD vs FRD?](#q2-brd-vs-frd)
3. [Functional vs non-functional?](#q3-functional-vs-non-functional)
4. [What is a user story?](#q4-what-is-a-user-story)
5. [How do you write acceptance criteria?](#q5-how-do-you-write-acceptance-criteria)
6. [How do you handle conflicting stakeholders?](#q6-how-do-you-handle-conflicting-stakeholders)
7. [What do you do when requirements keep changing?](#q7-what-do-you-do-when-requirements-keep-changing)
8. [How do you identify business requirements?](#q8-how-do-you-identify-business-requirements)
9. [How do you perform gap analysis?](#q9-how-do-you-perform-gap-analysis)
10. [What is UAT?](#q10-what-is-uat)

**Ten more high-frequency**

11. [Walk me through how you work as a BA](#q11-walk-me-through-how-you-work-as-a-ba)
12. [How do you prioritize requirements?](#q12-how-do-you-prioritize-requirements)
13. [How do you validate requirements?](#q13-how-do-you-validate-requirements)
14. [What is a business rule vs a requirement?](#q14-what-is-a-business-rule-vs-a-requirement)
15. [How do you manage scope creep?](#q15-how-do-you-manage-scope-creep)
16. [What is traceability / RTM?](#q16-what-is-traceability--rtm)
17. [How do you facilitate a workshop?](#q17-how-do-you-facilitate-a-workshop)
18. [How do you work with developers and QA?](#q18-how-do-you-work-with-developers-and-qa)
19. [Tell me about a missed requirement](#q19-tell-me-about-a-missed-requirement)
20. [Agile vs waterfall — where does the BA sit?](#q20-agile-vs-waterfall--where-does-the-ba-sit)

---

## Weak vs strong (all BA answers)

| Weak | Strong |
|---|---|
| Template names only (“I write BRD, FRD, FSD”) | Problem → users → evidence → in/out → AC → validate |
| “I would escalate” as the whole story | Clarify, options, recommendation, owner, document |
| Fake employment at ShopEase | “In my ShopEase **practice case**…” |
| Perfect process, no conflict | Name the fight (CX vs sellers; credit vs digital) |
| AI as the hero | Process and rules first; AI only if they ask |

---

## Q1. What is requirement elicitation?

**Answer.**  
Requirement elicitation is how I draw out needs, constraints, and unspoken rules from people and from evidence — not how I type a template. I use workshops, interviews, observation, artifact review, and data. On the ShopEase Easy Returns practice case I did not start from “build returns.” I sat with CX, seller-ops, warehouse, and finance. CX talked tickets; warehouse talked QC; finance talked fraud GMV. Elicitation was getting those into the same room and writing what was **decided** versus still **open** — for example branded apparel between ₹2,000 and ₹5,000 was not decided, so I logged it as an open question instead of inventing a rule.

**Follow-up.**  
*Which technique when?* Interview when one SME owns a rule (NovaBank credit completeness). Workshop when trade-offs cross teams (ShopEase auto-approve). Data when people argue baseline (return-to-refund days). Observation when the SOP and the floor disagree.

**Trap.**  
“Elicitation is gathering requirements from stakeholders by conducting meetings.” No example, no open questions, no conflict.

---

## Q2. BRD vs FRD?

**Answer.**  
A BRD says **why** we are spending money and **what success looks like** for the business: problem, outcomes, in/out scope, high-level needs, assumptions, KPIs. An FRD says **what the system must do** so delivery can build and test: functions, rules, data, exceptions. In ShopEase practice, the BRD said we are cutting return-to-refund time and holding fraud ≤ 1.2% GMV; chatbot was out of scope. The FRD said auto-approve when reason is Size, prepaid, amount under ₹2,000, not innerwear, not Damaged; refund to original instrument; SMS at requested, picked, refunded. I would not put every validation message in the BRD, and I would not hide the business KPI only in Jira tickets.

**Follow-up.**  
*Does Agile still need this?* Often not a 40-page book, but the **content** still exists: a lean brief plus stories plus a rule table. NovaBank 10-day demo: I would not fake a giant BRD; I would baseline rules and five stories.

**Trap.**  
“BRD is for business, FRD is for functional, SRD is for software” with no example of what goes in which.

---

## Q3. Functional vs non-functional?

**Answer.**  
Functional is **behavior**: what the system does for a user or a process. Non-functional is **how well** it must do it: performance, security, audit, availability, usability — qualities we still must test. ShopEase FR: seller sees the reason code before reverse pickup closes. ShopEase NFR: warehouse asked for no second QC inspection on auto-approved Size — that is an operational quality of the flow. NovaBank FR: show a document checklist on the application. NovaBank NFR: bureau API timeout and no PAN in application logs. MediCare+ FR: send an appointment reminder. MediCare+ NFR: psychiatry specialty suppressed from SMS — that is privacy/safety, not a screen widget.

**Follow-up.**  
*Where do you write NFRs?* I put testable NFRs next to the story or in a quality section, not a vague “system should be fast.” “Inbox loads in under 3 seconds for 50 open cases” is an NFR I can test.

**Trap.**  
“Functional is BRD, non-functional is FRD.” Wrong split. Both documents can contain both types.

---

## Q4. What is a user story?

**Answer.**  
A user story is a small, user-centered reminder: **as a** role, **I want** a capability, **so that** there is value. It is not the full spec — acceptance criteria and rules carry the detail. ShopEase: “As a buyer, I want SMS when my return is requested, picked, and refunded so that I do not call support for status.” The so-that is ticket deflection, not “so that I receive SMS.” I split work so one story is not “the whole returns module.”

**Follow-up.**  
*Epic vs story vs task?* Epic = Easy Returns auto-approve increment. Story = SMS milestones. Task = copy legal SMS text. I do not pretend story points are hours.

**Trap.**  
“As a user I want a dashboard so that I can view the dashboard.” No role, no outcome.

---

## Q5. How do you write acceptance criteria?

**Answer.**  
I write behavior the PO and QA can check, usually Given / When / Then, plus at least one exception. ShopEase auto-approve: Given a prepaid Size return under ₹2,000 that is not innerwear, When the buyer submits, Then seller approval is skipped and the RMA moves to pickup eligible. Exception: Given reason is Damaged, When they submit, Then photos are required and auto-approve does not run. I put the rule ID in the AC so we do not hide policy in Slack. I do not paste 40 test steps into AC — QA expands those.

**Follow-up.**  
*DoR / DoD?* Ready: actor, AC, dependency named (Payments API v3). Done: AC tested, audit if we auto-approved, demoable. UAT still belongs to the business.

**Trap.**  
“AC is the developer’s checklist: button color, API name.” That is implementation, not acceptance.

---

## Q6. How do you handle conflicting stakeholders?

**Answer.**  
I do not pick a side in the room to be liked. I name the **risk each person is protecting**, give **options**, recommend, and get a **decision owner** to sign. NovaBank practice: credit wanted more documents to protect NPA risk; digital wanted fewer fields to protect drop-off. I clarified the stall rate on incomplete files, proposed progressive disclosure — PAN and salary slip mandatory, extra docs optional — and asked credit head plus PO to sign the mandatory list. ShopEase: CX wanted speed; seller-ops wanted protection from used-item returns. Auto-approve Size under ₹2,000 was the compromise; Damaged stayed on photos. I write the decision and the rejected options so the fight does not restart every sprint.

**Follow-up.**  
*What if they still disagree?* I escalate the **decision**, not the emotion, with impact: “If we mandate six extra docs, drop-off stays X; if we skip salary slip, credit residual risk is Y.” I do not privately promise both sides opposite things.

**Trap.**  
“I escalate to my manager immediately” or “I go with the most senior title.” No analysis.

---

## Q7. What do you do when requirements keep changing?

**Answer.**  
I treat change as normal, but I **name the change**, **impact**, and **whether it serves the original outcome**. MediCare+ practice: mid-sprint, ops wanted WhatsApp instead of SMS. I clarified: is this channel only, or do psychiatry suppress rules still apply? Options: CR this sprint and slip, or park WhatsApp to the next increment. I recommended keep SMS+app for the reminder KPI, park WhatsApp, and write a change request even if we reject it. ShopEase: “while you are in the code, add pickup-slot redesign” — that did not serve the refund-time objective, so I put it on the out-of-scope list. Silent change is how UAT fails.

**Follow-up.**  
*Stakeholder is angry you said no.* I show the baseline objective and the cost of the slip. I offer a date for the new item. I do not call them difficult in the interview — I call the **scope** difficult.

**Trap.**  
“I freeze all requirements” or “I accept every change because Agile.” Both are unprofessional.

---

## Q8. How do you identify business requirements?

**Answer.**  
Business requirements are outcomes and constraints of the **enterprise**, not screens. I start from the problem and the KPI, then ask what must be true for that KPI. ShopEase BR: reduce return-to-refund time; keep fraud GMV ≤ 1.2%. Those are not “add a button.” I find them by asking why we are funding this, who pays if we fail, and what policy already exists (innerwear non-returnable v3.2). Data helps: if 18% of tickets are status, a business need may be visibility, not a new warehouse. I keep BRs stable; FRs may slice across sprints.

**Follow-up.**  
*How is that different from a stakeholder want?* Priya wanting a chatbot is a want. The BR is faster refunds and fewer tickets. Chatbot was out of scope because it did not win the increment.

**Trap.**  
Listing every feature the VP mentioned as a business requirement.

---

## Q9. How do you perform gap analysis?

**Answer.**  
Gap analysis is AS-IS versus TO-BE versus what we must build or change — process, data, rules, systems, skills. ShopEase: AS-IS seller approval sat in the path (~2.1 days in the practice numbers). TO-BE: skip that wait for a narrow Size rule. The gap was not “we lack AI”; it was a process wait plus missing SMS events. NovaBank: AS-IS files stall ~34% on documents (*illustrative practice*). TO-BE: completeness checklist before underwriting. The gap was rules and UX, not a new core banking product. I write gaps as testable items, not “improve experience.”

**Follow-up.**  
*Tools?* Process map, rule table, sometimes SQL to confirm the stall definition. I reconcile if ops says 28% and the dashboard says 34% before I present a gap.

**Trap.**  
“Gap analysis is finding the gap between current and future.” Circular, no example.

---

## Q10. What is UAT?

**Answer.**  
UAT is **business acceptance** that the solution meets the agreed behavior in a production-like setting, using real roles and realistic data — not the same as system testing. QA proves we built the spec; UAT proves the spec still matches the business. ShopEase: a seller persona tries a Damaged return without photos and must be blocked; a Size prepaid under ₹2,000 must skip seller wait; finance checks refund to original instrument. MediCare+: a psychiatry appointment must **not** get the generic SMS. I write UAT scenarios from AC, not from screenshots. I do not call it UAT if only developers click around.

**Follow-up.**  
*You find a defect in UAT.* I classify: spec gap vs build bug vs data. Psychiatry SMS going out was a missed requirement in my practice notes — hotfix suppress, add specialty to RTM, legal review. I do not argue “it wasn’t in the story” as a victory.

**Trap.**  
“UAT is the last test cycle testers do” or “users just play with the system.”

---

## Q11. Walk me through how you work as a BA

**Answer.**  
Discovery and clarification, current-state evidence, requirements and rules, validation with SMEs, documentation at the right depth, then AC and UAT support through delivery. ShopEase: vague “make returns like Amazon” became window, pickup, refund speed, and fraud cap — then auto-approve Size under ₹2,000 plus SMS, chatbot out. I keep a decision log. I do not start in Figma or in a prompt.

**Follow-up.**  
*Where does data sit?* I use SQL/Excel/Power BI to challenge stories. If volume of Size returns is tiny, I would not sequence that first.

**Trap.**  
Reciting SDLC phases from a textbook with no case.

---

## Q12. How do you prioritize requirements?

**Answer.**  
I prioritize by outcome and evidence, not by who shouted last. ShopEase: SMS status and auto-approve Size hit tickets and cycle time; chatbot and pickup-slot redesign waited. I can use MoSCoW with the PO: Must = original-instrument refund and the Size rule; Should = SMS; Could = extra reason codes; Won’t = chatbot this increment. NovaBank: completeness of mandatory docs before a prettier tracker. I bring volume × pain, not a RICE formula I cannot populate.

**Follow-up.**  
*PO and CX disagree.* Same as conflict: options, KPI, owner. I do not secretly reorder Jira.

**Trap.**  
“We do MoSCoW” with every item marked Must.

---

## Q13. How do you validate requirements?

**Answer.**  
Validation asks “did we capture the right thing?” Verification asks “did we build what we captured?” I read back rules in the workshop, walk the process map, and test with examples. ShopEase: “Size, prepaid, under 2000, not innerwear, not Damaged — yes or no?” I use a table of examples, including a ₹1,999 Size vs ₹2,000 Size. NovaBank: I validate the stall metric definition with SQL before I baseline a KPI. If AI drafts a pack, I still HITL-check open questions (see my requirements-assistant practice project).

**Follow-up.**  
*Stakeholder signs then changes later.* That is change control, not a failed validation. I still keep the signed version.

**Trap.**  
“I send the BRD by email and if they do not reply I assume approved.”

---

## Q14. What is a business rule vs a requirement?

**Answer.**  
A requirement is a need the solution must satisfy. A business rule is a constraint the **business** already uses — it may exist even if we build nothing. ShopEase rule: innerwear is non-returnable per policy v3.2. That rule can generate FRs (block the reason on innerwear SKUs). NovaBank rule: salaried loans need PAN and salary slip. FR: checklist cannot submit without them. I give rules IDs so stories do not each rewrite policy.

**Follow-up.**  
*Rule conflict.* ShopEase SOP said sellers confirm all returns in 24 hours vs auto-approve Size. I raise precedence, update SOP, communicate seller-ops — I do not leave both in production.

**Trap.**  
Using “business rule” for every FR (“the rule is there shall be a button”).

---

## Q15. How do you manage scope creep?

**Answer.**  
I keep an explicit out-of-scope list and I force a change path. ShopEase: chatbot and pickup-slot redesign were written as out. When someone said “while you are in the code,” I asked whether it served the 4-day refund objective. If not, phase 2. I document even rejected CRs so we do not relitigate. Creep is not extra enthusiasm — it is extra **outcome** without extra **time**.

**Follow-up.**  
*Tiny ask: add one field.* I still ask: data source, validation, NFR, UAT. One field can be a bureau call.

**Trap.**  
“I am flexible so I add it to the sprint.”

---

## Q16. What is traceability / RTM?

**Answer.**  
Traceability links business outcome → BR/FR/rule → story/AC → test/UAT. An RTM is the table that shows those links. MediCare+ practice: the psychiatry suppress requirement must appear in the story, the AC, and a UAT case. If Dr. Mehta said it once in a workshop and it never entered the RTM, SMS went out — that is a traceability failure. ShopEase: fraud cap on the BRD should connect to the sample-audit control, not die as a slogan.

**Follow-up.**  
*How heavy?* For a junior increment, a spreadsheet with IDs is enough. I do not claim a live ALM platform I have not used.

**Trap.**  
“RTM is a QA document I do not touch.”

---

## Q17. How do you facilitate a workshop?

**Answer.**  
I set an objective, attendees, and decisions we must leave with. I timebox. I write **decision / parking lot / open question** in the room. ShopEase returns workshop: I restated auto-approve in one sentence and asked Finance to confirm they had **not** approved a 24-hour SLA. I do not let the loudest warehouse lead skip the fraud constraint. Afterward I circulate a decision mail, not a 30-page transcript.

**Follow-up.**  
*Someone talks over others.* I give them a KPI to own (QC fail rate), take a floor walk, then bring the rule back to the table. I do not fight live for dominance.

**Trap.**  
“I present my BRD and they sign at the end of the meeting.” That is a readout, not elicitation.

---

## Q18. How do you work with developers and QA?

**Answer.**  
I bring examples and rules, not novels. Developers get: trigger, data, exceptions, out of scope. QA gets AC plus edge examples (₹2,000 boundary). I join refinement; I do not throw documents over a wall. If engineering says Payments API v3 is late, that is a dependency I already logged with Finance — we slip go-live rather than invent a wallet refund. I respect that QA owns test design; I own expected business behavior.

**Follow-up.**  
*Dev says the story is unclear.* I do not get defensive. I add an example table the same day.

**Trap.**  
“I write everything so clearly that I do not need to talk to them.”

---

## Q19. Tell me about a missed requirement

**Answer.**  
I use a **practice** miss, labeled as such. MediCare+ UAT: psychiatry SMS went out; a doctor had said “don’t SMS this specialty” once in a workshop. I treated it as a spec gap, not a tester error. Options: hotfix suppress plus RCA. We added a specialty table, legal review, apology path, and an RTM row so it could not fall off again. Lesson: offhand comments need a home in AC, or they are not requirements.

**Follow-up.**  
*How do you prevent repeats?* Decision log, RTM for safety/privacy items, SME sign on exception lists.

**Trap.**  
Inventing a heroic production incident at a real hospital, or saying you have never missed anything.

---

## Q20. Agile vs waterfall — where does the BA sit?

**Answer.**  
In waterfall-like programs I still see BRD/FRD gates — common in banks and hospitals I studied. In Scrum I slice: baseline rules that must not wobble (NovaBank mandatory docs), and sprint-sized stories (SMS). I am not the Scrum Master. I am not the PO unless the JD says so. I help the PO with backlog quality: AC, splits, UAT. ShopEase auto-approve could be a thin increment without waiting for a 40-page book — but Finance still signs the fraud constraint.

**Follow-up.**  
*Ceremonies?* I can speak to refinement, review, and why UAT is not the sprint review. I do not fake being a certified SM.

**Trap.**  
“Agile means no documentation” or “I only work waterfall BRDs.”

---

## 90-second closer if they ask “any questions for us?”

Ask about: how BAs pair with QA; whether the squad owns a metric; how change requests work; whether the role is on an automation/AI workstream (if that is the JD). Do not ask only about WFH and CTC in the first round.

---

## Notes

- First-person, practice cases, Follow-up, Trap on every question.
- Spine for scenarios: clarify → options → recommendation → communication → documentation.
- You are a BA. SQL/Power BI are how you evidence; GenAI is optional unless they hire for it.
