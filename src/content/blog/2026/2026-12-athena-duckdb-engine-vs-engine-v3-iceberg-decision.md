---
title: "When the Serverless Query Service Runs DuckDB: Deciding Between Athena Engine v3 and the DuckDB Engine Preview for Iceberg"
description: "Athena's DuckDB engine preview against engine v3: SQL dialect, pricing model, Iceberg v3 support and a test plan to run before moving any workload."
date: 2026-12-07T09:00:00Z
author: "Alex Merced"
tags:
  - Amazon Athena
  - DuckDB
  - Query Engines
slug: "athena-duckdb-engine-vs-engine-v3-iceberg-decision"
draft: false
image: "/images/blog.png"
---

Amazon Athena's DuckDB engine, in public preview since December 1, 2026, puts DuckDB behind Athena's serverless interface, reading Iceberg v3 and Parquet through the Glue Data Catalog and distributing one query across many workers. Teams on Athena engine v3 should treat AWS's speed and cost figures as claims to test against their own workloads.

DuckDB started as an in-process database you run on a laptop. It became the default tool for local analytics because it is fast on one machine and easy to embed. The open question for years was what happens when the data outgrows that machine. The usual answer was to move to a distributed engine with a different SQL dialect.

At re:Invent 2026, AWS gave a different answer. Athena, its serverless SQL service, now offers an engine built on DuckDB, in preview, next to the Trino-based Athena engine version 3 it has run for years. Simple queries run on one worker. Large ones spread across many, using a distributed DuckDB that AWS calls DuckDB Scales. The same SQL runs locally and in the service.

For teams that run Iceberg on AWS, this is a real decision with a long list of fine print. The SQL dialect changes. The pricing model changes. The set of supported table formats and governance features changes. And Iceberg v3 tables, which the new engine supports, cannot be read by engine v3 at all.

This article walks through what AWS announced, what the documentation confirms, what is missing in preview, how the pricing models compare, and how to test before moving any workload. It is an engine-choice decision, not an endorsement of either engine.

Disclosure: I work at Dremio, which builds a lakehouse query engine that competes with both Athena engines. I have kept this to documented facts and a test plan you can run yourself.

## What AWS Announced

The details below come from AWS's announcement and documentation, as summarized by AWS's Builder Center and by Classmethod's walkthrough of the preview documentation, FAQ and console on December 1, 2026. Classmethod notes that it reviewed documentation and console screens without running queries.

**The engine.** Amazon Athena, powered by DuckDB, runs queries written in DuckDB's SQL dialect on serverless workers that Athena provisions. Per the FAQ cited by Classmethod, the engine is DuckDB 2.0 and is positioned as the future SQL engine for Athena. Engine v3 workgroups remain supported. Classmethod also notes that Amazon announced on August 26, 2026 that it had agreed to acquire DuckDB Labs, the company behind DuckDB.

**Distribution.** Athena scales each query to its complexity and data volume. Simple queries run on a single worker. When a query processes more data than one worker handles quickly, Athena distributes tasks across workers. AWS says DuckDB Labs will release the distributed code as open source when the service reaches general availability, planned for early 2027, with DuckDB coming to Amazon EMR and Amazon Redshift after that.

**Catalog and tables.** Athena connects to the AWS Glue Data Catalog automatically. You query existing tables without redefining them. The documentation lists Apache Iceberg format v3 and Parquet tables through the Data Catalog, including tables in Amazon S3 Tables.

**Results in Arrow.** A new `GetQueryResultStream` API returns results in Apache Arrow format as they arrive. AWS also ships an Arrow Database Connectivity (ADBC) driver, and JDBC 4.x and ODBC 4.x drivers that support DuckDB workgroups.

**Local development.** An open source Athena extension for DuckDB, under the Apache License 2.0, lets a local DuckDB session attach an Athena workgroup, run queries in Athena and join the results with local data. AWS's pitch: build and prototype locally, then run the same SQL at scale.

**Migration help.** An Athena migration agent assesses a workgroup's recent queries for compatibility, translates them to DuckDB SQL, and validates translated queries by comparing row counts and schemas with the original.

**AWS's performance claim.** AWS says the engine runs up to 2x faster and costs up to 50% less than engine v3 on large datasets. The Builder Center recap specifies queries over 100 GB and labels these as vendor numbers, not independent benchmarks. Treat them as a hypothesis to test.

## What the Preview Supports for Iceberg

The Iceberg details matter most for lakehouse teams, so here they are in one place, from the documentation as summarized by Classmethod.

- **Read:** Iceberg format versions 1 through 3.
- **Write:** Iceberg format versions 2 and 3.
- **v3 features supported:** deletion vectors, the VARIANT type, row lineage, column default values and nanosecond-precision timestamps.
- **Not supported in preview:** `MERGE INTO`, `OPTIMIZE` and `VACUUM`. So row-level upserts and table maintenance through this engine are not available yet.
- **The compatibility trap:** tables in format version 3 cannot be read by Athena engine v3, and cannot be downgraded to version 2. The FAQ advises keeping tables at format version 2 if both engines share them.

That last point decides more migrations than any performance number. Upgrading a table to v3 to use deletion vectors or VARIANT makes it unreadable to every engine v3 workgroup in your account. If your estate runs both engines during a transition, which almost every estate will, keep shared tables on v2 until the last v3 reader is gone.

For the broader state of Iceberg v3 adoption across engines, see [The Iceberg v3 Readiness Report, November 2026](https://iceberglakehouse.com/posts/iceberg-v3-default-readiness-report-november-2026/). For how engine v3 handles Iceberg today, see [Athena Iceberg Tables](https://iceberglakehouse.com/iceberg/aws-athena-iceberg/). For how DuckDB reads Iceberg as a local engine, see [DuckDB and Apache Iceberg](https://iceberglakehouse.com/iceberg/duckdb-apache-iceberg/).

## What the Preview Does Not Support

The limitations list is long, and several items are deal-breakers for specific workloads. From the documentation as summarized by Classmethod:

**Formats and table types.** ORC, Ion and CloudTrail tables, Delta Lake and Apache Hudi tables, and tables that use partition projection cannot be read.

**Statements.** `MERGE INTO`, `OPTIMIZE`, `VACUUM` and `MSCK REPAIR TABLE` are unavailable. Use `glue_repair_table` in place of `MSCK REPAIR TABLE`. `SHOW CREATE TABLE`, `SHOW COLUMNS`, `SHOW PARTITIONS` and similar statements are unavailable. Session statements such as `SET`, `USE`, `ATTACH`, `INSTALL` and `LOAD` either fail or have no lasting effect.

**Engine settings.** The time zone is fixed to UTC. Memory limits and thread counts cannot be changed.

**Ordering.** Without `ORDER BY`, result row order is not guaranteed. Queries and tests that relied on incidental ordering in engine v3 will see different orders.

**Governance and catalogs.** S3 locations managed by AWS Lake Formation, cross-account catalogs and federated query catalogs are not supported. Only a Glue Data Catalog in the same Region as the workgroup is read.

**Production use.** The FAQ states the preview is for evaluation and testing and recommends running production workloads on engine v3 until general availability.

The Lake Formation item stands out. Many organizations enforce table, row and column permissions on Athena through Lake Formation. Those tables are out of reach in the preview. If your governance model runs through Lake Formation, the DuckDB engine is a testing tool for now, not a migration target. For how access policy placement affects engine choice in general, see [Policy That Travels With the Data](https://datalakehousehub.com/blog/policy-that-travels-with-the-data-lakehouse-enforcement/).

## A Single-Node Engine Going Distributed

The architecture shift deserves its own look, because it explains both the appeal and the risk.

Andy Warfield's keynote framing, as reported by attendees, was that more than 95% of queries fit on one host, but the remaining few percent account for most of the bytes processed in services like Athena. A single-node engine handles the many small queries efficiently. Something has to handle the few large ones.

DuckDB's strength has always been single-node efficiency: vectorized execution, tight memory use and no coordination overhead. Distributed engines like Trino pay coordination costs on every query, even small ones, in exchange for scaling out on large ones. An engine that runs small queries on one worker and only distributes when it has to aims to get both.

That design is sound in principle. The questions for a preview are practical:

- **Where is the switch point?** Athena decides when to distribute based on complexity and data volume. You cannot set it. Watch which of your queries cross it and how they behave on each side.
- **How mature is the distributed path?** Single-node DuckDB is battle-tested. Distributed DuckDB under Athena is new, and its code is not yet open for review. Expect the largest, most complex queries to find the most issues.
- **How do memory-heavy queries behave?** Engine settings like memory limits are fixed. Large joins and aggregations that spill are worth testing specifically.

For the broader case for single-node engines and where they stop scaling, see [Single-Node Data Engineering](https://iceberglakehouse.com/posts/2026-05-23-single-node-data-engineering-duckdb-datafusion-polars-lakesail/) and [The Whole Lakehouse Fits on Your Laptop Now](https://iceberglakehouse.com/posts/laptop-scale-lakehouse/).

## The SQL Dialect Change

The DuckDB engine runs DuckDB SQL, not the Trino-derived SQL of engine v3. Athena does not translate between them automatically. That is the largest migration cost for most teams.

DuckDB's dialect adds conveniences: `GROUP BY ALL`, `QUALIFY`, `PIVOT` and `UNPIVOT`, `ASOF JOIN`, queries that start with `FROM`, and `SELECT * EXCLUDE`. It also changes function names and semantics. The clearest example from the documentation is date formatting:

```sql
-- Athena engine v3 (Trino-based)
SELECT date_format(order_ts, '%Y-%m-%d %H:%i:%s') AS ts_text
FROM sales.orders;

-- Athena powered by DuckDB
-- Minutes change from %i to %M, and seconds from %s to %S
SELECT strftime(order_ts, '%Y-%m-%d %H:%M:%S') AS ts_text
FROM sales.orders;
```

The two functions use different format codes. In `date_format`, `%M` is the month name. In `strftime`, `%M` is minutes. Copy a format string from one engine to the other without changing it, and a report labeled with month names silently shows minutes. The query runs, returns rows and looks plausible.

That is the pattern to worry about throughout the migration. Queries that fail to parse are easy. Queries that parse and return different values are the expensive ones.

The migration agent helps. Its three steps:

1. **Assess** reads a workgroup's recent queries and reports compatibility with DuckDB.
2. **Translate** rewrites queries into DuckDB SQL and lists the changes.
3. **Validate** runs the translated query on DuckDB and compares the **row count and schema** with the original.

Validate does not compare values. A translated query that returns the right number of rows with the right column types and wrong numbers passes. The `%M` case passes. Aggregates computed with a different function, or decimal and date arithmetic with different semantics, pass. You need your own value-level comparison.

## How the Pricing Models Compare

The pricing model changes completely. This is where AWS's "up to 50% less" claim lives, and where your own numbers will differ most.

**Engine v3** charges for data scanned, or uses capacity reservations. The Tokyo Region list price checked by Classmethod is $5.00 per terabyte scanned.

**The DuckDB engine** charges for compute: DPU-hours, billed per millisecond, with a 100 millisecond minimum per query. One DPU typically provides 4 vCPUs and 16 GB of memory. The Tokyo list price is $0.35 per DPU-hour. Capacity reservations are also available. AWS's pricing page examples, as quoted by Classmethod: a 2-second query on 4 DPUs costs about $0.00078, and a 1-second query on 0.25 DPU costs about $0.0000243.

Those models reward different queries. Scan-priced engines charge for bytes read no matter how cheap the computation is. Compute-priced engines charge for time and resources no matter how few bytes are read. So:

- **Small, frequent queries** get cheaper under compute pricing, especially ones that scan a lot but compute little. This is the agentic and dashboard workload AWS highlights.
- **Heavy queries that scan little** can cost more under compute pricing, since a complex join over a small, well-pruned table burns compute without scanning much.

A simple break-even calculation helps frame tests. At the Tokyo list prices, a query scanning 100 GB costs $0.50 on engine v3. The same $0.50 buys about 1.43 DPU-hours on the DuckDB engine, which is 4 DPUs for about 21 minutes or 32 DPUs for about 2.7 minutes. If your 100 GB query finishes well inside that on the DuckDB engine, it is cheaper there. If it does not, it is not. Prices vary by Region, so redo this with your own Region's list prices.

### Cost controls change too

Three details from the documentation matter for budgets:

- You can set `min-dpu-count` and `max-dpu-count` per workgroup or per query, from 0.25 to 124. The per-query maximum varies by Region: 60 DPUs in Tokyo and Ohio, 124 in N. Virginia, Oregon and Ireland. The minimum is not a minimum charge.
- `BytesScannedCutoffPerQuery`, the scan limit many teams use as a cost guardrail on engine v3, can be configured on DuckDB workgroups but **is not enforced**. Use `max-dpu-count` and CloudWatch alarms on usage metrics instead.
- During preview, `DpuConsumedInMillis` from `GetQueryExecution` can vary even for the same query. Measure several runs per query before comparing.

The unenforced scan cutoff is the item most likely to cause a surprise bill. If your cost governance relies on it, replace it before you let real users near a DuckDB workgroup.

## Agent Workloads and the Compute Pricing Model

AWS lists high-volume and agentic querying as a primary use case for the DuckDB engine, and the pricing model explains why.

AI agents query differently from people. An agent answering one question often issues several queries: one to inspect a schema, one to sample values, a few to test hypotheses, then the final query. Each one is usually small. Under scan pricing, every query that touches a large table pays for the bytes it reads, even when the agent only needed ten rows. Under compute pricing with a 100 millisecond minimum, a query that finishes quickly on a fraction of a DPU costs a fraction of a cent. The pricing page example of a 1-second query on 0.25 DPU, at about $0.0000243, shows the scale.

That makes the DuckDB engine a sensible target to test for agent traffic, with three cautions.

**Agents write unbounded queries.** A human analyst rarely runs a cross join on two large tables by accident. An agent does it more often. With the scan cutoff not enforced, set `max-dpu-count` low on any workgroup agents can reach, and alarm on usage.

**Agents depend on ordering and formatting less, but on semantics more.** An agent reading `strftime` output with the wrong format code produces a confident wrong answer. Translated queries need the same value-level checks whether a person or an agent wrote them.

**Agents need governance most of all.** The preview's lack of Lake Formation support means governed tables are out of reach. Do not solve that by giving an agent's workgroup access to ungoverned copies. Route agents to governed data through a semantic layer or a governed engine until the DuckDB engine supports your policy model.

## Arrow Results and the Local Extension

Two features change how applications and developers connect to Athena, independent of which engine they choose for production.

**Arrow results.** `GetQueryResultStream` returns results in Apache Arrow format as they arrive, and the new ADBC driver speaks Arrow natively. For Python and other data-frame clients, that removes the row-by-row conversion older drivers do. Large result sets arrive as columnar batches that libraries like PyArrow, pandas and Polars use directly. If your application pulls large results out of Athena, test the Arrow path even if you keep engine v3 for the queries themselves, and check driver support for your workgroup's engine.

**The Athena extension for DuckDB.** A developer attaches an Athena workgroup from a local DuckDB session. Queries against attached tables run in Athena, and results come back to the local session as Arrow, where they join with local files. That supports a workflow many teams already want: explore and prototype on a laptop against samples, then run the same query against full tables without rewriting it for another dialect.

Two practical notes. The extension is open source under the Apache License 2.0, so you can read what it sends to the service. And the session statements unsupported in the service, such as `ATTACH` and `SET`, are local DuckDB statements in this workflow, so keep track of which side of the connection each statement runs on.

## A Test Plan

Here is a plan you can run in a week or two, in a non-production account or workgroup.

**1. Set up separately.** Create a dedicated DuckDB workgroup. Do not switch an existing engine v3 workgroup. Note from Classmethod's console review that a new workgroup's engine version cannot be changed after creation, and that creating a workgroup without specifying an engine uses automatic selection, which picks engine v3 and never DuckDB. Update the AWS CLI and SDKs, since versions released before December 1, 2026 do not support the new `EngineVersion` parameter or `GetQueryResultStream`. You can list engine versions with:

```bash
aws athena list-engine-versions --region us-east-1 \
  --query "EngineVersions[].SelectedEngineVersion" --output table
```

**2. Bucket your workload.** Pull a week of queries from engine v3 history and group them: small interactive queries, dashboard refreshes, large scans, complex joins, and any agent-generated queries. Pick 10 to 20 representative queries per bucket.

**3. Run the migration agent's Assess step.** It reports which queries need changes. Record the share that runs unchanged per bucket.

**4. Translate and compare values, not just counts.** For each query, run the engine v3 version and the DuckDB version against the same snapshot. Iceberg time travel makes this clean: pin both to the same snapshot ID. Compare full result sets, or at minimum checksums of sorted results. Add `ORDER BY` everywhere before comparing.

**5. Run the Iceberg feature checklist.** For your tables, check v2 tables with position deletes, tables with equality deletes, time travel by snapshot and timestamp, partition evolution, schema evolution, and any v3 tables you test with. Confirm results match engine v3 for every v2 case.

**6. Measure cost per query.** Record `DpuConsumedInMillis` over several runs per query, convert with your Region's price, and compare against engine v3's scanned bytes times its price. Do this per bucket, not as one average. Expect some buckets to get cheaper and others not.

**7. Check governance.** List every table governed by Lake Formation, every cross-account catalog and every federated source your queries touch. Those are out of scope in preview.

**8. Write down the result per bucket.** Move, wait for GA, or stay on engine v3.

## Failure Modes to Expect in a Mixed Fleet

Most accounts will run both engines for a while. These are the problems that shows up as.

**A v3 table breaks engine v3 dashboards.** Someone upgrades a shared table to format version 3 to test deletion vectors. Every engine v3 query against it fails. The upgrade cannot be reversed. Restrict who can change table format versions while both engines are in use.

**Silent value differences.** A translated query returns the same row count and schema with different values, through format codes, function semantics or time zone handling. The engine's fixed UTC time zone is worth checking against any engine v3 queries that assumed a session time zone.

**Surprise spend.** A workgroup without `max-dpu-count` and without alarms runs an expensive query, and the scan cutoff that used to catch it does nothing.

**Tests that pass by accident.** Result comparisons without `ORDER BY` fail randomly, and teams loosen the comparison until it passes. Sort before you compare, always.

## When to Stay on Engine v3 for Now

The preview is a strong candidate for experimentation and a weak candidate for production today. Stay on engine v3 when any of these hold:

- Your tables or permissions run through Lake Formation.
- You depend on `MERGE INTO`, `OPTIMIZE` or `VACUUM` in Athena.
- You read Delta Lake, Hudi, ORC or partition-projected tables.
- You use cross-account catalogs or federated queries.
- Your cost controls rely on `BytesScannedCutoffPerQuery`.
- Your SQL library is large and nobody has time for value-level validation.
- You need production support terms, since the FAQ recommends engine v3 for production until GA.

Use the preview to answer the questions that matter for GA: how much of your SQL translates cleanly, which buckets get cheaper, and which Iceberg features behave identically.

## How This Fits the Wider Engine Picture

Athena powered by DuckDB is one instance of a broader trend: in-process engines moving into managed services, and managed services exposing local-first workflows. The Athena extension for DuckDB is the interesting piece there. Developing against a local DuckDB, then attaching a remote workgroup for the heavy parts, shortens the loop between a laptop and production.

For Iceberg users, the healthiest outcome is more engines that read the same tables correctly. A table written by Spark, read by Trino, by Dremio, by DuckDB on a laptop and by DuckDB inside Athena is the open lakehouse working as designed. The v3 compatibility trap is the reminder that "reads Iceberg" is not one thing. Every engine supports a specific set of format versions and features, and you have to check the matrix for every table before you upgrade it. For how a single script tests several catalogs and engines against the same tables, see [Seven REST Catalogs, One DuckDB Script](https://iceberglakehouse.com/posts/seven-rest-catalogs-one-duckdb-script/).

Caching and acceleration interact with the choice too. A compute-priced engine changes the economics of caching results and materializations compared with a scan-priced one. For the general framework, see [Where to Cache in an Iceberg Lakehouse](https://datalakehousehub.com/blog/where-to-cache-iceberg-lakehouse/).

## What to Watch Before GA

Four things will decide whether the DuckDB engine becomes a default choice in 2027:

1. **Governance support.** Lake Formation and cross-account catalog support are the biggest gaps for enterprise adoption.
2. **Write and maintenance statements.** `MERGE INTO`, `OPTIMIZE` and `VACUUM` support decides whether the engine can own Iceberg pipelines or only read them.
3. **Open source DuckDB Scales.** AWS says the distributed code will be open sourced at GA. Open code lets the community review the distributed path and run it outside AWS.
4. **Stable billing metrics.** `DpuConsumedInMillis` varying in preview makes cost comparisons noisy. Stable metering at GA is what makes cost planning possible.

## Conclusion

Athena now offers two engines with different SQL dialects, different pricing models and different Iceberg support. The DuckDB engine reads Iceberg v1 through v3, writes v2 and v3, supports v3 features like deletion vectors and VARIANT, returns Arrow results, and runs the same SQL locally and in the service. AWS claims up to 2x speed and up to 50% lower cost on large datasets compared with engine v3. Those are vendor numbers.

The preview's limits are specific and, for many teams, decisive: no Lake Formation-managed locations, no cross-account or federated catalogs, no `MERGE INTO`, `OPTIMIZE` or `VACUUM`, no Delta, Hudi, ORC or partition projection, a scan cutoff that is not enforced, and the recommendation to stay on engine v3 for production until GA. Above all, upgrading a table to Iceberg v3 locks out engine v3 readers. Run the test plan, compare values rather than row counts, measure cost per workload bucket, and keep shared tables on v2 until every reader can handle v3.

## Keep Going

If this piece was useful, I have written a lot more on query engines, Apache Iceberg and lakehouse architecture. *Architecting an Apache Iceberg Lakehouse* covers how to choose and combine engines over shared Iceberg tables, including format version planning across mixed engine fleets. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [Amazon Athena documentation: Use Amazon Athena, powered by DuckDB](https://docs.aws.amazon.com/athena/latest/ug/use-duckdb.html)
- [AWS What's New: Amazon Athena now powered by DuckDB](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)
- [Classmethod: Amazon Athena previews a new DuckDB-based SQL engine](https://dev.classmethod.jp/en/articles/20261201-amazon-athena-now-powered-by-duckdb/), December 1, 2026
- [AWS Builder Center: re:Invent 2026 Data & AI keynote, what was announced](https://builder.aws.com/content/3MxF6Q3oUMigIelb03zsXYkaIxB/aws-reinvent-2026-data-and-ai-keynote-what-was-announced), December 3, 2026
- [re:Invent 2026 Data & AI Keynote, live notes](https://schristoph.online/blog/reinvent-2026-data-ai-keynote-live/)
