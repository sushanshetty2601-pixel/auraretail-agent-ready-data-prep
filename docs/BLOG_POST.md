# Closing the 5:00 PM Semantic Gap with Google Cloud Knowledge Catalog

> **Independent Repository:** [`sushanshetty2601-pixel/auraretail-agent-ready-data-prep`](https://github.com/sushanshetty2601-pixel/auraretail-agent-ready-data-prep)
>
> **Upstream Attribution:** Based on [Project 2: Semantic Data Prep, Unstructured Enrichment & Context Sets with Google Cloud Knowledge Catalog](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics) by **Abirami Sukumaran**, licensed under the [Apache License 2.0](../LICENSE).
>
> This technical post documents my hands-on implementation in Google Cloud Shell against GCP project `gdp-event-l27oin` and Project 1's `auraretail_ds` dataset (`US`), publishing the bounded Context Set via **Path B (OKF v0.2 + `@google-cloud/kcmd`)**.

![Google Cloud Knowledge Catalog Architecture](images/kc_architecture.jpg)

---

## The Problem: Why Smart Data Science Agents Still Fail at 5:00 PM

In Project 1, an analytical agent could generate syntactically valid SQL across BigQuery tables (`customers`, `orders`, `support_tickets`, `web_events`)—yet failed when asked a business-critical executive question:

> *"Calculate last quarter's net revenue for Enterprise VIP customers who were eligible for an exception under our refund policy."*

Without semantic context, an ungrounded SQL query makes three compounding errors:
1. **Inverted tier code:** Assumes `cust_tier_cd = 3` is the highest tier, whereas `1` = Enterprise VIP, `2` = Gold, and `3` = Standard.
2. **Missing adjustment hygiene:** Sums `net_amount_usd` across returns, chargebacks (`rev_adj_flg = 'Y'`), and legacy negative POS glitches (`net_amount_usd <= 0`).
3. **Invisible unstructured policy:** Misses the **30-Day VIP Refund Exception (`FIN-POL-2026-04`)** defined in `refund_policy.pdf` (`tenure_days >= 180`, `>= 1` escalated ticket or average CSAT `< 3.0`, excluding `'Beauty'`).

---

## Step 1: Unstructured Policy Grounding & Statistical Trust Signals

Using the Project 2 automation scripts in Google Cloud Shell on `gdp-event-l27oin`:
1. **3-Identity IAM & APIs ([`infra/01_enable_apis_and_iam.sh`](../infra/01_enable_apis_and_iam.sh)):** Enabled Knowledge Catalog (`dataplex.googleapis.com`), BigQuery, BigQuery Connection, Storage, and Vertex AI APIs, and bound least-privilege roles across the User, Execution Service Account (`auraretail-kc-enrichment-sa`), and Knowledge Catalog Service Agent.
2. **Policy PDFs & BigQuery Object Table ([`infra/02_upload_unstructured_signals.sh`](../infra/02_upload_unstructured_signals.sh)):** Generated `refund_policy.pdf` and `vip_tier_sla_handbook.pdf` alongside Markdown dictionaries (`knowledge_signals/*.md`), uploaded them to Cloud Storage, and created BigQuery Object Table `auraretail_ds.obj_policy_documents` via Cloud Resource connection `auraretail-gcs-conn` ([`sql/01_unstructured_object_table.sql`](../sql/01_unstructured_object_table.sql)). *(Note: Stage 1B Gemini `ML.GENERATE_TEXT` PDF extraction in the repo notebook is left unverified here because its executed cell output was not captured.)*
3. **Data Profiling & AutoDQ ([`infra/03_run_profiling_and_dq_scans.sh`](../infra/03_run_profiling_and_dq_scans.sh)):** Ran all three DataScan jobs (`auraretail-profile-customers`, `auraretail-profile-orders`, and `auraretail-dq-orders` using [`infra/dq_specs/orders_dq_spec.json`](../infra/dq_specs/orders_dq_spec.json)) to `SUCCEEDED` status.

![Data Profiling and AutoDQ DataScan Execution](images/ss_01_profile_and_dq.png)

4. **Business Glossary ([`infra/04_setup_glossary_and_templates.py`](../infra/04_setup_glossary_and_templates.py)):** Created **AuraRetail Business Glossary** (`auraretail-business-glossary`) with **2 categories** (`Customer Tiers & Channels`, `Revenue & Finance Metrics`) and **4 canonical terms** (`net-revenue`, `enterprise-vip`, `revenue-adjustment-flag`, `vip-refund-exception`).

![AuraRetail Business Glossary in Knowledge Catalog](images/ss_02_business_glossary.png)

---

## Step 2: Publishing the Bounded Context Set (`Path B — OKF v0.2`)

Knowledge Catalog offers two interoperable paths to curate a bounded Context Set:
* **Path A (Knowledge Studio Cloud Enrichment Task):** Initiated `auraretail-semantic-enrichment` in Knowledge Studio (captured in **`Running`** state below); this cloud run was **not** completed or used for final publication.

![Knowledge Studio Enrichment Task Run](images/ss_03_knowledge_studio_enrichment.png)

* **Path B (OKF v0.2 + `@google-cloud/kcmd`) — Completed:** Selected the Git-versioned [`okf_bundle/`](../okf_bundle) and published via `kcmd` into **`auraretail-churn-context`** (location `us`). `kcmd` published **9 entries** (`agents`, `assets`, `documents`, `customers`, `orders`, `support_tickets`, `enterprise-vip-tier`, `net-revenue`, `refund-exception-policy`) with **0 updates** and **0 deletions**.

![Context Set Hierarchy](images/context_set_hierarchy.jpg)

![Published AuraRetail Context Set in Knowledge Studio](images/ss_04_context_set_graph.png)

---

## Step 3: Programmatic Agent Grounding (`LookupContext` & Remote MCP)

1. **`LookupContext` API ([`scripts/01_lookup_context_demo.py`](../scripts/01_lookup_context_demo.py)):** Retrieved compact YAML metadata and schemas (`net_amount_usd`, `rev_adj_flg`, `order_channel`, and `gdp-event-l27oin.auraretail_ds` resource linkage) for `auraretail_ds.customers` and `auraretail_ds.orders`.
2. **Remote MCP Discovery ([`scripts/02_remote_mcp_discovery.py`](../scripts/02_remote_mcp_discovery.py)):** Sent `tools/list` (`MCP-Protocol-Version: 2026-07-28`) to `https://dataplex.googleapis.com/mcp`. The endpoint returned HTTP 400 (`{"error":{"code":-32600,"message":"Unsupported protocol version"}}`), and the script fell back cleanly to the standard Knowledge Catalog MCP specification catalog, discovering **`search_entries`**, **`lookup_context`**, and **`lookup_entry`**.

![LookupContext YAML Output and Remote MCP Tool Discovery](images/ss_05_lookup_context_and_mcp.png)

---

## Step 4: Quantifying the Impact (Before vs. After Proof)

Executing the Stage 4 comparison in BigQuery Studio ([`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](../notebooks/02_semantic_prep_and_grounded_ds.ipynb) / [`sql/02_grounded_5pm_query.sql`](../sql/02_grounded_5pm_query.sql)) over Q3 FY2026 (`2026-07-01` to `2026-09-30`) proved the exact financial cost of ungrounded SQL:

| Metric | Ungrounded | Grounded (`FIN-POL-2026-04`) | Delta |
|---|---:|---:|---:|
| **Customer count** | 1,473 | 35 | -1,438 |
| **Order count** | 3,545 | 58 | -3,487 |
| **Revenue (USD)** | $605,831.91 | $17,653.70 | -$588,178.21 |

![Before vs After Grounding Diagram](images/before_after_grounding.jpg)

![Before vs After Notebook Execution Result](images/ss_06_before_after_notebook.png)

---

## Key Takeaways

* **Semantic governance is measurable:** Grounding `cust_tier_cd`, `rev_adj_flg`, and `FIN-POL-2026-04` removed a **$588,178.21** overstatement on a single executive revenue query.
* **Path B (`OKF v0.2` + `kcmd`) gives fast Git-first control:** Publishing the 9 OKF Markdown documents into `auraretail-churn-context` (`us`) succeeded cleanly without waiting for an asynchronous cloud enrichment job.
* **Protocol fallback matters in agent tooling:** Handling the HTTP 400 `Unsupported protocol version` response on `https://dataplex.googleapis.com/mcp` kept MCP tool discovery resilient.
* **Full audit trail:** See [`EXECUTION_REPORT.md`](EXECUTION_REPORT.md) and the project [`README.md`](../README.md) for the complete verification matrix and open items.
