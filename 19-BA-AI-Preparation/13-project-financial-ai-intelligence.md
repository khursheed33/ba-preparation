# Project 1: AI Financial Intelligence Dashboard

**Practice case only.** ShopEase, NovaBank, MediCare+, and ShieldSure are teaching companies. Do not present them as employers. Public/sample equity data only (Yahoo-style schema). Not live Bloomberg. Not a production trading system.

**Candidate stance:** 1 year analyst work with SQL, Power BI, Excel, basic Python, and Bloomberg/financial-data exposure. Position as an **AI-fluent Business Analyst**, not as a Prompt Engineer or quant.

**Numbers:** **Sourced** = named public source. **Illustrative** = teaching figures for this portfolio. Label both in interviews.

---

## Teaching companies used in this project

| Company | Sector in the sample universe | How it appears |
|---|---|---|
| **NovaBank** | Banking (practice listed ticker `NVBK`) | Primary *stakeholder*: Wealth research desk wants the dashboard |
| **ShopEase** | E-commerce (`SHPE`) | One of the names RMs compare on returns and P/E |
| **MediCare+** | Healthcare (`MDCR`) | Sector-ranking example (healthcare vs banks) |
| **ShieldSure** | Insurance (`SHLD`) | Unusual-volume / underperformance example |

---

## Table of contents

1. [Definition](#1-definition)
2. [Why it matters](#2-why-it-matters)
3. [Weak vs strong](#3-weak-vs-strong)
4. [Scenario / use case](#4-scenario--use-case)
5. [Architecture](#5-architecture)
6. [Dataset (Yahoo-style sample)](#6-dataset-yahoo-style-sample)
7. [Mini BRD](#7-mini-brd)
8. [Eight user stories with Given/When/Then](#8-eight-user-stories-with-givenwhenthen)
9. [AI use-case one-pager](#9-ai-use-case-one-pager)
10. [Sample SQL](#10-sample-sql)
11. [Python and Power BI layer (what you actually build)](#11-python-and-power-bi-layer)
12. [STAR: how to talk about this in interviews](#12-star-how-to-talk-about-this-in-interviews)
13. [What NOT to claim](#13-what-not-to-claim)
14. [Interview Q&A](#14-interview-qa)

---

## 1. Definition

An **AI Financial Intelligence Dashboard** is a read-only research product that:

1. Lands **public/sample** company and market fields into a structured store.
2. Uses **SQL** and **Python** to clean, join, and compute metrics (returns, MoM/QoQ, sector rank, unusual movement).
3. Exposes those metrics in **Power BI**.
4. Lets an analyst ask **GenAI** questions that are answered **only from computed metrics and labeled fields** — with human-in-the-loop (HITL) before anything is shared with a client.

It is **not** a trading engine, not a Bloomberg terminal replica, and not a live market-data feed.

---

## 2. Why it matters

This is the roadmap **Project 1** because it uses your real analyst stack (SQL, Power BI, Excel, Python, financial data literacy) and adds a **BA-owned AI layer**: insight generation with guardrails.

Hiring managers at junior BA / DA / AI-BA interviews are not buying a hedge-fund platform. They are buying evidence that you can:

- turn a business question into a metric definition
- keep grain, as-of date, and data lineage honest
- write requirements for an LLM that **must not invent numbers**
- put a human between the model and the client

### Weak vs strong (preview)

| Weak portfolio story | Strong portfolio story |
|---|---|
| “I built an AI stock predictor with ChatGPT” | “I specified a research dashboard; AI summarizes *our* metrics with citations and HITL” |
| Live Bloomberg screenshots in GitHub | Yahoo-style sample CSV + SQL + Power BI + prompt/eval notes |
| “The model told me to buy ShieldSure” | “The model may only quote fields we computed; it cannot recommend trades” |

---

## 3. Weak vs strong

| Dimension | Weak | Strong |
|---|---|---|
| Problem | “Finance people need AI” | NovaBank Wealth RMs take 40+ minutes (*illustrative*) to assemble a one-name snapshot from three files |
| Data | “Bloomberg dump” | Documented sample schema; as-of date on every visual; no live feed |
| AI | Chat over the internet about stocks | Chat grounded on dashboard metrics; refuse if the number is missing |
| HITL | Auto-email insights to clients | Analyst must accept/edit; audit log stores prompt, sources, and decision |
| KPI | “Users like the chatbot” | Time-to-snapshot, insight edit rate, hallucination incidents, unused-insight rate |
| Resume | “Built production trading AI at Bloomberg” | “Portfolio project; public sample data; Bloomberg is prior *tool exposure*, not this data source” |

---

## 4. Scenario / use case

**Context (practice).** NovaBank Wealth supports relationship managers (RMs) who prepare weekly “name reviews” for affluent clients. Today an RM copies close price and volume from one spreadsheet, pastes last-quarter revenue from another, and types a paragraph in Word. Numbers drift. Two RMs disagree on whether ShieldSure “underperformed” because one used 1-month return vs Nifty-like benchmark and the other used 3-month absolute return.

**Ask.** A BA (you) delivers a **single dashboard** plus an **AI insight pane** that drafts: *Why did this name underperform? Summarize the quarter. What changed vs last quarter? Flag unusual moves.* Drafts are **not** client-ready until an analyst accepts them.

**What goes wrong if ignored.** AI writes “ShieldSure missed earnings by 12%” when the sample file has no earnings surprise field. The RM pastes it into a client note. That is a conduct and trust failure — even on a portfolio project you must design against it.

---

## 5. Architecture

Roadmap boxes, expanded into BA language:

```text
Financial Dataset (Yahoo-style sample CSV / SQLite)
       ↓
     SQL          -- grain, joins, MoM, sector rank, top movers
       ↓
    Python        -- cleaning, returns, unusual-move flags, export to model tables
       ↓
   Analysis       -- metric dictionary (what “underperform” means)
       ↓
    Power BI      -- KPI cards, sector, time series, drill-through
       ↓
   Dashboard      -- RM / analyst UI; as-of date always visible
       ↓
     GenAI        -- prompt + structured metric JSON only (no web browse)
       ↓
AI-generated insights  -- draft + citations + HITL accept/edit/reject
```

**System of record for numbers:** SQL/Python outputs (and the Power BI model).  
**System of record for narrative:** the analyst after HITL.  
**LLM:** drafting engine, not a price feed.

---

## 6. Dataset (Yahoo-style sample)

Use a **static sample** (CSV or SQLite) with a documented `as_of_date`. You may *practice* the same field names you saw on Bloomberg in your job, but **this project does not connect to Bloomberg**.

### 6.1 Fields (minimum)

| Field | Grain | Notes |
|---|---|---|
| `ticker` | Company | e.g. `SHLD`, `NVBK` |
| `trade_date` | Daily | Calendar date of the price row |
| `close_price` | Daily | Split-unadjusted in sample is OK if you **document** it |
| `volume` | Daily | Shares traded |
| `market_cap` | Daily or as published | Sample may be end-of-day snapshot |
| `sector` | Company | Banking, E-commerce, Healthcare, Insurance |
| `revenue` | Fiscal quarter | Company reported (sample) |
| `earnings` | Fiscal quarter | Net income or EPS — pick one and stick to it in the metric dictionary |
| `pe_ratio` | Daily or quarter-end | Nulls allowed; AI must not invent P/E |
| `return_1d` / `return_1m` / `return_1q` | Computed | Prefer compute in SQL/Python; do not trust a random column named “returns” without a definition |

### 6.2 Metric dictionary (write this; interviewers ask)

| Term | Definition used in *this* project (illustrative) |
|---|---|
| **Underperform** | `return_1m` of the ticker **minus** `return_1m` of the sector median, for the same window. Negative = underperformed the sector. |
| **Unusual movement** | Daily return **or** volume z-score vs trailing 20 trading days; flag if abs(z) ≥ 2.5 (*illustrative threshold*; tune in UAT). |
| **Quarterly change** | Current fiscal quarter revenue/earnings vs prior fiscal quarter for the same ticker (not vs year-ago unless the visual says YoY). |
| **As-of** | Last `trade_date` loaded. Every insight must echo this date. |

If the sample has no benchmark index, **do not** let the model talk about “the market.” Sector median is the honest substitute.

---

## 7. Mini BRD

**Document ID:** BRD-FINAI-001  
**Title:** NovaBank Wealth — AI Financial Intelligence Dashboard (practice)  
**Version:** 1.0 baseline  
**Author:** Business Analyst (portfolio)  
**Audience:** Wealth Head (sponsor), Research Lead, RM Lead, Compliance (read), Engineering  
**Status:** Practice artifact — not a live bank document

### 7.1 Problem

Relationship managers and junior research analysts assemble a one-name snapshot from disconnected files. Definitions of “underperform,” “strong quarter,” and “unusual volume” are inconsistent. Narrative is typed by hand, so numbers in the paragraph can disagree with the spreadsheet. There is no audit trail of what was said about a name on a given as-of date.

**Business outcome sought:** One trusted snapshot per name, plus a **draft** insight that an analyst can accept, edit, or reject in under five minutes.

### 7.2 Business objectives and KPIs

| ID | Objective | KPI | Baseline (illustrative) | Target (illustrative) | Window |
|---|---|---|---|---|---|
| OBJ-01 | Faster snapshot | Median time RM spends to produce a one-name pack | 40 min | ≤ 12 min | 60 days post go-live of the *demo* |
| OBJ-02 | Consistent definitions | % of insights that use the metric dictionary terms | Unknown | 100% of accepted insights | Ongoing |
| OBJ-03 | No invented numbers | Count of insights that cite a figure not in the metric JSON | n/a | 0 in golden-set UAT; 0 Sev-1 in monitoring | Every eval run |
| OBJ-04 | HITL actually used | % of AI drafts accepted with **zero** edit | n/a | Track; investigate if > 80% (automation bias) | Weekly |
| OBJ-05 | Adoption | Weekly active RMs using dashboard | 0 | ≥ 70% of pilot group | 30 days |

**Non-goals as KPIs:** prediction accuracy of future prices; trading P&L; Bloomberg-parity field coverage.

### 7.3 In scope

- Read-only dashboard for a **fixed sample universe** (illustrative: 20–40 tickers including SHPE, NVBK, MDCR, SHLD).
- Daily price/volume/market cap and quarterly revenue/earnings/P/E as available in the sample.
- SQL + Python metric layer: returns, MoM price change, sector ranking, unusual-move flags.
- Power BI: filters (ticker, sector, date), KPI cards, time series, sector bar, drill-through to daily rows.
- GenAI insight pane for the four question types in §7.5, grounded on **structured metric payload** for the selected ticker and as-of date.
- HITL: Accept / Edit / Reject; store payload, prompt version, output, reviewer, timestamp.
- Metric dictionary and “cannot answer” behavior when a field is null.

### 7.4 Out of scope

- Live Bloomberg, Reuters, or any licensed terminal feed.
- Order management, execution, portfolio optimization, or “buy/sell” recommendations.
- Real-time streaming prices.
- Client-facing portal (RMs may copy *accepted* text; the AI does not send to clients).
- Predicting next-day price or earnings.
- Multi-tenant production IAM beyond a demo login.
- Using the model’s pretraining as a source of financial facts (no “I recall ShieldSure’s 2019 IPO…”).

### 7.5 AI questions in scope (only these in v1)

1. Why did this stock underperform (vs sector median, defined window)?
2. Summarize quarterly performance (revenue, earnings, P/E if present).
3. What changed vs the previous quarter?
4. Identify unusual movements in the selected date window.

Any other question class (e.g. “Should we overweight healthcare?”) → refuse with a standard message.

### 7.6 Stakeholders

| Role | Interest | Decision rights |
|---|---|---|
| Wealth Head | Time saved, no client-conduct incident | Sponsor sign-off |
| Research Lead | Metric definitions, insight quality | Accepts metric dictionary |
| RM | Snapshot speed | Feedback, not architecture |
| Compliance (practice) | No advice language; audit trail | Veto on “buy/sell” wording |
| BA | Scope, AC, eval golden set | Owns BRD/stories |
| Engineer | Build | How, within NFRs |

### 7.7 Assumptions

- Sample data is **sufficiently complete** for demo tickers; nulls are real and must surface as “not in dataset.”
- Users are internal employees, not end clients.
- “Underperform” is **relative to sector median**, not vs a licensed index, unless we later add an index series to the sample.
- English only in v1.
- Power BI Desktop + published demo workspace is acceptable for the portfolio; no claim of enterprise Fabric deployment.

### 7.8 Constraints

- No paid market-data licence for this project.
- Candidate Python is **basic** (pandas, cleaning, groupby) — not a research engineering platform.
- LLM via a consumer/API playground or local notebook is acceptable; document the model name and date.

### 7.9 Dependencies

- Sample file version (`finai_sample_v1.csv`) frozen for UAT.
- Power BI gateway/refresh not required if data is static.
- Prompt version ID stored with each insight.

### 7.10 Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Hallucinated numbers | Client-conduct style failure | Grounding JSON + “do not invent” + golden set + HITL |
| Ambiguous “underperform” | RMs argue in front of clients | Metric dictionary in UI |
| Stale as-of date | Wrong narrative | Banner on every page |
| Automation bias | Analysts click Accept | Track zero-edit rate; sample review by Research Lead |
| Overclaiming Bloomberg | Interview integrity | Explicit “sample data” label on dashboard and README |

### 7.11 Non-functional requirements (NFRs)

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Accuracy | 100% of numeric tokens in AI output must match the metric JSON for that request (character-level check in eval). |
| NFR-02 | Latency | Dashboard filter-to-visual < 3s on sample (*illustrative*); insight draft < 15s p95. |
| NFR-03 | Availability | Demo: best effort. Not a 99.9% claim. |
| NFR-04 | Security | No client PII in this dataset. Do not upload real NovaBank customer holdings. |
| NFR-05 | Audit | Insight events retained for the demo period; include ticker, as-of, prompt_id, JSON hash, decision. |
| NFR-06 | Explainability | Insight UI shows the JSON fields used (or a human-readable source list). |
| NFR-07 | Temperature | Insight generation temperature ≤ 0.2 (*illustrative*; specify in FR). |
| NFR-08 | Refusal | If required fields for the question are null, return `[CANNOT ANSWER]` plus which fields are missing — no filler statistics. |

### 7.12 High-level process (AS-IS vs TO-BE)

**AS-IS:** RM opens three files → copies numbers → writes paragraph → no shared definition → no log.

**TO-BE:** RM selects ticker + as-of → dashboard shows metrics → RM clicks “Draft insight” → model sees JSON only → draft + citations → analyst Accept/Edit/Reject → optional paste into client note (human-owned).

---

## 8. Eight user stories with Given/When/Then

Label in Jira/GitHub: **Practice case — NovaBank Wealth (not employment).**

### US-01 — Company snapshot

**As a** NovaBank Wealth RM,  
**I want** a one-screen snapshot (price, volume, market cap, P/E, sector, 1m/1q return) for a selected ticker,  
**so that** I do not copy those fields from three spreadsheets.

**Acceptance criteria**

```
Given the sample is loaded and as_of_date is displayed
When I select ticker SHLD
Then I see close_price, volume, market_cap, pe_ratio, sector, return_1m, return_1q for that as-of
And if pe_ratio is null I see “P/E not in dataset” rather than a blank that looks like zero
```

```
Given I select a ticker that is not in the universe
When the snapshot loads
Then I see a not-found state and no leftover numbers from the previous ticker
```

---

### US-02 — Sector ranking

**As a** research analyst,  
**I want** tickers in a sector ranked by 1-month return,  
**so that** I can see whether ShieldSure is a sector laggard or the whole insurance book is down.

**Acceptance criteria**

```
Given sector = Insurance and window = 1 month as defined in the metric dictionary
When I open Sector ranking
Then SHLD and peer tickers appear ordered by return_1m descending
And the visual title states the window and as-of date
And I can see the sector median return on the same visual
```

---

### US-03 — What changed vs previous quarter

**As a** research analyst,  
**I want** current vs prior fiscal quarter revenue and earnings for the selected ticker,  
**so that** “the quarter changed” is a computed fact, not a memory.

**Acceptance criteria**

```
Given SHLD has two consecutive fiscal quarters in fact_fundamentals_quarterly
When I open Quarterly change
Then I see revenue and earnings for Q and Q-1 and the % change
And the grain is fiscal quarter, not calendar month
```

```
Given a ticker has only one quarter in the sample
When I open Quarterly change
Then I see “Prior quarter not in dataset” and no fabricated % 
```

---

### US-04 — Unusual movements

**As a** research analyst,  
**I want** days flagged where return or volume is unusual vs the trailing 20 sessions,  
**so that** I start from an evidence list before I ask “what happened.”

**Acceptance criteria**

```
Given unusual = abs(z) ≥ 2.5 on daily return or volume vs trailing 20 trading days
When I select SHLD and last 60 trading days
Then flagged days appear in a table with trade_date, close_price, volume, z_return, z_volume
And days that do not meet the rule are not flagged
```

```
Given a ticker has fewer than 21 daily rows
When unusual movement runs
Then I see “Insufficient history” and no flags
```

---

### US-05 — MoM price and volume

**As a** RM,  
**I want** month-over-month close and average volume for the selected ticker,  
**so that** I can describe the last month without calculating in Excel during the client call.

**Acceptance criteria**

```
Given monthly buckets use calendar month-end close (documented)
When I view MoM for NVBK
Then I see prior month close, this month close, MoM % , and avg volume both months
And MoM % uses the documented formula (this/prior − 1)
```

---

### US-06 — AI insight: why did the stock underperform? (HITL + no invented numbers)

**As a** research analyst,  
**I want** a draft paragraph that explains underperformance **using only the metric JSON**,  
**so that** I start from our numbers, not from the model’s memory.

**Acceptance criteria**

```
Given ticker SHLD is selected and metric JSON includes return_1m, sector_median_return_1m, and the difference
When I click “Draft: Why underperform?”
Then the model is sent only that JSON plus the question template
And the draft quotes those figures exactly (including signs and as-of date)
And the draft does not mention news, management quotes, or macro events not in the JSON
```

```
Given sector_median_return_1m is null
When I click “Draft: Why underperform?”
Then the UI returns [CANNOT ANSWER] listing the missing field
And no paragraph is produced
```

```
Given a draft is shown
When I have not clicked Accept
Then the draft is labeled “Not client-ready”
And no export/copy-as-final is enabled
```

```
Given I click Accept, Edit, or Reject
When the action saves
Then ticker, as-of, prompt_id, JSON hash, output, decision, and my user id are stored
```

**Business rule BR-AI-01:** The model must not invent numbers. If a figure is not in the JSON, it must not appear in the draft.

**Business rule BR-AI-02:** The model must not give buy, sell, hold, overweight, or price-target language.

---

### US-07 — AI insight: quarterly summary and vs previous quarter (HITL)

**As a** research analyst,  
**I want** a draft summary of quarterly performance and a draft of what changed vs the prior quarter,  
**so that** I can edit tone while keeping the figures locked to the dataset.

**Acceptance criteria**

```
Given quarterly JSON has revenue, earnings, pe_ratio (nullable), and QoQ % for available fields
When I click “Draft: Quarterly summary”
Then the draft uses only present fields
And any null field is omitted or stated as not in dataset — never filled with a typical sector P/E
```

```
Given I click “Draft: What changed vs previous quarter?”
When QoQ % exists for revenue and/or earnings
Then the draft states the direction and the % from JSON
And it does not attribute the change to “cost cutting” or “demand” unless those strings exist in the JSON (they will not in v1)
```

```
Given HITL is required (same as US-06)
When the draft is displayed
Then Accept / Edit / Reject are the only paths to a stored “final” insight
```

---

### US-08 — AI insight: unusual movements narrative + analyst override

**As a** Research Lead,  
**I want** a draft that lists flagged unusual days from the table, not a story about “panic selling,”  
**so that** narrative cannot run ahead of the flag logic.

**Acceptance criteria**

```
Given US-04 has produced zero flags in the window
When I click “Draft: Unusual movements”
Then the draft states that no days met the unusual rule
And it does not invent a “quiet tape” theory beyond that sentence
```

```
Given three flagged days exist
When the draft is generated
Then each flagged trade_date and the triggering metric (return z or volume z) from JSON appear
And no unflagged day is described as unusual
```

```
Given I Edit the draft and remove a flagged date
When I save
Then the stored record keeps the original JSON and stores my edited text plus decision = Edit
```

---

## 9. AI use-case one-pager

**Title:** Grounded insight drafts for NovaBank Wealth name reviews  
**Pattern:** Structured metrics → LLM draft → HITL  
**Not:** Autonomous research agent, not web-browsing summarizer

| Gate | Assessment (practice) |
|---|---|
| **Problem** | RMs spend ~40 min (*illustrative*) assembling a snapshot; narratives drift from numbers; “underperform” is undefined. Owner: Wealth Head. |
| **Data** | Yahoo-style sample with price, volume, market cap, sector, returns (computed), revenue, earnings, P/E. Lawful because it is public/sample, not client holdings. Gaps: no news, no index, null P/Es. |
| **Feasibility** | SQL + Python + Power BI are in the candidate’s skill set. LLM draft is one call per question on a small JSON. No 12-system integration. |
| **ROI** | Time saved per name review minus review minutes minus token cost. At *illustrative* 15 names/week/RM and 25 min saved, payback is analyst time, not trading alpha. Token cost is small vs RM time if JSON is tiny. Kill if RMs still rebuild Excel anyway. |
| **Risk** | Invented numbers in a client-like note; implied investment advice; stale as-of. Residual risk accepted only with grounding + HITL + no-advice wording. |
| **AI suitability** | Rules/SQL do ranking and flags. GenAI is for **language** over **already-computed** facts. Do not use GenAI to compute returns. |
| **HITL** | Research analyst or RM must Accept/Edit/Reject. UI shows JSON. Zero-edit rate monitored. |
| **KPI** | Time-to-snapshot; invented-number count on golden set (must be 0); refusal correctness; HITL cycle time; % drafts rejected. |

**Kill criteria:** Golden-set invented-number > 0 after prompt freeze; users treat drafts as client-ready without Accept; sponsor demands live Bloomberg in v1.

---

## 10. Sample SQL

Schema (illustrative):

```text
dim_company(ticker, company_name, sector)
fact_daily_prices(ticker, trade_date, close_price, volume, market_cap, pe_ratio)
fact_fundamentals_quarterly(ticker, fiscal_year, fiscal_quarter, revenue, earnings)
```

Compute returns in Python or as views; below assumes `v_daily` already has `return_1d` and month-end helpers, or we compute in SQL.

### 10.1 Top movers (1-day return, latest as-of)

```sql
-- Top 5 gainers and bottom 5 (losers) on the latest trade_date in sample
WITH asof AS (
  SELECT MAX(trade_date) AS as_of_date
  FROM fact_daily_prices
),
day_ret AS (
  SELECT
    p.ticker,
    c.company_name,
    c.sector,
    p.trade_date,
    p.close_price,
    p.volume,
    (p.close_price / LAG(p.close_price) OVER (
        PARTITION BY p.ticker ORDER BY p.trade_date
     ) - 1) AS return_1d
  FROM fact_daily_prices p
  JOIN dim_company c ON c.ticker = p.ticker
)
SELECT
  d.ticker,
  d.company_name,
  d.sector,
  d.trade_date,
  d.close_price,
  d.volume,
  ROUND(d.return_1d * 100, 2) AS return_1d_pct
FROM day_ret d
JOIN asof a ON a.as_of_date = d.trade_date
WHERE d.return_1d IS NOT NULL
ORDER BY d.return_1d DESC
LIMIT 5;

-- Bottom 5: same CTE, ORDER BY d.return_1d ASC LIMIT 5
```

### 10.2 Month-over-month close (MoM)

```sql
-- Month-end close vs prior month-end close
WITH month_end AS (
  SELECT
    ticker,
    DATE_TRUNC('month', trade_date) AS month_start,
    trade_date,
    close_price,
    volume,
    ROW_NUMBER() OVER (
      PARTITION BY ticker, DATE_TRUNC('month', trade_date)
      ORDER BY trade_date DESC
    ) AS rn
  FROM fact_daily_prices
),
m AS (
  SELECT ticker, month_start, trade_date AS month_end_date, close_price, volume
  FROM month_end
  WHERE rn = 1
)
SELECT
  curr.ticker,
  c.company_name,
  curr.month_start AS this_month,
  prev.close_price AS prior_month_close,
  curr.close_price AS this_month_close,
  ROUND((curr.close_price / prev.close_price - 1) * 100, 2) AS mom_price_pct,
  prev.volume AS prior_month_end_volume,
  curr.volume AS this_month_end_volume
FROM m curr
JOIN m prev
  ON prev.ticker = curr.ticker
 AND prev.month_start = curr.month_start - INTERVAL '1 month'
JOIN dim_company c ON c.ticker = curr.ticker
ORDER BY curr.ticker, curr.month_start;
```

### 10.3 Sector ranking (1-month return vs sector)

```sql
-- 1-month return ≈ last close / close from ~21 trading days earlier − 1
-- Then rank within sector; sector median via PERCENTILE_CONT
WITH asof AS (
  SELECT MAX(trade_date) AS as_of_date FROM fact_daily_prices
),
px AS (
  SELECT
    p.ticker,
    c.sector,
    p.trade_date,
    p.close_price,
    LAG(p.close_price, 21) OVER (
      PARTITION BY p.ticker ORDER BY p.trade_date
    ) AS close_21d_ago
  FROM fact_daily_prices p
  JOIN dim_company c ON c.ticker = p.ticker
),
ret AS (
  SELECT
    ticker,
    sector,
    trade_date,
    (close_price / close_21d_ago - 1) AS return_1m
  FROM px
  JOIN asof a ON a.as_of_date = px.trade_date
  WHERE close_21d_ago IS NOT NULL
),
sec AS (
  SELECT
    sector,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY return_1m) AS sector_median_return_1m
  FROM ret
  GROUP BY sector
)
SELECT
  r.sector,
  r.ticker,
  ROUND(r.return_1m * 100, 2) AS return_1m_pct,
  ROUND(s.sector_median_return_1m * 100, 2) AS sector_median_1m_pct,
  ROUND((r.return_1m - s.sector_median_return_1m) * 100, 2) AS vs_sector_pct,
  RANK() OVER (PARTITION BY r.sector ORDER BY r.return_1m DESC) AS rank_in_sector
FROM ret r
JOIN sec s ON s.sector = r.sector
ORDER BY r.sector, rank_in_sector;
```

**Interview note:** Say you would **validate** row counts against the sample README (e.g. 20 tickers × N dates). Do not claim you ran this on a bank warehouse.

---

## 11. Python and Power BI layer

**Python (basic, honest):** pandas read_csv → parse dates → sort ticker/date → compute `return_1d`, rolling z-scores, merge quarterly fundamentals → write `metrics_asof.parquet` / CSV that Power BI and the LLM JSON builder both read.

**Power BI:** one fact from the metrics table; dim_company; relationships on ticker. KPI cards for close, 1m return, vs sector, P/E. Line chart of close. Bar of sector rank. Table of unusual flags. Slicers: ticker, sector, date. **Title and as-of on every page.**

**GenAI:** a notebook or small app that, for the selected ticker, builds JSON from the same metrics table Power BI uses (do not scrape the visual). Prompt: role = research drafting assistant; only use JSON; do not invent numbers; no investment advice; output short paragraphs + source field names.

**Eval:** 15–20 golden questions (see also Project 2’s eval discipline). Fail the build if a number appears that is not in JSON.

---

## 12. STAR: how to talk about this in interviews

Use **practice case** language. Bloomberg is prior **tool exposure**, not this project’s source.

**Situation.**  
I had one year of analyst work using SQL, Power BI, Excel, Python, and Bloomberg for financial data. For my portfolio I wanted one project that showed BA requirements plus that stack — not a fake trading desk.

**Task.**  
Define a research dashboard for an illustrative NovaBank Wealth use case: one-name snapshot, sector context, and AI drafts for four questions, without live market data or client holdings.

**Action.**  
I wrote a mini BRD with in/out scope and a metric dictionary so “underperform” meant vs sector median, not vs a licensed index we did not have. I modeled sample Yahoo-style fields, wrote SQL for top movers, MoM, and sector rank, used Python for cleaning and unusual-move flags, and built Power BI on those outputs. For GenAI I required a structured metric JSON, HITL accept/edit/reject, and a rule: do not invent numbers, no buy/sell language. I kept a golden set for the four question types.

**Result.**  
(*Simulated / demo, say so.*) Snapshot time in the walkthrough dropped from a multi-file copy-paste to a filtered page plus a draft I could edit. The more important result for interviews is the **design**: the model cannot outperform the data quality, and I can show where I killed features (prediction, live Bloomberg, auto-send to clients).

**Follow-up they may ask:** “Did you use Bloomberg here?”  
**Answer:** No. Bloomberg is from my analyst role. This project is a frozen public/sample dataset so I can publish it.

---

## 13. What NOT to claim

| Do not say | Say instead |
|---|---|
| I built a production trading system | Read-only research dashboard on sample data |
| I connected live Bloomberg / I used official Bloomberg API | I have used Bloomberg as an analyst; this repo is Yahoo-style sample |
| The AI predicts prices / generates alpha | The AI drafts language from computed metrics |
| I worked at NovaBank / ShopEase | Practice case / teaching company |
| We beat the market | We defined underperform vs sector median in sample |
| Enterprise-grade 99.9% SLA | Demo / portfolio NFR |
| I am a Prompt Engineer because of this | I specified prompts and guardrails as a BA |
| ChatGPT browsed the web for earnings | JSON only; refuse if the field is missing |

If a recruiter says “so you automated NovaBank research,” correct them in the same sentence.

---

## 14. Interview Q&A

### Q. Why is this a BA project and not just a Power BI project?

**Answer.**  
Because the hard part was the contract: what “underperform” means, what is out of scope, what the model is allowed to see, and when a human must accept the draft. Power BI is the UI. SQL/Python are the metric engine. The BA work is the metric dictionary, stories, HITL, and kill criteria.

**Follow-up.**  
They may ask who owns the metric dictionary. I say Research Lead signs it; I facilitate and write it down.

**Trap.**  
“I created dashboards and then added a ChatGPT sidebar.” That sounds like a widget, not analysis.

---

### Q. Why not let the LLM compute returns?

**Answer.**  
Returns are deterministic. I want one definition in SQL/Python that Power BI and the insight JSON both use. If the model computes, I get a second, untestable number. GenAI is for sentences, not for `close_t / close_t-21 - 1`.

**Follow-up.**  
How do you keep Power BI and the JSON in sync? Same metrics table; no scraping visuals.

**Trap.**  
“The model is smart enough to calculate.” That is how invented numbers get into client-like text.

---

### Q. How did you use your Bloomberg background without putting Bloomberg in the repo?

**Answer.**  
Bloomberg taught me to care about field meaning, as-of time, and not mixing price and fundamental grain. I applied that discipline to a publishable sample. I did not copy terminal data into GitHub.

**Follow-up.**  
They may ask a field question (P/E trailing vs forward). I say: in this project P/E is whatever the sample column is, documented as nullable; I would not name it “forward P/E” unless the source said so.

**Trap.**  
“My dashboard is Bloomberg but free.” That overclaims licence and product.

---

## Notes

- Architecture is Dataset → SQL → Python → Analysis → Power BI → Dashboard → GenAI → insights with HITL.
- Four AI questions only in v1; refuse the rest.
- Full artifacts: mini BRD, 8 stories, one-pager, SQL, STAR, anti-claim list.
- Practice case; public/sample data; AI-fluent BA positioning.
