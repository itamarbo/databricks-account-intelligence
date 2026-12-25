<div align="center">

<br/>

# ⚡ Databricks Account Intelligence Platform

<br/>

[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://databricks.com)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=for-the-badge&logo=delta&logoColor=white)](https://delta.io)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-0078D4?style=for-the-badge)](https://www.databricks.com/product/unity-catalog)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Tavily](https://img.shields.io/badge/Tavily_API-00C244?style=for-the-badge)](https://tavily.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<br/>

### Transform raw CRM data into AI-ready enterprise intelligence

An end-to-end **Medallion Architecture** pipeline that enriches enterprise accounts<br/>with real-time web intelligence, LLM-powered analysis, and a production-ready<br/>Gold layer for **Databricks Genie** and BI analytics.

<br/>

[**Explore the Docs »**](#-architecture-overview)

<br/>

[Architecture](#-architecture-overview) · [Quick Start](#-quick-start) · [Features](#-features-at-a-glance) · [Roadmap](#-roadmap) · [Contributing](#-contributing)

<br/>

---

</div>

<br/>

## 💡 Why This Project?

> **The Problem:** Enterprise account teams rely on scattered, stale data — CRM records lag behind reality, market signals live in browser tabs, and strategic context is trapped in people's heads.

> **The Solution:** This platform automatically enriches your internal CRM with fresh web intelligence, structures it with LLMs, and serves a unified **Account 360** view through Databricks Genie and BI dashboards — all governed by Unity Catalog.

<br/>

## ✨ Features at a Glance

<table>
<tr>
<td width="50%" valign="top">

### 📡 Real-Time Web Intelligence
Automated ingestion via **Tavily Search API** delivers fresh market signals, news, and competitive data — with full audit trail and Bronze-layer immutability.

</td>
<td width="50%" valign="top">

### 🧠 LLM-Powered Enrichment
Foundation model inference extracts **structured business signals** — sentiment, risk indicators, strategic events, and competitive threats — from raw web data.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 Account 360 Analytics
A unified Gold table joins internal CRM metrics with external intelligence, ready for **Databricks Genie** natural-language queries and BI dashboards.

</td>
<td width="50%" valign="top">

### 🔐 Metadata-First Governance
Every schema, table, and column carries descriptive SQL `COMMENT`s — enabling Genie and AI agents to accurately interpret business context and generate reliable queries.

</td>
</tr>
</table>

<br/>

## 🏗 Architecture Overview

<div align="center">

```
                    ╔══════════════════════════════════════════════════╗
                    ║            I N T E R N A L   C R M              ║
                    ║     Accounts  ·  ARR  ·  Renewals  ·  Segments  ║
                    ╚═══════════════════════╦══════════════════════════╝
                                            ║
                                            ▼
                ┌───────────────────────────────────────────────────┐
                │                   01  S E T U P                   │
                │   ─────────────────────────────────────────────   │
                │   Unity Catalog  ·  Schemas  ·  Metadata Comments │
                │   Volume Storage  ·  Access Governance            │
                └───────────────────────────┬───────────────────────┘
                                            │
                ╭ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─╮
                │   M E D A L L I O N       │    A R C H I T E C T  │
                ╰ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─╯
                                            │
                                            ▼
           ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┐
           │  🥉  B R O N Z E    02_bronze_tavily_ingestion            │
           │                                                            │
           │  Tavily Search API  ───►  Raw JSONL / Delta Lake           │
           │  Immutable snapshots  ·  Full audit trail                  │
           └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┬─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
                                            │
                                            ▼
           ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┐
           │  🥈  S I L V E R    03_silver_ai_enrichment               │
           │                                                            │
           │  LLM Inference  ───►  Structured Account Signals           │
           │  Sentiment · Risks · Events · Competitive Intel            │
           └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┬─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
                                            │
                                            ▼
           ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┐
           │  🥇  G O L D        04_gold_account_360                   │
           │                                                            │
           │  CRM + Web Intel + AI Insights  ═══►  Account 360         │
           │  Databricks Genie  ·  BI Dashboards  ·  AI Agents         │
           └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
```

</div>

<br/>

<table>
<tr>
<th width="15%">Layer</th>
<th width="30%">What It Does</th>
<th width="30%">Technology</th>
<th width="25%">Output</th>
</tr>
<tr>
<td align="center"><h4>🥉 Bronze</h4></td>
<td>Ingests raw web search results and preserves them as immutable snapshots for auditability and reprocessing</td>
<td>Tavily Search API → JSONL → Delta Lake</td>
<td>Raw, versioned search snapshots</td>
</tr>
<tr>
<td align="center"><h4>🥈 Silver</h4></td>
<td>Cleans and enriches raw data using LLM inference to extract structured business signals</td>
<td>Foundation Model Inference (Databricks)</td>
<td>Structured insights per account</td>
</tr>
<tr>
<td align="center"><h4>🥇 Gold</h4></td>
<td>Joins enriched signals with internal CRM data into a unified analytics-ready table</td>
<td>SQL Aggregation + Delta Lake</td>
<td><strong>Account 360</strong> for Genie & BI</td>
</tr>
</table>

<br/>

## 🎯 Quick Start

### Prerequisites

| Requirement | Details |
|:--|:--|
| **Databricks Workspace** | Unity Catalog enabled |
| **Tavily API Key** | [Sign up at tavily.com](https://tavily.com) |
| **Python** | 3.9 or higher |
| **Cluster** | DBR 13.3 LTS+ recommended |

<br/>

### Step 1 — Configure Secrets

Choose **one** of the following:

<details>
<summary><b>Option A: Local <code>.env</code> file</b> (for development)</summary>
<br/>

```bash
# Create .env in project root — already in .gitignore
echo "TAVILY_API_KEY=tvly-your-key-here" > .env
```

</details>

<details>
<summary><b>Option B: Databricks Secrets</b> (recommended for production)</summary>
<br/>

```bash
# Using Databricks CLI
databricks secrets create-scope ai-intelligence
databricks secrets put-secret ai-intelligence tavily-api-key --string-value "tvly-your-key-here"
```

</details>

<br/>

### Step 2 — Run the Pipeline

Execute the notebooks sequentially in your Databricks workspace:

```
 STEP 1       STEP 2              STEP 3                STEP 4
┌────────┐   ┌──────────────┐   ┌───────────────┐   ┌────────────────┐
│ Setup  │──►│ Bronze       │──►│ Silver        │──►│ Gold           │
│        │   │ Ingestion    │   │ AI Enrichment │   │ Account 360    │
└────────┘   └──────────────┘   └───────────────┘   └────────────────┘
 01_setup     02_bronze_         03_silver_           04_gold_
              tavily_            ai_enrichment        account_360
              ingestion
```

<br/>

### Step 3 — Query Your Account 360

```sql
-- Natural language via Databricks Genie, or SQL directly:
SELECT
    account_name,
    revenue_arr,
    market_sentiment,
    strategic_risks,
    growth_signals,
    last_enriched_at
FROM catalog.intelligence.account_360
WHERE market_sentiment = 'Positive'
ORDER BY revenue_arr DESC
LIMIT 20;
```

<br/>

## 📂 Repository Structure

```
databricks-account-intelligence/
│
├── 📄 README.md                            This file
├── 📄 .gitignore                           Secrets & build artifacts
│
├── 📁 01_setup/
│   └── 📓 setup.py                         Unity Catalog, schemas, comments, volumes
│
├── 📁 02_bronze_tavily_ingestion/
│   └── 📓 ingest.py                        Tavily API → Raw JSONL / Delta Lake
│
├── 📁 03_silver_ai_enrichment/
│   └── 📓 enrich.py                        LLM inference → structured account signals
│
└── 📁 04_gold_account_360/
    └── 📓 build_account_360.py             Curated Account 360 for Genie & BI
```

<br/>

## 🧭 Design Decisions

<details>
<summary><h3>🏷️ Why Metadata-First Governance?</h3></summary>
<br/>

Every schema, table, and column is annotated with descriptive SQL `COMMENT`s. This isn't just documentation — it's **infrastructure for AI**:

- **Databricks Genie** uses these comments to understand business context (e.g., distinguishing internal ARR from external signals)
- **AI agents** generate more accurate SQL when column semantics are explicit
- **Human analysts** can explore the catalog without tribal knowledge

```sql
COMMENT ON COLUMN account_360.market_sentiment IS
  'AI-derived sentiment score from recent web articles about this account.
   Values: Positive, Neutral, Negative. Source: LLM enrichment pipeline.';
```

</details>

<details>
<summary><h3>📡 Why Tavily for Web Intelligence?</h3></summary>
<br/>

Tavily provides **search-optimized web intelligence** out of the box:

- Built-in relevance ranking and deduplication
- Structured JSON responses ready for Delta Lake
- Rate limiting and retry logic included
- Purpose-built for AI agent consumption

Compared to raw web scraping, Tavily eliminates the need for custom crawlers, HTML parsing, and content extraction — letting the pipeline focus on **enrichment rather than plumbing**.

</details>

<details>
<summary><h3>🧠 Why LLM Enrichment in Silver?</h3></summary>
<br/>

Raw web results are noisy and unstructured. The Silver layer uses foundation models to extract **actionable business signals**:

| Signal | Example |
|:--|:--|
| **Market Sentiment** | _"Positive — recent product launch received strong analyst coverage"_ |
| **Strategic Events** | _"Announced partnership with major cloud provider"_ |
| **Risk Indicators** | _"CFO departure, ongoing regulatory investigation"_ |
| **Competitive Intel** | _"Lost two enterprise deals to competitor X in Q3"_ |

This transforms a wall of web text into structured columns that analysts and AI agents can query directly.

</details>

<details>
<summary><h3>🔐 Secrets & Version Control</h3></summary>
<br/>

- API keys managed via `.env` (excluded by `.gitignore`) or **Databricks Secrets** — never committed to source control
- Development managed inside **Databricks Git Folders** for native notebook versioning
- Principle of least privilege applied to Unity Catalog grants

</details>

<br/>

## 🗺 Roadmap

| Status | Feature | Description |
|:------:|:--------|:------------|
| ✅ | **Medallion Pipeline** | Bronze → Silver → Gold data flow |
| ✅ | **Tavily Ingestion** | Live web search integration |
| ✅ | **LLM Enrichment** | Structured signal extraction |
| ✅ | **Account 360** | Unified analytics table |
| ✅ | **Unity Catalog Governance** | Metadata-first design |
| 🔲 | **Databricks Workflows** | Scheduled orchestration via Lakeflow Jobs |
| 🔲 | **Data Quality Monitoring** | Expectations & alerts with Delta Live Tables |
| 🔲 | **Genie Space** | Natural-language dashboard on Gold layer |
| 🔲 | **AI/BI Dashboard** | Executive-ready visual analytics |
| 🔲 | **CI/CD with DABs** | Databricks Asset Bundles for deployments |
| 🔲 | **CRM Writeback** | Sync insights to Salesforce / HubSpot |
| 🔲 | **Real-Time Alerts** | Notifications for high-risk account changes |

<br/>

## 🤝 Contributing

Contributions are welcome! Whether it's a bug fix, new feature, or documentation improvement:

```
1. Fork the repository
2. Create your feature branch          git checkout -b feature/your-feature
3. Commit your changes                 git commit -m "Add: your feature"
4. Push to the branch                  git push origin feature/your-feature
5. Open a Pull Request
```

<br/>

## 🆘 Troubleshooting

<details>
<summary><b>❌ "Invalid TAVILY_API_KEY"</b></summary>

- Verify your key in `.env` or Databricks Secrets
- Ensure the key hasn't expired — regenerate at [tavily.com](https://tavily.com)
- Check that the secret scope name matches your notebook config

</details>

<details>
<summary><b>❌ "Unity Catalog not found"</b></summary>

- Confirm Unity Catalog is enabled in your workspace admin settings
- Verify your cluster is running DBR 13.3 LTS or later
- Check that your user has `CREATE CATALOG` permissions

</details>

<details>
<summary><b>❌ "LLM enrichment timeout"</b></summary>

- Scale up cluster compute for parallel model inference
- Review Tavily API rate limits and add backoff
- Consider batching accounts into smaller enrichment groups

</details>

<br/>

## 📚 Resources

| Resource | Link |
|:--|:--|
| Databricks Documentation | [docs.databricks.com](https://docs.databricks.com) |
| Tavily API Reference | [docs.tavily.com](https://docs.tavily.com) |
| Medallion Architecture Guide | [databricks.com/glossary/medallion-architecture](https://www.databricks.com/glossary/medallion-architecture) |
| Unity Catalog Best Practices | [docs.databricks.com/en/data-governance](https://docs.databricks.com/en/data-governance) |
| Databricks Community Forum | [community.databricks.com](https://community.databricks.com) |

<br/>

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

<br/>

---

<div align="center">

<br/>

**Built with ❤️ for enterprise data & AI teams**

[⬆ Back to Top](#-databricks-account-intelligence-platform)

<br/>

</div>
