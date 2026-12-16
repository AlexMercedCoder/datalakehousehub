---
title: "Velox Moves to the Linux Foundation: What a Neutral Execution Engine Changes for Lakehouse Engine Choice"
description: "Meta is contributing Velox to the Linux Foundation. What the move changes for teams weighing Velox and Apache DataFusion execution layers in the lakehouse."
date: 2026-12-16T09:00:00Z
author: "Alex Merced"
tags:
  - velox
  - apache-datafusion
  - query-engines
  - open-source-governance
  - linux-foundation
  - apache-arrow
slug: "velox-foundation-lakehouse-engine-choice"
draft: false
image: "/images/blog.png"
---

Meta announced on December 7, 2026 that it is contributing Velox, its C++ execution engine, to the Linux Foundation, which intends to form a Velox Foundation. For lakehouse teams the change is governance: a vendor-neutral home for an execution layer used by several engines, alongside Apache DataFusion at the Apache Software Foundation.

Most lakehouse users never touch Velox directly. They use Presto, Spark, or a managed service, and Velox sits inside, doing the work of reading columns, evaluating expressions, joining, and aggregating. That is exactly why its governance matters. When one execution library sits underneath several products from several companies, who controls that library shapes what those products can do and how fast they can change.

This article covers what the announcement says and does not say, how Velox compares to the other shared execution layer in the open lakehouse, Apache DataFusion, and how to use governance as one input when choosing engines. It is a decision piece. For a technical comparison of the two execution kernels, read [Building Composable Query Engines with Rust Runtimes](https://iceberglakehouse.com/posts/2026-05-24-composable-query-engines/) on IcebergLakehouse.com.

A note on affiliation: I work at Dremio, whose query engine is built around Apache Arrow. Dremio is not a party to the Velox announcement, and this article treats both Velox and DataFusion as open projects that lakehouse teams evaluate on their merits.

## What Was Announced, and What Was Not

The [Linux Foundation press release](https://www.linuxfoundation.org/press/linux-foundation-announces-intent-to-launch-velox-foundation) went out on December 7, 2026, timed to Open Source Summit Japan in Tokyo. Meta published a companion post on its engineering blog the same day, [Meta is contributing Velox to the Linux Foundation](https://engineering.fb.com/2026/12/07/open-source/meta-is-contributing-velox-to-the-linux-foundation/).

Here is what the announcement contains.

- **An intent to launch.** The Linux Foundation "announced its intent to launch" the Velox Foundation. The foundation does not exist yet as a formal entity with a charter and board.
- **A contribution.** Meta is contributing Velox, which it describes as a library of reusable, high-performance data processing components, to the Linux Foundation.
- **A list of supporters.** The release names Ant Group, DataPelago, IBM, Google, Meta, Microsoft, NVIDIA, and Uber, "and more."
- **Statements of current use.** IBM says Velox powers Presto C++ and GPU-native execution in IBM watsonx.data. Google says it co-develops Velox to power its Lightning Engine for Spark workloads. Microsoft says Velox powers the Native Execution Engine in Microsoft Fabric. NVIDIA describes a Velox-cuDF module that runs workloads on GPUs.
- **A scope beyond one project.** The foundation will support "the neutral growth of Velox and related projects," which will be added over time.

Here is what the announcement does not contain.

- **No launch date.** There is no date for the formal launch, governance structure, or first board.
- **No charter.** There is no published charter describing membership tiers, technical governance, voting, or trademark policy.
- **No list of related projects.** "Related projects" are not named.

That last group matters for anyone making decisions. Most of what makes a foundation neutral lives in its charter. Until the charter is public, the announcement says where Velox is going, not exactly how it will be run.

## What Velox Is

Velox is an execution library, not a query engine. It does not parse SQL, manage users, or talk to catalogs. It provides the components an engine uses to execute a physical plan once the engine has decided what to run.

Those components include an in-memory columnar data format called vectors, an expression evaluator for filters and projections, operators for scans, joins, aggregations, sorts, and exchanges, memory management, and connectors to read file formats such as Parquet and ORC. An engine built on Velox keeps its own front end, including the SQL dialect, the optimizer, the catalog integration, and the scheduling, and hands Velox a plan to run.

Meta open sourced Velox in 2022 to share one execution layer across its own systems instead of maintaining separate ones for each engine. The idea spread. Presto's C++ worker, often called Prestissimo, replaces Presto's Java execution with Velox. Several Spark accelerators replace Spark's JVM execution with Velox while keeping Spark's planner and APIs, including Google's Lightning Engine, Microsoft Fabric's Native Execution Engine, and the Apache Gluten project.

Velox's memory format is closely aligned with Apache Arrow's columnar format. Velox vectors and Arrow arrays describe data the same way for most types, and the two communities have influenced each other. The string view layout that Arrow added in recent years, for example, came out of the same design thinking that Velox and other engines used for fast string processing. For lakehouse users, that alignment means data moves between Velox-based engines and Arrow-based tools with little conversion cost.

## The Other Shared Layer: Apache DataFusion

Velox is not the only shared execution layer in the open lakehouse. Apache DataFusion fills a similar role in Rust.

DataFusion started as a subproject of Apache Arrow and became its own top-level Apache project. It is a query engine library with a SQL front end, a planner and optimizer, and an execution engine built directly on Arrow's Rust implementation. Projects build on DataFusion at different levels. Some use the full stack, SQL included. Others use only its execution layer, the way engines use Velox. Apache DataFusion Comet, for example, accelerates Spark by translating Spark plans into DataFusion execution, which is the same pattern Velox-based Spark accelerators follow.

The two projects differ in three ways that matter for engine choice.

| Factor | Velox | Apache DataFusion |
| --- | --- | --- |
| Language | C++ | Rust |
| Scope | Execution components only | Full engine library with SQL, planner, and execution |
| Memory format | Velox vectors, aligned with Arrow | Apache Arrow arrays natively |
| Governance today | Contributed to the Linux Foundation, foundation forming | Apache Software Foundation top-level project |
| Spark acceleration project | Apache Gluten and vendor engines | Apache DataFusion Comet |
| Named production uses in this release | Presto C++, IBM watsonx.data, Google Lightning Engine, Microsoft Fabric | Not covered by this announcement |

The table shows the two projects are closer in purpose than their languages suggest. Both aim to be the shared execution layer that many engines build on. Velox was built inside a large company and is now moving to a foundation. DataFusion was built inside an Apache project and has been foundation-governed from the start.

## Trying Both in Spark

Both layers show up most often for lakehouse teams as Spark accelerators, so that is the easiest place to compare them on your own workloads. Here are the core settings for each. Use one at a time on a test cluster, with your real Iceberg tables and queries.

```properties
# Option A: Apache Gluten with the Velox backend.
spark.plugins=org.apache.gluten.GlutenPlugin
spark.memory.offHeap.enabled=true
spark.memory.offHeap.size=20g
spark.shuffle.manager=org.apache.spark.shuffle.sort.ColumnarShuffleManager

# Option B: Apache DataFusion Comet.
# spark.plugins=org.apache.spark.CometPlugin
# spark.comet.enabled=true
# spark.comet.exec.enabled=true
# spark.memory.offHeap.enabled=true
# spark.memory.offHeap.size=20g
# spark.shuffle.manager=org.apache.spark.sql.comet.execution.shuffle.CometShuffleManager
```

In Option A, `spark.plugins` loads the Gluten plugin, which intercepts Spark's physical plan and offloads supported operators to Velox. Off-heap memory is enabled and sized because native execution allocates memory outside the JVM heap. The columnar shuffle manager keeps data in columnar form between stages instead of converting it back to rows.

Option B follows the same pattern for Comet. The plugin loads Comet, the two `spark.comet` flags turn on native scans and native execution, off-heap memory is sized the same way, and Comet's own shuffle manager handles exchanges.

The 20 GB off-heap size is a starting value for a test, not a recommendation. Size it from your executor memory and your workload. Both projects fall back to Spark's own execution for operators or expressions they do not support, so check the query plan to see how much of each query actually ran natively. A benchmark where most operators fell back measures Spark, not the accelerator.

Build both accelerators against the same Spark and Iceberg versions you run in production. Accelerator support for Iceberg features, such as deletion vectors and new types, varies by release.

## Why Governance Matters for an Execution Layer

For most libraries, governance is a background concern. For a shared execution layer, it is closer to the front, for three reasons.

**Many products depend on one roadmap.** When Presto, several Spark accelerators, and multiple cloud services all build on Velox, Velox's roadmap shapes all of them. Support for a new Iceberg feature, a new file format encoding, or a new hardware target lands in Velox first and in products later. Whoever sets priorities for Velox sets them for everyone downstream. Under single-company control, that is one company's priorities.

**Contributors compete as products.** Google, Microsoft, IBM, and others build competing products on Velox. Each one has reasons to contribute and reasons to hold back. A neutral home with clear rules for who can merge, who sets direction, and who owns the name makes it easier for competitors to contribute to the shared parts without worrying that the project will tilt against them.

**Longevity outlasts any one sponsor.** Pedro Pedreira, Meta's Velox lead, said in the release that he hopes the foundation provides neutrality and longevity. Execution engines are long-lived infrastructure. A project tied to one company's strategy is exposed to that company changing direction. A foundation-governed project has a better chance of outliving any single sponsor, as long as it keeps a diverse contributor base.

None of this says anything about code quality or performance. Governance does not make a library faster. It changes who can steer it and how safe it is to bet on it for years.

## Linux Foundation Versus Apache Software Foundation

Velox is heading to the Linux Foundation. DataFusion lives at the Apache Software Foundation. The two foundations run projects differently, and the difference is relevant when you compare them.

The Apache Software Foundation uses a single model for every project. Each project has a Project Management Committee (PMC) of individuals, not companies. Decisions happen in public on mailing lists, releases need PMC votes, and the foundation owns the trademark. Companies have no formal seat. Influence comes from individuals who contribute and earn committer and PMC roles.

The Linux Foundation hosts many sub-foundations, and each one sets its own charter. Many have paid membership tiers, a governing board where member companies hold seats, and a separate technical steering committee for engineering decisions. That model gives companies a formal role, which suits projects where large companies fund most of the work and want a voice in budget and direction.

Neither model is better in general. The ASF model keeps company influence informal and individual. The Linux Foundation model makes it formal and visible. For a deeper comparison, see [ASF vs Linux Foundation vs CNCF: Which Fits a New Project?](https://iceberglakehouse.com/posts/open-source-foundations-explained/).

For Velox, the details of the charter will decide a lot. How the technical steering committee is chosen, whether board seats influence technical direction, and who owns the Velox trademark are the questions to watch.

## Evaluating a Native Accelerator Without Fooling Yourself

Swapping Spark's JVM execution for a native layer is the most common way lakehouse teams meet Velox or DataFusion. The evaluation is easy to get wrong in ways that have nothing to do with which project is better.

**Measure coverage before speed.** Every accelerator supports a subset of Spark operators, expressions, and data types. Anything outside that subset falls back to Spark's own execution, often with a conversion between columnar and row formats at each boundary. A query that falls back halfway through runs native, converts, runs in the JVM, and converts again. Before you compare timings, use the query plan or the accelerator's own fallback reporting to record what fraction of each query ran natively. Two accelerators with very different coverage on your workload are not comparable on speed alone.

**Check results, not just timings.** Native layers reimplement functions that Spark defines. Most match exactly. Some differ at the edges, such as floating-point rounding in aggregations, decimal overflow behavior, regular expression dialects, time zone handling, and null semantics in unusual functions. Both projects track Spark compatibility carefully and document known differences, but your queries are the real test. Run every benchmark query on plain Spark and on the accelerator and diff the results.

**Use your Iceberg tables, not generated data.** Benchmarks on generated data in plain Parquet miss the work that matters in a lakehouse: reading Iceberg metadata, applying deletion vectors or position deletes, handling schema evolution, and reading the column types you actually use. An accelerator that runs fast on clean Parquet and falls back on every table with deletes does not help a table with heavy merge-on-read traffic.

**Account for memory.** Native execution uses off-heap memory. A cluster sized for JVM execution has the wrong split between heap and off-heap for an accelerator. Size off-heap memory deliberately and watch for out-of-memory failures outside the JVM, which surface differently from Java heap errors.

**Run long enough to see stability.** A single run of a benchmark suite says little about how an accelerator behaves under weeks of production load. Run a shadow workload for a while before switching production jobs.

## What It Means for Teams Building on Velox

Some readers build products or internal platforms on Velox directly. For them the foundation changes the working relationship with the project.

**Upstream first gets easier to justify.** Teams that carry private patches on top of Velox pay to rebase them on every upstream release. Under single-company governance, a vendor contributing work aimed at its own product has to trust that the owning company reviews it on equal terms with its own priorities. A neutral home with published rules for review and merge makes upstream contribution an easier case to make internally.

**Membership becomes a decision.** Linux Foundation sub-foundations usually offer paid membership tiers with governance rights. Companies that depend heavily on Velox will need to decide whether a seat is worth the cost. That decision should rest on how much the roadmap matters to you and how much influence a seat actually carries under the charter.

**Trademark rules affect product naming.** If the foundation owns the Velox name, products that use it in their branding will need to follow the foundation's trademark policy. Watch for the policy when the charter is published.

**Related projects create a place for shared pieces.** The release says related projects will join over time. Shared components that several vendors maintain separately today, such as connectors, GPU modules, or format readers, have a natural place to land. Pooling that work is where a foundation saves its members the most effort.

## How Shared Execution Layers Got Here

The Velox move is the latest step in a pattern that has repeated across the open lakehouse for a decade: a component starts inside one company or one engine, proves useful to many, and moves to a neutral home.

Apache Arrow is the clearest example. Arrow was co-created by Jacques Nadeau and others as a shared in-memory columnar format, so that engines and tools stop converting data every time it crosses a boundary. It launched at the Apache Software Foundation, and today almost every analytical tool in the stack reads and writes it. The value of Arrow comes from the fact that no single vendor controls it.

Apache DataFusion followed a similar path one layer up. It began as a subproject of Arrow, grew a community of its own, and graduated to a top-level Apache project in 2024. Its users range from embedded analytics libraries to distributed engines, and none of them has to worry that a competitor owns the code they depend on.

Apache Iceberg and Apache Parquet started inside companies too, and both became Apache projects, which is why multiple engines and cloud services can build on them without fear of being shut out. Apache Polaris, the Iceberg REST catalog, was donated to the ASF and graduated to a top-level project in February 2026.

Velox now takes the same step for the execution layer, with one difference: it is going to the Linux Foundation rather than the ASF. Its largest users are large companies that compete with each other, and the Linux Foundation model gives those companies formal seats. Whether that model serves Velox as well as the ASF model served Arrow and DataFusion depends on the charter, and on whether the contributor base broadens over the next few years.

## A Scorecard for Your Engine Inventory

Use these questions to turn the announcement into a short review of your own stack. Answer them for every engine and service that reads your lakehouse tables.

- **Which execution layer does it use?** Velox, DataFusion, its own JVM or native engine, or something else.
- **Who governs that layer?** A foundation, a single company, or the engine's own project.
- **How diverse are that layer's contributors?** Look at the last year of commits and the list of maintainers.
- **Which Iceberg features does the execution layer support?** Format versions, delete types, V3 types, and anything on your roadmap.
- **What happens if you remove it?** For accelerators, you fall back to the host engine. For full engines, you migrate workloads. Write down the cost of each.
- **Does it speak Arrow and Substrait?** These standards make later swaps cheaper.

The answers do not pick an engine for you. They show where your stack depends on a single company's roadmap, and where a governance change like this one lowers that risk.

## Choosing an Engine Family With Governance in Mind

Most teams do not choose Velox or DataFusion directly. They choose engines and services, and those engines come with an execution layer inside. Governance is one input into that choice, next to performance, features, and cost. Here is how to weigh it.

**Know what is inside each engine you run.** List the engines and services in your lakehouse and note which execution layer each uses. Presto C++ and several Spark accelerators use Velox. Comet and many Rust-native tools use DataFusion. Others use their own execution, such as Java Spark, Trino, and many commercial engines. This tells you which project roadmaps your stack depends on.

**Prefer engines whose execution layer has diverse contributors.** A shared layer with contributors from several companies keeps working if one company leaves. Check contributor diversity in the project's history, not just the supporter list in a press release.

**Check Iceberg feature support in the execution layer, not just the engine.** A Spark engine that supports Iceberg deletion vectors in its planner still needs the native execution layer to support them, or it falls back to slower JVM execution for those tables. Ask for specifics: which Iceberg format versions, which delete types, which new V3 types.

**Treat accelerators as reversible.** Spark accelerators are plugins. If one stops meeting your needs, you can remove it and fall back to Spark's own execution without rewriting queries. That makes them lower-risk bets than engines that require you to move workloads.

**Watch for convergence on standards.** Both Velox and DataFusion align with Arrow for in-memory data. Both projects have work on Substrait, an open standard for representing query plans across engines. The more an execution layer speaks these standards, the easier it is to swap engines later. That is a stronger protection against lock-in than any foundation charter.

## What It Changes for Iceberg and Arrow Lakehouses

For a lakehouse built on Apache Iceberg tables and Arrow-based tools, the Velox move is good news with a waiting period.

Iceberg support in Velox comes from the engines that use it. Presto C++ reads Iceberg tables through Velox's Iceberg connector, and Spark accelerators read Iceberg through their own integration with Velox. As those engines add Iceberg V3 and V4 features, much of the work lands in Velox's file readers and operators. A neutral governance model makes it easier for every engine vendor to contribute that work upstream instead of keeping it in private forks.

The Arrow alignment matters for the same reason. Lakehouse stacks pass data between engines, Python tools, and services using Arrow, often through Arrow Flight. An execution layer whose vectors map cleanly to Arrow arrays fits that stack with less conversion. Velox and DataFusion both meet that bar, which keeps the choice between them about engines and governance, not about data interchange.

Hardware is the third reason this matters. NVIDIA's statement in the release describes a Velox-cuDF module that runs Velox workloads on GPUs. GPU execution for SQL analytics is still a small part of most lakehouse workloads, but it is one of the areas where a shared layer helps most, because GPU support is expensive to build and, without a shared layer, every engine vendor builds it separately. A module that plugs into a neutral execution layer gives every engine built on Velox the same path to GPU execution. If the foundation adds GPU modules as related projects, that path gets a neutral home too.

The waiting period is the charter. Until the Velox Foundation publishes its governance model, teams should treat the announcement as a positive signal and keep evaluating engines on their current merits.

## What to Watch

- **The charter.** Look for the technical governance model, how committers and maintainers are chosen, and how the board relates to technical decisions.
- **Trademark ownership.** A foundation that owns the Velox name protects downstream users from a sponsor restricting it later.
- **Related projects.** The release says related projects will be added over time. Which ones join, such as accelerators, connectors, or GPU modules, will show what the foundation aims to cover.
- **Contributor mix over the next year.** Watch whether commits and maintainer roles spread beyond Meta as the foundation forms.
- **Iceberg feature parity.** Track Velox's support for Iceberg V3 deletion vectors, row lineage, and new types, and V4 features as they land in the spec.
- **Arrow and Substrait alignment.** Watch for continued work on Arrow compatibility and Substrait plan support in both Velox and DataFusion.

## Conclusion

Meta is contributing Velox to the Linux Foundation, which announced its intent to launch a Velox Foundation on December 7, 2026, with Ant Group, DataPelago, IBM, Google, Microsoft, NVIDIA, Uber, and others named as supporters. Velox already runs inside Presto C++, IBM watsonx.data, Google's Lightning Engine for Spark, and Microsoft Fabric's Native Execution Engine. Moving it to a foundation gives that shared layer a neutral home, though the charter that defines what neutral means is not yet public.

For lakehouse teams, the practical steps are the same as before, with one more input. Know which execution layer each of your engines uses. Prefer layers with diverse contributors and strong Iceberg and Arrow support. Treat Spark accelerators as reversible experiments, and test Gluten and Comet on your own workloads. Then watch the Velox Foundation charter, which will say more about the project's future than the announcement does.

## Keep Going

If this piece was useful, I have written a lot more on how open standards shape lakehouse architecture. *Architecting an Apache Iceberg Lakehouse* covers how engines, catalogs, and table formats fit together, and how to choose components that stay interchangeable. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
