<div align="center">

<br/>

# ⚡ Databricks Account Intelligence Platform

<br/>

[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://databricks.com)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=for-the-badge&logo=delta&logoColor=white)](https://delta.io)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-0078D4?style=for-the-badge)](https://www.databricks.com/product/unity-catalog)
[![Llama 3.3](https://img.shields.io/badge/Llama_3.3_70B-6C47FF?style=for-the-badge&logo=meta&logoColor=white)](https://ai.meta.com/llama/)
[![Tavily](https://img.shields.io/badge/Tavily_API-00C244?style=for-the-badge)](https://tavily.com)

<br/>

### Turn CRM accounts into AI-enriched intelligence — automatically

A four-notebook **Medallion Architecture** pipeline on Databricks that pulls live web signals<br/>for every enterprise account, runs **LLM inference** to extract structured insights,<br/>and delivers a prioritized **Account 360** view for sales teams, Genie, and BI.

<br/>

[**Get Started »**](#-quick-start) · [Architecture](#-architecture) · [Pipeline Details](#-pipeline-deep-dive) · [Roadmap](#-roadmap)

<br/>

---

</div>

> **About the data:** the CRM data is synthetic. Company names are real so that the news search returns real articles, but every ARR figure, renewal date, account owner, and health score is invented. No business relationship with these companies is implied.

<br/>

## 💡 The Problem & The Solution

<table>
<tr>
<td width="50%" valign="top">

### ❌ Before

- Account data lives only in the CRM — static, inward-looking
- Market signals are trapped in browser tabs and Slack threads
- Account Executives discover risks **after** the renewal call
- No structured way to prioritize which accounts need attention now

</td>
<td width="50%" valign="top">

### ✅ After

- Every account is enriched with **live web intelligence** automatically
- LLMs extract sentiment, risk scores, and recommended actions
- A single **Account 360** table surfaces the accounts that matter most
- Databricks Genie lets anyone ask _"Which renewals are at risk?"_ in plain English and get verified SQL answers and charts

</td>
</tr>
</table>

<br/>

## ✨ What It Does

<table>
<tr>
<td align="center" width="25%">
<br/>
<h3>📡</h3>
<h4>Live Ingestion</h4>
<p>Searches Tavily for business news, earnings, launches, M&A, and risk signals for each account</p>
</td>
<td align="center" width="25%">
<br/>
<h3>🧠</h3>
<h4>LLM Enrichment</h4>
<p>Llama 3.3 70B scores sentiment, risk (1–10), signal category, and writes an executive summary per article</p>
</td>
<td align="center" width="25%">
<br/>
<h3>🎯</h3>
<h4>Smart Prioritization</h4>
<p>Automatic triage: <em>Critical — Renewal at Risk</em>, <em>High — Monitor</em>, <em>Expansion Opportunity</em>, or <em>Stable</em></p>
</td>
<td align="center" width="25%">
<br/>
<h3>💬</h3>
<h4>Genie Space</h4>
<p>Natural-language Q&A over Gold tables with curated business instructions, verified SQL examples, and instant charts</p>
</td>
</tr>
</table>

<br/>

## 🏗 Architecture

<div align="center">

```
                      ╔══════════════════════════════════════════════════════╗
                      ║            I N T E R N A L   C R M                  ║
                      ║   22 Enterprise Accounts · ARR · Renewals · Health  ║
                      ╚═════════════════════════╦════════════════════════════╝
                                                ║
           ┌────────────────────────────────────────────────────────────────┐
           │  📓 01_setup                                                  │
           │  Unity Catalog  ·  4 Schemas  ·  Volume  ·  Column Comments   │
           └────────────────────────────────┬───────────────────────────────┘
                                            │
      ╭─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─╮
      │       M E D A L L I O N             │      A R C H I T E C T U R E   │
      ╰─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─╯
                                            │
                                            ▼
           ┌────────────────────────────────────────────────────────────────┐
           │  🥉 B R O N Z E   02_bronze_tavily_ingestion                  │
           │                                                                │
           │  Tavily REST API  ──►  JSONL snapshots (Volume)                │
           │  Per-account news search  ──►  Delta table append              │
           │  Fields: title, url, content, published_date, relevance_score  │
           └────────────────────────────────┬───────────────────────────────┘
                                            │
                                            ▼
           ┌────────────────────────────────────────────────────────────────┐
           │  🥈 S I L V E R   03_silver_ai_enrichment                     │
           │                                                                │
           │  Dedup by account+URL  ──►  ai_query() with Llama 3.3 70B     │
           │  Extracts: sentiment · risk_score · signal_category            │
           │            executive_summary · recommended_action              │
           └────────────────────────────────┬───────────────────────────────┘
                                            │
                                            ▼
           ┌────────────────────────────────────────────────────────────────┐
           │  🥇 G O L D   04_gold_account_360                             │
           │                                                                │
           │  account_360_summary  ─── One row per account (executive view) │
           │   ├── CRM data + aggregated signals + priority triage          │
           │   └── Top signal with summary & recommended action             │
           │                                                                │
           │  account_signals_detail ── Article-level drill-down            │
           │   └── Every signal joined with CRM attributes                  │
           └────────────────────────────────────────────────────────────────┘
                            │                              │
                     ┌──────┘                              └──────┐
                     ▼                                            ▼
              ┌─────────────┐                           ┌──────────────┐
              │ 💬 Genie    │                           │ 📊 AI/BI     │
              │   (Agent)   │                           │  Dashboards  │
              └─────────────┘                           └──────────────┘
```

</div>

<br/>

## 📓 Pipeline Deep Dive

<details>
<summary><h3>📓 01 — Setup & Governance</h3></summary>
<br/>

Creates the full Unity Catalog structure with metadata-first design:

| Object | Name | Purpose |
|:--|:--|:--|
| **Catalog** | `account_intelligence` | Top-level namespace |
| **Schema** | `internal` | CRM accounts, ARR, renewals |
| **Schema** | `bronze` | Raw ingested Tavily data |
| **Schema** | `silver` | Deduplicated, LLM-enriched signals |
| **Schema** | `gold` | Business-ready Account 360 views |
| **Volume** | `bronze.tavily_raw` | Landing zone for JSONL snapshots |

Seeds `internal.accounts` with **22 synthetic CRM accounts** spanning cybersecurity, SaaS, fintech, cloud, and industrial tech across NA, IL, and EMEA regions:

| Company | Industry | Tier | Region |
|:--|:--|:--|:--|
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

All four schemas, the volume, and every column of the CRM table carry a SQL `COMMENT`, so that Databricks Genie and other users can interpret the business context.

</details>

<details>
<summary><h3>📓 02 — Bronze: Tavily Web Ingestion</h3></summary>
<br/>

For each account in the CRM, the notebook:

1. Builds a targeted search query: `"<company>" business news earnings OR product launch OR acquisition OR risk`
2. Calls the **Tavily REST API** (`search_depth: basic`, `topic: news`, last 90 days, up to 5 results per account), excluding video, social, and blog sites
3. Writes raw results as a timestamped **JSONL snapshot** to the Unity Catalog Volume
4. Appends to `bronze.tavily_raw_news` Delta table with `source_file` and `bronze_created_at` metadata

**Key design choices:**
- **JSONL + Delta append** — raw data is never overwritten; every snapshot is fully auditable
- **Israel timezone** (`Asia/Jerusalem`) throughout — timestamps match the team's working hours
- **Rate limiting** — 300ms sleep between API calls to stay within Tavily quotas
- **Databricks Secrets** — key is retrieved at runtime via `dbutils.secrets.get`, never hardcoded or exposed in logs

</details>

<details>
<summary><h3>📓 03 — Silver: LLM Enrichment</h3></summary>
<br/>

This is where raw web text becomes structured intelligence:

1. **Deduplication** — `ROW_NUMBER()` over account and URL keeps the freshest version of each article. An article that mentions two customers counts for both
2. **LLM Inference** — Databricks `ai_query()` calls **Llama 3.3 70B Instruct** with a carefully engineered prompt
3. **JSON Parsing** — `from_json()` extracts the structured output into typed columns
4. **Source Filter** — Videos, social posts, blogs, and stock quote pages are removed before the LLM call
5. **Signal Date** — `signal_date` is the date of the event itself when the LLM can find it in the text. Otherwise it is the article date, because a search result date can be the last page update rather than the original publication

The LLM returns a JSON object with seven fields per article:

| Field | Type | Description |
|:--|:--|:--|
| `sentiment` | `positive / neutral / negative` | Overall tone of the article for this account |
| `is_relevant` | Boolean | Whether the article reports a specific event about this company. Only relevant articles reach Gold |
| `event_date` | Date | When the event happened |
| `risk_score` | `1–10` | Risk to the contract renewal, not to investors. A share price move alone scores 1–3 |
| `signal_category` | Enum | `financial`, `product_launch`, `m_and_a`, `security_incident`, `regulatory`, `partnership`, `other` |
| `executive_summary` | String | One-sentence briefing for an Account Executive |
| `recommended_action` | String | Specific next step tied to the event |

**Model config:** `temperature: 0.1` for more consistent output, `max_tokens: 350`, `responseFormat: json_object`

</details>

<details>
<summary><h3>📓 04 — Gold: Account 360</h3></summary>
<br/>

Produces **two Gold tables** that power dashboards and Genie:

#### `gold.account_360_summary` — Executive View

One row per account. Joins CRM data with aggregated signal metrics and applies **priority triage logic**:

```
┌──────────────────────────────────────────────────────────────────┐
│                     PRIORITY TRIAGE RULES                        │
├──────────────────────────────────────────────────────────────────┤
│  🔴 Critical — Renewal at Risk                                   │
│     Renewal ≤ 90 days AND internal health score < 75             │
│     AND at least 1 negative article with risk ≥ 7                │
│                                                                  │
│  🟠 High — Monitor Closely                                       │
│     Internal health score < 75                                   │
│     OR at least 1 negative article with risk ≥ 7                 │
│     OR at least 2 negative articles                              │
│                                                                  │
│  🟢 Expansion Opportunity                                        │
│     Internal health score ≥ 80 AND positive signals ≥ 3          │
│     AND zero negative signals                                    │
│                                                                  │
│  ⚪ Healthy / Stable                                              │
│     Everything else                                              │
└──────────────────────────────────────────────────────────────────┘
```

Rules are evaluated top to bottom, and only relevant events from the **last 90 days** count. News alone never makes an account Critical: a close renewal and weak internal health must support it.

**Columns include:** ARR, days to renewal, internal health score, signal counts (positive/neutral/negative/high-risk), avg & max risk scores, top signal summary, recommended action, and the computed priority.

#### `gold.account_signals_detail` — Drill-Down View

Every relevant article joined with CRM attributes — lets analysts filter by industry, region, tier, or signal category. It keeps the full history, so filter on `signal_date` to match the 90-day counts in the summary.

Both tables have a table-level `COMMENT`, and the key metrics in the summary table have column-level `COMMENT`s for Genie.

</details>

<br/>

## 🎯 Quick Start

### Prerequisites

| Requirement | Details |
|:--|:--|
| **Databricks Workspace** | Unity Catalog enabled, serverless compute or DBR 15.4 LTS+ (required by `ai_query()`) |
| **Tavily API Key** | Free tier at [tavily.com](https://tavily.com) |
| **Foundation Model Access** | `ai_query()` enabled (Llama 3.3 70B Instruct) |

<br/>

### 1 — Clone & Import

```bash
git clone https://github.com/itamarbo/databricks-account-intelligence.git
```

Import the four `.ipynb` notebooks into your Databricks workspace via **Repos** or **Git Folders**.

### 2 — Configure Your API Key

Store your Tavily API key securely using **Databricks Secrets** via the Databricks CLI:

```bash
# 1. Create a secret scope
databricks secrets create-scope account_intelligence

# 2. Store the API key (you'll be prompted to paste the value)
databricks secrets put-secret account_intelligence tavily_api_key
```

The Bronze notebook automatically retrieves the key at runtime via:

```python
api_key = dbutils.secrets.get(
    scope="account_intelligence",
    key="tavily_api_key"
)
```

### 3 — Run in Order

```
 ①                ②                     ③                      ④
┌──────────┐    ┌────────────────┐    ┌─────────────────┐    ┌──────────────────┐
│  Setup   │───►│  Bronze        │───►│  Silver         │───►│  Gold            │
│          │    │  Ingestion     │    │  AI Enrichment  │    │  Account 360     │
└──────────┘    └────────────────┘    └─────────────────┘    └──────────────────┘
 01_setup.ipynb  02_bronze_*.ipynb     03_silver_*.ipynb      04_gold_*.ipynb
```

### 4 — Explore the Results

```sql
-- Which accounts need immediate attention?
SELECT company_name, arr_usd, days_to_renewal,
       account_priority, top_signal_summary
FROM account_intelligence.gold.account_360_summary
WHERE account_priority LIKE 'Critical%'
ORDER BY days_to_renewal;
```

Or open a **Databricks Genie Space** on `gold.account_360_summary` and ask in plain English.

<br/>

## 📂 Repository Structure

```
databricks-account-intelligence/
│
├── 📄 .gitignore                                 Excludes .env
├── 📄 README.md                                  This file
│
├── 📓 01_setup.ipynb                             Unity Catalog, schemas, seed data
├── 📓 02_bronze_tavily_ingestion.ipynb           Tavily API → JSONL → Delta
├── 📓 03_silver_ai_enrichment.ipynb              Dedup + LLM enrichment → structured signals
├── 📓 04_gold_account_360.ipynb                  Account 360 summary + detail tables
│
└── 📁 scripts/
    └── 📓 manual_tavily_check.ipynb              Optional: manual Tavily API and secret check
```

<br/>

## 🧭 Key Design Decisions

<table>
<tr>
<td width="30%" valign="top">

### 🏷️ Metadata-First

Schemas, CRM columns, and the key Gold metrics have SQL `COMMENT`s. Unity Catalog becomes a **data dictionary** that Genie and AI agents can use, including what each metric means and which time window it covers.

</td>
<td width="30%" valign="top">

### 🧠 ai_query() in SQL

LLM enrichment runs inside SQL via Databricks' `ai_query()` function — no Python serving infrastructure, no model deployment. The prompt is versioned alongside the query.

</td>
<td width="30%" valign="top">

### 🔐 Secrets Never Committed

The Tavily API key lives in **Databricks Secrets** and is read at runtime with `dbutils.secrets.get`. It never appears in the notebooks or in Git history.

</td>
</tr>
</table>

<br/>

## 🗺 Roadmap

| Status | Feature | Description |
|:------:|:--------|:------------|
| ✅ | **Unity Catalog Setup** | Catalog, schemas, volume, comments on key columns |
| ✅ | **Bronze Ingestion** | Tavily API → JSONL → Delta with full audit trail |
| ✅ | **LLM Enrichment** | Llama 3.3 70B structured signal extraction |
| ✅ | **Account 360 Summary** | Executive-level prioritized view |
| ✅ | **Account Signals Detail** | Article-level drill-down table |
| ✅ | **Priority Triage Logic** | Automated Critical / High / Expansion / Stable classification |
| ✅ | **Lakeflow Job** | Pipeline orchestration. Built in the workspace, not yet exported to this repo |
| ✅ | **AI/BI Dashboard** | Visual analytics on the Gold layer. Built in the workspace, not yet exported to this repo |
| ✅ | **Genie Space** | Natural-language Q&A on Gold tables with curated instructions and verified SQL examples. Built in the workspace, not yet exported to this repo |
| 🔲 | **Declarative Automation Bundles** | Job and dashboard as code, with automated deployment |
| 🔲 | **Incremental Enrichment** | Send only new articles to the LLM instead of the full history on every run |
| 🔲 | **Lakeflow Pipelines** | Data quality expectations and monitoring |
| 🔲 | **CRM Writeback** | Sync insights back to Salesforce / HubSpot |
| 🔲 | **Real-Time Alerts** | Notifications for high-risk account changes |

<br/>

## 🛠 Tech Stack

| Layer | Technology |
|:--|:--|
| **Platform** | Databricks Workspace + Unity Catalog |
| **Storage** | Delta Lake + Unity Catalog Volumes |
| **Ingestion** | Tavily Search API (REST) |
| **LLM** | Llama 3.3 70B Instruct via `ai_query()` |
| **Language** | SQL + Python (PySpark) |
| **Notebooks** | Databricks `.ipynb` |
| **Governance** | Unity Catalog, with `COMMENT`s on schemas and key columns |
| **Orchestration** | Databricks Lakeflow Jobs (Serverless) |
| **Analytics & AI** | Databricks AI/BI Dashboards + Genie Space |

<br/>

## 🤝 Contributing

Contributions are welcome! Whether it's a new enrichment model, a Genie space config, or better triage logic:

```
1. Fork the repo
2. Create a feature branch          git checkout -b feature/your-idea
3. Commit your changes              git commit -m "Add: your feature"
4. Push and open a Pull Request     git push origin feature/your-idea
```

<br/>

## 🆘 Troubleshooting

<details>
<summary><b>❌ Tavily API returns HTTP 401 / 403</b></summary>

- Verify your API key is stored in Databricks Secrets (scope: account_intelligence, key: tavily_api_key)
- Check the key hasn't expired — regenerate at [tavily.com](https://tavily.com)
- Ensure outbound HTTPS to `api.tavily.com` is allowed (run the connectivity check in `01_setup`)

</details>

<details>
<summary><b>❌ ai_query() fails or returns empty JSON</b></summary>

- Confirm your workspace has Foundation Model APIs enabled
- Check that `databricks-meta-llama-3-3-70b-instruct` is available in your region
- Use serverless compute or DBR 15.4 LTS+. The model runs on a serving endpoint, so cluster memory is not the limit

</details>

<details>
<summary><b>❌ Unity Catalog / schema not found</b></summary>

- Run `01_setup.ipynb` first — it creates the catalog and all schemas
- Confirm Unity Catalog is enabled in your workspace admin settings
- Check you have `CREATE CATALOG` and `CREATE SCHEMA` grants

</details>

<br/>

## 📚 Resources

| Resource | Link |
|:--|:--|
| Databricks Unity Catalog | [docs.databricks.com/data-governance](https://docs.databricks.com/en/data-governance/) |
| Databricks AI Functions (`ai_query`) | [docs.databricks.com/sql/language-manual/functions/ai_query](https://docs.databricks.com/en/sql/language-manual/functions/ai_query.html) |
| Tavily API Docs | [docs.tavily.com](https://docs.tavily.com) |
| Medallion Architecture | [databricks.com/glossary/medallion-architecture](https://www.databricks.com/glossary/medallion-architecture) |
| Databricks Genie | [docs.databricks.com/genie](https://docs.databricks.com/en/genie/) |

<br/>


---

<div align="center">

<br/>

**Built for enterprise data & AI teams**

[⬆ Back to Top](#-databricks-account-intelligence-platform)

<br/>

</div>
