# Databricks Account Intelligence

Live news in. A renewal-risk call for every CRM account out.

[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)](https://databricks.com)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-0078D4?style=flat-square)](https://www.databricks.com/product/unity-catalog)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=flat-square&logo=delta&logoColor=white)](https://delta.io)
[![Medallion](https://img.shields.io/badge/Medallion_Architecture-1F2937?style=flat-square)](https://www.databricks.com/glossary/medallion-architecture)
[![Tavily](https://img.shields.io/badge/Tavily_API-00C244?style=flat-square)](https://tavily.com)
[![Llama 3.3 70B](https://img.shields.io/badge/Llama_3.3_70B-6C47FF?style=flat-square&logo=meta&logoColor=white)](https://ai.meta.com/llama/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Spark SQL](https://img.shields.io/badge/Spark_SQL-E25A1C?style=flat-square&logo=apachespark&logoColor=white)](https://docs.databricks.com/en/sql/)

A four-notebook medallion pipeline on Databricks. It searches Tavily for each CRM account, scores the articles with Llama 3.3 70B through `ai_query()`, and publishes two Unity Catalog Gold tables for an AI/BI dashboard and a Genie space.

Company names are real, so the search returns real articles. ARR, renewal dates, account owners, and health scores are synthetic. No business relationship with these companies is implied.

## 💡 Why this matters

- **The risk shows up late.** Budget cuts, breaches, and M&A sit in browser tabs until the renewal call.
- **The score is about the contract.** The model judges whether this customer can or will renew a software contract. A share-price move alone stays in the low band.
- **The answer is a table.** Genie and BI read `gold.account_360_summary` and `gold.account_signals_detail`, with the priority rule stored as four exact labels.

## 🏗 Architecture

One catalog, `account_intelligence`. Each search is kept. The scored table and the two serving tables are rebuilt from the latest account-and-URL set.

```mermaid
flowchart TB
  subgraph sources ["1 · Sources"]
    direction LR
    CRM["internal.accounts<br/>22 accounts · ARR · renewal · health"]
    TV["Tavily Search API<br/>news · 5 results · 90-day start_date"]
  end

  CRM -->|company name| TV

  subgraph bronze ["2 · Bronze · 02_bronze_tavily_ingestion · append"]
    direction LR
    VOL["bronze.tavily_raw<br/>JSONL snapshot per run"]
    BR["bronze.tavily_raw_news<br/>raw article rows"]
  end

  TV -->|JSON response| VOL
  VOL -->|append| BR

  subgraph silver ["3 · Silver · 03_silver_ai_enrichment · full refresh"]
    SV["silver.enriched_signals<br/>latest row per account + URL<br/>Llama 3.3 70B via ai_query"]
  end

  BR -->|dedup, then score| SV

  subgraph gold ["4 · Gold · 04_gold_account_360 · full refresh · CRM join"]
    direction LR
    SU["gold.account_360_summary<br/>1 row per account<br/>priority + top signal"]
    DE["gold.account_signals_detail<br/>1 row per relevant article<br/>full history"]
  end

  SV -->|relevant · last 90 days| SU
  SV -->|every relevant article| DE

  subgraph consumers ["5 · Workspace · not in this repo"]
    direction LR
    BI["AI/BI Dashboard"]
    GE["Genie Space"]
  end

  SU --> BI
  DE --> BI
  SU --> GE
  DE --> GE

  style sources fill:#F4F4F5,stroke:#D4D4D8,color:#18181B
  style bronze fill:#FFF7ED,stroke:#FDBA74,color:#18181B
  style silver fill:#F1F5F9,stroke:#CBD5E1,color:#18181B
  style gold fill:#FFFBEB,stroke:#FCD34D,color:#18181B
  style consumers fill:#ECFDF5,stroke:#6EE7B7,color:#18181B
```

| Layer | Grain | Write | What changes on that hop |
|---|---|---|---|
| **Source** · `01_setup.ipynb` | One CRM account | Seed is replaced with the same 22 rows | Commented catalog, four schemas, volume, `internal.accounts` |
| **Bronze** | One search hit | New JSONL file, then append | Title, URL, content, `published_date`, Tavily score, `bronze_created_at` |
| **Silver** | One account + URL | Table is replaced. This hop calls the model. | Non-articles dropped. Sentiment, risk, category, summary, action, `signal_date` |
| **Gold** | One account, and one article | Both tables replaced. No model call. | 90-day counts, `account_priority`, top signal. CRM attributes on every article. |

`internal.accounts` is the search key at ingest and the attribute source at Gold. Silver keeps a row only when that account is still in the CRM. A Lakeflow job in the workspace runs the notebooks. The job, the dashboard, and the Genie space are not files in this folder.

## ✨ Key capabilities

| Capability | What it does |
|---|---|
| **Live ingestion** | One Tavily news search per account. JSONL snapshot in a Unity Catalog volume. Append-only Delta. |
| **LLM enrichment** | `ai_query()` on `databricks-meta-llama-3-3-70b-instruct`. Sentiment, relevance, event date, risk 1–10, category, executive summary, next action. |
| **Priority triage** | First match wins on renewal window, CRM health, and recent negative articles. |
| **Two serving tables** | One row per account, plus every relevant article joined back to CRM attributes. |
| **Genie-ready metrics** | Table comments, CRM column comments, and comments on the Gold summary metrics the rules depend on. |

Priority values are stored exactly as:

| `account_priority` | Rule, top to bottom |
|---|---|
| `Critical - Renewal at Risk` | Renewal within 90 days, health below 75, and at least one negative article with risk 7 or higher |
| `High - Monitor Closely` | Health below 75, or one such article, or at least two negative articles |
| `Expansion Opportunity` | Health 80 or higher, at least three positive articles, and zero negative articles |
| `Healthy / Stable` | Everything else |

Only relevant articles with `signal_date` in the last 90 days enter the summary counts. News alone cannot mark an account Critical. The detail table keeps older relevant articles, so filter it on `signal_date` when comparing it to the summary.

The top signal on the summary row is the highest `risk_score` in that window, then the higher Tavily relevance score.

## 🧱 Data architecture

| Layer | Notebook | Target | Key logic | Purpose |
|---|---|---|---|---|
| **Setup / CRM** | `01_setup.ipynb` | Catalog `account_intelligence`. Schemas `internal`, `bronze`, `silver`, `gold`. Volume `bronze.tavily_raw`. Table `internal.accounts`. | Commented schemas, volume, and CRM columns. 22-row synthetic seed. | Governance shell and the account source. |
| **Bronze** | `02_bronze_tavily_ingestion.ipynb` | `bronze.tavily_raw_news` | News search, `start_date` 90 days back, up to 5 results, JSONL in the volume, Delta append. | Raw, replayable landing. |
| **Silver** | `03_silver_ai_enrichment.ipynb` | `silver.enriched_signals` | Dedup on account + URL. Drop video, social, blog, and stock-quote URLs. `ai_query()`, `from_json()`, `signal_date`. | One structured signal per account and URL. |
| **Gold** | `04_gold_account_360.ipynb` | `gold.account_360_summary`, `gold.account_signals_detail` | 90-day relevant aggregate, priority `CASE`, top signal, CRM join. | Current snapshot for BI and Genie. |

Bronze keeps every snapshot. A Tavily `start_date` prefers the last 90 days. Undated pages can still come back. Silver parses dates like `Tue, 11 Mar 2025 17:00:00 GMT`. When that parse misses, the article date falls back to the first day that URL was seen. `signal_date` is the earlier of the extracted event date and the article date. A missing event date keeps the article date.

Each layer has one pipeline timestamp, shifted to `Asia/Jerusalem`: `bronze_created_at`, `silver_created_at`, `gold_updated_at`.

<details>
<summary><strong>CRM seed — 22 accounts</strong></summary>

| Company | Industry | Tier | Region |
|---|---|---|---|
| NVIDIA | Semiconductors & AI | Strategic | NA |
| Check Point Software | Cybersecurity | Strategic | IL |
| monday.com | SaaS / Work OS | Enterprise | IL |
| CrowdStrike | Cybersecurity | Strategic | NA |
| Palo Alto Networks | Cybersecurity | Strategic | NA |
| Cloudflare | Cloud & Networking | Enterprise | NA |
| Datadog | Observability | Enterprise | NA |
| ServiceNow | Enterprise SaaS | Strategic | NA |
| Stripe | FinTech | Strategic | EMEA |
| Shopify | E-Commerce | Enterprise | NA |
| Siemens | Industrial Tech | Strategic | EMEA |
| SAP | Enterprise SaaS | Strategic | EMEA |
| ASML | Semiconductors | Strategic | EMEA |
| Adyen | FinTech | Enterprise | EMEA |
| Spotify | Media & Tech | Enterprise | EMEA |
| JFrog | DevTools | Mid-Market | IL |
| Taboola | AdTech | Mid-Market | IL |
| Atlassian | DevTools | Mid-Market | NA |
| Palantir | AI & Analytics | Enterprise | NA |
| Wix | SaaS / Web Builder | Enterprise | IL |
| Cato Networks | Cybersecurity | Enterprise | IL |
| Adobe | Enterprise SaaS | Strategic | NA |

Region is a sales territory: `NA`, `IL`, or `EMEA`. Tier is `Strategic`, `Enterprise`, or `Mid-Market`.

</details>

<details>
<summary><strong>Model output and table columns</strong></summary>

The model returns one JSON object per article. `responseFormat` is `json_object`. `temperature` is `0.1`. `max_tokens` is `350`.

| Field | Meaning |
|---|---|
| `sentiment` | `positive`, `neutral`, or `negative` for the customer's business |
| `is_relevant` | A specific event about this company. Quote pages, generic risk lists, and articles about another company stay out of Gold. |
| `event_date` | When the event happened, or null when the text does not say |
| `risk_score` | Integer 1–10 for renewal risk. 1–3 includes a share move or analyst note on its own. 9–10 is a threat to the company. |
| `signal_category` | `financial`, `product_launch`, `m_and_a`, `security_incident`, `regulatory`, `partnership`, `other` |
| `executive_summary` | One sentence for the account executive |
| `recommended_action` | One next step tied to the event |

`gold.account_360_summary` carries CRM attributes plus `days_to_renewal`, `internal_health_score`, signal counts, `avg_external_risk_score`, `max_external_risk_score`, `account_priority`, the top-signal columns, and `gold_updated_at`. An average or max of `0` means the account has no qualifying article in the window.

`gold.account_signals_detail` is one relevant article per row: CRM attributes, `sentiment`, `risk_score`, `signal_category`, title, summary, action, `url`, raw `published_date`, `signal_date`, and `gold_updated_at`.

Bronze search excludes `youtube.com`, `tipranks.com`, `note.com`, `medium.com`, `substack.com`, `reddit.com`, `stocktwits.com`, `x.com`, `twitter.com`, `facebook.com`, and `linkedin.com`. Silver applies that domain list again and also drops quote URLs on Investing, Yahoo Finance, TradingView, MarketWatch, Nasdaq, MarketBeat, and StockAnalysis.

</details>

## 📂 Repository

```text
databricks-account-intelligence/
├── 01_setup.ipynb                      Catalog, schemas, volume, CRM seed
├── 02_bronze_tavily_ingestion.ipynb    Tavily → JSONL → bronze.tavily_raw_news
├── 03_silver_ai_enrichment.ipynb       Dedup, URL filters, ai_query, signal_date
├── 04_gold_account_360.ipynb           Summary, detail, column comments
├── README.md
├── .gitignore                          .env and .DS_Store
└── scripts/
    └── manual_tavily_check.ipynb       Optional secret and API check
```

## 📊 Dashboard and analytics

Both surfaces read the Gold tables. The AI/BI dashboard and the Genie space, including its business instructions and verified SQL examples, live in the workspace.

### Executive overview

`gold.account_360_summary`. One row per account: ARR, days to renewal, health, signal counts, priority, and the highest-risk article.

This folder has no dashboard image yet.

<!--
![Executive overview](docs/dashboard-executive-overview.png)
-->

Drop the export at `docs/dashboard-executive-overview.png` and uncomment the line above.

### Signal details

`gold.account_signals_detail`. Article-level drill-down with industry, region, tier, category, and `signal_date`.

This folder has no dashboard image yet.

<!--
![Signal details](docs/dashboard-signal-details.png)
-->

Drop the export at `docs/dashboard-signal-details.png` and uncomment the line above.

Ask the Genie space which renewals are at risk, or run:

```sql
SELECT company_name, arr_usd, days_to_renewal,
       account_priority, top_signal_summary
FROM account_intelligence.gold.account_360_summary
WHERE account_priority = 'Critical - Renewal at Risk'
ORDER BY days_to_renewal;
```

## 🚀 Quickstart

| Requirement | Details |
|---|---|
| **Workspace** | Unity Catalog. Serverless compute or Databricks Runtime 15.4 LTS+. `ai_query()` needs both the runtime and a Foundation Model endpoint. |
| **Tavily** | API key from [tavily.com](https://tavily.com) |
| **Model** | `databricks-meta-llama-3-3-70b-instruct` available in the workspace region |

1. **Clone and import.** Repos or Git Folders.

   ```bash
   git clone https://github.com/itamarbo/databricks-account-intelligence.git
   ```

2. **Store the API key in Databricks Secrets.**

   ```bash
   databricks secrets create-scope account_intelligence
   databricks secrets put-secret account_intelligence tavily_api_key
   ```

   Bronze reads it at runtime:

   ```python
   api_key = dbutils.secrets.get(
       scope="account_intelligence",
       key="tavily_api_key"
   )
   ```

3. **Optional check.** Run `scripts/manual_tavily_check.ipynb` to confirm the secret before ingestion. `01_setup.ipynb` also checks DNS and HTTPS to `api.tavily.com`.

4. **Run the notebooks in order.**

   ```mermaid
   flowchart LR
     A[01_setup] --> B[02_bronze_tavily_ingestion]
     B --> C[03_silver_ai_enrichment]
     C --> D[04_gold_account_360]
   ```

   | Notebook | On a re-run |
   |---|---|
   | `01_setup.ipynb` | Replaces `internal.accounts` with the same 22-row seed. |
   | `02_bronze_tavily_ingestion.ipynb` | Appends a new JSONL snapshot. It does not call the model. |
   | `03_silver_ai_enrichment.ipynb` | Rebuilds `silver.enriched_signals` and calls `ai_query()` for every deduplicated article. This is the costly step. |
   | `04_gold_account_360.ipynb` | Rebuilds both Gold tables from Silver. It does not call the model. `days_to_renewal` is computed at this build. |

5. **Open the Gold table, the dashboard, or the Genie space.**

## 🔐 Design decisions and governance

**Unity Catalog is the contract.** One catalog, `account_intelligence`. Schema comments on `internal`, `bronze`, `silver`, and `gold`. A commented volume, `bronze.tavily_raw`. Every CRM column is commented. `silver.enriched_signals` and both Gold tables have table comments. The summary metrics that drive triage — counts, both risk aggregates, ARR, days to renewal, and `account_priority` — have column comments for Genie.

**Bronze is an audit log. Silver dedupes. Gold is a snapshot.** Each Tavily run writes a timestamped JSONL file and appends `bronze.tavily_raw_news`. Silver keeps the latest row per `account_id` and `url`, including when one article names two customers. Gold is `CREATE OR REPLACE`, so consumers always read the current 90-day picture. Scoring only new URLs is a roadmap item. Today, notebook 03 sends the full deduplicated set to the model.

**Cost and failure stay narrow.** `search_depth` is `basic`, `max_results` is 5, and raw page content is off. Calls are paced at 300 ms. Non-article domains are dropped before `ai_query()`. The Tavily key is a secret, read with `dbutils.secrets.get`, and it is not in the notebooks or in git. The query sent to Tavily is the company name plus the news terms. ARR, health, and owner stay in Databricks. Inference uses a workspace Foundation Model endpoint, so there is no separate model key and no serving cluster to run.

## 🗺 Roadmap

| Status | Item | Where it stands |
|---|---|---|
| ✅ **In repo** | Unity Catalog setup | Catalog, four schemas, volume, CRM seed, comments |
| ✅ **In repo** | Bronze ingestion | Tavily to JSONL to append-only Delta |
| ✅ **In repo** | LLM enrichment | Llama 3.3 70B structured extraction |
| ✅ **In repo** | Account 360 | Summary, detail, and the priority rules |
| ☁️ **Workspace** | Lakeflow Job | Orchestration on serverless. Not exported here. |
| ☁️ **Workspace** | AI/BI Dashboard | Visuals on the Gold tables. Not exported here. |
| ☁️ **Workspace** | Genie Space | Instructions and verified SQL on the Gold tables. Not exported here. |
| 🔲 **Next** | Declarative Automation Bundles | Job and dashboard as code |
| 🔲 **Next** | Incremental enrichment | Send only new articles to the model |
| 🔲 **Next** | Lakeflow Pipelines | Expectations and monitoring |
| 🔲 **Next** | CRM writeback | Push insights to Salesforce or HubSpot |
| 🔲 **Next** | Real-time alerts | Notify on high-risk account changes |

## Troubleshooting

<details>
<summary><strong>Tavily returns HTTP 401 or 403</strong></summary>

- Confirm scope `account_intelligence` and key `tavily_api_key`.
- Regenerate an expired key at [tavily.com](https://tavily.com).
- Run the HTTPS check in `01_setup.ipynb` if `api.tavily.com` is blocked.

</details>

<details>
<summary><strong><code>ai_query()</code> fails or returns JSON that will not parse</strong></summary>

- Foundation Model APIs must be enabled.
- The endpoint name in the notebook is `databricks-meta-llama-3-3-70b-instruct`.
- Use serverless compute or Databricks Runtime 15.4 LTS+. The model runs on a serving endpoint.

</details>

<details>
<summary><strong>Catalog or schema not found</strong></summary>

- Run `01_setup.ipynb` first.
- Unity Catalog has to be enabled on the workspace.
- The principal needs `CREATE CATALOG` and `CREATE SCHEMA`.

</details>

## Resources

| | |
|---|---|
| Unity Catalog | [docs.databricks.com/data-governance](https://docs.databricks.com/en/data-governance/) |
| `ai_query` | [docs.databricks.com/sql/language-manual/functions/ai_query](https://docs.databricks.com/en/sql/language-manual/functions/ai_query.html) |
| Tavily API | [docs.tavily.com](https://docs.tavily.com) |
| Medallion architecture | [databricks.com/glossary/medallion-architecture](https://www.databricks.com/glossary/medallion-architecture) |
| Genie | [docs.databricks.com/genie](https://docs.databricks.com/en/genie/) |
