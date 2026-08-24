# Power BI Interview for Business Analysts

**Study notes — BA / analyst interview, not a full-time BI developer**  
**Audience:** junior BA who can model a star, write a few measures, and defend a visual  
**Frame:** Grain and definitions first. Charts second. GenAI on top of a trusted model — never instead of one.

**Teaching companies used throughout (illustrative)**

| Company | Sector | Typical Power BI work |
|---|---|---|
| **ShopEase** | E-commerce | GMV, refund rate, late dispatch, finance vs ops pages |
| **NovaBank** | Retail bank | Disbursals, KYC TAT, branch RLS |
| **MediCare+** | Healthcare | Appointments, no-show % (no patient names on exec page) |
| **ShieldSure** | Insurance | Open claims, aging buckets, duplicate-count traps |

**Numbers** are **illustrative**. Do not quote them as company facts.

**Your interview stance**

> I can explain star schema, measures vs columns, and why this chart is on the page. I partner with a BI developer on production DAX. I will not publish a pretty report on a many-to-many accident.

---

## Definition

A **Power BI interview for a BA** tests whether you can turn a business question into a **model** (tables, relationships, grain) and a **decision surface** (KPI cards, a trend, a split, a work list) — not whether you have memorised every DAX iterator.

**Power Query** is the prep (clean, type, merge queries). **The model** is how tables relate. **DAX measures** are the KPIs that respond to filters. **The canvas** is what a human uses at 9 a.m.

## Why it matters

Wrong relationship + pretty visuals = a confident lie. ShieldSure can show “open claims down 12%” because each claim was counted once per coverage line. ShopEase finance will not trust a MoM card if “Revenue” includes cancelled test orders. The BA who can say *one row in the fact* and *why this visual* is hired. The BA who only says “I used a slicer” is not.

## Weak vs strong

| Weak | Strong |
|---|---|
| Connect Excel, click Auto-detect | Name fact grain, date table, many-to-one keys |
| Calculated column for every KPI | Measure for ratios; column for static buckets |
| 16 charts, no target | 4 KPI cards, 2 splits, 1 exception table |
| Pie of 20 categories | Sorted bar, top 10 + Other |
| “AI will explain the dashboard” | Model is certified; GenAI summarises *this page’s* numbers with citations to the cards |
| Bidirectional filters everywhere | Single-direction star; both-ways only with a reason |
| Drill-down when they need a work list | Drill-through to order / claim / application IDs |

---

## Data cleaning and Power Query

Power Query (M) is where you **make the file honest** before DAX:

- Types: dates as dates, amounts as decimal, IDs as text if leading zeros matter.
- Rename to business names (`gmv`, not `col_17`).
- Filter test orders, cancelled-void if the definition excludes them — as a **documented step**, not a silent click.
- Split or map status (`DELIVRD` → `DELIVERED`).
- Merge queries only when you know the grain (same fan-out rule as SQL).
- Unpivot only when the source is a crosstab Excel (months across columns).

**BA ownership.** You write the transformation as a business rule: “Exclude `channel = 'TEST'`. Refunds are a separate fact or a flag, not negative GMV unless finance says so.” The BI developer may click the UI; you own the rule.

**Applied steps vs one giant query.** I prefer named steps (`Removed test channels`, `Mapped delivery status`) so a finance walkthrough can see the rule. If the interviewer opens Power Query, I talk the step names, not M syntax.

**Import vs DirectQuery (BA level).** Import = a scheduled copy; fast, needs a refresh SLA. DirectQuery = live against the source; slower, can lock an OLTP. ShopEase ops “today’s late orders” may justify DirectQuery or a short-lag warehouse. An exec MoM pack should be Import with a stamped refresh time in the footer. I do not pick DirectQuery “so the number is real-time” if checkout cannot take the extra load.

---

## Relationships, star schema, data modeling

A **star schema** puts a **fact** (events) in the centre and **dimensions** (who / what / when / where) around it. Filters flow from dimensions to the fact.

```
        dim_date          dim_customer
             \                /
              \              /
               fact_orders
              /              \
             /                \
      dim_product          dim_channel
```

| Table | Grain (say this) | Role |
|---|---|---|
| `fact_orders` | One row = one order **or** one order line — pick one | Numbers: gmv, qty, flags |
| `dim_date` | One row = one day; marked as date table | Time intelligence (MoM, YTD) |
| `dim_customer` | One row = one customer | Slice: city, segment |
| `dim_product` | One row = one SKU | Slice: category, brand |
| `fact_returns` | One row = one return | Refunds; relate to date and product |

**Cardinality.** Many orders to one customer (`* : 1`). Single-direction filter unless you have a documented many-to-many (bridge table).

**Duplicate trap — ShieldSure.** `fact_claims` joined to many coverage lines, then `COUNT` of rows = inflated open claims. Fix: claim-level fact for counts; line-level fact for amounts; `DISTINCTCOUNT(claim_id)` if you must.

**NovaBank.** Fact: applications. Dimensions: product, branch, date, RM. RLS by branch so a Pune RM does not see all-India PAN.

**MediCare+.** Fact: appointments. Do not put patient name on the exec page. Clinic-level no-show % is enough.

**Role-playing date.** `fact_orders` may need `order_date` and `dispatch_date`. Two relationships to `dim_date`: one active (order date for Revenue), one inactive (dispatch date for Late %). Inactive needs `USERELATIONSHIP` inside a measure. If I activate both, visuals fight. I say this if they ask “can one date table do two dates?” — yes, with an inactive relationship, not with two unmarked date columns on the fact used as calendars.

**RLS (row-level security).** NovaBank: filter `dim_branch` to the RM’s branch so the same report cannot leak PAN. MediCare+: clinic scope. I specify the *rule* (who sees which dim rows); IT implements roles. I never “just hide the column” and call it security.

**Refresh is a requirement.** Footer shows last refresh. ShopEase finance: daily 08:00 IST after the warehouse job. If the job failed, the card is yesterday’s truth — I would rather a stale banner than a silent lie.

---

## Measures vs calculated columns vs basic DAX

| | **Calculated column** | **Measure** |
|---|---|---|
| When it computes | At refresh, row by row | At query time, in **filter context** (slicers, row in a matrix) |
| Use for | Static bucket: `Size` vs `Other`; FY flag from date | Totals, ratios, MoM, anything that must respond to a slicer |
| Storage | Sits on the table | Not stored per row |
| BA rule | “Does this belong on the row even with no filters?” | “Is this a KPI?” |

**Basic DAX you should be able to speak**

- `SUM` — add a numeric column.
- `DIVIDE(num, den)` — ratio without exploding on zero.
- `CALCULATE` — this metric, but with a different filter (paid only, last month).
- `DISTINCTCOUNT` — unique orders / customers; expensive and a *definition*.
- Date table required for `DATEADD` / `SAMEPERIODLASTYEAR` / `TOTALYTD`.

You specify the **business formula**. You should still be able to read three measures in a workshop (see ShopEase pack below).

---

## Filters, drill-through, time-series, KPI cards

| Control | What it does | ShopEase example |
|---|---|---|
| Slicer / page filter | Restricts the model | Last 90 days, exclude TEST, warehouse |
| Drill-down | Hierarchy *inside* one visual | Year → month → day on GMV |
| Drill-through | Another page, filtered context | From late-% card to order list for BHI-01 |
| KPI card | One number vs target | Revenue, MoM %, refund rate |
| Time-series | Line (or column) over the date table | Daily / weekly GMV vs last year |

**Default date is a requirement.** Ops: today or last 24 hours. Finance: complete months, hide the in-flight week if it misleads.

**Sync slicers.** Date/channel on finance and ops pages should be the same *or* explicitly not — I decide per job. A warehouse page that inherits “last FY” from the exec page is how ops ignores the report.

**Performance (BA, not engine internals).** Too many visuals, high-cardinality slicers (`order_id`), bidirectional filters, and `DISTINCTCOUNT` on huge IDs make the page spin. Fix: fewer visuals, pre-aggregate, do not put fact IDs in slicers, keep the star. A slow report is an unused report.

---

## Dashboard design and why this visualization

**Layout rule.** One page, one job. Action at the top (cards), why in the middle (splits), work at the bottom (table). Footer: refresh time and definitions.

**Chart chooser (BA)**

| Question | Visual | Why |
|---|---|---|
| Are we on target? | KPI card | One number; comparison is the point |
| How did it move? | Line over date | Time is the x-axis; pie-per-month is not |
| Who / what is worst? | Sorted bar | Rank; not a 12-line spaghetti |
| Part of whole, ≤6 parts | Bar or simple donut | 20-slice pie is unreadable |
| What do I work now? | Table | IDs, SLA, owner — charts cannot assign work |

### Five strong answers: “Why did you choose this visualization?”

1. **KPI card for Revenue** — “The decision is ‘are we on plan?’ A card with target and RAG is the fastest honest answer. A gauge would decorate the same number.”
2. **Line for weekly GMV** — “The question is change over time. A line keeps sequence. A pie of months would hide May’s outage dip.”
3. **Horizontal bar for refund rate by reason** — “I need rank: Size vs Damaged vs Late. Bars sort; a pie of eight reasons fights for angles.”
4. **Table of late orders** — “Warehouse cannot pick a parcel from a trend. Drill-through lands on `order_id`, promised_at, minutes late, owner.”
5. **Map only if location is the question** — “I used a bar of city late-% instead of a map because the action is ‘call Pune hub,’ not ‘admire geography.’ I would map if we were siting a warehouse.”

Weak answer: “It looked nice” / “Power BI suggested it.”

---

## ShopEase financial / ops dashboard — text wireframe

**Audience.** Finance controller + CX/ops lead (shared definitions; two *uses* of the same model).  
**Page question.** “How is ShopEase revenue quality this period — growth, leakage (refunds), and operational drag (late dispatch) — and which slice do we act on?”

```
+--------------------------------------------------------------------------+
|  SHOPEASE  |  Finance & ops  |  Last refresh: 24 Aug 2026 08:15 IST      |
|  Filters:  [Date: complete months] [Channel] [Region] [Warehouse]        |
+--------------------------------------------------------------------------+
|  KPI CARDS (action)                                                      |
|  +-------------+  +-------------+  +-------------+  +-------------+      |
|  | Revenue     |  | MoM %       |  | Refund rate |  | Late %      |      |
|  | Rs 18.4 Cr  |  | +8.1%       |  | 4.6% orders |  | 11.2%       |      |
|  | vs plan 96% |  | vs May      |  | target 3.5% |  | target 5%   |      |
|  +-------------+  +-------------+  +-------------+  +-------------+      |
+--------------------------------------------------------------------------+
|  LEFT (why — time)              |  RIGHT (why — split)                   |
|  Line: Revenue by week          |  Bar: Refund rate by reason            |
|  (this FY vs last FY)           |  (Size, Damaged, Late, Other)          |
|                                 |  Bar: Late orders by warehouse         |
+--------------------------------------------------------------------------+
|  TABLE (work list) — drill-through from Late % or warehouse bar          |
|  order_id | region | warehouse | promised_at | minutes_late | owner     |
+--------------------------------------------------------------------------+
|  Footer: Revenue = SUM net_gmv where status in {DELIVERED, REFUNDED}.    |
|  Refund rate = refunded orders / orders. Late = dispatched_at > promised.|
|  Excludes channel = TEST. MoM uses complete months only.                 |
+--------------------------------------------------------------------------+
```

**Not on this page.** Annual brand awareness, 12-month customer cohort, seller P&L — those are other reports. Cohort belongs with acquisition; this page is period quality.

**Drill-through page (hidden from nav).** Filtered order table + small cards that inherit region/warehouse context.

---

## Three DAX measures (ShopEase)

Assume `fact_orders[net_gmv]`, `fact_orders[order_id]`, `fact_orders[is_refunded]`, `fact_orders[is_late]`, and `dim_date[Date]` marked as the date table. Status filter is either in Power Query or inside CALCULATE — pick one and put it in the footer.

### 1. Revenue

```dax
Revenue =
CALCULATE(
    SUM ( fact_orders[net_gmv] ),
    fact_orders[status] IN { "DELIVERED", "REFUNDED" }
)
```

**Why this, not a column.** Totals must change when the user slices region or month. A column would bake a row value; it would not be “revenue in West in June.”  
**Insight I would tell a stakeholder.** “This is net GMV of delivered-or-refunded orders, not checkout clicks. If finance uses collections, we recon in a separate card — we do not silently mix them.”

### 2. MoM %

```dax
Revenue PM =
CALCULATE (
    [Revenue],
    DATEADD ( dim_date[Date], -1, MONTH )
)

MoM % =
DIVIDE ( [Revenue] - [Revenue PM], [Revenue PM] )
```

**Why two measures.** `Revenue PM` is auditable on a card (“May = …”). `DIVIDE` protects a blank or zero prior month.  
**Caveat I say out loud.** Needs a continuous date table. I hide the incomplete current month on the exec view, or I compare month-to-date vs month-to-date — I do not compare 24 days to 31 and call it growth.

### 3. Refund rate

```dax
Refunded Orders =
CALCULATE (
    DISTINCTCOUNT ( fact_orders[order_id] ),
    fact_orders[is_refunded] = TRUE
)

Orders =
DISTINCTCOUNT ( fact_orders[order_id] )

Refund rate =
DIVIDE ( [Refunded Orders], [Orders] )
```

**Why a measure, not a column.** The rate is a ratio in filter context. A column of 0/1 averaged without `DISTINCTCOUNT` double-counts if the fact is line-level.  
**Insight.** “This is *order-count* refund rate. I would add `Refund GMV rate = DIVIDE ( [Refund GMV], [Revenue] )` because appliances can move money without moving the count. I would not put both on one card without labels.”

---

## How GenAI sits on top of the dashboard

The model and the measures stay the system of record. GenAI is a **reader**, not a second finance engine.

| GenAI may | GenAI must not |
|---|---|
| Summarise visible cards: “Refund rate is red; Size is the top bar.” | Invent a MoM number that is not on the page |
| Draft talking points for the weekly meeting from *certified* metrics | Replace DAX (“the AI said revenue is…”) |
| Suggest a *question* (“should we drill-through BHI-01?”) | Change relationships or silently filter TEST back in |
| Answer “what does Refund rate include?” from a glossary you wrote | Train on exported patient or PAN-level tables |

**Interview line.** “If Copilot is on the report, I still certify Revenue, MoM %, and Refund rate in the model. The assistant is allowed to narrate those cards. It is not allowed to be the definition.”

Same stance as SQL: the insight is yours; the tool is a megaphone.

---

## Numbered examples

1. **ShopEase** — star with `fact_orders` + `fact_returns`; do not SUM GMV after exploding lines.
2. **NovaBank** — date table + TAT measure; RLS by branch.
3. **MediCare+** — no-show % as `DIVIDE`, clinic slicer, no names on the exec page.
4. **ShieldSure** — aging buckets as a column (`0–7`, `8–15`, …); count claims with `DISTINCTCOUNT`.
5. **ShopEase** — drill-through from warehouse bar to the late-order table (wireframe).
6. **ShopEase** — Power Query maps `DELIVRD`; DAX never sees two spellings.
7. **NovaBank** — calculated column: `OTP_required` from amount threshold; measure: `% of apps with OTP`.
8. **ShieldSure** — both-direction relationship removed after the board number disagreed with the floor.

---

## Scenario / Use case: “Why is refund rate 4.6% on the card and 7% in Excel?”

**Context.** ShopEase finance brings a CSV. Your card uses the measures above.

**What you do.** Recon grain and filters, not colours:

1. Excel counted *return lines*; the card counts *orders*.
2. Excel included requested returns; the card uses `is_refunded = TRUE`.
3. Excel was MTD; the card was last complete month.
4. TEST channel still in the CSV.

You show the footer definition, then either align Excel or add a second card labelled “return lines.” You do not “fix” it with a different visual.

**What goes wrong if ignored.** You change the chart type and the trust problem remains.

---

## 12 interview Q&As

**Q1. What is a star schema and why do BAs care?**  
**A:** A fact in the middle, dimensions around it, many-to-one keys, filters flowing to the fact. ShopEase `fact_orders` to `dim_product` and `dim_date`. It stops GMV doubling when someone joins coverage-style many rows. I would rather a simple star than a flat 80-column dump.  
**Follow-up:** Snowflake? — Normalized dimensions; I can read it, but I still ask “what is one row in the fact?”

**Q2. Power Query vs DAX — where do you clean?**  
**A:** Types, status maps, exclude TEST, merge at known grain — Power Query. KPIs that must respond to slicers — DAX measures. I do not hide a business filter only in one visual if it belongs in the definition.  
**Follow-up:** What if finance wants TEST in a recon page? — Separate page or a slicer default, not two competing Revenue measures with the same name.

**Q3. Measure vs calculated column?**  
**A:** Column = row-time, static (reason bucket). Measure = filter context (Refund rate, MoM %). Ratios as columns are how people average percentages wrong.  
**Follow-up:** Can a measure reference a column? — Yes. A column referencing a measure is the pattern I avoid.

**Q4. Explain filter context.**  
**A:** The filters from slicers, rows of a matrix, and CALCULATE. The Revenue card is all-up; the same measure on a Region row is West only. If a card ignores the date slicer, I check relationships and ‘do not filter’ settings.  
**Follow-up:** Row context? — Columns and iterators; I mention it, then I do not pretend I am a DAX consultant.

**Q5. Write Revenue, MoM %, Refund rate.**  
**A:** Revenue = `CALCULATE(SUM(net_gmv), status in delivered/refunded)`. MoM = `DIVIDE([Revenue]-[Revenue PM],[Revenue PM])` with `DATEADD` on a marked date table. Refund rate = `DIVIDE(DISTINCTCOUNT refunded orders, DISTINCTCOUNT orders)`. I state complete-month and order-vs-GMV caveats.  
**Follow-up:** Why DIVIDE? — Blank or zero prior month must not blow the card.

**Q6. Why this visualization — KPI cards on top?**  
**A:** The first job is “are we in trouble?” Four cards with targets beat a dashboard of twelve unnamed charts. ShopEase: Revenue, MoM, refund, late. Then the line and bars explain the red card.  
**Follow-up:** Why not one pie? — Pie cannot show target or time.

**Q7. Drill-down vs drill-through?**  
**A:** Drill-down is hierarchy in place (category → SKU). Drill-through is a work page (warehouse late % → order list). ShopEase ops cannot assign a parcel from a hierarchy click alone.  
**Follow-up:** Tooltip? — Extra n and p90 on hover; not a substitute for the work list.

**Q8. How do you design a dashboard?**  
**A:** One question, one audience, cards, splits, table, footer definitions, default date. I cut maps and 3-D. I split finance quality vs warehouse today if the jobs disagree.  
**Follow-up:** How many visuals? — If I cannot name the decision for a visual, it goes.

**Q9. Relationships went both ways and claims exploded — what happened?**  
**A:** ShieldSure-style: claim to many coverage lines, both-direction, COUNT of rows. I freeze grain, split claim vs line facts, `DISTINCTCOUNT(claim_id)` for headcount, SUM amount on the line fact, recon to core.  
**Follow-up:** Many-to-many? — Bridge table, or two facts; I do not “just enable both directions.”

**Q10. Time-series — what do you need?**  
**A:** A real date dimension, one row per day, marked as date table, related to the fact’s date key. Then a line of [Revenue] by week. I do not plot a pie per month or use the fact’s datetime as the only calendar.  
**Follow-up:** YTD? — `TOTALYTD` only with that date table; fiscal year is a column I confirm with finance.

**Q11. How does GenAI sit on this dashboard?**  
**A:** It narrates certified cards and the glossary. It does not invent MoM or replace the model. I would not export MediCare+ names into a prompt to “get insights.”  
**Follow-up:** Copilot wrong number? — I point at the measure definition, not at the chat.

**Q12. Why did you choose a bar for refund reason instead of a pie?**  
**A:** I need rank and a leftover “Other.” Bars sort; labels stay readable at eight reasons. A pie fights for slice angle and hides Size as the actionable majority (illustrative). The card still holds the overall rate so nobody sums slices as a second truth.  
**Follow-up:** When would you use a table instead? — When legal or finance must audit the exact % and n — I put a matrix under the bar or on drill-through.

---

## Notes

- Grain first, relationships second, measures third, visuals last.
- Star schema + single-direction many-to-one is the default interview answer.
- Measures for KPIs; columns for static labels; `DIVIDE` for rates; date table for MoM.
- “Why this visualization?” = the decision, not the palette. Five answers above are enough to practise.
- Wireframe: cards, time, split, work list, footer definitions.
- GenAI summarises the page; it does not become Finance.
- Practice-case names (ShopEase, NovaBank) — do not fake employment.
- Recon to a known system total whenever a stakeholder’s Excel disagrees.
