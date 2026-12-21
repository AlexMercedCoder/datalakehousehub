---
title: "2026 Year in Review: Apache Iceberg, Polaris, Ossie, Parquet and Arrow"
description: "The open lakehouse in 2026: Iceberg 1.11 and 1.12 plus v4 decisions, Polaris graduation and nine releases, Ossie in the Incubator, Parquet types and Arrow 27."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-iceberg
  - apache-polaris
  - apache-ossie
  - parquet
  - apache-arrow
  - year-in-review
slug: "2026-year-in-review-iceberg-polaris-ossie-parquet-arrow"
draft: false
image: "/images/blog.png"
---

At the end of 2025, I wrote a year in review on DataLakehouseHub covering four Apache projects: Iceberg, Polaris, Parquet and Arrow. This year the list has five names. Apache Ossie, the open semantic interchange standard, entered the Apache Incubator in June and spent the second half of the year preparing its first release. That addition says a lot about where the open lakehouse went in 2026. The stack that started with files and tables now reaches all the way up to business meaning.

The other theme of the year was maturity. Very little in 2026 was about convincing anyone to adopt open formats. At Iceberg Summit in April, more than 600 attendees sat through over 70 sessions, and the conversation was about operating these systems well: encryption, credential handling, upgrade policies, conformance, security advisories and the next spec version. That is what happens when real money depends on a technology.

This review goes project by project, then pulls out the threads that cut across all five, and ends with what to watch in 2027. If you want the 2025 baseline for comparison, start with last year's edition, the 2025 Year in Review covering Apache Iceberg, Polaris, Parquet and Arrow. This piece picks up where that one stopped.

A disclosure: I work at Dremio, which SAP acquired in July 2026. Dremio contributes to several of these projects, and I co-authored O'Reilly's books on Iceberg and Polaris. This review covers the open source projects only.

## The year at a glance

| Month | What happened |
|---|---|
| January | Polaris 1.3.0, the final incubating release. Arrow 23.0.0 moves C++ to C++20 |
| February | Polaris graduates to a top-level Apache project on February 18. Parquet publishes its Variant and geospatial type guides. Arrow 23.0.1 ships a security fix |
| April | Iceberg Summit 2026 in San Francisco, April 8 and 9. Polaris 1.4.0. Arrow 24.0.0 |
| May | Iceberg 1.11.0 on May 19. Polaris 1.5.0. Parquet forms a footer working group |
| June | Parquet format 2.13.0. Ossie enters the Apache Incubator |
| July | Polaris 1.6.0. Arrow 25.0.0. SAP completes its Dremio acquisition |
| August | Polaris 1.7.0. Parquet-java 1.18.0 |
| September | Polaris 1.8.0. Iceberg 1.12.0 release candidate. Parquet Modular Footer proposal |
| October | Iceberg 1.12.0 announced |
| November | Polaris 1.9.0 and 1.9.1. Arrow 26.0.1 |
| December | Ossie reaches spec freeze for 0.3.0-incubating. Iceberg v4 decisions land. Arrow 27.0.0 |

## Apache Iceberg: two big releases and a real v4

Iceberg had the busiest year of the five projects, and its work split into three streams: the Java release line, the spec, and the growing set of native implementations.

### Iceberg 1.11.0 and 1.12.0

Iceberg 1.11.0 shipped on May 19, 2026, with more than 1,000 commits from over 200 contributors. Two parts of that release stood out. The REST catalog protocol took on more responsibility, moving from a simple metadata endpoint toward a service that participates in planning and commits. And table encryption reached production completeness, including manifest list encryption. Encryption had been the most requested enterprise feature for years, and 1.11 closed that gap.

Iceberg 1.12.0 followed in early fall. Its release candidate passed in late September, and the community announced the release on October 1, with 777 commits from 142 contributors since 1.11. It was not a routine release. It removed Spark 3.4 support and Flink 2.0 support, removed position deletes that carry row data, and changed the default AWS HTTP client. It also expanded geospatial and Variant support, improved encryption and streaming reliability, and landed a large amount of groundwork for format version 4. Supported Spark lines moved to 3.5, 4.0 and 4.1.

For practitioners, the lesson of 1.12 was about upgrade order. Catalog servers such as Polaris embed the Iceberg Java library and need their own release before they fully support new client features. PyIceberg, iceberg-go and iceberg-rust release on their own schedules. Upgrading engines, catalogs and clients as one coordinated set became the expected practice. I wrote an upgrade guide for 1.12 on DataLakehouseHub that walks through that order.

### The v4 spec moved from design to decisions

In 2025, format version 4 was a set of design documents. In 2026 it turned into votes. The community worked through an adaptive metadata tree that replaces the fixed manifest list structure, root manifests that cut the number of metadata reads at planning time, and statistics changes such as stats-only fields. The guiding principle that came through the discussion is that the cost of a change to a table should be proportional to the size of the change, not to the size of the table.

By December, v4 decisions had locked in support for vectors, row timestamps and root manifest encryption. v4 is not finished, and no engine ships it by default. But the shape of the next format is now clear enough for engine and catalog teams to plan around.

### Iceberg beyond the JVM

The third stream was native implementations. Iceberg's Rust, Go, C++ and Python implementations all shipped substantial releases in 2026. iceberg-go 0.7.0 merged nearly 750 pull requests from 53 contributors in about four months. iceberg-cpp reached 0.4.0. PyIceberg reached 0.12.0. Iceberg Rust 0.11 went through several release candidates in September before shipping.

That matters because the next wave of engines and tools is not written in Java. DuckDB, DataFusion-based engines, Python data tools and native scan operators inside larger engines all need Iceberg libraries in their own languages. 2026 was the year those libraries became good enough to build on, which turned Iceberg from a Java project with ports into a multi-language format. It also raised new spec questions, because each fresh implementation hits edge cases the original Java code glossed over, and those threads sharpened the spec for everyone.

### The community

Iceberg Summit 2026, the third edition of the ASF-sanctioned conference, ran April 8 and 9 at the Marriott Marquis in San Francisco and grew to two full days. In the interest of full disclosure, I co-founded the event. The 2027 edition is set for May 19 and 20 in Santa Clara, California.

## Apache Polaris: graduation and a monthly release train

Polaris had the clearest milestone of the year. It graduated from the Apache Incubator to a top-level project on February 18, 2026, after roughly eighteen months of incubation. Graduation means the project met the ASF's bar for community governance, independence from any single vendor and release discipline.

The project then shipped at a steady monthly pace: 1.4.0 in April, 1.5.0 in May, 1.6.0 in July, 1.7.0 in August, 1.8.0 in September and 1.9.0 on November 14, followed by the 1.9.1 patch. The board report for May through July counted 761 pull requests opened and 651 merged.

### What Polaris added

The feature work in 2026 turned Polaris from a solid Iceberg REST catalog into a broader control plane.

**More formats.** Generic tables reached general availability in 1.3.0, so Polaris registers Delta Lake and Hudi tables alongside Iceberg. Later in the year, work on commit coordination for generic tables began, with formats like Lance in view.

**Federation.** Polaris 1.4.0 added federation to Hive Metastore, AWS Glue and other Iceberg REST catalogs. Polaris 1.5.0 added the Google BigQuery metastore.

**Authorization.** Open Policy Agent integration arrived in 1.3.0, an Apache Ranger authorizer arrived in beta in 1.5.0, and chain-aware authorization for views came together over the year.

**Storage and credentials.** Releases added STS session tags, KMS encryption support, a unified credential vending payload, multiple named storage configurations per catalog, stricter location checks, and Cloudflare R2 credential vending as a beta in 1.9.0.

**Persistence.** CockroachDB joined PostgreSQL as a Relational JDBC backend in 1.4.0, and a DynamoDB backend arrived as a beta in 1.9.0.

**Events.** Polaris gained multiple event listeners, a dedicated executor for them and a Kafka listener.

**Semantic models.** Polaris added a catalog entity for Apache Ossie semantic models, stored in namespaces next to the tables they describe, behind a feature flag with a beta label.

### Adoption and security

Commercial adoption broadened. Snowflake runs Snowflake Open Catalog as a managed Polaris service and stated in April that its Horizon Catalog uses Polaris as its catalog engine. Dremio's Open Catalog is built on Polaris. After acquiring Dremio, SAP announced a universal open catalog built on Polaris for SAP Business Data Cloud. Fivetran's managed data lake service uses Polaris as its default catalog. I mapped all of this on DataLakehouseHub in the Apache Polaris Ecosystem in 2026.

Success also brought scrutiny. The project published several security advisories during the year, and I tracked them on DataLakehouseHub in the Lakehouse Dependency CVE Ledger, which covered six Polaris advisories in its December edition. A public advisory process is a sign of a healthy project. It also means self-hosters need a patching practice.

One more community milestone: Jean-Baptiste Onofré, who shepherded Polaris through incubation, was elected to the ASF Board of Directors at the 2026 annual members' meeting, with the new board effective March 6, 2026.

## Apache Ossie: the newest layer arrives

Ossie is the story that will matter most in hindsight.

The project began as the Open Semantic Interchange, launched by Snowflake on September 23, 2025, with 17 participants including Salesforce, dbt Labs, BlackRock and RelationalAI. Its pre-Apache spec reached version 0.1.1 in December 2025. Over the following months the coalition grew past 50 organizations, including Databricks, AtScale, Qlik and Denodo.

In June 2026, Jean-Baptiste Onofré proposed the project to the Apache Incubator, the vote passed, and the Open Semantic Interchange became Apache Ossie (incubating). The mentors include Onofré, Holden Karau, Zili Chen and Russell Spitzer. Contributors from Snowflake, Dremio, Salesforce, Databricks, dbt Labs, RelationalAI, GoodData and Honeydew have all landed code.

### What Ossie defines

Ossie is a YAML and JSON specification for semantic models. A document holds datasets that point at tables, typed fields, metrics with aggregate expressions, relationships with explicit cardinality, `ai_context` text for agents and a clearly labeled block for vendor-specific extensions. The spec defines its own SQL dialect, OSSIE_SQL_2026, so that function behavior inside metric expressions means the same thing everywhere.

I wrote a full explainer on DataLakehouseHub, What Is Apache Ossie, for readers new to the spec.

### Ossie's year

Most of Ossie's 2026 went into the hard, unglamorous work of a young standard. The dev list argued through function semantics such as NULL handling in `GREATEST` and `LEAST` and week numbering in `DAYOFWEEK`. It debated whether semantic models should describe actions agents can take, and kept the spec on the describe side. It worked on what `Dataset.source` guarantees, on compatibility rules for minor and patch releases, and on a semantic query interface for agents and BI tools. In late October and early November, the Ossie list was the second busiest of the lakehouse lists, behind only Iceberg.

The first release took shape over the fall. The community settled on 0.3.0-incubating as its version, framed explicitly as a release that proves the ASF release process and passes legal review, not as a 1.0 declaration. Converters moved toward their own repository so they can release independently. In December, the spec reached freeze for 0.3.0.

Meanwhile, the Polaris integration gave Ossie a home in the catalog, so semantic models now live next to the tables they describe under the same access control.

## Apache Parquet: extending a format without breaking readers

Parquet's 2026 was about a problem only successful formats get to have. The community has more good ideas than safe ways to ship them, because billions of files and dozens of readers depend on every byte of the format.

### New types

Two long-awaited logical types arrived. The Variant type stores semi-structured data, such as JSON, in a binary form that engines read efficiently, with shredding that pulls common fields out into regular columns. Native geospatial types let Parquet store geometry and geography data with proper statistics. The Parquet project published guides for both in February. Iceberg adopted both types in its own spec, so table-level support and file-level support moved together.

### Releases and policy

Parquet format 2.13.0 shipped on June 13, 2026. On the Java side, parquet-java 1.17.1 shipped in May and 1.18.0 in August. Just as important as any release, the community voted in a major-version policy, which sets rules for when the format can make incompatible changes. The community also voted on IEEE 754 total order semantics for floating point comparisons, which fixes long-standing inconsistencies in how readers sort and compare NaN and signed zero values.

### The footer redesign

The biggest open question in Parquet is the footer. Today's footer is serialized with Apache Thrift and holds metadata for every column chunk. Readers must parse all of it, which hurts on very wide tables with thousands of columns.

In May, the community stood up a footer working group. In September, Jiayi Wang posted the first version of the Modular Footer proposal to the dev list, with a design document and a draft Thrift definition in parquet-format pull request 623. The proposal compares the modular approach with alternatives such as removing redundant fields, switching to FlatBuffers and adding a column chunk jump table. The debate continued through the end of the year. I covered the proposal in detail on DataLakehouseHub in the piece on the Parquet Modular Footer proposal.

## Apache Arrow: steady releases and a cleaner scope

Arrow kept its quarterly major release rhythm in 2026: 23.0.0 on January 18, 24.0.0 on April 21, 25.0.0 on July 10, a 26 line in the fall with 26.0.1 on November 3, and 27.0.0 in December.

A few changes stand out.

**C++20.** Arrow 23.0.0 moved the C++ codebase to the C++20 standard, a large modernization for downstream projects that build against Arrow C++.

**Flight SQL ODBC.** Arrow 23.0.0 also completed an ODBC driver for Arrow Flight SQL, buildable from source, which gives BI tools that speak ODBC a path to Flight SQL servers.

**Security.** Arrow 23.0.1 in February shipped a fix for a use-after-free vulnerability in the C++ IPC file reader, tracked as CVE-2026-25087. It was a reminder that the in-memory layer is part of the attack surface too.

**Deprecations.** Arrow 24.0.0 deprecated `pyarrow.gandiva` and several Feather features, trimming parts of the project that saw little use.

**ADBC scope.** The Arrow Database Connectivity (ADBC) project moved development of its DataFusion, BigQuery, Databricks and Snowflake drivers to the ADBC Driver Foundry, an independent community project. Arrow itself continues to maintain the Flight SQL, PostgreSQL and SQLite drivers.

**Language implementations.** Arrow Java 19.0.0 shipped in March, Arrow Go continued its 18.x line, and the Rust implementation continued its fast release cadence.

The pattern across Arrow's year was focus. The project kept the core formats and libraries strong, moved peripheral work to places better suited to it, and spent its effort on security, modern toolchains and connectivity.

## Threads that ran through all five projects

Looking across the five projects, a few themes repeat.

**Encryption and credentials.** Iceberg finished table encryption. Polaris tightened credential vending across clouds and added location checks and KMS support. Iceberg v4 locked in root manifest encryption. Security moved from an afterthought to a design constraint at every layer.

**Release discipline.** Polaris adopted a monthly train. Parquet voted in a major-version policy. Ossie debated stability rules before its first release. Iceberg 1.12 removed old integration surfaces on purpose. Each project made its rules for change more explicit.

**Security advisories as normal operations.** Polaris published advisories, Arrow shipped a CVE fix, and dependency vulnerabilities across the stack got tracked publicly. Teams running open source lakehouse components now need a patching practice for each one.

**Conformance and interoperability testing.** The community leaned into testing whether implementations actually match the spec, from REST catalog compatibility to Ossie function semantics. Claims of support are cheap. Tests are what separate deep support from shallow.

**AI agents as a design input.** Agents showed up in nearly every project's discussions. Ossie added `ai_context` and debated agent actions. Polaris added semantic models to the catalog and became a common target for Model Context Protocol (MCP) servers. Iceberg's metadata became context for agents choosing tables. The stack is now designed with non-human consumers in mind.

**Consolidation around open standards.** SAP acquired Dremio. Snowflake built Horizon's interoperability on Polaris. Fivetran defaulted to Polaris. Competitors joined the same semantic standard. The industry consolidated, and it consolidated toward open formats rather than away from them.

## Checking your own stack against 2026

A year in review is most useful if you act on it. One quick exercise is to check which Iceberg format versions your tables use, since v3 features such as Variant and deletion vectors only apply to v3 tables, and v4 planning starts with knowing your baseline.

This PyIceberg script walks every namespace in a REST catalog, such as Polaris, and counts tables by format version.

```python
from collections import Counter

from pyiceberg.catalog import load_catalog

catalog = load_catalog(
    "polaris",
    **{
        "type": "rest",
        "uri": "https://polaris.example.com/api/catalog",
        "warehouse": "prod",
        "credential": "client-id:client-secret",
        "scope": "PRINCIPAL_ROLE:ALL",
    },
)

def walk(namespace=()):
    for child in catalog.list_namespaces(namespace):
        yield child
        yield from walk(child)

versions = Counter()
for ns in walk():
    for identifier in catalog.list_tables(ns):
        table = catalog.load_table(identifier)
        versions[table.metadata.format_version] += 1

for version, count in sorted(versions.items()):
    print(f"format v{version}: {count} tables")
```

The script connects with the same REST settings any engine uses. The `walk` function recurses through nested namespaces, since Polaris allows namespaces inside namespaces. For each table it loads metadata and reads `format_version` from the table's metadata file. The output tells you how many tables are still on v1 or v2, which is your upgrade backlog before you adopt v3 features. Run it with a read-only principal, since it only loads metadata.

A second exercise takes five minutes. List the version of every lakehouse component you run: each engine's Iceberg client, your catalog, PyIceberg, Arrow and Parquet libraries. Compare them with the releases above. Anything more than two releases behind deserves a ticket, because the security fixes of 2026 landed in recent versions.

## What 2026 means for your role

The same year looks different depending on the job you do. Here is the short version for four roles.

**Platform engineers.** Your biggest 2026 change is release cadence. Polaris ships monthly, Iceberg shipped two releases with real breaking changes, and Arrow and Parquet kept moving. Build an upgrade calendar that covers every component, read upgrade notes on release day, and coordinate engine, catalog and client upgrades as one set. Add the security advisories for Polaris, Arrow and their dependencies to your patching process, if they are not there already.

**Analytics engineers.** Your biggest change is Ossie. For the first time, there is an open, vendor-neutral format for the metric definitions you maintain. You do not need to migrate anything yet, since the first release is 0.3.0-incubating and the spec is pre-1.0. You do want to try writing your ten most important metrics in Ossie, with explicit keys, cardinality and `ai_context`, so you understand the format before your tools start asking for it. The DataLakehouseHub guide to migrating MetricFlow and LookML models covers how.

**Architects.** Your biggest change is that the catalog became the center of the design. Polaris now holds Iceberg tables, generic tables, views and semantic models, federates other catalogs, vends credentials across clouds and publishes events. Decisions about catalog layout, access control and deployment model carry more weight than they did a year ago. The DataLakehouseHub article on mapping your org chart to Polaris catalogs, namespaces and roles is a good starting point.

**AI and agent builders.** Your biggest change is that the open stack now describes itself well enough for agents to use safely. Catalogs expose tables and semantic models through standard APIs, semantic models carry agent context, and table metadata tells agents about schemas, freshness and statistics. The work in 2027 is connecting those pieces with tight access control, so agents get the context they need and nothing more.

## The numbers behind the year

A few figures from 2026 give a sense of scale, all drawn from project announcements and reports.

- Iceberg 1.11.0 carried more than 1,000 commits from over 200 contributors, and Iceberg 1.12.0 carried 777 commits from 142 contributors.
- Polaris shipped seven feature releases in the calendar year, from 1.3.0 to 1.9.0, plus patches, and merged 651 pull requests in a single three-month window.
- Arrow 24.0.0 alone included 325 commits from 57 contributors.
- iceberg-go 0.7.0 merged nearly 750 pull requests from 53 contributors, 33 of them first-time contributors.
- The coalition behind Ossie grew from 17 launch participants to more than 50 organizations.
- Iceberg Summit drew more than 600 attendees to over 70 sessions.

Numbers like these do not measure quality by themselves. They do show that each project has a broad, active contributor base, which is the best predictor of whether an open source project stays healthy.

## What to watch in 2027

Here is my watch list for next year.

**Ossie's first release and the path to 1.0.** The 0.3.0-incubating release tests the process. The more important milestone is when the spec covers windowing and complex metric logic, and when the semantic query interface ships. Those two changes decide whether Ossie becomes the default format for metric definitions.

**Iceberg v4 in engines.** The spec decisions of 2026 turn into engine implementations in 2027. Watch for the first engines and catalogs that read and write v4 tables, and for the migration story from v2 and v3.

**The Parquet footer decision.** Whether the community adopts the Modular Footer, a variant of it, or an alternative shapes how Parquet handles very wide tables for the next decade.

**Polaris data sharing and lineage.** Cross-organization sharing, OpenLineage support and a broader catalog directory were all under discussion in 2026. Any of them landing changes what a catalog is expected to do.

**Catalog-level fine-grained authorization.** Row and column rules enforced at the catalog promise consistent security across engines. It remained a roadmap goal at the end of 2026.

**Agent-native interfaces everywhere.** Expect more MCP servers in front of catalogs and engines, more `ai_context` in semantic models, and more debate about what agents are allowed to do, not just what they are allowed to read.

## Conclusion

2026 was the year the open lakehouse grew a fifth layer and grew up in the other four. Iceberg shipped two major releases, made encryption production ready and turned v4 into concrete decisions. Polaris graduated, shipped nearly every month and became the catalog that competing vendors build on. Ossie entered the Apache Incubator and brought business meaning into the open stack. Parquet added Variant and geospatial types and started rethinking its footer. Arrow modernized its toolchain, fixed security issues fast and narrowed its scope.

Across all five, the conversation moved from adoption to operations: encryption, credentials, release policies, advisories and conformance. That is the sign of a stack that organizations now depend on, and it is a good place to be.

I will write the 2027 edition next December. Between now and then, the best way to keep up is to follow the dev lists, or a weekly digest of them, and to upgrade in small, regular steps.

## Keep Going

If this piece was useful, I have written a lot more on every layer of the open lakehouse. *Apache Iceberg: The Definitive Guide* and *Apache Polaris: The Definitive Guide* (O'Reilly) cover the table format and the catalog in depth, and *Architecting an Apache Iceberg Lakehouse* (Manning) shows how all the layers fit together. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
