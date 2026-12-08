---
title: "Managed Database-to-Iceberg Replication vs Self-Run CDC: A Decision Matrix After Aurora PostgreSQL to S3 Tables"
description: "Managed Aurora to S3 Tables replication or self-run Debezium and Flink: a decision matrix for deletes, schema changes, catalog choice and maintenance."
date: 2026-12-07T09:00:00Z
author: "Alex Merced"
tags:
  - Apache Iceberg
  - CDC
  - Ingestion
slug: "managed-database-replication-vs-self-run-cdc-iceberg"
draft: false
image: "/images/blog.png"
---

Managed database-to-Iceberg replication, such as the Aurora PostgreSQL to S3 Tables preview announced December 2, 2026, moves change capture into the provider's service. Self-run CDC with Debezium and Flink or Spark leaves you owning connectors, merge logic and compaction. The choice turns on schema change handling, delete semantics, catalog choice and who maintains the tables.

Every analytics team eventually needs the operational database in the lakehouse. Orders, accounts, inventory and support tickets live in PostgreSQL or MySQL. Reporting, machine learning and AI agents need them next to everything else, in Apache Iceberg tables, fresh enough to matter.

For years the answer was a pipeline you built. Capture changes from the database log, stream them through Kafka, merge them into Iceberg with Flink or Spark, then run compaction so the tables stay fast. It works, and it is a lot of moving parts to own.

At re:Invent on December 2, 2026, AWS announced a preview that replaces that pipeline with a setting. Point an Aurora PostgreSQL cluster at an S3 table bucket, pick which tables to include, and changes show up as Iceberg tables within minutes. That is a real option now, and it raises the question this article answers: when does managed replication fit, and when do you still want to run CDC yourself?

This is a decision piece. It covers the three shapes of database-to-Iceberg change capture, compares them on the dimensions that decide real projects, and lists where each one breaks. The row-level mechanics of how Iceberg stores updates and deletes are covered on IcebergLakehouse.com in [What Iceberg V3 Advances Mean for CDC Pipelines](https://iceberglakehouse.com/posts/2026-05-24-iceberg-cdc-pipelines/) and the [Iceberg CDC knowledge base entry](https://iceberglakehouse.com/iceberg/iceberg-cdc/). This article links there for mechanism and stays on the decision.

## What the Aurora Preview Does

Start with the facts, since the preview is new and easy to over-read. The details below come from AWS's announcement as summarized by InfoQ and SiliconANGLE, and from Classmethod's walkthrough of the preview documentation and console on December 3. AWS calls it the Amazon Aurora PostgreSQL and Amazon S3 Tables integration.

**What it does.** You specify an Aurora PostgreSQL cluster as the source and an S3 table bucket as the target. After an initial full sync, the integration continuously applies inserts, updates, deletes and schema changes using change data capture. Changes normally appear within minutes after the source transaction commits. Tables register automatically in the AWS Glue Data Catalog.

**How it captures changes.** It uses Aurora's enhanced logical replication. Enabling it writes the values of all columns to the write-ahead log, which can raise I/O on the source cluster.

**What it writes.** Iceberg v2 tables. Updates and deletes are written as Iceberg equality delete files. S3 Tables runs maintenance like compaction on the replicated tables.

**Naming.** Each source database becomes a namespace named `{TargetPrefix}_{database}`, and each table becomes `{schema}_{table}`.

**Scope control.** Data rules, written as a JSON array, choose what replicates at the database, schema, table and column level. You can exclude columns that hold personal data. Filtering stops at columns. There is no row-level filter.

**Consistency.** Each table is transactionally consistent. Across tables the integration is eventually consistent, so a join across two replicated tables can see each one at a slightly different point in time.

**Limits worth knowing before you plan around it:**

- Tables without a primary key, partitioned tables and UNLOGGED tables are not replicated.
- One integration replicates one cluster to one table bucket, in the same Region.
- Adding a column with a default value, or changing a column to an incompatible type, triggers an automatic resync of that table.
- Dynamic masking with the `pg_columnmask` extension does not apply to replicated data. Exclude sensitive columns instead.
- You must delete the integration before a major version upgrade of the source, then recreate it.
- Target tables can be queried and dropped, but their data cannot be modified.
- Supported versions are Aurora PostgreSQL 16.4 and later, 17.4 and later, and 18.3 and later.

**Cost during preview.** No charge for continuous replication itself. Standard charges apply for the Aurora export used in the initial sync, the I/O and storage for the extra log data, and S3 Tables storage and compaction.

That is a capable feature with clear edges. Most of the decision below comes down to whether your tables and requirements sit inside those edges.

## Three Shapes of Database-to-Iceberg Change Capture

There are three ways to get OLTP changes into Iceberg today. They differ in how much the provider owns and how much you own.

**Shape 1: Managed replication.** The database or cloud provider runs capture, apply and table maintenance as one feature. You configure scope and target. The Aurora to S3 Tables preview is the newest example. Zero-ETL integrations from operational databases into warehouses follow the same model.

**Shape 2: Managed streaming CDC.** A managed service reads the database log and writes to Iceberg, but it is a separate product from the database. You choose the destination catalog and tables, and some tuning is yours. Managed ingestion services and cloud data streaming services that offer database-to-Iceberg replication fit here, as do hosted Debezium services.

**Shape 3: Self-run CDC.** You run the pieces: Debezium or a similar log reader, usually Kafka in the middle, and Apache Flink, Apache Spark or Kafka Connect with the Apache Iceberg sink to apply changes. You also run compaction and snapshot expiration.

These are not just points on a cost curve. Each shape decides who owns schema changes, how deletes land in Iceberg, which catalog holds the tables, and what happens when something goes wrong at 2 a.m.

For the related question of how event streams, rather than database changes, should land in Iceberg, see [Managed Row Ingestion vs Self-Run Streaming Into Iceberg](https://datalakehousehub.com/blog/managed-row-ingestion-vs-self-run-streaming-iceberg/). Event streams are append-heavy and schema-light. Database replication is update-heavy, delete-heavy and tied to a source schema that changes. The trade-offs differ enough to treat separately.

## The Decision Matrix

This is the core of the article. Each row is a question that decides real projects.

| Dimension | Managed replication (Aurora to S3 Tables preview) | Managed streaming CDC | Self-run CDC (Debezium plus Flink or Spark) |
|---|---|---|---|
| Sources | Aurora PostgreSQL 16.4+, 17.4+, 18.3+ | Several databases, varies by service | Any database with a supported log reader |
| Target catalog | S3 Tables, registered in Glue Data Catalog | Varies, often several Iceberg catalogs | Any Iceberg catalog you choose |
| Tables without primary keys | Not replicated | Varies | Supported with append or full-row handling you design |
| Partitioned source tables | Not replicated | Varies | Supported |
| Schema changes | Applied automatically, some trigger a table resync | Usually applied, rules vary | You decide, through Iceberg schema evolution |
| How updates and deletes land | Iceberg v2 equality delete files | Varies, often equality deletes | Your choice: equality deletes, MERGE with position deletes, or v3 deletion vectors |
| Freshness | Normally within minutes | Seconds to minutes | Seconds to minutes, your tuning |
| Row-level filtering | No, column-level only | Varies | Yes, any transform you write |
| Transformations in flight | None | Limited | Anything |
| Cross-table consistency | Per table, eventual across tables | Usually per table | Possible with transactional sinks, your design |
| Table maintenance | Handled by S3 Tables | Often handled | Yours: compaction, expiration, orphan cleanup |
| Writes to target by others | Not allowed | Varies | Allowed, with care |
| Source major version upgrade | Delete and recreate the integration | Varies | Your connectors handle it with a plan |
| Pricing model | Preview: no replication fee, standard resource charges | Service pricing | Your infrastructure and people |
| Who gets paged | Provider for the service, you for scope | Provider and you | You |

Three rows in that table usually decide the outcome. The next sections take them one at a time.

## Deletes: Equality Deletes and What They Cost Readers

The Aurora preview writes updates and deletes as Iceberg v2 equality delete files. That one fact has the largest effect on everyone who reads the tables, so it deserves a careful look.

An equality delete file says "delete any row where these columns equal these values," usually the primary key. It is cheap to write. The writer does not need to know where the old row lives. That makes it the natural choice for streaming CDC writers.

The cost moves to readers. To answer a query, an engine has to apply equality deletes against data files, which means comparing keys across files. Until compaction rewrites the affected data files, every read pays that cost. Tables with heavy update traffic accumulate equality deletes fast.

Two practical consequences follow:

- **Engine support.** The Classmethod summary of the preview documentation advises checking that engines other than Athena, EMR and Redshift support equality deletes. Most mature Iceberg engines do. Some lighter readers and libraries have had partial or slower support. Test every engine that will read the tables.
- **Compaction matters more.** S3 Tables runs maintenance on the replicated tables, which is a real advantage of the managed shape. Watch query performance on your highest-churn tables anyway, since maintenance runs on its own schedule.

Self-run CDC lets you choose. Flink's upsert mode writes equality deletes too. Spark `MERGE INTO` jobs that apply batches of changes write position deletes in v2 tables, or deletion vectors in v3 tables, which readers apply much more cheaply. The trade is freshness. A batch merge every few minutes is fresher than hourly but slower than continuous streaming. For the v3 mechanics, see [Iceberg V3 Deletion Vectors for Streaming Ingest](https://iceberglakehouse.com/posts/apache-iceberg-v3-deletion-vectors-streaming-ingest/).

If your downstream workload is dashboards and agents hammering the same high-churn tables, delete representation decides your query costs more than the replication choice does.

## Schema Changes: Automatic Is Not the Same as Free

Managed replication's biggest selling point is that schema changes apply automatically. That is true and valuable. Read the fine print anyway.

In the Aurora preview, adding a column with a default value, or changing a column to an incompatible type, triggers an automatic resync of that table. A resync rewrites the table from a fresh export. For a small table that is fine. For a large table it means time, Aurora export charges and a period when the target table is being rebuilt.

Developers add columns with defaults all the time. It is one of the most common migrations in any application. If your source team ships those regularly on large tables, managed replication turns routine migrations into rebuilds. That is not a reason to avoid it. It is a reason to coordinate with the application team and to know which of your tables are large enough for a resync to matter.

Self-run CDC puts schema handling in your hands. Debezium emits schema changes with events, and Iceberg supports adding, dropping, renaming and widening columns without rewriting data. Your pipeline decides how to map each source change to an Iceberg schema change. That is more work and more control. A self-run pipeline that handles a new column with a default as a plain Iceberg column add, with no rewrite, is cheaper for that case than a resync.

There is also the source upgrade. The preview requires deleting the integration before a major version upgrade of the Aurora cluster and recreating it afterward, which means a fresh initial sync. Self-run Debezium pipelines also need care across major PostgreSQL upgrades, mainly around replication slots, but you control the plan.

## Catalog and Lock-In

The preview writes to S3 Tables and registers tables in the Glue Data Catalog. The data is Iceberg, which is open. The tables live in one provider's table bucket and catalog.

That is fine if your lakehouse already runs on that catalog. If it runs on another Iceberg REST catalog, like Apache Polaris, you have a choice to make. Read from S3 Tables through catalog federation, or copy the tables into your main catalog. Each adds a step the managed feature was supposed to remove. For how catalogs federate today and where the gaps are, see the [Iceberg Catalog Federation Map, November 2026](https://datalakehousehub.com/blog/iceberg-catalog-federation-map-november-2026/).

Target tables are read-only for everyone but the integration. You can query and drop them, but not modify them. That is the right design for a replica. It also means you cannot enrich, repartition or reorganize the replicated table in place. Downstream modeling has to write new tables.

Self-run CDC writes wherever you point it, with whatever partitioning and sort order you design. For teams that treat the catalog as a strategic choice, that flexibility weighs heavily.

## Two Configurations Side by Side

Concrete configuration makes the difference in ownership easy to see.

### Managed: data rules for the Aurora preview

This rule set, adapted from the example in the preview documentation as summarized by Classmethod, replicates the `public` schema of the `sales` database and drops the `ssn` column everywhere:

```json
[
  {
    "Database": "*", "Schema": "*", "Table": "*",
    "Properties": { "TargetPrefix": "my_prefix", "ExcludeColumns": ["*"] }
  },
  {
    "Database": "sales", "Schema": "public", "Table": "*",
    "Properties": { "IncludeColumns": ["*"] }
  },
  {
    "Database": "*", "Schema": "*", "Table": "*",
    "Properties": { "ExcludeColumns": ["ssn"] }
  }
]
```

Rules apply top to bottom, and Aurora adds a default include-everything rule before yours. So the first rule excludes everything and sets the target prefix, the second includes what you want, and the last removes sensitive columns. Order matters. A later `IncludeColumns: ["*"]` re-includes columns an earlier rule excluded, so exclusion rules for sensitive data go last. The `TargetPrefix` cannot change after creation. The source cluster also needs logical replication enabled in its parameter group, which the console prompts for, followed by a reboot.

The replicated table then reads like any S3 Tables table in Athena:

```sql
SELECT *
FROM "s3tablescatalog/my-table-bucket"."my_prefix_sales"."public_orders"
LIMIT 10;
```

That is the whole pipeline. Everything else is the provider's job.

### Self-run: Debezium into Flink into Iceberg

The self-run equivalent needs at least two pieces of configuration. First, a Debezium PostgreSQL connector, here as Kafka Connect properties:

```properties
name=sales-cdc
connector.class=io.debezium.connector.postgresql.PostgresConnector
plugin.name=pgoutput
database.hostname=sales-db.internal
database.port=5432
database.user=cdc_reader
database.password=${secrets:cdc/password}
database.dbname=sales
topic.prefix=sales
table.include.list=public.orders,public.customers
column.exclude.list=public.customers.ssn
slot.name=sales_cdc_slot
publication.autocreate.mode=filtered
```

Second, a Flink SQL sink that applies those changes as upserts into an Iceberg table:

```sql
CREATE TABLE lake.sales.orders (
  order_id    BIGINT,
  customer_id BIGINT,
  status      STRING,
  amount      DECIMAL(12, 2),
  updated_at  TIMESTAMP(6),
  PRIMARY KEY (order_id) NOT ENFORCED
) WITH (
  'format-version' = '2',
  'write.upsert.enabled' = 'true'
);
```

The Debezium side reads the PostgreSQL log through the built-in `pgoutput` plugin, using a replication slot and a filtered publication so only the listed tables are captured. The column exclusion drops the sensitive field before it ever leaves the database host. The Flink side declares a primary key and turns on upsert mode, so each change event becomes a delete of the old row plus an insert of the new one. In v2 tables, those deletes are equality deletes, the same representation the managed preview uses.

Between those two configurations sit Kafka, the Flink job that reads Debezium's change events into that table, checkpointing, monitoring, compaction jobs and snapshot expiration. All of that is yours. In exchange you get row filters, in-flight transformations, tables without primary keys handled your way, any catalog, and partitioned source tables.

## Monitoring Each Shape

Whichever shape you choose, two signals tell you whether it is healthy: how far behind the source the capture is, and how much delete debt the Iceberg tables carry.

For self-run PostgreSQL CDC, replication slot lag is the signal that prevents outages. Run this on the source database:

```sql
SELECT slot_name,
       active,
       pg_size_pretty(
         pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)
       ) AS lag
FROM pg_replication_slots;
```

`active` tells you whether a consumer is attached. `lag` is the amount of write-ahead log the database is holding for that slot. A number that keeps growing means the consumer is stuck or too slow, and the source disk is filling. Alert on it.

For any shape, delete debt shows up in the Iceberg `files` metadata table, which lists data and delete files with a `content` column: 0 for data files, 1 for position deletes, and 2 for equality deletes. In Spark SQL:

```sql
SELECT content,
       COUNT(*)          AS files,
       SUM(record_count) AS records
FROM lake.sales.orders.files
GROUP BY content
ORDER BY content;
```

Run it on your highest-churn tables daily. A steadily rising count of content 2 files means equality deletes are accumulating faster than compaction removes them, and read performance will follow. On a managed table you cannot run compaction yourself, so that trend is the evidence to bring to the provider. On a self-run table, it tells you to compact more often.

For managed replication, also watch the source. Enhanced logical replication writes full row images to the log, so compare source I/O and log volume before and after you enable the integration.

## Where Each Shape Breaks

Every option fails somewhere. Knowing where saves you from discovering it in production.

**Managed replication breaks on:**

- Source tables outside its rules: no primary key, partitioned, or UNLOGGED. These are silently out of scope, so audit your source schema before committing.
- Frequent column adds with defaults on large tables, which trigger resyncs.
- Requirements for row-level filtering, such as replicating only one region's customers.
- Cross-table consistency. Joins across replicated tables can see slightly different points in time. Reports that must reconcile across tables at an exact moment need a different approach.
- Engines with weak equality delete support.
- A catalog strategy that is not centered on the provider's catalog.
- Major version upgrades, which force a full re-sync.

**Managed streaming CDC breaks on:**

- Gaps between what the service supports and what your source uses, such as specific data types or schema changes.
- Opaque failure handling. When it stalls, you depend on the provider's visibility.
- Cost at high change volumes, depending on the pricing model.

**Self-run CDC breaks on:**

- Replication slots that fall behind. A stalled consumer keeps PostgreSQL from discarding write-ahead log, and disk on the source database fills up. This is the most common serious incident in self-run PostgreSQL CDC. Monitor slot lag.
- Missing compaction. Equality deletes and small files pile up, and query performance degrades week over week.
- Schema changes the pipeline was not written to handle.
- People. The pipeline works as well as the team that owns it, and it needs owners on call.

## Which Workloads Fit Which Shape

Here is the practical guidance, by situation.

**Choose managed replication when** your source is a supported Aurora PostgreSQL version, your tables have primary keys and are not partitioned, column-level filtering is enough, minutes of latency is fine, and your lakehouse already uses the provider's catalog or federates with it. This covers a large share of "get the app database into analytics" projects. The time saved is real.

**Choose managed streaming CDC when** you need a source or target the database-native feature does not support, or you need a specific Iceberg catalog, and you still do not want to run the pipeline yourself.

**Choose self-run CDC when** you need row-level filtering or transformations in flight, your sources include partitioned tables or tables without primary keys, you need tables in a catalog of your choice with your own partitioning, you need control over delete representation for read-heavy workloads, or you already operate Kafka and Flink well.

**Mix them when** it makes sense. Many teams run managed replication for the long tail of simple tables and self-run CDC for the handful of large, complex or sensitive ones. Nothing forces one answer for an entire database estate.

For a broader view of ingestion tools and when batch beats CDC altogether, see [The Lakehouse Ingestion Tools Guide: Fivetran, Airbyte, dlt, and CDC vs Batch](https://iceberglakehouse.com/posts/lakehouse-ingestion-tools/). And for when you do not need to move data at all, see [The Era of Zero-ETL Federation](https://datalakehousehub.com/blog/zero-etl-federation-ai-agents/).

## Questions to Ask Before a Preview Becomes Your System of Record

A preview is for evaluation. AWS's preview terms apply, and features change before general availability. Before you build reporting or agent workloads on a preview integration, answer these:

1. **What is out of scope in our schema?** List tables without primary keys, partitioned tables and UNLOGGED tables. Decide how each gets into the lakehouse.
2. **How often do we add columns with defaults?** Estimate the resync cost on the largest affected tables.
3. **Which engines read these tables?** Test equality delete support and performance on each.
4. **What does the source pay?** Measure write-ahead log volume and I/O on the source cluster with enhanced logical replication on.
5. **Where do the tables need to live?** If not in the provider's catalog, plan federation or copying now.
6. **What is the plan for the next major version upgrade?** Schedule the re-sync window.
7. **What does it cost at GA?** Preview pricing waives the replication fee. Plan for a fee at general availability, and budget for it.
8. **Which reports need cross-table consistency?** Move them to a design that provides it.

If the answers fit, managed replication removes a pipeline you otherwise build and run yourself. If they do not, you know exactly which tables need a self-run path, and you can keep that path small.

## A Note on Postgres-Native Alternatives

One more option belongs in the picture. A growing set of PostgreSQL extensions read and write Iceberg directly from inside the database, and some managed PostgreSQL services now embed analytical engines like DuckDB. SiliconANGLE's coverage of the Aurora announcement notes that AWS previously embedded DuckDB in Aurora PostgreSQL so applications can query operational and lake data in one statement.

These approaches blur the line between replication and federation. Instead of copying changes out, the database reaches into the lake, or the lake reaches into the database. They fit different needs than replication, mainly mixed operational and analytical queries in one place. For an overview, see [Postgres Meets the Lakehouse](https://iceberglakehouse.com/posts/postgres-meets-the-lakehouse/).

## Conclusion

The Aurora PostgreSQL to S3 Tables preview makes the managed path real for a common case: a supported PostgreSQL database with primary-keyed, unpartitioned tables, column-level filtering, minutes of latency and a lakehouse built around the provider's catalog. It handles capture, schema changes and table maintenance for you, and the preview waives the replication fee.

The edges matter. Updates and deletes land as equality deletes, which shifts cost to readers until compaction runs. Some schema changes trigger full resyncs. Tables without primary keys and partitioned tables are out of scope. The target lives in one provider's catalog and cannot be modified. Self-run CDC with Debezium and Flink or Spark still wins when you need row filters, transformations, any catalog, control over delete representation, or sources the managed feature skips. Many teams will run both, and the decision matrix above is the way to sort each table into the right bucket.

## Keep Going

If this piece was useful, I have written a lot more on getting data into Apache Iceberg and designing lakehouse architecture. *Architecting an Apache Iceberg Lakehouse* covers ingestion patterns, CDC, table maintenance and catalog strategy end to end. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [InfoQ: AWS re:Invent 2026 highlights](https://infoq.com/news/2026/12/aws-reinvent-2026-highlights/), December 6, 2026
- [SiliconANGLE: AWS adapts its Aurora database to the demands of AI agents](https://siliconangle.com/2026/12/02/aws-adds-four-features-that-adapt-the-aurora-database-to-the-demands-of-ai-agents/), December 2, 2026
- [Classmethod: Aurora PostgreSQL continuous replication to S3 Tables (preview)](https://dev.classmethod.jp/en/articles/20261203-amazon-aurora-postgresql-s3-tables-preview/), December 3, 2026
- [AWS What's New: Aurora PostgreSQL and S3 Tables integration](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)
- [Debezium PostgreSQL connector documentation](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
