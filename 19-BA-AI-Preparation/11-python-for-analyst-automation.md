# Python for Analyst Automation (Not Software Engineering)

**Study notes — BA / analyst interview**  
**Audience:** junior BA who can open a notebook, not someone who will ship a production service  
**Goal:** automate the work you already do in Excel — clean, join, KPI, light chart, pull a public API — and talk about it without pretending to be a developer.

**Teaching companies used throughout (illustrative)**

| Company | Sector | Typical Python work |
|---|---|---|
| **ShopEase** | E-commerce | Clean returns CSV, weekly GMV / refund KPI |
| **NovaBank** | Retail bank | Join applications to bureau files, TAT tables |
| **MediCare+** | Healthcare | Appointment no-show flags (no patient names in exports) |
| **ShieldSure** | Insurance | Claims aging from two ops extracts |

**Numbers** are **illustrative**. Do not quote them as company facts.

**Your interview stance**

> I use Python to make a repeatable analyst workflow: read files, clean, join, group, write a KPI table. I am not applying for a backend role. When I use GenAI to draft code, I still verify grain, joins, and totals against a known number.

---

## Definition

**Python for an analyst** is a scripting habit: pandas for tables, a little numpy for numeric arrays, openpyxl / pandas for Excel, requests for JSON APIs, and matplotlib or seaborn for a chart you would otherwise screenshot from Excel.

It is not object-oriented design, not FastAPI, not pytest pyramids. If you can replace a Monday morning of copy-paste with a script you re-run, you are in scope.

## Why it matters

Excel breaks at ~100k messy rows, at two files that need a `merge`, and at “I did this by hand last week and cannot remember the filter.” ShopEase returns arrive as a vendor CSV with extra spaces in `Size `. NovaBank ops sends applications in one extract and bureau in another. The BA who can join them, keep `application_id` as the grain, and email a KPI table is useful. The BA who recites list comprehensions is not.

## Weak vs strong

| Weak | Strong |
|---|---|
| “I know pandas” | “I cleaned ShopEase returns: trim reason, parse dates, drop test orders, then groupby reason” |
| Pastes GenAI code untested | Drafts with GenAI, then checks row count and SUM vs Finance |
| Secrets in the notebook | Env var or a local ignored config; never commits a key |
| Writes a class for a CSV | Ten lines: `read_csv` → clean → `to_excel` |
| Chart with no question | One bar: refund rate by reason, n labelled |
| `merge` without checking duplicates | Names grain; `validate='1:1'` or inspect `duplicated()` |

---

## What you actually use (BA toolkit)

1. **pandas** — DataFrame = a spreadsheet in memory. `read_csv`, `read_excel`, `head`, `info`, `fillna`, `drop_duplicates`, `groupby`, `merge`, `loc` filters, `to_excel`.
2. **numpy (basics)** — `np.where` for a vectorised flag; `np.nan` awareness. You do not need broadcasting theory.
3. **CSV / Excel** — encoding (`utf-8` vs `cp1252`), header row, dtypes (`reason` as string so `01` does not become `1`).
4. **Cleaning** — strip whitespace, unify case, parse dates, map “DELIVRD” → “DELIVERED”, drop test SKUs, flag NULLs.
5. **Filtering** — `df[df['status'] == 'DELIVERED']`; combine with `&` and parentheses.
6. **groupby** — same idea as SQL `GROUP BY`: `df.groupby('region', as_index=False)['gmv'].sum()`.
7. **merge** — SQL JOIN. `how='left'` keeps the left file. Always check row count before vs after.
8. **datetime** — `pd.to_datetime`, `.dt.to_period('W')` or `'M'` for weekly / monthly grains.
9. **Basic viz** — one chart that answers one question; save PNG for the slide. Not a dashboard product.
10. **API + JSON** — `requests.get`, `response.json()`, then `pd.json_normalize` into a table. Public APIs only in interviews unless the company gives a sandbox.

**Mental model:** every pandas pipeline is SQL you already know — SELECT columns, WHERE filter, JOIN merge, GROUP BY groupby, ORDER BY sort_values.

| SQL you already write | pandas |
|---|---|
| `SELECT col` | `df[["col"]]` |
| `WHERE status = 'DELIVERED'` | `df[df["status"] == "DELIVERED"]` |
| `INNER JOIN` / `LEFT JOIN` | `merge(..., how="inner")` / `how="left"` |
| `GROUP BY region` | `groupby("region", as_index=False)` |
| `HAVING COUNT(*) > 100` | `.loc[lambda x: x["orders"] > 100]` after agg |
| `ORDER BY gmv DESC LIMIT 5` | `sort_values("gmv", ascending=False).head(5)` |
| `CASE WHEN …` | `np.where` or `df.loc[mask, "flag"] = 1` |
| `COUNT(DISTINCT order_id)` | `df["order_id"].nunique()` |

### Cleaning, files, datetime, viz — what interviewers poke

**Cleaning order I actually use.** Profile (`head`, `isna().sum()`, `value_counts`) → types → strip/case → dates and numbers → drop test/duplicate keys → *then* the business flag. If I flag auto-approve before trimming `Size `, the count is wrong and I will not know why.

**CSV vs Excel.** CSV has no types: `01` becomes `1` unless I pass `dtype={"reason_code": str}`. Excel has hidden sheets, merged headers, and a filter someone left on. I `read_excel(sheet_name=..., header=0)` and I print `shape` immediately. Encoding: if ShopEase India vendor files mojibake, I retry `encoding="utf-8-sig"` or `cp1252` — I say that out loud rather than guessing.

**Filtering.** Use `&` / `|` with parentheses: `(df["reason"] == "Size") & (df["amount"] < 2000)`. Do not write `and` between Series. Filter *copies* for a branch (`june = apps[...].copy()`) so you do not get SettingWithCopy surprises in a live task.

**Datetime.** `errors="coerce"` turns garbage into `NaT` — I count those; I do not `fillna` with today. Week grain needs a defined week start (`W-SUN` vs Monday). IST vs UTC is the same trap as SQL `placed_at`. Fiscal month is a mapping, not `.dt.month`.

**numpy basics.** I use it as a helper, not a library to recite: `np.where(df["amount"] > 10000, "OTP", "NO_OTP")` for a NovaBank rule flag; `np.nanmean` if I must average and I have already decided NULLs should be skipped. I still prefer pandas `clip` / boolean columns when the team reads Excel.

**Basic viz.** One question, one chart, labelled n. Bar for rank (refund reason). Line for a weekly KPI. I `savefig` a PNG for the slide; I do not live-demo twenty seaborn themes. If the interviewer wants a dashboard, I say Power BI — Python is the extract.

**Laptop talk-track (live task).** Restate grain → `read_*` → `shape` vs expected → clean → recon `sum`/`nunique` → result. Same seven steps as SQL; different spelling.

---

## How a BA uses Python *with* GenAI

GenAI is a junior pair-programmer. You still own the metric.

**Workflow I would describe**

1. **I write the contract first:** grain, filters, output columns, one recon number (“Finance said 12,400 delivered orders in June”).
2. **I ask GenAI to draft** the pandas, not the business rule. Prompt includes column names and the join key.
3. **I verify:** `len(df)`, `df['order_id'].nunique()`, `df['gmv'].sum()` vs the known number.
4. **I read the merge.** If row count exploded, I look for a many-to-many — same fan-out as SQL.
5. **I keep the prompt and the checks in comments** so next week’s me can rerun it.

**What I never do.** Paste production data into a public chatbot. Paste API keys into the prompt. Ship generated code I have not run on a 20-row sample.

**Prompt shape I would actually type** (column names only, no customer rows):

> Grain is one row per `return_id`. Columns: `return_id`, `order_id`, `reason`, `payment_type`, `amount`, `requested_at`, `sku`. Trim `reason`, parse dates, drop SKUs starting TEST, flag prepaid Size under 2000. Print row count in/out and `auto_approve_flag` sum. Do not invent columns.

Then I run it and compare to a hand COUNTIFS on 20 rows. If GenAI used `inner` merge on returns, I catch it when delivered orders disappear from the denominator.

---

## Safety: no secrets in notebooks

| Risk | BA rule |
|---|---|
| API keys, DB passwords, tokens | Environment variable or a local `.env` that is gitignored. Never a cell that says `API_KEY = "sk-..."`. |
| Customer email, PAN, UHID | Aggregate or hash in the export; MediCare+ notebooks do not leave the laptop with names. |
| Sharing `.ipynb` | Notebooks store *outputs*. Clear output before you attach to email if the sample had PII. |
| GenAI | Dummy column names in the prompt if the real file is sensitive; run the code on your machine. |

If an interviewer asks how you call an internal API, the strong answer is: “Sandbox URL, token from a vault or env, never committed, and I would not print the header in logs.”

---

## Four worked scripts

Illustrative ShopEase / NovaBank files. Run in a folder that contains the CSVs. Comments are the talk-track, not decoration.

### Script 1 — Clean a ShopEase returns file

**Business question.** How many prepaid Size returns under ₹2,000 are eligible for auto-approve after we fix dirty reason codes?

```python
import pandas as pd

raw = pd.read_csv("shopease_returns.csv")

df = raw.copy()
df["reason"] = df["reason"].astype(str).str.strip().str.title()
df["payment_type"] = df["payment_type"].astype(str).str.strip().str.upper()
df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
df["requested_at"] = pd.to_datetime(df["requested_at"], errors="coerce")

df = df[df["order_id"].notna()]
df = df[~df["sku"].astype(str).str.upper().str.startswith("TEST")]
df = df.drop_duplicates(subset=["return_id"])

eligible = (
    (df["reason"] == "Size")
    & (df["payment_type"] == "PREPAID")
    & (df["amount"] < 2000)
)
df["auto_approve_flag"] = eligible.astype(int)

print("rows in:", len(raw), "rows out:", len(df))
print("eligible:", int(df["auto_approve_flag"].sum()))
df.to_excel("shopease_returns_clean.xlsx", index=False)
```

**Insight.** Cleaning is the requirement. `Size ` with a trailing space would have missed the rule in Excel COUNTIFS too. I spot-check five eligible rows before I send the count to the PO.

### Script 2 — Join two CSVs (NovaBank applications + bureau)

**Business question.** How many June applications have no bureau pull — the LEFT JOIN question, in pandas?

```python
import pandas as pd

apps = pd.read_csv("novabank_applications.csv", parse_dates=["submitted_at"])
bureau = pd.read_csv("novabank_bureau.csv", parse_dates=["pulled_at"])

june = apps[apps["submitted_at"].dt.to_period("M") == "2026-06"].copy()
print("june applications:", len(june), "unique ids:", june["application_id"].nunique())

# Grain check: bureau should be 1 row per application for this extract
dupes = bureau[bureau.duplicated("application_id", keep=False)]
if len(dupes):
    print("WARNING: duplicate bureau rows", dupes["application_id"].nunique())
    bureau = bureau.sort_values("pulled_at").drop_duplicates("application_id", keep="last")

merged = june.merge(
    bureau[["application_id", "score", "pulled_at"]],
    on="application_id",
    how="left",
    validate="1:1",
)

no_pull = merged[merged["pulled_at"].isna()]
print("no bureau pull:", len(no_pull))
merged.to_csv("novabank_june_apps_with_bureau.csv", index=False)
```

**Insight.** `how='left'` keeps applications with no pull — that *is* the stall. `validate='1:1'` fails loudly if I was about to fan-out scores. I would take `no_pull` to ops as a work list, not as a pie chart.

### Script 3 — Call a public API and parse JSON

**Business question.** For a ShopEase “rates on the ops slide” demo, pull a public FX rate and turn JSON into a one-row table. (Public API — no secrets.)

```python
import requests
import pandas as pd

url = "https://open.er-api.com/v6/latest/USD"
resp = requests.get(url, timeout=15)
resp.raise_for_status()
payload = resp.json()

if payload.get("result") != "success":
    raise RuntimeError("unexpected payload: " + str(payload.get("result")))

rates = payload["rates"]
row = {
    "as_of": payload.get("time_last_update_utc"),
    "base": payload.get("base_code"),
    "inr_per_usd": rates.get("INR"),
    "eur_per_usd": rates.get("EUR"),
}
table = pd.json_normalize(row)
print(table)
table.to_csv("fx_snapshot.csv", index=False)
```

**Insight.** I treat JSON as a tree: I print `payload.keys()` first, then I take only the fields the slide needs. I never log headers. If this were a *company* API, the token would come from an environment variable, not from a notebook cell.

### Script 4 — Produce a weekly ShopEase KPI table

**Business question.** What should the Monday ops email contain: orders, GMV, refund rate, late dispatch — by week?

```python
import pandas as pd
import matplotlib.pyplot as plt

orders = pd.read_csv("shopease_orders.csv", parse_dates=["placed_at", "promised_at", "dispatched_at"])
returns = pd.read_csv("shopease_returns.csv", parse_dates=["requested_at"])

delivered = orders[orders["status"].isin(["DELIVERED", "REFUNDED"])].copy()
delivered["week"] = delivered["placed_at"].dt.to_period("W-SUN").dt.start_time
delivered["late_flag"] = delivered["dispatched_at"] > delivered["promised_at"]

refunded_ids = set(returns.loc[returns["status"] == "REFUNDED", "order_id"])
delivered["refunded_flag"] = delivered["order_id"].isin(refunded_ids)

kpi = delivered.groupby("week", as_index=False).agg(
    orders=("order_id", "nunique"),
    gmv=("gmv", "sum"),
    late_orders=("late_flag", "sum"),
    refunded_orders=("refunded_flag", "sum"),
)
kpi["late_pct"] = kpi["late_orders"] / kpi["orders"]
kpi["refund_pct"] = kpi["refunded_orders"] / kpi["orders"]

print(kpi.tail(8))
kpi.to_excel("shopease_weekly_kpi.xlsx", index=False)

ax = kpi.set_index("week")["gmv"].plot(kind="line", title="ShopEase weekly GMV (illustrative)")
ax.set_ylabel("GMV")
plt.tight_layout()
plt.savefig("shopease_weekly_gmv.png")
```

**Insight.** The artefact is the table plus one line chart. I would say in the email: “Refund *order* rate is stable; check GMV refund rate separately if appliances moved.” I would not paste the DataFrame into Slack without the definitions in the footer.

---

## Numbered examples

1. **ShopEase** — trim `reason`, parse amounts, flag auto-approve (script 1).
2. **NovaBank** — left-merge applications to bureau; count NULL pulls (script 2).
3. **ShopEase** — public FX JSON to a snapshot CSV for an ops footnote (script 3).
4. **ShopEase** — weekly KPI workbook for the Monday mail (script 4).
5. **MediCare+** — same groupby pattern on appointments: no-show % by clinic; never write UHID into the PNG.
6. **ShieldSure** — merge FNOL extract to document-complete extract; aging buckets with `pd.cut`.
7. **ShopEase** — `drop_duplicates('email')` is a *policy* (which ID survives?), not a one-liner to run on production.
8. **NovaBank** — `np.where(amount > 10000, 'OTP', 'NO_OTP')` as a rule flag, then a count — helper column, not nested ifs.

---

## Scenario / Use case: Monday 9 a.m. ShopEase returns dump

**Context.** Vendor emails `returns_2026-08-24.csv`. Last week you spent 40 minutes in Excel. Interviewer: “How would you automate this?”

**What you do.** Save the file in a known folder. Run script 1. Confirm row count vs the vendor’s trailer (“5,002 rows”). Confirm eligible count vs last week’s order of magnitude. Write `shopease_returns_clean.xlsx` for QC. If GenAI drafted the script, you still print `value_counts()` on `reason` because `Damaged` vs `Damage` will silently drop.

**What goes wrong if ignored.** You demo a notebook that only works on *your* column names, or you commit a token, or you merge on `email` and duplicate GMV.

---

## 10 interview Q&As

**Q1. Why would a BA use Python instead of Excel?**  
**A:** When the steps must repeat weekly or the join is unsafe to do by hand. ShopEase returns: trim, type, flag, export. Excel is still where I spot-check. Python is the runbook.  
**Follow-up:** When would you *not*? — One-off 80-row UAT sample; I stay in Excel.

**Q2. What is a DataFrame, in one sentence?**  
**A:** A labelled table I can filter and aggregate like a SQL result — rows and columns with dtypes. pandas is the library; a DataFrame is the object.  
**Follow-up:** Series? — One column. I groupby a column, I get a Series unless I pass `as_index=False`.

**Q3. How do you join two CSVs without double-counting?**  
**A:** I name the grain, check `duplicated` on the key, then `merge(..., how='left', validate='1:1')` when that is the contract. NovaBank applications to bureau is the example I use. If validate fails, I stop — that is the fan-out trap.  
**Follow-up:** Many-to-one? — `validate='m:1'` when many orders point at one customer.

**Q4. Walk me through cleaning a dirty file.**  
**A:** Profile first: `head`, nulls, dtypes. Then strip, unify case, `to_datetime` / `to_numeric` with `errors='coerce'`, drop test rows, drop duplicate business keys, *then* the business flag. ShopEase `Size ` with a space is my standard story.  
**Follow-up:** What do you do with coerced NaT dates? — Count them, do not silently fill with today.

**Q5. groupby vs SQL GROUP BY?**  
**A:** Same idea. `df.groupby('region', as_index=False)['gmv'].sum()` is `SELECT region, SUM(gmv) GROUP BY region`. I still say the grain out loud.  
**Follow-up:** Multiple metrics? — `.agg(orders=('order_id','nunique'), gmv=('gmv','sum'))`.

**Q6. How do you handle dates?**  
**A:** `pd.to_datetime`, then `.dt` for week or month. Weekly KPI uses a week start I can explain (`W-SUN`). I ask timezone if `placed_at` is UTC and the business lives in IST.  
**Follow-up:** Fiscal year? — I do not guess; I map from a calendar file or a given FY start.

**Q7. How do you call an API and parse JSON?**  
**A:** `requests.get` with a timeout, `raise_for_status`, then `response.json()`. I print keys, then `json_normalize` into a table. Public FX is my demo; for internal APIs the token is an env var, never a cell.  
**Follow-up:** Nested lists? — I normalize the list I need; I do not flatten the whole payload into one mystery table.

**Q8. How do you use GenAI to write Python?**  
**A:** I specify grain, columns, and a recon number, ask for a draft, run it on a sample, check `nunique` and `sum`. I do not paste PII into the prompt. GenAI does not own refund rate; I do.  
**Follow-up:** What if the generated merge is wrong? — Row count vs left file; that check catches it.

**Q9. How do you keep secrets out of notebooks?**  
**A:** No keys in cells. `.env` gitignored, or the company’s vault. Clear notebook output before sharing if the sample had emails. MediCare+ — no UHID on a chart I attach to LinkedIn.  
**Follow-up:** What if the interviewer asks you to type a key? — I refuse and describe env-based config.

**Q10. Show me you can produce a weekly KPI.**  
**A:** Filter to the status set, stamp a week, flag late and refunded, `groupby` week with `nunique` orders and `sum` GMV, divide for rates, `to_excel`, one line chart. ShopEase Monday mail is the story — table first, chart second, definitions in the footer.  
**Follow-up:** Refund rate by orders vs GMV? — I can compute both; I would not mix them on one card.

---

## Notes

- Analyst Python is a repeatable pipeline: read → clean → join → group → export.
- Name grain before `merge`. Check row counts. That is the same discipline as SQL.
- GenAI drafts; you verify with a known total. No PII in prompts. No secrets in notebooks.
- Four artefacts worth practising: clean returns, left-join two CSVs, JSON to table, weekly KPI workbook.
- pandas ≈ SQL; numpy is a helper; matplotlib is a slide, not a product.
- Practice-case names only — do not fake a Python job at ShopEase.
- If you freeze, say the output table you need, then write the pandas that gets there.
