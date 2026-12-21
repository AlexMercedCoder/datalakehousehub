---
title: "What Is Apache Ossie, the Open Semantic Interchange Standard"
description: "Apache Ossie is an incubating Apache spec for portable semantic models: datasets, relationships, metrics and AI context in one YAML file. How it works."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-ossie
  - semantic-layer
  - open-standards
  - ai-agents
  - explainer
slug: "what-is-apache-ossie"
draft: false
image: "/images/blog.png"
---

Apache Ossie is an incubating Apache Software Foundation specification for writing a semantic model once and reading it in any tool. A single YAML or JSON document describes datasets, the joins between them, the metrics built on them, and context for AI agents. BI tools, semantic layers, catalogs and agents then consume the same definitions instead of each keeping its own copy.

Here is the problem it targets. Your finance team defines revenue in a Looker model. Your analytics engineers define revenue again in dbt. Someone builds a Snowflake semantic view for a Cortex agent, and a product manager wires a chatbot to the warehouse with a prompt that says "revenue means the sum of the amount column." Four tools now hold four definitions. Two of them subtract refunds. One excludes test accounts. None of them agree at quarter close.

Every team that has run more than one analytics tool knows this pattern. The data itself is fine. The meaning drifted.

This article explains what Ossie defines, where it came from, how a model file is put together, and where Ossie sits next to Apache Iceberg, Apache Polaris, Apache Parquet and Apache Arrow. If you want the deeper specifics after this, I cover individual parts of the spec elsewhere: how relationship cardinality changes join behavior, how semi-additive measures travel between formats, and how Polaris stores Ossie models. Links to those pieces appear where they fit below.

A disclosure before going further: I work at Dremio, now part of SAP. Dremio engineers contribute to Ossie, and Dremio ships a semantic layer product. This article covers the open specification only.

## Why semantic definitions fragmented in the first place

A semantic layer translates physical tables into business terms. It says that `fct_orders.amount` summed over completed orders is "Gross Revenue," that orders join to customers on `customer_id`, and that "Region" comes from the customer's billing address. The concept is decades old. OLAP cubes did it. BusinessObjects universes did it. LookML, dbt's MetricFlow, Cube, AtScale, Power BI datasets and Snowflake semantic views all do it now.

The trouble is that each of these tools invented its own file format. LookML uses its own language. MetricFlow uses YAML with its own keys. Snowflake semantic views use DDL. Power BI stores models in its own tabular format. None of them read each other's definitions without a converter, and most converters are one-off scripts that someone wrote during a migration and never maintained.

That fragmentation was annoying when humans were the only consumers. People can read a dashboard footnote and ask a colleague what "active customer" means. AI agents changed the cost of the problem. An agent that generates SQL against your lakehouse picks whichever definition it finds first, or invents one from column names. When the agent answers "What was revenue last quarter?" with a number that matches no dashboard, trust in every AI project at the company drops.

So the pressure shifted. Vendors who compete on BI and semantic tooling started to see shared definitions as a precondition for agent adoption, which helps all of them sell. That is the commercial logic behind a neutral standard, and it explains why competitors showed up to build it together.

## Where Ossie came from

Ossie started life as the Open Semantic Interchange, usually shortened to OSI. Snowflake announced the initiative on September 23, 2025, with 17 launch participants including Salesforce, dbt Labs, BlackRock and RelationalAI, plus partners such as Alation, Atlan, Cube, Hex, Honeydew, Mistral AI, Omni, Select Star, Sigma and ThoughtSpot. Tableau co-led the effort from the Salesforce side.

The working group held its first session on October 17, 2025, and the public repository opened in November 2025. The pre-Apache spec reached version 0.1.1 on December 11, 2025. Over the following months the coalition grew past 50 organizations, and Databricks, AtScale, Qlik and Denodo joined the effort.

In June 2026, Jean-Baptiste Onofré proposed the project to the Apache Incubator. The vote passed, and the project took a new name: Apache Ossie (incubating). The rename avoided confusion with the many other projects that already use the OSI acronym, including the Open Systems Interconnection model that every networking course teaches. The spec format did not change with the name. Files written against the OSI spec still parse.

The incubator roster tells you something about the project's direction. The mentors include Jean-Baptiste Onofré, Holden Karau, Zili Chen and Russell Spitzer. The initial committers come from multiple vendors and include independent contributors such as Jochen Christ, who is known for work on data contracts. Contributors from Snowflake, Dremio, Salesforce, Databricks, dbt Labs, RelationalAI, GoodData and Honeydew have all landed code.

Incubation matters for one reason above the others. Under ASF governance, no single company controls the roadmap. Spec changes go through public discussion on the dev mailing list and votes. Committership comes from contribution, not from a membership fee. For a standard that competitors have to trust, that governance is the product.

## What an Ossie document defines

An Ossie document describes one semantic model. The current draft spec, version 0.3.0.dev0 at the time of writing, puts these keys at the root of the document:

- `version`: the spec version the document follows. Required.
- `name`: the model's name. Required.
- `description`: free text for humans.
- `ai_context`: text or a structured object that tells AI agents how to use the model.
- `datasets`: the logical tables in the model. Required, and it cannot be empty.
- `relationships`: how datasets join to each other.
- `metrics`: model-scoped metrics that can span datasets.
- `nonportable_extensions`: vendor-specific settings that other tools are free to ignore.

Earlier drafts wrapped everything in a `semantic_model` key and used `custom_extensions` for vendor settings. The draft removed the wrapper and renamed the extensions key. If you see older examples online, that is why they look different.

Each part deserves a closer look.

### Datasets

A dataset is a logical table. It has a `name` and a `source`, which points to a physical table, a view, or a query. It optionally declares a `primary_key` and `unique_keys`. Those keys matter more than they look, because engines use them to decide whether a join fans out rows and inflates a sum.

A dataset also holds `fields` and dataset-scoped `metrics`. A dataset in Ossie maps cleanly to an Iceberg table or view registered in a catalog, which is one reason the lakehouse community took an early interest.

### Fields and dimensions

A field is a named, typed expression over the dataset's source columns. The spec lists a fixed set of datatypes: String, Integer, Decimal, Float, Boolean, Date, Time, DateTime, DateTimeTz, and Opaque for anything the spec cannot describe.

Ossie does not have a separate top-level list of dimensions. Dimension behavior lives on the field itself, through a `dimension` object with an `is_time` flag. If you leave `is_time` unset, the spec defaults it to true for date and time types and false for everything else. That design keeps the model compact. A field is a field, and the model says how tools should treat it when grouping.

Field expressions must be scalar. You cannot hide an aggregate inside a field. Aggregation belongs to metrics.

### Metrics

A metric is a named expression that can use aggregate functions. Metrics live in two places. A dataset-scoped metric sits inside a dataset and refers to that dataset's fields by unqualified name. A model-scoped metric sits at the root and refers to fields as `dataset.field`, which lets it combine data across joined datasets.

That two-level design solves a real problem. Most metrics belong to one table: order count, total amount, average discount. Some metrics need two tables, such as revenue per active customer. Keeping both kinds explicit tells a consuming tool which joins it has to plan before it computes the number.

### Relationships

A relationship names a `from` dataset and a `to` dataset, plus matching lists of `from_columns` and `to_columns` paired by position. It carries an optional `cardinality` of ManyToOne, OneToMany or OneToOne, with ManyToOne as the default.

Cardinality looks like metadata, but it decides correctness. If a tool thinks a join is one-to-one when it is one-to-many, every sum over the "one" side gets multiplied. Different semantic engines guess cardinality differently when it is missing, which is exactly the kind of silent disagreement Ossie exists to remove. I wrote a separate piece on DataLakehouseHub about how engines handle relationship cardinality and join types in semantic models, and why Ossie's explicit field matters.

### AI context

The `ai_context` key is the part of the spec that most clearly reflects 2026. It is valid on the model, datasets, fields, metrics and relationships. It holds text or structured hints that tell an agent what something means and when to use it.

For example, a metric called `net_revenue` carries context saying it excludes refunds and test accounts, and that agents should prefer it over `gross_revenue` for financial questions. A field called `region` notes that it reflects billing address, not shipping address. Humans read descriptions. Agents read `ai_context`. Keeping both in the model means you stop writing that context into a dozen separate prompts.

### Nonportable extensions

No standard covers every vendor feature. Ossie handles that with `nonportable_extensions`, an array of vendor-specific settings attached to any object. A Snowflake semantic view setting or a Looker display option goes here. Other tools ignore what they do not understand.

The name is deliberate. Calling the key "nonportable" tells everyone reading the file that anything inside it will not survive a trip to another tool. That honesty is useful during migrations, because you can grep for the key and see exactly which logic you are about to lose.

## Expressions and the OSSIE_SQL_2026 dialect

Every field and metric carries an `expression` object. That object holds a `sql` value, a list of `nonportable_dialects`, or both.

The `sql` value is the portable expression. It is written in OSSIE_SQL_2026, a SQL dialect the project defines so that every consuming tool can agree on what a function means. The `nonportable_dialects` list holds pairs of a dialect name and an expression, such as a Snowflake-specific or Databricks-specific variant.

The rules are simple. At least one of the two must be present. If both `sql` and an OSSIE_SQL_2026 entry exist, `sql` wins. Only OSSIE_SQL_2026 has defined semantics in the spec. Every other dialect string is opaque, and consuming tools are free to skip it.

Why define a dialect at all? Because "portable SQL" does not exist in practice. `GREATEST` and `LEAST` treat NULLs differently across engines. `DAYOFWEEK` starts the week on different days. Integer division truncates in some engines and returns decimals in others. If a metric definition relies on any of those behaviors, two tools that both claim to support the same SQL will compute different answers. The Ossie community is working through those function semantics one by one on the dev list, and I track that work on IcebergLakehouse.com in a recurring function semantics ledger.

## A complete example model

Here is a small two-dataset model for an online store. It follows the structure of the 0.3.0 draft. Treat it as illustrative, because the spec is pre-1.0 and field names can still change before the first release.

```yaml
version: 0.3.0.dev0
name: online_store
description: Orders and customers for the online store
ai_context: >
  Use this model for sales and customer questions.
  Revenue questions should use net_revenue unless the user asks for gross.

datasets:
  - name: orders
    source: lakehouse.sales.orders
    primary_key: [order_id]
    description: One row per completed order
    fields:
      - name: order_id
        expression:
          sql: order_id
        datatype: Integer
      - name: customer_id
        expression:
          sql: customer_id
        datatype: Integer
      - name: order_date
        expression:
          sql: CAST(ordered_at AS DATE)
        datatype: Date
      - name: amount
        expression:
          sql: amount
        datatype: Decimal
      - name: refund_amount
        expression:
          sql: COALESCE(refund_amount, 0)
        datatype: Decimal
    metrics:
      - name: order_count
        expression:
          sql: COUNT(order_id)
      - name: gross_revenue
        expression:
          sql: SUM(amount)
      - name: net_revenue
        expression:
          sql: SUM(amount - refund_amount)
        ai_context: Preferred revenue metric for finance questions

  - name: customers
    source: lakehouse.crm.customers
    primary_key: [customer_id]
    fields:
      - name: customer_id
        expression:
          sql: customer_id
        datatype: Integer
      - name: region
        expression:
          sql: billing_region
        datatype: String
        ai_context: Billing region, not shipping region
      - name: signup_date
        expression:
          sql: signup_date
        datatype: Date

relationships:
  - name: orders_to_customers
    from: orders
    to: customers
    from_columns: [customer_id]
    to_columns: [customer_id]
    cardinality: ManyToOne

metrics:
  - name: revenue_per_customer
    expression:
      sql: SUM(orders.amount - orders.refund_amount) / COUNT(DISTINCT customers.customer_id)
    description: Net revenue divided by distinct customers with orders
```

Walk through it from the top.

The `version` line pins the spec version. A validator uses it to pick the right schema, and Polaris uses it to decide how to handle the document without a separate wrapper.

The model-level `ai_context` sets a default rule for agents: prefer net revenue. That one sentence replaces the same instruction copied into every agent prompt.

The `orders` dataset points at an Iceberg table through its `source`. It declares `order_id` as the primary key, which tells a consuming tool that each order appears once. The `order_date` field shows a scalar transformation, a cast from timestamp to date, and the datatype tells tools to treat it as a time dimension by default.

The three dataset-scoped metrics refer to fields by bare name because they live inside `orders`. The `net_revenue` metric carries its own `ai_context`, so an agent browsing metrics sees which one to choose.

The `customers` dataset adds a `region` field with context that clears up a common ambiguity. Billing region and shipping region produce different regional revenue numbers. Writing that down once is cheaper than debugging it in every dashboard.

The relationship states the join and its cardinality. Many orders map to one customer. A tool computing `revenue_per_customer` knows the join will not duplicate order rows.

The model-scoped metric uses qualified names because it spans two datasets. Any tool that reads this file computes the same number, as long as it implements OSSIE_SQL_2026 functions the same way.

## What Ossie is not

Clear boundaries prevent most adoption mistakes, so it pays to spell them out.

**Ossie is not a query engine.** An Ossie file does not run anything. A semantic layer or BI tool reads the model and generates SQL for an engine such as Dremio, Spark, Trino or Snowflake. The engine runs the query.

**Ossie is not a semantic layer product.** It is the interchange format that semantic layer products read and write. Think of it the way you think about Parquet. Parquet does not query data. It lets every engine read the same bytes. Ossie lets every semantic tool read the same meaning.

**Ossie is not a catalog.** Catalogs such as Apache Polaris store and govern Ossie documents alongside tables. The catalog answers "where does this model live and who can read it." Ossie answers "what does this model say."

**Ossie does not execute actions.** The community has debated whether semantic models should describe operations an agent can take, such as "issue a refund." The current position keeps Ossie on the describe side of that line. I covered that boundary in detail on DataLakehouseHub in the piece on whether semantic models should describe actions.

**Ossie is not finished.** The spec is pre-1.0. Function semantics, the query interface and some object rules are still under active design. Production use today means pinning a version and expecting migrations.

## Where Ossie fits in the open lakehouse stack

The open lakehouse now has five Apache layers, and each one owns a distinct job.

| Layer | Project | What it owns |
|---|---|---|
| File format | Apache Parquet | How column data is encoded in files |
| Table format | Apache Iceberg | Which files make up a table, snapshots, schema and partition evolution |
| Catalog | Apache Polaris | Where tables live, who can access them, credential vending |
| Memory and transport | Apache Arrow | How data looks in memory and moves between processes |
| Semantics | Apache Ossie | What the data means: metrics, joins, business context |

Before Ossie, the top of this stack was proprietary in almost every deployment. You stored tables in open formats and queried them with any engine, and then locked all of your business logic inside one vendor's semantic layer. Ossie closes that gap. Business meaning becomes a portable file, just like the data underneath it.

The link between Ossie and Polaris is the most concrete integration so far. In 2026 the Polaris community added a semantic model entity to the catalog. Ossie documents live in a namespace, next to the tables they describe, and Polaris exposes create, list, load, update and drop operations under a Polaris-specific REST path. The feature sits behind a flag and carries a beta label. Access uses Polaris's existing role-based access control, so the same grants that protect a table also protect the model that describes it. I go through the endpoints, the payload debate and the open discovery questions on IcebergLakehouse.com in the article on putting semantic models in the open catalog.

That pairing matters for agents. An agent connected to a catalog through the Model Context Protocol (MCP) can find a table, find the model that describes it, and read the `ai_context` before it writes a query. The catalog becomes the place where data and meaning are discovered together.

## Tooling: validation, SDKs and converters

A spec only helps if tools read and write it. Ossie's tooling has grown in three directions.

**Schema and validation.** The core repository ships the spec text, a machine-readable YAML schema and a JSON Schema file. A validation module checks documents against that schema. Any CI pipeline that already runs JSON Schema validation can lint Ossie files with no new tooling.

**A Python SDK.** The repository includes a Python package built on Pydantic v2 that parses, validates and serializes Ossie documents. That gives you typed objects to work with in scripts, which is handy for generating models from warehouse metadata or for writing custom converters.

**Converters.** Reference converters translate between Ossie and existing formats. The community has merged converters for the dbt Semantic Layer and MetricFlow, Snowflake semantic models, GoodData, Salesforce and Apache Polaris catalog metadata. The converters are moving into their own repository so they can release on a separate schedule from the spec.

Converters are where most teams will first touch Ossie. You do not rewrite your dbt semantic models by hand. You convert them, validate the output, review what landed in `nonportable_extensions`, and fix the gaps. That last step is where the real work lives, because no converter preserves every feature of every source format. The DataLakehouseHub Semantic Model Interchange Matrix tracks which platforms import and export which formats, and it is the place to check before you plan a conversion.

## Who should adopt Ossie now, and who should wait

Ossie is young, so a clear-eyed answer helps more than enthusiasm.

**Adopt now if** you run more than one semantic tool and already suffer from definition drift. Writing your core metrics in Ossie and generating tool-specific models from it gives you one reviewed source of truth, even if some tools still need converters. The format is simple YAML, and pinning a spec version limits the blast radius of changes.

**Adopt now if** you are building AI agents over a lakehouse. The `ai_context` fields and the explicit relationships give agents what they need to avoid the most common text-to-SQL failures: wrong joins, wrong metric, wrong grain. Even if no tool in your stack reads Ossie natively yet, an agent can read the YAML directly.

**Adopt now if** you build tools. If you ship a BI product, a semantic layer or an agent platform, import and export support for Ossie is quickly becoming a procurement checkbox. The coalition behind it includes most of the vendors your customers already use.

**Wait if** you run a single semantic tool, your definitions are stable, and you have no agent plans. Ossie gives you portability you are not using yet. Watch for the 1.0 spec and revisit.

**Wait if** your metric logic depends heavily on features the spec does not cover yet, such as complex window logic or advanced period-over-period calculations. Those live in `nonportable_extensions` today, which defeats the point.

## Failure modes to watch for

Teams adopting a new standard hit predictable problems. These are the ones to plan for.

**Dialect drift inside "portable" SQL.** A metric written in plain SQL still depends on function behavior. If you use `DATE_TRUNC`, integer division or NULL-sensitive functions, check how OSSIE_SQL_2026 defines them and test the generated SQL on every engine you target. Two tools reading the same Ossie file and producing different numbers is the failure Ossie is supposed to prevent, and dialect differences are the most common cause.

**Extensions creep.** Converters put anything they cannot map into `nonportable_extensions`. Over time, a model that started portable fills up with vendor settings, and the portable core shrinks. Track the size of that key in CI. If it grows, someone is writing logic that only one tool understands.

**Missing keys and cardinality.** Without primary keys and explicit cardinality, consuming tools guess. Guesses produce fan-out joins that inflate sums. Make primary keys and cardinality required in your own lint rules, even though the spec treats them as optional.

**Version pinning.** Pre-1.0 specs change. Minor releases are allowed to break things. Pin the `version` field, run the validator for that version in CI, and treat a spec upgrade as a planned migration with tests.

**Treating the file as documentation.** An Ossie model that nobody tests rots like any other documentation. The value comes from generating tool configurations from the model and checking query results against known numbers. A model that only sits in a repository is a nicer wiki page, nothing more.

## What comes next for the project

As of December 2026, Ossie has reached spec freeze for its first Apache release, 0.3.0-incubating. The community chose that version number on purpose. The first release exists mainly to prove the ASF release process, complete the legal review of licenses and notices, and give tools a stable, versioned target. It will be a source release of the specification and reference tooling, not a 1.0 declaration.

The project organizes design work into working groups for the metric language, catalog integration and ontology. The roadmap items that come up most often on the dev list are richer metric expressiveness for windowing and complex relationships, more converters, catalog discoverability through Polaris, and a standardized semantic query interface. That last item describes how agents and BI tools ask a semantic layer for a metric without generating SQL themselves. I follow that thread on IcebergLakehouse.com in the article on how Ossie is deciding what agents and BI tools can ask a semantic layer.

There is also active discussion of an ontology module that describes business concepts and rules beyond metrics and dimensions. If that work lands, Ossie grows from a metrics format into a broader description of what a business means by its data. That is a big step, and the community is treating it carefully.

The path to graduation looks like every other Apache project's path. The podling has to show repeatable releases, a diverse committer base and decisions made in public. Polaris walked that path and graduated to a top-level project on February 18, 2026. Ossie starts with a broader vendor coalition than most podlings ever see, which helps, and a harder neutrality test, because so many of its contributors compete with each other.

## Conclusion

Apache Ossie gives business meaning the same treatment the lakehouse already gave to data. Parquet made file bytes portable. Iceberg made tables portable. Polaris made catalog access portable. Ossie makes metric definitions, joins and agent context portable, written in a plain YAML or JSON file that any tool can validate.

The spec is small on purpose. Datasets point at tables. Fields are typed scalar expressions. Metrics aggregate. Relationships state joins and cardinality. AI context tells agents how to use all of it. Vendor features go in a clearly labeled extension block so nobody mistakes them for portable logic.

It is not finished, and it is not a product you install. It is the format your tools will read. If you run more than one semantic tool or plan to put agents on your lakehouse, start by writing your ten most important metrics as an Ossie model, validating it in CI, and comparing the numbers each tool produces. That small exercise shows you exactly where your definitions disagree today.

## Keep Going

If this piece was useful, I have written a lot more on the open lakehouse stack and how its layers fit together. *Architecting an Apache Iceberg Lakehouse* (Manning) walks through designing a lakehouse from storage through catalog to the semantic and AI layers on top. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
