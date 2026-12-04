# Oracle Integration Engineered on Medallion Architecture

![Oracle Integration Engineered on Medallion Architecture](images/medallion-banner.png)

> **Companion to Edition #6 of the [Real-World Oracle Integration](https://www.linkedin.com/newsletters/real-world-oracle-integration-7513260462159888384) newsletter on LinkedIn.** [Read the article](https://www.linkedin.com/pulse/oracle-integration-engineered-medallion-architecture-lo-psm-ii-euo3c/), [watch the ODTUG webinar](https://www.odtug.com/news/beyond-point-to-point-applying-the-medallion-architecture-to-oracle-integration), [subscribe](https://www.linkedin.com/newsletters/real-world-oracle-integration-7513260462159888384) for the next edition, or [connect with me](https://www.linkedin.com/in/moonraylo).

Most file-based integrations repeat the same nine steps: pull the data, keep a copy, read the file, stage it, transform it, build the target structure, deliver it, reconcile, and report the result. Point-to-point delivery builds those steps again for every feed.

This guide is the design detail behind the article. It takes the **Medallion Architecture** from data engineering (Bronze, Silver and Gold layers) and turns it into a framework for Oracle Integration 3 (OIC) and Oracle Fusion Cloud Applications: one architecture for every Fusion load and every Fusion extract, structured for **performance, auditability, support and maintainability**.

It covers the reference architecture, the folder layout, the run log and staging design, validation and reconciliation, HDL and FBDI load patterns, feeds out of Fusion, retention and security, and a runbook for support teams. It is a design guide: it shows how the framework fits together and why, so your team can build it to its own standards.

**Based on:** integration designs on recent Oracle Cloud projects, presented at the ODTUG webinar of December 3, 2026. Oracle facts are checked against the Oracle Integration 3 documentation through release 26.10 (November 2026). Names, file layouts and examples here are generic.

**Requirements:** Oracle Integration 3, Oracle Fusion Cloud Applications, and Oracle Autonomous AI Database for the database option. The folders-only option needs no database.

---

## Contents

* [The three layers](#the-three-layers)
* [Five rules that make it a framework](#five-rules-that-make-it-a-framework)
* [Reference architecture](#reference-architecture)
* [Folder layout and naming](#folder-layout-and-naming)
* [Interface configuration](#interface-configuration)
* [Run log and staging design](#run-log-and-staging-design)
* [Validation and reconciliation](#validation-and-reconciliation)
* [Loads into Oracle Fusion](#loads-into-oracle-fusion)
* [Feeds out of Oracle Fusion](#feeds-out-of-oracle-fusion)
* [Folders or a database?](#folders-or-a-database)
* [Retention and security](#retention-and-security)
* [Support runbook](#support-runbook)
* [Onboarding a new interface](#onboarding-a-new-interface)
* [AI agents on the same layers](#ai-agents-on-the-same-layers)
* [Limits worth knowing](#limits-worth-knowing)
* [Oracle sources](#oracle-sources)

---

## The three layers

![Three layers, adapted for integration](images/01-three-layers.png)

In a lakehouse, the layers serve many reports. In an integration, they serve one run and one target, so each layer gets one job, one store and one rule.

| Layer | Job | Where it lives | Rule |
|---|---|---|---|
| **Bronze** | Keep exactly what arrived | Its own OIC File Server folder (default) or its own OCI Object Storage bucket, with a run log row | Write once, never modify |
| **Silver** | Validate and transform | Staging tables in Autonomous AI Database: every line as text, a status and business reason on every row, then the valid rows in the target's shape | Reject rows, not files |
| **Gold** | Build what the target expects | An HDL zip, FBDI zip, vendor file or REST batch, stored with when and where it went | One output per target |

Bronze keeps a file **still encrypted** if it arrived encrypted. Gold is stored as proof of delivery: Bronze proves what arrived, Gold proves what was sent, and Silver explains the difference, row by row.

**Where the analogy ends.** A lakehouse Gold layer is a shared, long-lived data product. Integration Gold belongs to one target and one run. Silver here is not a curated analytics model either: it's a working area with a short retention period.

## Five rules that make it a framework

![From architecture to framework: five rules](images/02-five-rules.png)

| # | Rule | What it gives you |
|---|---|---|
| 1 | **One job per layer.** Bronze keeps, Silver validates and transforms, Gold delivers. | A change stays inside one layer |
| 2 | **One run ID.** Created when the file arrives, stamped on every file name, table row and output, and set as the **primary business identifier** in every OIC integration. | Any run can be found in OIC monitoring and in the database by the same value |
| 3 | **Counts at every layer.** Received, valid, rejected, delivered and loaded, written to a run log you own. | Reconciliation becomes arithmetic |
| 4 | **Restart from the layer that failed.** Each layer keeps its output. | No restaging at the source |
| 5 | **Build once, then set up.** The common steps are built once; a new interface is a lookup row, a typed view, a rules package and a Gold template. | Development time drops with every interface |

## Reference architecture

![One path for every load into Oracle Fusion](images/03-one-path-into-fusion.png)

**OIC moves the bytes; the database does the data work.** OIC routes, decrypts, transfers, delivers and records. Parsing, typing, validation and building Gold run in set-based SQL in Autonomous AI Database.

```
Source drops a file in /inbound/<interface>/ on the OIC File Server
   │  file-created event
   ▼
[Land]  (OIC integration)
   1. Interface key = file name prefix; read its row from the routing lookup
      (missing or inactive: move to /quarantine, alert, stop)
   2. Start the run in the database: run ID, duplicate check, interface lock, dependency check
   3. Move the file, unchanged, to /bronze/<interface>/<yyyy-mm>/<runId>_<file>
   4. Read it (decrypting PGP on the way if needed) and send the bytes to the database
   ▼
[Database job]  (Autonomous AI Database scheduler)
   5. Checksum, header and layout check, parse every line into the Silver staging table
   6. Validate: business rules, a status and reason on every row
   7. Transform: valid rows into target-ready rows
   8. Build Gold (one file per target object, zipped if the target needs it)
   9. Write the counts to the run log and call OIC back
   ▼
[Deliver]  (OIC integration, REST trigger called by the database)
  10. Fetch Gold, copy it to /gold/<interface>/<yyyy-mm>/
  11. Deliver by target: HDL submit, FBDI import, vendor push, or REST batches
  12. Send the masked reject report to the data owner, if there are rejects
   ▼
[Target result]  HDL status poll or FBDI callback, loaded counts to the run log, run closed
```

### OIC integrations

| Integration | Trigger | Job |
|---|---|---|
| Land | File Server file-created event | Steps 1 to 4 |
| Deliver | REST, called by the database | Steps 10 to 12 |
| FBDI Result | ERP Cloud adapter callback | Writes the import result to the run log |
| HDL Status | In-flow polling or scheduled | Polls the HDL job status, writes object counts to the run log |
| Rerun | REST (run ID, starting layer) | Restarts a run from stored data |
| Sweep | Scheduled, every 15 minutes | Picks up files with no run (missed events), runs past their expected callback, and runs waiting on a lock or dependency |
| Purge | Scheduled, daily | Deletes File Server files past retention, calls the database purge |
| Health Check | Scheduled daily and after each deployment | Verifies every lookup row: the connection exists, the rules package and typed view are valid |

Every integration sets the run ID as its primary business identifier and releases the interface lock in its global fault handler.

### Connections

| Connection | Purpose |
|---|---|
| File Server, plain | List, move to Bronze, write Gold, quarantine, purge |
| File Server, one per PGP key | Each feed's PGP keys. The lookup holds the connection identifier and the FTP adapter's **dynamic connections** (since 25.02) select it at runtime, so no Switch is needed |
| REST adapter to ORDS on the database | Sends files to Silver and fetches Gold, with OAuth client credentials |
| Autonomous AI Transaction Processing (ATP) adapter | Starts runs, takes locks, reads the run log |
| HCM Cloud and ERP Cloud adapters | HDL and FBDI submission, on OAuth |

### Moving the file into the database

| File size | Path |
|---|---|
| Most files | OIC sends the file as binary to an ORDS endpoint on the database. The handler stores it, starts a scheduler job and returns **202** at once, so no OIC call waits on parsing |
| Where ORDS isn't allowed | Base64 into a stored procedure through the ATP adapter. Practical up to about 7 MB: the encode function and the stored procedure request are each limited to 10 MB, and base64 adds about a third |
| Very large files | Land in Object Storage and load with `DBMS_CLOUD.COPY_DATA` (the ATP adapter's bulk import uses it), so the file never passes through OIC |

Test the request size your ORDS endpoint accepts in your own environment before you commit to a ceiling.

## Folder layout and naming

```
/inbound/<interface>/                      senders write here, nowhere else
/bronze/<interface>/<yyyy-mm>/<runId>_<original file name>
/gold/<interface>/<yyyy-mm>/<runId>_<gold file name>
/rejects/<interface>/<yyyy-mm>/<runId>_rejects.csv
/quarantine/                               unknown prefix, inactive interface, failed header check, duplicate
```

| Object | Pattern | Example |
|---|---|---|
| Inbound file | `<interface prefix>_<yyyymmdd>[_<seq>].<ext>` | `vendor_contribution_20261201.csv` |
| Interface ID | `<MODULE>_<OBJECT>_<SOURCE>_<IN or OUT>` | `PAY_CONTRIB_VENDOR_IN` |

## Interface configuration

One OIC lookup row per interface drives the whole framework. The Land integration reads it by the file name prefix. Each row holds:

* **Routing:** the interface ID, whether it's active, and which connection to read the file with. With one connection per PGP key, the FTP adapter's dynamic connections pick it at runtime.
* **File layout:** format, character set, header rows and layout version, for the parser and the header check.
* **Rules:** which per-interface rules to run in Silver.
* **Target and Gold settings:** HDL, FBDI, REST or a vendor file, with the output format and file names.
* **Ordering:** any interface that must load first for the same business date.
* **Retention** per layer, and **notification groups** for file, row and technical issues, as distribution list aliases, never personal addresses.

The lookup holds **configuration only**. Run state lives in the run log.

## Run log and staging design

The database side has three kinds of tables:

| Area | Holds |
|---|---|
| **Run log** | One row per run: file, checksum, business date, every count, status, the layer that failed, the target's request ID, and the Bronze and Gold locations. A unique key on interface, file name and checksum stops the same file loading twice. A second table keeps counts per target object (HDL business object, FBDI file), and a lock row per interface stops two runs from overlapping |
| **Silver** | Every line of every file as text, in one generic staging table for all interfaces, with a status and reason on every row. A second generic table holds the valid rows in the target's shape, header rows included, each traced to its source line: the only input to Gold. A correction log records every fix to Silver data, with old and new values |
| **Gold** | Exactly what was sent, one file per target object, with checksum, row count, when and where |

Design choices that matter:

* **Generic staging, one shared frame.** Both Silver tables share the same control columns (run, interface, record type, line order, status, reason), so one purge routine, one query pattern and one support view work across every interface.
* **Per-interface rules on top.** Each interface adds a typed view that names and types its columns, and a rules package with the same two entry points for every interface: validate the run, then transform it. The generic job calls them by run ID only, and checks the package name from the configuration against an allow list before it runs anything.
* **Monthly partitions** make the Silver purge a partition drop.
* **Run states** from received to loaded, plus quarantined, duplicate, waiting and failed (with the layer), so every run is in exactly one known state.
* **Who columns** on every table hold the real actor (an integration or a support user), not the shared database account.
* **Freeze enrichment per run.** Reference values are written into the transformed rows, so a later change in reference data never alters what a run sent.

## Validation and reconciliation

**Silver in two steps.** First load every line as text, so a bad value never stops the load. Then type and check it in SQL. Bulk loads reject nothing by default, so set a deliberate reject limit, and use DML error logging when you insert into typed tables.

**Rules run in this order**, each as one set-based statement:

1. File level, before staging: the header matches the agreed layout version (a new column shifts every later column in a positional file, so a mismatch quarantines the file), and the trailer count matches the detail rows.
2. Required fields and formats.
3. Reference data, against a **cached copy of Fusion data** refreshed from a BI Publisher, HCM Extract or BICC feed. Never one Fusion call per row.
4. Duplicates within the file and across earlier runs.
5. Totals and cross-row checks.

Every rejected row gets a **business reason** a data owner can act on ("Person number not found in Oracle Fusion"), not a technical error.

**Reconciliation is arithmetic.** Every run must balance:

| Check | If it fails, open |
|---|---|
| Trailer count = rows received | Bronze: the file is incomplete |
| Rows received = valid + rejected | Silver: rows unaccounted for |
| Valid = delivered | Gold: valid rows not built or not sent |
| Delivered = loaded (+ target errors) | The target's result: Fusion error report |

For example: 1,000 rows received, 990 valid, 10 rejected with a reason, 990 delivered, 990 loaded, nothing lost.

## Loads into Oracle Fusion

Arrive, Bronze and Silver work the same way for every target. Only the Gold output and the adapter change.

| Target | Gold | How it loads | Rerun |
|---|---|---|---|
| **HDL** | `.dat` files zipped | HCM Cloud adapter submits the load. HDL has no callback, so OIC polls the job status (within OIC's asynchronous time limits) and records success and error counts per business object | Safe: use `SourceSystemOwner` and `SourceSystemId` source keys with the `MERGE` instruction, so a reload updates records instead of duplicating them. MERGE never deletes |
| **FBDI** | CSV files per interface table, zipped | ERP Cloud adapter **Import Bulk Data** with a callback. The callback integration correlates the result to the run by ESS request ID | Not idempotent: send only the rejected rows again, after the interface tables are corrected or purged. Purge interface tables after a successful load |
| **REST** | Batches of records | REST or Fusion adapter calls for real-time and low-volume loads | Send in batches, never one call per record. Oracle lists invokes inside a loop as an antipattern |

HDL and FBDI still validate at import. Silver catches what you can check before you send; Fusion's own error report covers the rest, and its counts go into the run log per target object.

## Feeds out of Oracle Fusion

The same layers run in the same order, starting with the right extract.

| Extract | Use it for | How it reaches Bronze |
|---|---|---|
| **BI Publisher** | Targeted integration extracts: the common choice | Run as a scheduled job; OIC collects the output |
| **HCM Extract** | Worker and HR changes | Scheduled in HCM with WebCenter Content delivery; the HCM adapter picks up the latest document |
| **BICC** | Heavy volumes | Bulk extract to Object Storage, incremental, with a manifest |
| **Data Extraction Tool** (read-optimized data store) | Heavy volumes, going forward | Oracle describes it as the long-term replacement for BICC; rolling out by product area from 26B |

The extract lands in Bronze once and is checked in Silver once. **Each recipient gets its own Gold**: a payroll provider file, a bank file with its trailer totals checked before it's sent, a warehouse batch with its manifest.

## Folders or a database?

![Folders or a database for Silver](images/04-folders-or-database.png)

**Rule of thumb: if Silver needs SQL, it needs a database.**

| Folders (no database) | Autonomous AI Database |
|---|---|
| Small to medium files: Read Entire File up to 100 MB, or larger files in segments of 200 to 2,000 records | High volumes, large files or many runs a day |
| Row-level checks, each row validated on its own in OIC | Cross-row checks: duplicates, totals, joins |
| No database in the landscape, or none approved | Support and audit queries on staged rows |
| A handful of interfaces that rarely change | Many interfaces on one staging model |
| OIC lookups for mappings and settings | Reconciliation reports on the same staged data |

With folders, keep the same layers: `/bronze`, `/silver` (valid and rejected rows as files) and `/gold`, with the run log as a control file. Gold is stored either way. A real-time call that updates one record doesn't need three layers at all.

**Bronze on the File Server or Object Storage.** The OIC File Server is the cost-saving default: its 500 GB of storage is part of the Oracle Integration platform. Choose OCI Object Storage when Bronze needs more control: retention rules that block overwrite and delete, bucket-level access policies, lifecycle tiering to Archive storage, very large files loaded straight into the database with `DBMS_CLOUD`, or cross-region recovery. Give Bronze **its own bucket**: retention rules apply to a whole bucket, and prefixes aren't an isolation boundary.

## Retention and security

| Store | Default retention | Purge |
|---|---|---|
| Bronze | 13 months | Purge integration, by folder month (the File Server has no automatic cleanup) |
| Silver | 60 days (30 to 90) | Database job: drop monthly partitions past retention |
| Gold | 13 months | Database job and Purge integration |
| Run log | 7 years | Database job |

Set retention from your records policy, and get privacy sign-off before you lock Bronze under an Object Storage retention rule: HR and payroll files can be subject to erasure requests.

Bronze often holds the most sensitive data in the landscape. Keep each layer safe:

* **File Server:** senders write only to their own inbound folder; only OIC writes Bronze and Gold.
* **PGP:** files stay encrypted in Bronze. Decrypted bytes go straight to the database and never touch the File Server. PGP private keys live only in their connections; restrict who can edit them.
* **Database:** a dedicated staging schema. OIC's database user can only run the framework's entry points. Support reads masked views, not base tables. Encryption at rest is on by default; keep customer-managed keys in OCI Vault and use Data Safe to find sensitive columns.
* **Network:** a private endpoint where available, otherwise an access list limited to OIC's outbound addresses. ORDS endpoints are protected by an ORDS privilege and OAuth client credentials; the database calls OIC back with OAuth.
* **Logs:** counts and run IDs only, never personal data. Production tracing stays off.
* **Fusion:** OAuth on every Fusion connection. Password-based connections must move before Oracle's **March 31, 2027** deadline; the [Fusion OAuth guide](../fusion-oauth/README.md) covers how.

## Support runbook

**Where a run fails tells you who fixes it.**

| Failed at | Typical cause | Who fixes it | Notification | After the fix |
|---|---|---|---|---|
| Land or Bronze | Unknown prefix, duplicate, decryption failure, connection error | Integration support (or the sender, for a bad file) | File rejected, to the sender's business owner | Sender resends with a new name, or rerun from Bronze |
| Silver: rejected rows | Data quality | Data owner, with the rejected rows and reasons | Rows rejected: counts plus a masked reject report, attached if small, otherwise a link | Correct in the source for the next file, or correct in Silver (logged) and rerun from Transform |
| Transform or Gold | Mapping or format | Developers | Technical failure, to integration support | Rerun from Transform or Gold |
| Load | Fusion rejects records | Functional team, with Fusion's error report | Technical failure plus the target's counts | HDL: reload (MERGE). FBDI: resend only the rejected rows |

**Reruns** keep the original run ID and add a rerun entry to the run log:

| Start from | What it does |
|---|---|
| Silver | Re-parse from the Bronze file, then validate and transform again |
| Transform | Transform again only, for example after a mapping or reference data fix |
| Gold | Rebuild Gold from the stored transformed rows, with no re-enrichment |
| Load | Resend the stored Gold file |

Support never edits staged data directly (fixes go through the logged correction step), and never asks the source to resend while Bronze holds the file.


## Onboarding a new interface

1. Agree the file name, layout and layout version with the sender.
2. Create the PGP connection, if the feed uses a new key.
3. Write the typed view and the rules package (validate and transform) with unit tests.
4. Add the lookup row, including the Gold settings and retention.
5. Promote all of it as one release. The Health Check runs after the deployment and fails the release if the lookup row points to a missing connection or an invalid package or view.

No new integration is needed. That's rule 5: build once, then set up.

## AI agents on the same layers

Oracle Integration can expose integrations as agent tools through a project's MCP server (since 25.10), and the MCP Gateway (since 26.10) adds PII detection, tool filters and business policies in front of them. A support agent built on this framework uses the layers as its toolset:

| Tool | Reads or does |
|---|---|
| Run summary | Status and counts from the run log |
| Rejected rows | Reasons and counts from Silver, sensitive fields masked |
| Runbook search | A knowledge base built from this runbook |
| Request a rerun | From the failed layer, behind human approval |

Bronze is never a tool: raw files stay out of an agent's reach. Agent tools need REST-triggered integrations, so wrap scheduled flows. Agentic AI features need the Enterprise or Healthcare edition, and availability varies by release and region.

## Limits worth knowing

| Limit | Value | Design response |
|---|---|---|
| Read Entire File | 100 MB | Read larger files in segments, or load from Object Storage into the database |
| Base64 encode function, ATP adapter stored procedure request | 10 MB each | Use ORDS for files; base64 only as a fallback up to about 7 MB |
| Notification email (default method) | 2 MB in total for body and attachments; the body alone up to 500 KB | Send a link to large reject files |
| Production instance retention in OIC | 32 days by default | Your run log is the audit record |
| Resubmit | Asynchronous instances only | Restart from the failed layer instead |
| Business identifiers | Up to 3 per integration, one primary | Run ID as the primary |
| File Server storage | 500 GB included | Purge on schedule; Object Storage for long retention |
| Connectivity agent | Lower payload limits | Keep large file traffic off the agent |

**Licensing:** on Oracle Integration for SaaS, integrations need an Oracle SaaS endpoint. Sweep, Purge and Health Check have none, so confirm your edition before design.

Limits change between releases: check the service limits for your version.

## Oracle sources

**Oracle Integration 3**

* [Component: Integrations (service limits, instance retention)](https://docs.oracle.com/en-us/iaas/application-integration/doc/component-integrations.html)
* [About File Server](https://docs.oracle.com/en/cloud/paas/application-integration/file-server/file-server.html) and [File Server FAQ](https://docs.oracle.com/en/cloud/paas/application-integration/file-server/file-server-faq.html)
* [Process Files in Schedule Integrations with a Stage File Action](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/process-files-scheduled-integrations-stage-file-action.html)
* [Assign Business Identifiers for Tracking Fields in Messages](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/assign-business-identifiers-tracking-fields-messages.html)
* [Resubmit Failed Messages](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/resubmit-failed-messages.html)
* [Avoid Common Integration Pattern Pitfalls](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/avoid-common-integration-style-pitfalls.html)
* [FTP Adapter: Invoke Dynamic Connections Page](https://docs.oracle.com/en/cloud/paas/application-integration/ftp-adapter/invoke-dynamic-connectons-page.html) and [What's New, February 2025 (25.02)](https://docs.oracle.com/en/cloud/paas/application-integration/whats-new/release-25_02-february-2025.html)
* [What's New, September 2025 (25.10): projects as MCP servers](https://docs.oracle.com/en/cloud/paas/application-integration/whats-new/release-25_10-september-2025.html) and [What's New, September 2026 (26.10): MCP Gateway](https://docs.oracle.com/en/cloud/paas/application-integration/whats-new/release-26_10-september-2026.html)

**Oracle Fusion loads and extracts**

* [HCM Adapter: Invoke Operation Page (Query the Status of an HCM Data Loader Job)](https://docs.oracle.com/en/cloud/paas/application-integration/hcm-adapter/invoke-operation-page.html)
* [HCM Data Loader Data Sets REST Endpoints](https://docs.oracle.com/en/cloud/saas/human-resources/farws/api-hcm-data-loader-data-sets.html)
* [HCM Data Loader: How You Supply Source Keys](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/how-you-supply-source-keys.html)
* [ERP Cloud Adapter: Invoke a File-Based Data Import (FBDI) Job](https://docs.oracle.com/en/cloud/paas/application-integration/erp-adapter/invoke-file-based-data-import-fbdi-job.html)
* [Architecture Center: Learn About Importing File-Based Data to Oracle Fusion Cloud ERP](https://docs.oracle.com/en/solutions/import-data-for-enterprise-resource-planning/index.html)
* [Architecture Center: Learn About Loading Data into Oracle Fusion Cloud HCM](https://docs.oracle.com/en/solutions/load-data-into-hcm-cloud/index.html)
* [Data Extraction Tool (26B)](https://docs.oracle.com/en/cloud/saas/procurement/26b/fainp/prc-data-extraction-tool.html)

**OCI and Oracle AI Database**

* [Object Storage Data Retention Rules](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingretentionrules.htm)
* [Object Storage Object Lifecycle Management](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usinglifecyclepolicies.htm)
* [Autonomous AI Database: Copy Data into an Existing Table (DBMS_CLOUD.COPY_DATA)](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/load-data-cloud-copy.html)
* [SQL Reference: INSERT (DML error logging)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/INSERT.html)
* [APEX_DATA_PARSER.PARSE Function](https://docs.oracle.com/en/database/oracle/apex/26.1/aeapi/APEX_DATA_PARSER.PARSE-Function.html)
* [Overview of Oracle AI Data Platform (Medallion Architecture with bronze, silver and gold layers)](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/overview-oracle-ai-data-platform.html)

## Revision history

| Version | Date | Change |
|---|---|---|
| 1.0 | December 2026 | First public version: design guide and support runbook, companion to Edition #6 and the ODTUG webinar of December 3, 2026. |

---

## Follow the newsletter

This guide is the companion to **[Edition #6 of Real-World Oracle Integration](https://www.linkedin.com/pulse/oracle-integration-engineered-medallion-architecture-lo-psm-ii-euo3c/)**, my LinkedIn newsletter: production-tested Oracle Integration patterns, one edition at a time. The recording of the [ODTUG webinar](https://www.odtug.com/news/beyond-point-to-point-applying-the-medallion-architecture-to-oracle-integration) walks through the same design. Subscribe for the next edition, and connect with me if you want to compare notes on your own setup.

[![Subscribe to the Real-World Oracle Integration newsletter on LinkedIn](../../assets/newsletter-banner.png)](https://www.linkedin.com/newsletters/real-world-oracle-integration-7513260462159888384)

**[Subscribe to the newsletter](https://www.linkedin.com/newsletters/real-world-oracle-integration-7513260462159888384)** · **[Connect on LinkedIn](https://www.linkedin.com/in/moonraylo)** · **[Oracle ACE profile](https://ace.oracle.com/ords/ace/oapt/profile/moonraylo)**

*Moon Ray Lo, Oracle ACE Apprentice. The postings on this site are my own and do not represent Huron's positions, strategies or opinions. Oracle features and behavior change between releases: confirm each step against Oracle's current documentation for your version, and test in non-production first.*
