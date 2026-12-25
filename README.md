# Databricks Account Intelligence Platform

An end-to-end **Medallion Architecture** data and AI pipeline built on **Databricks**, designed to enrich enterprise CRM accounts with real-time web intelligence, LLM-powered analysis, and an AI-ready Gold layer for **Databricks Genie** and BI analytics.

---

## Architecture Overview

```text
Internal CRM Data (Accounts, ARR, Renewals)
        │
        ▼
┌──────────────────────────────────────────┐
│  01_setup                                │
│  Unity Catalog, Schemas, Comments, Vol.  │
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│  02_bronze_tavily_ingestion              │
│  Tavily Search API → Raw JSONL / Delta   │
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│  03_silver_ai_enrichment                 │
│  LLM Inference → Structured Insights     │
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│  04_gold_account_360                     │
│  Curated Account 360 Table → Genie / BI  │
└──────────────────────────────────────────┘
```

---

## Key Design Decisions

* **Unity Catalog & Metadata-First Governance:**
  Every schema, table, and column is created with descriptive SQL `COMMENT`s. Beyond human documentation, this enables **Databricks Genie** and AI agents to accurately understand business context (e.g., distinguishing internal CRM/ARR data from external market signals) and generate reliable SQL queries.
* **Medallion Architecture (Bronze → Silver → Gold):**
  * **Bronze:** Stores raw, immutable JSONL search snapshots from the **Tavily API** to guarantee full auditability and easy reprocessing.
  * **Silver:** Cleans, parses, and enriches raw web results using **LLM inference** to extract structured account signals (e.g., news sentiment, strategic events, risks).
  * **Gold:** Joins enriched external signals with internal enterprise account data into a unified `account_360` analytics table ready for BI dashboards and conversational AI.
* **Secrets & Version Control Best Practices:**
  API keys (such as `TAVILY_API_KEY`) are managed locally via `.env` (excluded via `.gitignore`) or Databricks Secrets, and never committed to source control. Development is managed directly inside **Databricks Git Folders**.

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── 01_setup                       # Creates Unity Catalog, schemas, comments, and volumes
├── 02_bronze_tavily_ingestion     # Ingests live account data from Tavily API
├── 03_silver_ai_enrichment        # Runs LLM enrichment and parses structured outputs
└── 04_gold_account_360            # Builds the curated Account 360 table for Genie & BI
```

---

## Prerequisites & Setup

1. **Databricks Workspace** with **Unity Catalog** enabled.
2. **Tavily API Key** for live web search ingestion.
3. **Configuration:**
   Create a `.env` file in the root directory (already ignored by `.gitignore`) or configure a Databricks Secret scope:
   ```env
   TAVILY_API_KEY=your_tavily_api_key_here
   ```
4. **Execution Order:**
   Run the notebooks sequentially from `01_setup` through `04_gold_account_360`.

---

## Future Enhancements

* Orchestrate the pipeline with **Databricks Workflows / Lakeflow Jobs** on a scheduled trigger.
* Add data quality expectations and monitoring.
* Connect a **Databricks Genie Space** and **AI/BI Dashboard** directly to the Gold layer.
* Add CI/CD automation using **Databricks Asset Bundles (DABs)**.
