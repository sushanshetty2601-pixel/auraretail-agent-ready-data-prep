# Project 2 Execution & Verification Report

> **Upstream Attribution:** Built from [Project 2: Semantic Data Prep, Unstructured Enrichment & Context Sets with Google Cloud Knowledge Catalog](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics) by **Abirami Sukumaran**, licensed under the [Apache License 2.0](../LICENSE).
>
> **Scope of This Document:** This report records the author's independent hands-on execution of Project 2 in Google Cloud Shell against an existing Project 1 dataset, keeping verified outcomes strictly separated from unexecuted paths and remaining deliverables.

---

## 1. Execution Environment & Scope

| Parameter | Verified Value |
|---|---|
| Execution Environment | Google Cloud Shell |
| Google Cloud Project | `gdp-event-l27oin` |
| Existing Project 1 BigQuery Dataset | `auraretail_ds` (location: `US`) |
| Context Set ID | `auraretail-churn-context` |
| Context Set Location | `us` |
| Context Set Curation Path | **Path B — OKF v0.2 (`okf_bundle/` + `@google-cloud/kcmd`)** |

*Note: Credentials, OAuth tokens, `.env` values, and personal email addresses are intentionally excluded from this repository.*

---

## 2. Stage-by-Stage Verified Results

### Stage 1 — APIs & 3-Identity IAM Configuration
* Configured via [`infra/01_enable_apis_and_iam.sh`](../infra/01_enable_apis_and_iam.sh) on project `gdp-event-l27oin` (no secrets or principal emails committed).

### Stage 2 — Unstructured Policy PDFs, Knowledge Signals & BigQuery Object Table
* Generated and uploaded **2 policy PDFs** (`refund_policy.pdf`, `vip_tier_sla_handbook.pdf`) along with the Markdown knowledge signals (`knowledge_signals/*.md`) to Cloud Storage via [`infra/02_upload_unstructured_signals.sh`](../infra/02_upload_unstructured_signals.sh).
* Created the BigQuery Cloud Resource connection and **BigQuery Object Table** (`auraretail_ds.obj_policy_documents`) referencing the uploaded PDFs in Cloud Storage (defined in [`sql/01_unstructured_object_table.sql`](../sql/01_unstructured_object_table.sql)).

### Stage 3 — Data Profiling, AutoDQ & Business Glossary
* **DataScan Jobs (3/3 succeeded):**
  1. `auraretail-profile-customers` (Data Profile on `auraretail_ds.customers`) — **Succeeded**
  2. `auraretail-profile-orders` (Data Profile on `auraretail_ds.orders`) — **Succeeded**
  3. `auraretail-dq-orders` (AutoDQ Data Quality scan on `auraretail_ds.orders` using [`infra/dq_specs/orders_dq_spec.json`](../infra/dq_specs/orders_dq_spec.json)) — **Succeeded**
* **Business Glossary (`auraretail-business-glossary`):** Created via [`infra/04_setup_glossary_and_templates.py`](../infra/04_setup_glossary_and_templates.py) with **2 categories** (`revenue-metrics`, `customer-segments`) and **4 terms** (`net-revenue`, `enterprise-vip`, `revenue-adjustment-flag`, `vip-refund-exception`).

### Stage 4 — Context Set Publication (`auraretail-churn-context`)
* **Path B (OKF v0.2 via `@google-cloud/kcmd`) — Completed:**
  * Published [`okf_bundle/`](../okf_bundle) into Knowledge Catalog Context Set **`auraretail-churn-context`** in location **`us`**.
  * `kcmd` publish summary: **9 entries published**, **0 updates**, **0 deletions** (`agents`, `assets`, `documents`, `assets/bigquery/auraretail_ds/customers`, `assets/bigquery/auraretail_ds/orders`, `assets/bigquery/auraretail_ds/support_tickets`, `documents/concepts/enterprise-vip-tier`, `documents/concepts/net-revenue`, `documents/policies/refund-exception-policy`).
* **Path A (Knowledge Studio Cloud Enrichment Task) — Not Completed:**
  * Path B was selected for Context Set curation; the Knowledge Studio UI Cloud Enrichment Task (Path A) was **not** run.

### Stage 5 — Programmatic Grounding (`LookupContext` API & Remote MCP)
* **`LookupContext` API (`scripts/01_lookup_context_demo.py`):** Verified; returned schemas for `auraretail_ds.customers` and `auraretail_ds.orders`.
* **Remote MCP Discovery (`scripts/02_remote_mcp_discovery.py`):** Executed and fell back to the standard Knowledge Catalog Remote MCP specification catalog, returning 3 tools:
  * `search_entries`
  * `lookup_context`
  * `lookup_entry`

### Stage 6 — Before vs. After Proof (5:00 PM Executive Query)
Comparison of the ungrounded SQL hypothesis (`cust_tier_cd = 3`, no `rev_adj_flg` or `FIN-POL-2026-04` policy filters) against the Knowledge Catalog-grounded SQL ([`sql/02_grounded_5pm_query.sql`](../sql/02_grounded_5pm_query.sql)) over Q3 FY2026 (`2026-07-01` to `2026-09-30`):

| Query Mode | Eligible Customers | Orders | Q3 Revenue (USD) |
|---|---:|---:|---:|
| **Before (Ungrounded)** | 1,473 | 3,545 | $605,831.91 |
| **After (Knowledge Catalog Grounded, `FIN-POL-2026-04`)** | 35 | 58 | $17,653.70 |
| **Delta (Ungrounded Overstatement)** | +1,438 | +3,487 | +$588,178.21 |

---

## 3. Verification Evidence & Unverified Items

### Captured Evidence (`docs/images/` & `docs/BLOG_POST.md`)
* [`docs/BLOG_POST.md`](BLOG_POST.md) — Grounded technical summary of the Path B implementation.
* [`docs/images/ss_01_profile_and_dq.png`](images/ss_01_profile_and_dq.png) — Cloud Shell execution of `03_run_profiling_and_dq_scans.sh` and `auraretail-dq-orders` job `SUCCEEDED`.
* [`docs/images/ss_02_business_glossary.png`](images/ss_02_business_glossary.png) — Knowledge Catalog Business Glossary (`AuraRetail Business Glossary`) with 2 categories.
* [`docs/images/ss_03_knowledge_studio_enrichment.png`](images/ss_03_knowledge_studio_enrichment.png) — Knowledge Studio Enrichment task (`auraretail-semantic-enrichment`) captured in `Running` state (Path A was not completed).
* [`docs/images/ss_04_context_set_graph.png`](images/ss_04_context_set_graph.png) — Context Set `auraretail-churn-context` (`gdp-event-l27oin`, location `us`) showing published entries.
* [`docs/images/ss_05_lookup_context_and_mcp.png`](images/ss_05_lookup_context_and_mcp.png) — Cloud Shell output for `LookupContext` YAML and Remote MCP fallback tool discovery (`search_entries`, `lookup_context`, `lookup_entry`).
* [`docs/images/ss_06_before_after_notebook.png`](images/ss_06_before_after_notebook.png) — BigQuery Studio notebook Stage 4 output (`1,473` / `3,545` / `$605,831.91` ungrounded vs. `35` / `58` / `$17,653.70` grounded).

### Unverified / Not Completed Items
1. **Gemini PDF Extraction (`ML.GENERATE_TEXT`):** Stage 1B in [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](../notebooks/02_semantic_prep_and_grounded_ds.ipynb) is **not marked as verified** here because its executed notebook output has not been captured or inspected.
2. **Path A (Knowledge Studio Cloud Enrichment Task):** Initiated (`Running` in `ss_03`), **not completed**; Context Set publication was completed via **Path B (`OKF v0.2` + `kcmd`)**.
