# AuraRetail Agent-Ready Data Prep: Semantic Grounding & Context Sets on Google Cloud

> **Independent Repository:** [`sushanshetty2601-pixel/auraretail-agent-ready-data-prep`](https://github.com/sushanshetty2601-pixel/auraretail-agent-ready-data-prep)
>
> **Original Upstream Project & Attribution:** Adapted from [Project 2: Semantic Data Prep, Unstructured Enrichment & Context Sets with Google Cloud Knowledge Catalog](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics) by **Abirami Sukumaran** (Part 2 of the 5-Part Enterprise Agentic Data Science Series on Google Cloud), licensed under the [Apache License 2.0](LICENSE).

---

## 1. Project Overview

**AuraRetail Agent-Ready Data Prep** is an end-to-end semantic data preparation and context engineering implementation built on **Google Cloud Knowledge Catalog** (Dataplex Universal Catalog) and **BigQuery**. Executed in **Google Cloud Shell** against GCP project `gdp-event-l27oin` and Project 1's `auraretail_ds` dataset (`US`), this implementation bridges cryptic relational schemas and unstructured Cloud Storage policy PDFs into a governed, agent-queryable semantic layer (`auraretail-churn-context`).

Detailed stage-by-stage verification records are maintained in [`docs/EXECUTION_REPORT.md`](docs/EXECUTION_REPORT.md), and a full technical narrative is available in [`docs/BLOG_POST.md`](docs/BLOG_POST.md).

---

## 2. Problem Statement and Objectives

### Problem Statement: The 5:00 PM Semantic Gap
In Project 1, an analytical agent could query `auraretail_ds` tables (`customers`, `orders`, `support_tickets`, `web_events`), yet failed when asked a business-critical executive question:

> *"Calculate last quarter's net revenue for Enterprise VIP customers who were eligible for an exception under our refund policy."*

Without semantic context, an ungrounded SQL query makes three compounding mistakes:
1. **Inverted loyalty codes:** Assumes `cust_tier_cd = 3` is Enterprise VIP, whereas `1` = Enterprise VIP, `2` = Gold, and `3` = Standard.
2. **Missing revenue hygiene:** Fails to filter out returns/chargebacks (`rev_adj_flg = 'Y'`) and legacy negative POS glitches (`net_amount_usd <= 0`).
3. **Invisible unstructured policy:** Misses the **30-Day VIP Refund Exception (`FIN-POL-2026-04`)** documented in `refund_policy.pdf` (`tenure_days >= 180`, `>= 1` escalated ticket or average CSAT `< 3.0`, excluding `'Beauty'`).

### Objectives
* Establish a least-privilege **3-identity IAM model** for Knowledge Catalog authoring, enrichment execution, and backend sampling.
* Index unstructured policy PDFs via Cloud Storage and a **BigQuery Object Table** (`auraretail_ds.obj_policy_documents`).
* Generate statistical trust signals through **Data Profiling**, **AutoDQ Data Quality** scans, and a canonical **Business Glossary**.
* Publish a bounded **Context Set** (`auraretail-churn-context` in `us`) using **Path B (OKF v0.2 + `@google-cloud/kcmd`)**.
* Validate programmatic agent grounding via **`LookupContext` API** (`format=yaml`) and **Remote MCP** discovery, and quantify the **Before vs. After** revenue accuracy delta.

---

## 3. Original Project Attribution and Reference Links

* **Upstream Repository:** [AbiramiSukumaran/project-02-knowledge-catalog-semantics](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics)
* **Series Context (Part 1):** [AbiramiSukumaran/project-01-data-science-agent](https://github.com/AbiramiSukumaran/project-01-data-science-agent)
* **Independent Repository (This Implementation):** [`sushanshetty2601-pixel/auraretail-agent-ready-data-prep`](https://github.com/sushanshetty2601-pixel/auraretail-agent-ready-data-prep)
* **Interactive Lab Skill:** [`.agents/skills/auraretail-kc-lab/SKILL.md`](.agents/skills/auraretail-kc-lab/SKILL.md)
* **Upstream Runbook:** [`docs/IMPLEMENTATION_GUIDE.md`](docs/IMPLEMENTATION_GUIDE.md)
* **Verification Report:** [`docs/EXECUTION_REPORT.md`](docs/EXECUTION_REPORT.md)

---

## 4. AuraRetail Google Cloud Architecture

![Google Cloud Knowledge Catalog Architecture](docs/images/kc_architecture.jpg)

The architecture unifies structured BigQuery analytics tables with unstructured Cloud Storage policy artifacts under Knowledge Catalog:
* **Structured Layer (`auraretail_ds` in `US`):** `customers`, `orders`, `support_tickets`, `web_events`, profiled and validated via serverless DataScans.
* **Unstructured Layer (Cloud Storage + BigQuery):** Generated policy PDFs (`refund_policy.pdf`, `vip_tier_sla_handbook.pdf`) and Markdown dictionaries surfaced through Cloud Storage and BigQuery Object Table `auraretail_ds.obj_policy_documents` via Cloud Resource connection `auraretail-gcs-conn`.
* **Semantic Governance Layer (`us`):** Business Glossary (`auraretail-business-glossary`) and bounded OKF v0.2 Context Set (`auraretail-churn-context`) published via `@google-cloud/kcmd`.
* **Agent Grounding Interfaces:** `LookupContext` REST API (`format=yaml`) and Knowledge Catalog Remote MCP (`https://dataplex.googleapis.com/mcp`).

![Progressive-Disclosure Context Set Hierarchy](docs/images/context_set_hierarchy.jpg)

---

## 5. Technologies and Google Cloud Services Used

* **Google Cloud Services:** BigQuery (tables, Cloud Resource Connection, Object Table), Knowledge Catalog / Dataplex Universal Catalog (Data Profiling, AutoDQ Data Quality, Business Glossaries, Knowledge Studio, Context Sets, `LookupContext` API, Remote MCP endpoint), Cloud Storage, IAM, Service Usage, and BigQuery Studio / Colab Enterprise.
* **CLI & Tooling:** Google Cloud Shell (`gcloud`, `bq`), Python 3 (`urllib`, `ast`, stdlib PDF 1.4 generator), Node.js & `@google-cloud/kcmd`, Bash, Open Knowledge Format (**OKF v0.2**), and **Antigravity** (`auraretail-kc-lab` Agent Skill).

---

## 6. Implementation Stages 1–6

| Stage | Scope | Execution Path / Status |
|---|---|---|
| **Stage 1 — APIs & 3-Identity IAM** | Enabled required GCP APIs and bound roles across User, `auraretail-kc-enrichment-sa`, and Knowledge Catalog Service Agent via [`infra/01_enable_apis_and_iam.sh`](infra/01_enable_apis_and_iam.sh) | **Completed** (`gdp-event-l27oin`) |
| **Stage 2 — Unstructured Signals & Object Table** | Generated 2 PDFs, uploaded PDFs/Markdown signals to GCS, created `auraretail-gcs-conn` and `auraretail_ds.obj_policy_documents` via [`infra/02_upload_unstructured_signals.sh`](infra/02_upload_unstructured_signals.sh) | **Completed** |
| **Stage 3 — Profiling, AutoDQ & Glossary** | Executed 3 DataScan jobs (`infra/03_run_profiling_and_dq_scans.sh`) and created `auraretail-business-glossary` (`infra/04_setup_glossary_and_templates.py`) | **Completed** (3/3 DataScans succeeded; 2 categories, 4 terms) |
| **Stage 4 — Context Set Curation** | **Path B (OKF v0.2 + `@google-cloud/kcmd`)** selected; Path A (`auraretail-semantic-enrichment`) initiated in UI (`Running` in Screenshot 3) and not completed | **Completed via Path B** (9 entries published, 0 updates, 0 deletions) |
| **Stage 5 — `LookupContext` & Remote MCP** | Executed [`scripts/01_lookup_context_demo.py`](scripts/01_lookup_context_demo.py) and [`scripts/02_remote_mcp_discovery.py`](scripts/02_remote_mcp_discovery.py) | **Completed** (schemas returned; MCP fallback discovered 3 tools) |
| **Stage 6 — Grounded Proof Notebook** | Executed Stage 4 Before vs. After query comparison in [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](notebooks/02_semantic_prep_and_grounded_ds.ipynb); Stage 1B Gemini PDF extraction (`ML.GENERATE_TEXT`) not claimed verified without captured cell output | **Stage 4 Proof Verified** |

---

## 7. Data Profiling, AutoDQ and Business Glossary Results

* **Data Profiling Scans:** Both `auraretail-profile-customers` (`auraretail_ds.customers`) and `auraretail-profile-orders` (`auraretail_ds.orders`) completed cleanly.
* **AutoDQ Data Quality Scan (`auraretail-dq-orders`):** Enforced 4 rules defined in [`infra/dq_specs/orders_dq_spec.json`](infra/dq_specs/orders_dq_spec.json) at `100.0%` sampling:
  * `order-id-unique` (`UNIQUENESS` on `order_id`)
  * `customer-id-non-null` (`COMPLETENESS` on `customer_id`)
  * `rev-adj-flg-valid-set` (`VALIDITY`: `['Y', 'N']` on `rev_adj_flg`)
  * `net-amount-positive-check` (`VALIDITY`: range `0.01`–`50000`, `threshold: 0.99`, flagging legacy negative POS reversal glitches on `net_amount_usd`)
* **Business Glossary (`auraretail-business-glossary`):** Created with **2 categories** (`revenue-metrics` / *Revenue & Finance Metrics*, `customer-segments` / *Customer Tiers & Channels*) and **4 terms** (`net-revenue`, `enterprise-vip`, `revenue-adjustment-flag`, `vip-refund-exception`).

---

## 8. Unstructured PDF Documents and BigQuery Object Table

Using [`knowledge_signals/generate_policy_pdfs.py`](knowledge_signals/generate_policy_pdfs.py) and [`infra/02_upload_unstructured_signals.sh`](infra/02_upload_unstructured_signals.sh):
* Generated two text-extractable PDF 1.4 documents—`refund_policy.pdf` (codifying `FIN-POL-2026-04`) and `vip_tier_sla_handbook.pdf` (codifying `cust_tier_cd` and channel mappings)—and uploaded them alongside `knowledge_signals/*.md` to Cloud Storage.
* Provisioned BigQuery Cloud Resource connection `auraretail-gcs-conn` (`US`) and external Object Table `auraretail_ds.obj_policy_documents` via [`sql/01_unstructured_object_table.sql`](sql/01_unstructured_object_table.sql) (`object_metadata = 'SIMPLE'`).
* *Note:* Although [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](notebooks/02_semantic_prep_and_grounded_ds.ipynb) includes a Stage 1B `ML.GENERATE_TEXT` cell for Gemini PDF extraction, its execution output was not captured and is intentionally **not** claimed as verified.

---

## 9. OKF v0.2 and the Nine Published Context Set Entries

Context Set **`auraretail-churn-context`** (location **`us`**, matching `auraretail_ds` multi-region `US`) was published via **Path B** using [`okf_bundle/`](okf_bundle) and `@google-cloud/kcmd` with **9 entries created, 0 updates, and 0 deletions**:

| # | OKF Entry ID | OKF `type` | Source File |
|---:|---|---|---|
| 1 | `agents` | `context-set` | [`okf_bundle/agents.md`](okf_bundle/agents.md) |
| 2 | `assets` | `knowledge-base-index` | [`okf_bundle/assets.md`](okf_bundle/assets.md) |
| 3 | `documents` | `knowledge-base-index` | [`okf_bundle/documents.md`](okf_bundle/documents.md) |
| 4 | `assets/bigquery/auraretail_ds/customers` | `table-context` | [`okf_bundle/assets/bigquery/auraretail_ds/customers.md`](okf_bundle/assets/bigquery/auraretail_ds/customers.md) |
| 5 | `assets/bigquery/auraretail_ds/orders` | `table-context` | [`okf_bundle/assets/bigquery/auraretail_ds/orders.md`](okf_bundle/assets/bigquery/auraretail_ds/orders.md) |
| 6 | `assets/bigquery/auraretail_ds/support_tickets` | `table-context` | [`okf_bundle/assets/bigquery/auraretail_ds/support_tickets.md`](okf_bundle/assets/bigquery/auraretail_ds/support_tickets.md) |
| 7 | `documents/concepts/enterprise-vip-tier` | `concept` | [`okf_bundle/documents/concepts/enterprise-vip-tier.md`](okf_bundle/documents/concepts/enterprise-vip-tier.md) |
| 8 | `documents/concepts/net-revenue` | `concept` | [`okf_bundle/documents/concepts/net-revenue.md`](okf_bundle/documents/concepts/net-revenue.md) |
| 9 | `documents/policies/refund-exception-policy` | `knowledge-base` | [`okf_bundle/documents/policies/refund-exception-policy.md`](okf_bundle/documents/policies/refund-exception-policy.md) |

---

## 10. LookupContext API and Remote MCP Discovery

* **`LookupContext` API ([`scripts/01_lookup_context_demo.py`](scripts/01_lookup_context_demo.py)):** Called `projects/gdp-event-l27oin/locations/us:lookupContext` (`format=yaml`, `context_budget=6000`) and returned schemas and related-resource metadata for `auraretail_ds.customers` and `auraretail_ds.orders`.
* **Remote MCP Discovery ([`scripts/02_remote_mcp_discovery.py`](scripts/02_remote_mcp_discovery.py)):** Sent a `tools/list` JSON-RPC request (`MCP-Protocol-Version: 2026-07-28`) to `https://dataplex.googleapis.com/mcp`. The endpoint returned HTTP 400 (`{"error":{"code":-32600,"message":"Unsupported protocol version"}}`), and the script fell back cleanly to the standard Knowledge Catalog MCP specification catalog, listing `search_entries`, `lookup_context`, and `lookup_entry`.

---

## 11. Before/After Revenue Comparison

Executing the Q3 FY2026 (`2026-07-01` to `2026-09-30`) 5:00 PM executive query in [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](notebooks/02_semantic_prep_and_grounded_ds.ipynb) (matching [`sql/02_grounded_5pm_query.sql`](sql/02_grounded_5pm_query.sql)) produced the following verified comparison:

| Metric | Ungrounded | Grounded (`FIN-POL-2026-04`) | Delta |
|---|---:|---:|---:|
| **Customer count** | 1,473 | 35 | -1,438 |
| **Order count** | 3,545 | 58 | -3,487 |
| **Revenue (USD)** | $605,831.91 | $17,653.70 | -$588,178.21 |

![Before vs After Grounding Diagram](docs/images/before_after_grounding.jpg)

---

## 12. Project Lessons and Challenges

1. **Location alignment matters:** Multi-region BigQuery dataset `auraretail_ds` (`US`) requires the Knowledge Catalog Context Set (`auraretail-churn-context`) to live in lowercase `us` so entry references and `LookupContext` calls align without cross-location mismatches.
2. **3-identity IAM separation:** `roles/dataplex.catalogAdmin` alone does not grant Context Set permissions; explicit `roles/dataplex.contentCreator` / `contentAdmin` / `contentEditor` bindings across User, Execution SA, and the Knowledge Catalog Service Agent are mandatory.
3. **Path B (`OKF v0.2` + `kcmd`) vs. Path A runtime:** Path A's Cloud Enrichment Task runs asynchronously (`Running` in Screenshot 3 and typically takes 20–60 minutes), whereas Path B (`okf_bundle/` + `@google-cloud/kcmd`) published all 9 entries deterministically in one pass with full Git traceability.
4. **Remote MCP protocol versioning:** `https://dataplex.googleapis.com/mcp` rejected `MCP-Protocol-Version: 2026-07-28` with HTTP 400 (`Unsupported protocol version`), highlighting why client fallback handling and protocol-version checks are important in agent integrations.

---

## 13. Setup and Reproduction Instructions

### Prerequisites
* An active Google Cloud project with billing enabled and Project 1's `auraretail_ds` dataset loaded in `US`.
* Google Cloud Shell (or local `gcloud`, `bq`, Python 3, and Node.js 22.12+ with `npm install -g @google-cloud/kcmd`).

### Steps
```bash
git clone https://github.com/sushanshetty2601-pixel/auraretail-agent-ready-data-prep.git
cd auraretail-agent-ready-data-prep

cp .env.example .env
# Edit .env with your PROJECT_ID, REGION (us-central1), GCS_SIGNALS_BUCKET, and PRINCIPAL_EMAIL

./infra/01_enable_apis_and_iam.sh
./infra/02_upload_unstructured_signals.sh
./infra/03_run_profiling_and_dq_scans.sh
source .env && python3 infra/04_setup_glossary_and_templates.py

# Path B: Initialize OKF workspace and preview/push okf_bundle/ (let kcmd create the context-set entry group)
kcmd init --entry-group "${PROJECT_ID}.${CONTEXT_SET_LOCATION}.${CONTEXT_SET_ID}" --format okf
# Copy okf_bundle/* into bundle/, run `kcmd push --dry-run`, inspect, and run `kcmd push` after review

# Verify LookupContext API & Remote MCP discovery
source .env && python3 scripts/01_lookup_context_demo.py
python3 scripts/02_remote_mcp_discovery.py
```

### Local Validation (No Cloud Spend)
```bash
python3 tests/validate_project.py
```
This workspace also includes the interactive [`auraretail-kc-lab`](.agents/skills/auraretail-kc-lab/SKILL.md) Antigravity Agent Skill ([`AGENTS.md`](AGENTS.md)) for step-by-step guided walkthroughs and audits.

---

## 14. Screenshots and Execution Evidence

#### Screenshot 1 – Data Profiling and AutoDQ
File: `docs/images/ss_01_profile_and_dq.png`

![Data Profiling and AutoDQ](docs/images/ss_01_profile_and_dq.png)

Shows Cloud Shell execution after submitting the profiling scans (`auraretail-profile-customers`, `auraretail-profile-orders`) and the AutoDQ scan (`auraretail-dq-orders`), including the `rev_adj_flg` valid-set and `net_amount_usd` range-check rules from [`infra/dq_specs/orders_dq_spec.json`](infra/dq_specs/orders_dq_spec.json) and `gcloud dataplex datascans jobs list` confirming `JOB_STATUS: SUCCEEDED` (alongside a newly queued `PENDING` run).

#### Screenshot 2 – Business Glossary
File: `docs/images/ss_02_business_glossary.png`

![Business Glossary](docs/images/ss_02_business_glossary.png)

Shows **AuraRetail Business Glossary** (`auraretail-business-glossary`) in Google Cloud Console → Knowledge Catalog → Glossaries with its two categories (**Customer Tiers & Channels** and **Revenue & Finance Metrics**) housing the four canonical business terms (`net-revenue`, `enterprise-vip`, `revenue-adjustment-flag`, `vip-refund-exception`).

#### Screenshot 3 – Knowledge Studio Enrichment
File: `docs/images/ss_03_knowledge_studio_enrichment.png`

![Knowledge Studio Enrichment](docs/images/ss_03_knowledge_studio_enrichment.png)

Shows the Path A Knowledge Studio Enrichment Task (`auraretail-semantic-enrichment`, job `5420f377-4749-4e1e-98a6-758eb68729df`) in **`Running`** status (`1 min 36 sec`). This enrichment run was initiated for inspection and was **not** completed; final Context Set publication was performed via Path B (`okf_bundle/` + `@google-cloud/kcmd`) rather than approving Path A Change Requests.

#### Screenshot 4 – Context Set Graph
File: `docs/images/ss_04_context_set_graph.png`

![Context Set Graph](docs/images/ss_04_context_set_graph.png)

Shows the published **AuraRetail Churn & Revenue Intelligence Context Set** (`auraretail-churn-context`) in Knowledge Studio (`Project ID: gdp-event-l27oin`, `Location: us`, `Enrichment task: -`), displaying the published `Document` entries (`Net Revenue`, `auraretail_ds.customers`, etc.) pushed from the 9-file OKF v0.2 bundle.

#### Screenshot 5 – LookupContext and Remote MCP
File: `docs/images/ss_05_lookup_context_and_mcp.png`

![LookupContext and Remote MCP](docs/images/ss_05_lookup_context_and_mcp.png)

Shows Cloud Shell output for `LookupContext` returning BigQuery YAML schemas (`net_amount_usd`, `rev_adj_flg`, `order_channel`) and dataset linkage (`gdp-event-l27oin.auraretail_ds`), followed by `02_remote_mcp_discovery.py` receiving HTTP 400 (`Unsupported protocol version`) from `https://dataplex.googleapis.com/mcp` and falling back cleanly to discover the three MCP tools:
* `search_entries`
* `lookup_context`
* `lookup_entry`

#### Screenshot 6 – Before/After Notebook
File: `docs/images/ss_06_before_after_notebook.png`

![Before/After Notebook](docs/images/ss_06_before_after_notebook.png)

Shows the executed Stage 4 comparison cell in BigQuery Studio ([`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](notebooks/02_semantic_prep_and_grounded_ds.ipynb)) comparing the ungrounded SQL guess against the `FIN-POL-2026-04` Knowledge Catalog-grounded SQL:

| Metric | Ungrounded | Grounded |
|---|---:|---:|
| **Customer count** | 1,473 | 35 |
| **Order count** | 3,545 | 58 |
| **Revenue (USD)** | $605,831.91 | $17,653.70 |

*(Note: Stage 1B Gemini `ML.GENERATE_TEXT` PDF extraction is not shown in this capture and is not claimed as verified.)*

---

## 15. Author's Independent Contribution

* Executed the full infrastructure, unstructured signal, profiling/AutoDQ, Business Glossary, and Path B OKF v0.2 publication pipeline in Google Cloud Shell against GCP project `gdp-event-l27oin` and `auraretail_ds`.
* Verified the live `LookupContext` API output, Remote MCP fallback behavior, and Q3 FY2026 Before vs. After notebook comparison (**$605,831.91** vs. **$17,653.70**).
* Authored [`docs/EXECUTION_REPORT.md`](docs/EXECUTION_REPORT.md), updated [`docs/BLOG_POST.md`](docs/BLOG_POST.md) and this `README.md`, captured and converted all six execution screenshots (`docs/images/ss_01..ss_06.png`), and used Antigravity (`auraretail-kc-lab`) to audit repository completeness and secret hygiene without leaking credentials or personal emails.

---

## 16. Credits and Licence

* **Original Author & Series Architect:** Abirami Sukumaran ([`AbiramiSukumaran/project-02-knowledge-catalog-semantics`](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics))
* **License:** Preserved under the original **Apache License, Version 2.0** — see [`LICENSE`](LICENSE).
