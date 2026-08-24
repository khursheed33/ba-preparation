# SQL Interview: Business Questions, Not Syntax

**Study notes — BA / analyst interview, not DBA**  
**Audience:** junior BA who already knows SELECT / JOIN / GROUP BY and now needs to *sound hired*  
**Frame:** Business question → clarifying question → SQL → insight you would tell a stakeholder. Never “memorize syntax.”

**Teaching companies used throughout (illustrative)**

| Company | Sector | Typical SQL work |
|---|---|---|
| **ShopEase** | E-commerce | Orders, GMV, returns, refunds, funnel |
| **NovaBank** | Retail bank | Applications, KYC TAT, SLA, disbursals |
| **MediCare+** | Healthcare provider | Appointments, no-shows, first-visit cohorts |
| **ShieldSure** | Insurance | Claims aging, duplicate FNOL, SLA breaches |

**Numbers** in this file are **illustrative** teaching figures. Do not quote them as company facts.

**Your interview stance**

> I already know SQL. In this round I will name the grain, ask what counts as the metric, write a readable query, and say what I would tell the stakeholder — including the caveat.

---

## Definition

**Interview SQL for a BA** is translating a business question into a trustworthy result set. The interviewer is not hiring a query tuner. They are checking whether you can define *revenue*, pick INNER vs LEFT, avoid double-counting, and speak an insight that a finance or ops lead could act on.

PostgreSQL-flavored SQL is used below (`DATE_TRUNC`, `INTERVAL`, `LIMIT`, `FILTER`). If they use SQL Server, say `TOP` and `DATEADD` out loud and keep going.

## Why it matters

A correct `GROUP BY` that answers the wrong question still fails the round. ShopEase finance asking “top customers” is not the same as “top *paying* customers this fiscal year excluding cancelled.” NovaBank “SLA breaches” is not `COUNT(*)` of tickets — it is a definition of *due* and *resolved*. The BA who asks that first looks senior. The BA who dumps window-function trivia looks like they studied a cheat sheet.

## Weak vs strong

| Weak | Strong |
|---|---|
| Writes `SELECT *` then debugs silently | Restates grain: “one row is a delivered order” |
| Memorises second-highest salary | Asks date range, status set, tax vs net |
| `RANK` vs `ROW_NUMBER` as a trivia card | Explains what a *tie* does to a top-N list |
| Perfect SQL, no insight | “West is 18% of GMV but two SKUs — I would check stock, not ads” |
| Joins `order_items` then `SUM(orders.gmv)` | Aggregates items first; names the fan-out trap |
| `WHERE month = 3` on a timestamp | `DATE_TRUNC` / calendar table; timezone called out |

---

## How to answer in the room

1. Restate the **business question** in one sentence.
2. Ask **one clarifying question** (metric definition, date window, grain).
3. Name **tables and grain**.
4. Write SQL **top-down** (CTE if it is a story with steps).
5. Give the **insight** you would say to a stakeholder — and one check (“sum of parts ≤ total”).

Do not freeze on dialect. Say: “I’ll write PostgreSQL; in SQL Server I’d swap LIMIT for TOP.”

---

## The SQL toolkit as business verbs

You already know the keywords. Interviewers want to hear *when* you reach for each one.

1. **SELECT** — the columns the decision-maker will see, not every column in the table.
2. **WHERE** — row filter *before* grouping (status, date, exclude test orders).
3. **GROUP BY** — collapse to the grain of the question (customer, month, region).
4. **HAVING** — filter *groups* (“cities with more than 100 orders”), never a substitute for WHERE.
5. **ORDER BY + LIMIT** — ranking and “top N” *after* the metric is computed.
6. **JOIN** — INNER when you only want matches; LEFT when absence is the story (no payment, no bureau pull).
7. **CASE** — bucket or flag a business rule in the SELECT list (late vs on-time, auto-approve vs queue).
8. **Aggregates** (`SUM`, `COUNT`, `COUNT(DISTINCT)`, `AVG`, `MIN`, `MAX`) — the metric itself. `COUNT(*)` counts rows; `COUNT(email)` skips NULLs.
9. **Subquery** — a question used as a filter or a derived table when the step is small.
10. **CTE (`WITH`)** — named steps you can narrate: “first monthly spend, then compare to last month.”
11. **Window functions** — keep row grain *and* add a calculation across a partition (running total, previous month, rank inside region).
12. **ROW_NUMBER / RANK / LAG / LEAD** — top-N per group, ties, “what was last month,” “what is next month.”

Window functions do not collapse rows. `GROUP BY` does. If you need both “each order” and “that customer’s rank,” you want a window, not a second GROUP BY on the same SELECT.

---

## ROW_NUMBER vs RANK vs DENSE_RANK (ties in top-N)

**Business setup — ShopEase (illustrative).** West region SKU revenue for last quarter. Leadership wants “top 5 products.” Two SKUs are tied at ₹12.4 lakh (second place).

| Function | What it does with that tie | Rows if you filter `rank_n <= 5` |
|---|---|---|
| **ROW_NUMBER** | Forces a unique sequence: 1, 2, 3, 4, 5. The two tied SKUs get 2 and 3 in an arbitrary order unless you add a tie-break (`sku`). | Always **5** rows. One of the tied SKUs may be pushed to 6 and drop off. |
| **RANK** | Same rank for ties, then a **gap**: 1, 2, 2, 4, 5. There is no “3.” | Can be **more than 5** (both tied SKUs stay). Rank 6 is the next after the gap. |
| **DENSE_RANK** | Same rank for ties, **no gap**: 1, 2, 2, 3, 4. | Can be **more than 5**. You get five *distinct ranks*, not five SKUs. |

**BA example you should say out loud**

> If the stakeholder means “five SKU slots on a slide,” I use `ROW_NUMBER` and I declare the tie-break — usually `revenue DESC, sku`. If they mean “anyone at the fifth-place *value*,” I use `RANK` and I warn that the list can be longer than five. I do not use `DENSE_RANK` for a “top 5” slide unless I have explained that 5 is a rank, not a row count.

That answer is the interview. The function names are just labels.

```sql
WITH sku_rev AS (
  SELECT
    o.region,
    i.sku,
    SUM(i.line_gmv) AS revenue
  FROM orders o
  INNER JOIN order_items i ON i.order_id = o.order_id
  WHERE o.status = 'DELIVERED'
    AND o.placed_at >= DATE '2026-04-01'
    AND o.placed_at <  DATE '2026-07-01'
  GROUP BY o.region, i.sku
)
SELECT
  region,
  sku,
  revenue,
  ROW_NUMBER() OVER (PARTITION BY region ORDER BY revenue DESC, sku) AS rn,
  RANK()       OVER (PARTITION BY region ORDER BY revenue DESC) AS rnk,
  DENSE_RANK() OVER (PARTITION BY region ORDER BY revenue DESC) AS dense_rnk
FROM sku_rev;
```

---

## Core business questions

For each: **clarifying question**, **SQL**, **insight**.

### 1. Top 5 customers by revenue

**Clarifying question.** What is revenue — `gmv`, net of discount, net of tax? Which statuses count (delivered only, or include shipped)? Which date window? Do we treat guest checkouts as customers?

```sql
SELECT
  c.customer_id,
  c.email,
  SUM(o.gmv) AS revenue,
  COUNT(*)   AS orders
FROM customers c
INNER JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'DELIVERED'
  AND o.placed_at >= DATE_TRUNC('year', CURRENT_DATE)
GROUP BY c.customer_id, c.email
ORDER BY revenue DESC
LIMIT 5;
```

**Insight I would tell a stakeholder.** “These five accounts are 11% of YTD delivered GMV (illustrative). Before we call them VIPs, I would check whether two of them are wholesale / test / employee IDs. If they are true retail, I would take the list to CX for a retention play — not blast a coupon to the whole base.”

### 2. Month-over-month revenue growth

**Clarifying question.** Calendar month or fiscal month? Complete months only (drop the in-flight current month)? Timezone of `placed_at`?

```sql
WITH monthly AS (
  SELECT
    DATE_TRUNC('month', placed_at)::date AS month,
    SUM(gmv) AS revenue
  FROM orders
  WHERE status = 'DELIVERED'
  GROUP BY 1
)
SELECT
  month,
  revenue,
  LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
  ROUND(
    100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
      / NULLIF(LAG(revenue) OVER (ORDER BY month), 0)
  , 1) AS mom_pct
FROM monthly
ORDER BY month;
```

**Insight I would tell a stakeholder.** “June is +8% vs May (illustrative), but May had a 3-day site outage — I would not treat the bounce as a demand win until I overlay promo calendar and working days. I would also hide the current incomplete month on the exec slide.”

`LEAD` is the same window looking *forward* (next month). I use it when the question is “did this month *predict* a drop next month,” not for a standard MoM pack.

### 3. Customers whose spending decreased for three consecutive months

**Clarifying question.** Consecutive *calendar* months, or last three months they happened to purchase (with gaps)? Delivered only? Minimum spend so we ignore ₹1 noise?

```sql
WITH monthly AS (
  SELECT
    customer_id,
    DATE_TRUNC('month', placed_at)::date AS month,
    SUM(gmv) AS spend
  FROM orders
  WHERE status = 'DELIVERED'
  GROUP BY 1, 2
),
with_prev AS (
  SELECT
    customer_id,
    month,
    spend,
    LAG(spend, 1) OVER (PARTITION BY customer_id ORDER BY month) AS prev1,
    LAG(spend, 2) OVER (PARTITION BY customer_id ORDER BY month) AS prev2,
    LAG(month, 1) OVER (PARTITION BY customer_id ORDER BY month) AS prev1_month,
    LAG(month, 2) OVER (PARTITION BY customer_id ORDER BY month) AS prev2_month
  FROM monthly
)
SELECT customer_id, prev2_month, prev1_month, month AS third_month,
       prev2 AS spend_m1, prev1 AS spend_m2, spend AS spend_m3
FROM with_prev
WHERE prev2 IS NOT NULL
  AND spend < prev1
  AND prev1 < prev2
  AND prev1_month = (prev2_month + INTERVAL '1 month')::date
  AND month       = (prev1_month + INTERVAL '1 month')::date;
```

**Insight I would tell a stakeholder.** “I would not email all 2,400 of these (illustrative). I would intersect with high LTV or last-year VIPs and give CX a short list. I also checked calendar continuity — a gap month is not ‘three consecutive declines,’ it is a lapsed buyer, which is a different playbook.”

### 4. Highest-performing product in each region

**Clarifying question.** Highest by revenue, units, or margin? Product = SKU or category? What if two SKUs tie?

```sql
WITH product_region AS (
  SELECT
    o.region,
    i.sku,
    SUM(i.line_gmv) AS revenue,
    SUM(i.qty)      AS units
  FROM orders o
  INNER JOIN order_items i ON i.order_id = o.order_id
  WHERE o.status = 'DELIVERED'
    AND o.placed_at >= CURRENT_DATE - INTERVAL '90 days'
  GROUP BY o.region, i.sku
),
ranked AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY region
      ORDER BY revenue DESC, sku
    ) AS rn
  FROM product_region
)
SELECT region, sku, revenue, units
FROM ranked
WHERE rn = 1;
```

**Insight I would tell a stakeholder.** “West’s winner is a fast-moving mid-price SKU; East’s winner is a low-volume high-GMV appliance (illustrative). Those need different actions — replenishment vs. attach-rate, not one national banner. I used `ROW_NUMBER` with SKU as tie-break so each region has exactly one row on the slide.”

---

## Extra patterns interviewers actually use

### 5. Duplicate detection (ShopEase guest checkout)

**Clarifying.** Duplicate of what — email, phone, or `customer_id` plus shipping address?

```sql
SELECT lower(email) AS email_norm, COUNT(*) AS n, MIN(customer_id) AS first_id
FROM customers
WHERE email IS NOT NULL
GROUP BY lower(email)
HAVING COUNT(*) > 1
ORDER BY n DESC;
```

**Insight.** “Duplicate emails inflate unique users and split order history. I would give CRM a merge list and stop the loyalty program from treating one person as two.”

### 6. Funnel conversion (ShopEase checkout)

**Clarifying.** Session grain or user grain? Same-day funnel or 7-day attributed?

```sql
SELECT
  COUNT(DISTINCT CASE WHEN event_name = 'view_pdp'     THEN session_id END) AS pdp_views,
  COUNT(DISTINCT CASE WHEN event_name = 'add_to_cart'  THEN session_id END) AS carts,
  COUNT(DISTINCT CASE WHEN event_name = 'checkout'     THEN session_id END) AS checkouts,
  COUNT(DISTINCT CASE WHEN event_name = 'purchase'     THEN session_id END) AS purchases,
  ROUND(
    100.0 * COUNT(DISTINCT CASE WHEN event_name = 'purchase' THEN session_id END)
      / NULLIF(COUNT(DISTINCT CASE WHEN event_name = 'view_pdp' THEN session_id END), 0)
  , 2) AS view_to_purchase_pct
FROM web_events
WHERE event_at >= DATE_TRUNC('week', CURRENT_DATE);
```

**Insight.** “If checkout is fine but purchase is the drop, I look at payment failures and COD — not at the PDP. Funnel SQL without a grain (session vs user) is how marketing and product report two conversion rates.”

### 7. Refund rate (ShopEase finance)

**Clarifying.** Rate of *orders* or of *GMV*? Approved refunds or requested? Same-month vs refunds of older orders?

```sql
SELECT
  DATE_TRUNC('month', o.placed_at)::date AS month,
  COUNT(*) AS orders,
  COUNT(*) FILTER (WHERE r.return_id IS NOT NULL AND r.status = 'REFUNDED') AS refunded_orders,
  ROUND(
    100.0 * COUNT(*) FILTER (WHERE r.return_id IS NOT NULL AND r.status = 'REFUNDED')
      / NULLIF(COUNT(*), 0)
  , 2) AS refund_order_pct
FROM orders o
LEFT JOIN returns r ON r.order_id = o.order_id
WHERE o.status IN ('DELIVERED', 'REFUNDED')
GROUP BY 1
ORDER BY 1;
```

**Insight.** “Order-count refund rate can look calm while GMV refund rate spikes if appliances return. I would show both, and I used LEFT JOIN so delivered orders with no return still sit in the denominator.”

### 8. SLA breach count (NovaBank / ShieldSure)

**Clarifying.** Clock start (`created_at` vs `assigned_at`)? Business hours? Open tickets past due counted as breach *today*?

```sql
SELECT
  queue,
  COUNT(*) FILTER (
    WHERE resolved_at > due_at
       OR (resolved_at IS NULL AND NOW() > due_at)
  ) AS sla_breaches,
  COUNT(*) AS tickets
FROM tickets
WHERE created_at >= DATE_TRUNC('month', CURRENT_DATE)
GROUP BY queue
ORDER BY sla_breaches DESC;
```

**Insight.** “KYC document queue is 34% of this month’s breaches (illustrative) — same bottleneck I would put in a process map. I would not staff the whole contact centre; I would staff the queue that misses `due_at`.”

### 9. Cohort by first purchase month (ShopEase / MediCare+)

**Clarifying.** First *delivered* order, or first account create? Calendar month vs fiscal?

```sql
WITH first_purchase AS (
  SELECT
    customer_id,
    DATE_TRUNC('month', MIN(placed_at))::date AS cohort_month
  FROM orders
  WHERE status = 'DELIVERED'
  GROUP BY customer_id
)
SELECT
  cohort_month,
  COUNT(*) AS new_customers
FROM first_purchase
GROUP BY cohort_month
ORDER BY cohort_month;
```

**Insight.** “March cohort is large because of a sale, not because acquisition ‘improved.’ I would not compare raw cohort size without campaign flags. For retention I would next join later months of spend onto this first-month key.”

MediCare+ analogue: first appointment month as the cohort, not first website visit.

---

## Numbered examples (same SQL idea, different company)

1. **ShopEase** top 5 customers — GMV; watch wholesale IDs.
2. **NovaBank** top 5 branches by disbursal — same `ORDER BY … LIMIT 5` pattern on a different grain.
3. **ShopEase** MoM GMV — `LAG` on monthly CTE.
4. **ShieldSure** MoM paid claims — same `LAG`; confirm paid vs reserved.
5. **ShopEase** three-month spend decline — CX save list.
6. **NovaBank** three-month drop in digital logins — engagement, not revenue, same window shape.
7. **ShopEase** best SKU per region — `ROW_NUMBER` + tie-break.
8. **MediCare+** busiest doctor per clinic last 90 days — same partition pattern on `clinic_id`.

---

## Scenario / Use case: ShopEase finance says GMV is 20% high vs yesterday

**Context.** Interviewer: “Finance’s number does not match your query. What do you do?”

**What you do.** You do not rewrite window functions. You reconcile:

1. Status set — are cancelled / test orders in?
2. Grain — did someone join `order_items` and `SUM(orders.gmv)` (fan-out)?
3. Timezone — IST date vs UTC `placed_at`.
4. Late-arriving rows — warehouse scan after midnight.

Write a breakdown by status and by hour, not `SELECT *`. That is the BA SQL interview.

**What goes wrong if ignored.** You argue about `RANK` while the bug is a join.

---

## 12 interview Q&As

Answers are first person. Adapt the company name; do not claim employment at ShopEase.

**Q1. How do you approach a SQL question in an interview?**  
**A:** I restate the business question, name grain, ask what counts as the metric, then write. For ShopEase “top customers” I ask delivered vs all, date window, and net vs gross before I type `GROUP BY`.  
**Follow-up:** What if you forget syntax? — I describe the result set I need and write the closest dialect I know.

**Q2. WHERE vs HAVING?**  
**A:** WHERE filters rows before grouping — ShopEase `status = 'DELIVERED'`. HAVING filters groups — `HAVING SUM(gmv) > 10000`. I do not put `status` in HAVING.  
**Follow-up:** Can HAVING use a column alias? — I repeat the aggregate or wrap in a CTE; I do not fight the engine in the room.

**Q3. INNER vs LEFT JOIN — write a query for customers with no orders.**  
**A:** LEFT JOIN orders, keep `order_id IS NULL`. INNER would hide the leftover customers, which is the whole question — same shape as MediCare+ patients with no next appointment.  
**Follow-up:** Why not `NOT IN (SELECT customer_id FROM orders)`? — NULLs in the subquery make `NOT IN` dangerous; I prefer LEFT JOIN / `NOT EXISTS`.

**Q4. Write MoM revenue growth.**  
**A:** I aggregate to month, then `LAG(revenue) OVER (ORDER BY month)`, then percent change with `NULLIF` on the previous month so I do not divide by zero. I drop the incomplete current month on an exec slide.  
**Follow-up:** What is LEAD? — Next row in the same order; useful for “this month vs next,” not for a standard MoM pack.

**Q5. Explain ROW_NUMBER vs RANK vs DENSE_RANK with a BA example.**  
**A:** ShopEase top-5 SKUs, two tied at #2. `ROW_NUMBER` forces five rows and can drop a tied SKU. `RANK` keeps both, skips 3, and the list can exceed five. `DENSE_RANK` keeps both with no gap, so “top 5” means five ranks, not five products. I pick based on whether the slide needs five slots or five values.  
**Follow-up:** How do you break a tie? — Add a deterministic key (`sku`) in `ORDER BY`.

**Q6. Write: highest-performing product in each region.**  
**A:** Aggregate revenue by region and sku, `ROW_NUMBER() OVER (PARTITION BY region ORDER BY revenue DESC, sku)`, filter `rn = 1`. I say the tie-break out loud.  
**Follow-up:** Why not a correlated subquery of `MAX(revenue)`? — Ties return two rows per region; that may be intended, but I say so.

**Q7. How do you find duplicates?**  
**A:** `GROUP BY` the business key (`lower(email)`) `HAVING COUNT(*) > 1`. On ShopEase I have seen guest checkout split one person into two IDs and inflate unique users.  
**Follow-up:** Then what? — I do not DELETE in an interview database. I return a merge list and a count impact on KPIs.

**Q8. Fan-out / double-counting — what is it?**  
**A:** If I join `order_items` and `SUM(orders.gmv)`, GMV multiplies by line count. I aggregate items first, or I sum `line_gmv`. This is the first place I look when a dashboard is “20% high.”  
**Follow-up:** How do you sanity-check? — Sum of grouped GMV vs a single `SUM(gmv)` on orders at the same filter.

**Q9. Write a refund rate.**  
**A:** I ask order-count vs GMV. Then LEFT JOIN returns so non-refunded orders stay in the denominator, and I `COUNT(*) FILTER (WHERE refunded)` over `COUNT(*)`. I do not INNER JOIN or I drop clean orders and the rate explodes.  
**Follow-up:** Same-month vs lagged refunds? — I would show refunds by *order month* and by *refund month*; finance cares about both.

**Q10. Write SLA breach count for NovaBank tickets.**  
**A:** A breach is `resolved_at > due_at`, or still open and `NOW() > due_at`. I group by queue. I ask whether clocks are business hours before I claim operations is failing.  
**Follow-up:** Open vs closed? — I always include still-open past-due; excluding them makes the queue look better as it gets worse.

**Q11. What is a CTE vs a subquery, and when do you use a window?**  
**A:** A subquery is a nested question. A CTE is the same idea with a name I can narrate — monthly spend, then lag. A window keeps the row and adds a value from its group (rank, previous month). I use GROUP BY to collapse; I use windows when I still need each row.  
**Follow-up:** Correlated subquery? — Runs per row; fine for a tiny UAT check; for reporting I join an aggregated CTE.

**Q12. Customers with three consecutive months of declining spend — talk through it, then write.**  
**A:** I first define consecutive *calendar* months, not last three purchase rows with a holiday gap. CTE of monthly spend per customer, `LAG` twice, require spend to fall twice and months to be one month apart. Insight: send a short VIP list to CX, not a blast.  
**Follow-up:** What about customers who bought only in Jan and Apr? — They are lapsed, not a three-month decline. Different playbook.

---

## Notes

- Business question → clarifying question → SQL → stakeholder insight. That is the round.
- Grain, status set, and fan-out kill more BA SQL interviews than missing `DENSE_RANK`.
- `ROW_NUMBER` vs `RANK` is a *top-N product* conversation, not trivia.
- `LAG`/`LEAD` are “previous / next” for MoM and consecutive-period stories.
- LEFT JOIN when absence matters (no return, no payment, no order).
- Never run unverified SQL on production; say sandbox and a recon check.
- Practice-case names (ShopEase, NovaBank) — do not fake employment.
- If you cannot remember a function, describe the result set; then write the closest query.
