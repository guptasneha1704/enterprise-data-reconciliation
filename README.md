# Enterprise Data Reconciliation

An end-to-end Python pipeline that reconciles three inconsistent enterprise data sources into an audited US-dollar revenue report and a CFO dashboard.

*Capstone project completed during the Data Analytics Internship at Internship Studio.*

![CFO Dashboard](images/dashboard.png)

---

## Business Problem

A FinTech company sells digital products to customers across Europe. Customers pay in **euros (EUR)**, but the Chief Financial Officer reports to the board and auditors in **US dollars (USD)**.

The CFO's question:

> *How much genuine revenue, in US dollars, did we earn from our currently active customers, how did it change month by month, and which customers are worth the most to us?*

The required data was spread across three independent systems, each with hidden data-quality problems:

| Source | Contents | Data-quality problem |
|---|---|---|
| Accounts database (`.db`) | Customer accounts and status (Pending / Active / Suspended) | A **status history**, not a snapshot: one customer appears up to three times |
| Server logs (`.txt`) | 100,000 raw log lines | Transaction details are **buried in free text**; ~5% are failed (`ERROR`) transactions |
| Exchange-rate feed (`.csv`) | Daily EUR→USD rate for 2023 | **104 of 365 days have no rate** |

---

## Pipeline

```
 Accounts DB ──► Phase 1: SQL window function ──► df_active_users ──┐
                                                                     │
 Server logs ──► Phase 2: Regex extraction ─────► extracted_data ───┼──► Phase 3: Merge + USD ──► df_final ──► Phase 4: Dashboard
                                                                     │
 FX rates ─────► Forward-fill missing rates ─────────────────────────┘
```

### Phase 1: SQL extraction
- Used `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY updated_at DESC)` to keep only each customer's **latest** status.
- A naive `WHERE status = 'Active'` returns 17,582 rows; the correct result is **14,183** currently active customers (3,399 had since been suspended).

### Phase 2: Regex and unstructured data
- `ERROR` lines also read "Transaction processed", so they were identified by the **log-level token**, not the message text. **5,098** failed transactions were removed.
- A single vectorised `.str.extract()` regex pulled out Date, User ID, Product ID and Euro Value, giving **94,902** genuine transactions with zero unparsed rows.

### Phase 3: Financial reconciliation
- 28.5% of calendar days had no exchange rate. A naive inner join would have **silently dropped 26,984 transactions**.
- Missing rates were **forward-filled** with the last published rate, so no transaction was lost.
- Transactions were `LEFT`-joined to rates, then `INNER`-joined to active customers. `USD_Revenue = Euro_Value × EUR_to_USD`.

### Phase 4: Dashboard
- Total USD revenue by month and the Top 5 most valuable customers, built with Matplotlib and Seaborn.

---

## Results

| Metric | Value |
|---|---|
| Total genuine revenue | **$148.27M** (€134.96M) |
| Transactions in final report | 53,899 |
| Monthly revenue range | $11.4M – $12.8M |
| Transactions lost to missing rates | **0** (26,984 saved by forward-fill) |
| Pipeline runtime | ~2.4 seconds for 100,000 rows (requirement: < 2 minutes) |

### Every record accounted for

![Reconciliation](images/reconciliation.png)

| Step | Rows |
|---|---|
| Raw log lines | 100,000 |
| − Failed (`ERROR`) transactions | −5,098 |
| = Genuine transactions | 94,902 |
| − Lost to missing exchange rates | 0 |
| − Customer not currently active | −41,003 |
| **= Final report** | **53,899** |

---

## Key Findings

- **Stable revenue:** monthly revenue is consistent; February is lowest only because it has 28 days.
- **No customer-concentration risk:** the top five customers contribute a very small share of total revenue.
- **Audit red flag:** 22,380 genuine purchases came from accounts still in *Pending* status (never activated), indicating a possible onboarding control gap.
- **Data-feed anomaly:** the brief describes missing *weekend* rates, but profiling showed the gaps fall on **Fridays and Saturdays**, suggesting a one-day offset in the source feed.

---

## Tech Stack

`Python` · `Pandas` · `NumPy` · `SQL (SQLite)` · `Regex` · `Matplotlib` · `Seaborn` · `Jupyter`

---

## How to Run

```bash
git clone https://github.com/guptasneha1704/enterprise-data-reconciliation.git
cd enterprise-data-reconciliation
pip install -r requirements.txt
```

1. Place the three data files in the project folder (see [`data/README.md`](data/README.md)).
2. Open `enterprise_reconciliation.ipynb` in Jupyter or VS Code.
3. Run all cells.

---

## Author

**Sneha Gupta**: B.Tech Computer Science (Data Science), Hindustan College of Science and Technology

[LinkedIn](https://www.linkedin.com/in/sneha-gupta-385a6330b) · [GitHub](https://github.com/guptasneha1704)
