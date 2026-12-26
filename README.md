<div align="center">

<br/>

# ⚡ Databricks Account Intelligence Platform

<br/>

[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://databricks.com)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=for-the-badge&logo=delta&logoColor=white)](https://delta.io)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-0078D4?style=for-the-badge)](https://www.databricks.com/product/unity-catalog)
[![Llama 3.3](https://img.shields.io/badge/Llama_3.3_70B-6C47FF?style=for-the-badge&logo=meta&logoColor=white)](https://ai.meta.com/llama/)
[![Tavily](https://img.shields.io/badge/Tavily_API-00C244?style=for-the-badge)](https://tavily.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<br/>

### Turn CRM accounts into AI-enriched intelligence — automatically

A four-notebook **Medallion Architecture** pipeline on Databricks that pulls live web signals<br/>for every enterprise account, runs **LLM inference** to extract structured insights,<br/>and delivers a prioritized **Account 360** view for sales teams, Genie, and BI.

<br/>

[**Get Started »**](#-quick-start) · [Architecture](#-architecture) · [Pipeline Details](#-pipeline-deep-dive) · [Roadmap](#-roadmap)

<br/>

---

</div>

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
- Databricks Genie lets anyone ask _"Which renewals are at risk?"_ in plain English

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
<h4>Genie-Ready</h4>
<p>Every column is commented for Databricks Genie — ask questions in natural language, get SQL answers</p>
</td>
</tr>
</table>

<br/>

## 🏗 Architecture

<div align="center">

```
                      ╔══════════════════════════════════════════════════════╗
                      ║            I N T E R N A L   C R M                  ║
                      ║   12 Enterprise Accounts · ARR · Renewals · Health  ║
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
           │  Deduplication by URL  ──►  ai_query() with Llama 3.3 70B     │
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
              │   Space     │                           │  Dashboards  │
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

Seeds `internal.accounts` with **12 enterprise accounts** spanning cybersecurity, SaaS, fintech, cloud, and industrial tech across NA, IL, and EMEA regions:

| Company | Industry | Tier | Region |
|:--|:--|:--|:--|
| NVIDIA | Semiconductors & AI | Strategic | NA |
| Check Point Software | Cybersecurity | Strategic | IL |
| monday.com | SaaS / Work OS | Enterprise | IL |
| CyberArk | Cybersecurity | Enterprise | IL |
| CrowdStrike | Cybersecurity | Strategic | NA |
| Palo Alto Networks | Cybersecurity | Strategic | NA |
| Cloudflare | Cloud & Networking | Enterprise | NA |
| Datadog | Observability | Enterprise | NA |
| ServiceNow | Enterprise SaaS | Strategic | NA |
| Stripe | FinTech | Strategic | EMEA |
| Shopify | E-Commerce | Enterprise | NA |
| Siemens | Industrial Tech | Strategic | EMEA |

Every schema, table, and column carries a SQL `COMMENT` so that Databricks Genie can interpret business context without human help.

</details>

<details>
<summary><h3>📓 02 — Bronze: Tavily Web Ingestion</h3></summary>
<br/>

For each account in the CRM, the notebook:

1. Builds a targeted search query: `"<company>" business news earnings OR product launch OR acquisition OR risk`
2. Calls the **Tavily REST API** (`search_depth: basic`, `topic: news`, up to 5 results per account)
3. Writes raw results as a timestamped **JSONL snapshot** to the Unity Catalog Volume
4. Appends to `bronze.tavily_raw_news` Delta table with `source_file` and `ingested_at_il` metadata

**Key design choices:**
- **JSONL + Delta append** — raw data is never overwritten; every snapshot is fully auditable
- **Israel timezone** (`Asia/Jerusalem`) throughout — timestamps match the team's working hours
- **Rate limiting** — 300ms sleep between API calls to stay within Tavily quotas
- **Secrets-based API key** — key is pulled at runtime via `dbutils.secrets.get()` from a Databricks Secret Scope, never hardcoded or typed into a widget

</details>

<details>
<summary><h3>📓 03 — Silver: LLM Enrichment</h3></summary>
<br/>

This is where raw web text becomes structured intelligence:

1. **Deduplication** — `ROW_NUMBER()` over URL keeps only the freshest version of each article
2. **LLM Inference** — Databricks `ai_query()` calls **Llama 3.3 70B Instruct** with a carefully engineered prompt
3. **JSON Parsing** — `from_json()` extracts the structured output into typed columns

The LLM returns a JSON object with five fields per article:

| Field | Type | Description |
|:--|:--|:--|
| `sentiment` | `positive / neutral / negative` | Overall tone of the article for this account |
| `risk_score` | `1–10` | Business risk severity (10 = critical churn/security risk) |
| `signal_category` | Enum | `financial`, `product_launch`, `m_and_a`, `security_incident`, `regulatory`, `partnership`, `other` |
| `executive_summary` | String | One-sentence briefing for an Account Executive |
| `recommended_action` | String | Concrete next step the AE should take |

**Model config:** `temperature: 0.1` for deterministic output, `max_tokens: 250`, `responseFormat: json_object`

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
│     Renewal ≤ 90 days AND (negative signals ≥ 1 OR risk ≥ 7)    │
│                                                                  │
│  🟠 High — Monitor Closely                                       │
│     Max risk ≥ 6  OR  internal health score < 75                 │
│                                                                  │
│  🟢 Expansion Opportunity                                        │
│     Positive signals ≥ 2  AND  zero negative signals             │
│                                                                  │
│  ⚪ Healthy / Stable                                              │
│     Everything else                                              │
└──────────────────────────────────────────────────────────────────┘
```

**Columns include:** ARR, days to renewal, internal health score, signal counts (positive/neutral/negative), avg & max risk scores, top signal summary, recommended action, and the computed priority.

#### `gold.account_signals_detail` — Drill-Down View

Every enriched article joined with CRM attributes — lets analysts filter by industry, region, tier, or signal category.

Both tables have column-level `COMMENT`s for Genie discoverability.

</details>

<br/>

## 🎯 Quick Start

### Prerequisites

| Requirement | Details |
|:--|:--|
| **Databricks Workspace** | Unity Catalog enabled, DBR 13.3 LTS+ |
| **Tavily API Key** | Free tier at [tavily.com](https://tavily.com) |
| **Foundation Model Access** | `ai_query()` enabled (Llama 3.3 70B Instruct) |

<br/>

### 1 — Clone & Import

```bash
git clone https://github.com/itamarbo/databricks-account-intelligence.git
```

Import the four `.ipynb` notebooks into your Databricks workspace via **Repos** or **Git Folders**.

### 2 — Configure Your API Key

The pipeline reads the Tavily key at runtime via `dbutils.secrets.get()` — the Databricks-native way to manage credentials, so the key is never typed into a widget or committed to the repo.

```bash
# Using the Databricks CLI
databricks secrets create-scope account_intelligence
databricks secrets put-secret account_intelligence tavily_api_key --string-value "tvly-your-key-here"
```

Or create the scope and secret from **Workspace Settings → Secrets** in the UI. The scope/key names must match what `02_bronze_tavily_ingestion.ipynb` expects: scope `account_intelligence`, key `tavily_api_key`.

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
└── 📂 scripts/
    └── 📓 manual_tavily_check.ipynb              Manual, ad-hoc Tavily connectivity check (not an automated test)
```

<br/>

## 🧭 Key Design Decisions

<table>
<tr>
<td width="30%" valign="top">

### 🏷️ Metadata-First

Every schema, table, and column has a SQL `COMMENT`. This turns Unity Catalog into a **self-documenting data dictionary** that Genie and AI agents can reason over — no tribal knowledge required.

</td>
<td width="30%" valign="top">

### 🧠 ai_query() in SQL

LLM enrichment runs inside SQL via Databricks' `ai_query()` function — no Python serving infrastructure, no model deployment. The prompt is versioned alongside the query.

</td>
<td width="30%" valign="top">

### 🔐 Databricks Secrets, Not Widgets

API keys are never hardcoded or typed into a widget — they're resolved at runtime via `dbutils.secrets.get()` from a Unity Catalog-governed Secret Scope, the platform-native way to manage credentials.

</td>
</tr>
</table>

<br/>

## 🗺 Roadmap

| Status | Feature | Description |
|:------:|:--------|:------------|
| ✅ | **Unity Catalog Governance** | Catalog, schemas, volumes, column-level comments |
| ✅ | **Bronze Ingestion** | Tavily API → JSONL → Delta with full audit trail |
| ✅ | **LLM Enrichment** | Llama 3.3 70B structured signal extraction |
| ✅ | **Account 360 Summary** | Executive-level prioritized view |
| ✅ | **Account Signals Detail** | Article-level drill-down table |
| ✅ | **Priority Triage Logic** | Automated Critical / High / Expansion / Stable classification |
| ✅ | **Databricks Workflows** | Scheduled orchestration via a Databricks Job |
| 🔲 | **Delta Live Tables** | Data quality expectations and monitoring |
| ✅ | **Genie Space** | Natural-language Q&A on the Gold layer |
| ✅ | **AI/BI Dashboard** | Executive-ready visual analytics |
| 🔲 | **CI/CD with DABs** | Databricks Asset Bundles for deployment automation |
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
| **Governance** | Schema & column-level `COMMENT`s |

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

- Verify the secret is set: `databricks secrets get-secret account_intelligence tavily_api_key`
- Check the key hasn't expired — regenerate at [tavily.com](https://tavily.com)
- Ensure outbound HTTPS to `api.tavily.com` is allowed (run the connectivity check in `01_setup`)

</details>

<details>
<summary><b>❌ ai_query() fails or returns empty JSON</b></summary>

- Confirm your workspace has Foundation Model APIs enabled
- Check that `databricks-meta-llama-3-3-70b-instruct` is available in your region
- Verify the cluster has sufficient memory for model serving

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
