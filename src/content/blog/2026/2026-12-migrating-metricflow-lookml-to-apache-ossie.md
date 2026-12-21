---
title: "Migrating dbt MetricFlow and LookML Models to Apache Ossie"
description: "How dbt MetricFlow and LookML concepts map to Apache Ossie, what lands in nonportable extensions, three migration patterns and how to prove the numbers match."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-ossie
  - migration
  - metricflow
  - lookml
  - semantic-layer
slug: "migrating-metricflow-lookml-to-apache-ossie"
draft: false
image: "/images/blog.png"
---

Most companies that care about Apache Ossie already have a semantic layer. It lives in dbt as MetricFlow YAML, in Looker as LookML, or in both. Nobody is starting from a blank file. The real question is whether to move those definitions into Ossie, which parts survive the trip, and how to prove that revenue still equals revenue on the other side.

That question has a cost attached. A semantic model holds years of fixes: the refund rule finance added after an audit, the test-account filter someone bolted on, the fiscal calendar join that only two people understand. A migration that drops one of those rules produces numbers that look right and are wrong. Wrong numbers that look right are the most expensive kind.

This guide covers the decision, not just the mechanics. It maps MetricFlow and LookML concepts to Ossie objects, shows where each format has features Ossie does not cover yet, lays out three migration patterns, and gives you a parity test plan. If you need background on the Ossie spec itself, start with the DataLakehouseHub explainer on what Apache Ossie is. If you want to see which platforms already import which formats, the DataLakehouseHub Semantic Model Interchange Matrix tracks that.

A disclosure: I work at Dremio, now part of SAP. Dremio contributes to Ossie and ships its own semantic layer. This guide stays on the open spec and the two source formats.

## Why migrate at all

Moving definitions is work, so the reasons need to be concrete.

**You run more than one consumer.** If dbt feeds one BI tool and nothing else, MetricFlow already serves you. The moment you add a second BI tool, a notebook environment, or an AI agent that writes SQL, each consumer needs the same definitions. Without an interchange format, each one gets its own copy, and copies drift.

**You are putting agents on the lakehouse.** Agents need explicit joins, explicit grain and plain-language context. Ossie carries all three in a format any agent can read, including agents built by vendors who will never parse LookML.

**You want to reduce lock-in at the semantic layer.** Open table formats removed lock-in at the storage layer. If all your business logic still lives in one vendor's proprietary language, the lock-in moved up a floor. Ossie gives you a neutral copy of the logic.

**You are consolidating tools anyway.** If a Looker contract is ending or you are standardizing on fewer BI tools, you are already rewriting definitions. Writing them into a neutral format during that rewrite costs little extra.

If none of these apply, stop here. A stable single-tool semantic layer gains little from a format change today.

## The concept map: MetricFlow to Ossie

MetricFlow is dbt's semantic engine. dbt Labs announced at Coalesce in October 2025 its plan to open source MetricFlow under the Apache 2.0 license, and dbt Labs is a founding participant in Ossie. That shared lineage shows up in the concepts. Ossie's YAML structure looks familiar to anyone who has written MetricFlow.

A classic MetricFlow definition looks like this:

```yaml
semantic_models:
  - name: orders
    model: ref('fct_orders')
    defaults:
      agg_time_dimension: ordered_at
    entities:
      - name: order_id
        type: primary
      - name: customer
        type: foreign
        expr: customer_id
    dimensions:
      - name: ordered_at
        type: time
        type_params:
          time_granularity: day
      - name: order_status
        type: categorical
    measures:
      - name: order_total
        agg: sum
        expr: amount

metrics:
  - name: revenue
    type: simple
    type_params:
      measure: order_total
```

Here is how each concept lands in Ossie.

**Semantic model to dataset.** A MetricFlow semantic model maps to an Ossie dataset. The `model: ref('fct_orders')` reference becomes the dataset `source`, resolved to the physical table name. That resolution step matters. Ossie does not understand dbt's `ref()` function, so the converter or your build process has to turn it into a real table path such as `lakehouse.sales.fct_orders`.

**Entities to keys and relationships.** MetricFlow uses entities to infer joins. A primary entity on one model and a matching foreign entity on another tell MetricFlow it can join them. Ossie makes those joins explicit. The primary entity becomes the dataset's `primary_key`. Each foreign entity becomes a `relationship` with `from_columns`, `to_columns` and a `cardinality`. This is the biggest structural shift in the migration. MetricFlow discovers joins from entity names. Ossie states them.

**Dimensions to fields.** Categorical dimensions become fields with a String or other datatype. Time dimensions become fields with a Date or DateTime datatype, which makes them time dimensions by default. MetricFlow's `time_granularity` has no direct Ossie key today. Most teams handle it by documenting the grain in `description` or `ai_context` and letting consuming tools apply their own truncation.

**Measures to metrics.** A MetricFlow measure is an aggregation over a column. In Ossie that becomes a dataset-scoped metric whose expression contains the aggregate: `SUM(amount)`. MetricFlow's `agg: count_distinct` becomes `COUNT(DISTINCT ...)`, and so on. The mapping is mechanical for sum, count, min, max, average and count distinct.

**Simple metrics to metrics.** A simple MetricFlow metric that points at one measure collapses into the same Ossie metric. You do not need two objects.

**Ratio metrics.** A ratio metric divides one measure by another. In Ossie, write the ratio as a single expression. If both measures live on one dataset, it becomes a dataset-scoped metric. If they span datasets, it becomes a model-scoped metric with qualified names. Watch division behavior here. Integer division and divide-by-zero handling differ across engines, so write the expression defensively with explicit casts and `NULLIF`.

**Derived metrics.** Derived metrics combine other metrics with arithmetic. Simple arithmetic maps to a model-scoped expression. Derived metrics that use `offset_window` for period-over-period comparisons do not map cleanly, because Ossie does not yet define a portable time-offset construct.

**Cumulative and conversion metrics.** Cumulative metrics, such as running totals over a window, and conversion metrics, such as funnel conversion between events, have no portable Ossie equivalent today. Windowing and complex metric logic sit on the Ossie roadmap. Until they land, these go into `nonportable_extensions` with the original MetricFlow definition attached, or they stay in dbt.

**Filters.** MetricFlow metrics can carry filters written in its Jinja-style filter syntax. Ossie has no metric-level filter key in the current draft. The portable approach folds the filter into the expression with a `CASE` statement, such as `SUM(CASE WHEN order_status = 'completed' THEN amount END)`. That works, but it changes how the definition reads, so review each one by hand.

## The concept map: LookML to Ossie

LookML is older and broader than MetricFlow. It describes presentation and access control as well as semantics, so a larger share of a typical LookML project has no Ossie home.

A short LookML example:

```lookml
view: orders {
  sql_table_name: lakehouse.sales.orders ;;

  dimension: order_id {
    primary_key: yes
    type: number
    sql: ${TABLE}.order_id ;;
  }

  dimension_group: ordered {
    type: time
    timeframes: [date, week, month, quarter, year]
    sql: ${TABLE}.ordered_at ;;
  }

  measure: total_revenue {
    type: sum
    sql: ${TABLE}.amount ;;
    value_format_name: usd
  }
}

explore: orders {
  join: customers {
    type: left_outer
    sql_on: ${orders.customer_id} = ${customers.customer_id} ;;
    relationship: many_to_one
  }
}
```

**Views to datasets.** A LookML view with `sql_table_name` becomes an Ossie dataset with that table as its `source`. A view built on a derived table, which is a SQL query defined in LookML, becomes a dataset whose `source` is a query reference. Persistent derived tables, which Looker materializes on a schedule, need a decision: either materialize them as real Iceberg tables in your pipeline and point Ossie at those, or keep the SQL as the source and let consumers handle performance.

**Dimensions to fields.** A LookML dimension with `sql: ${TABLE}.column` becomes a field with a plain column expression. Dimensions that reference other dimensions through `${dimension_name}` need those references expanded into raw SQL, because Ossie field expressions refer to source columns of their own dataset.

**Dimension groups.** A `dimension_group` with timeframes generates several fields in Looker: date, week, month and so on. In Ossie you define one time field and let consumers truncate. If specific timeframes carry business meaning, such as a fiscal quarter that starts in February, define those as explicit fields with the fiscal logic in the expression.

**Measures to metrics.** LookML measures with `type: sum`, `count`, `count_distinct`, `average`, `min` and `max` map to Ossie metrics with the matching aggregate. Measures of `type: number` that combine other measures become model-scoped or dataset-scoped metrics with the arithmetic expanded.

**Explores and joins to relationships.** This mapping is cleaner than you expect. LookML's `relationship: many_to_one` maps directly to Ossie's `cardinality: ManyToOne`. The `sql_on` condition becomes `from_columns` and `to_columns`. Joins with conditions beyond simple column equality, such as date-range joins, do not fit Ossie's column-pair model and need a different approach, usually a pre-joined dataset.

**Join types.** LookML specifies `left_outer`, `inner` or `full_outer` per join. Ossie relationships describe the link and its cardinality, not the join type. Consumers pick the join type when they plan a query. If your LookML relies on an inner join to filter rows, that filter has to move into the dataset source or a metric expression, or it disappears.

**What does not move.** A large part of LookML is presentation and governance. `value_format_name`, `drill_fields`, `html`, `link`, Liquid templating, `access_filter`, `sql_always_where`, `always_filter`, user attributes, and access grants all fall outside Ossie's scope. Formatting goes into `nonportable_extensions` or stays in the BI tool. Row-level security moves to the catalog or engine, which is where it belongs in a multi-tool world anyway. If access rules only live in LookML, every other tool reading the same data bypasses them.

## A worked conversion

Here is the MetricFlow example from earlier, converted into an Ossie dataset by hand, with a customers dataset added so the relationship has somewhere to point. This follows the 0.3.0 draft structure, so check the field names against the spec version you pin.

```yaml
version: 0.3.0.dev0
name: sales
datasets:
  - name: orders
    source: lakehouse.sales.fct_orders
    primary_key: [order_id]
    fields:
      - name: order_id
        expression: { sql: order_id }
        datatype: Integer
      - name: customer_id
        expression: { sql: customer_id }
        datatype: Integer
      - name: ordered_at
        expression: { sql: ordered_at }
        datatype: DateTime
        description: Default time dimension for order metrics, day grain
      - name: order_status
        expression: { sql: order_status }
        datatype: String
    metrics:
      - name: revenue
        expression: { sql: SUM(amount) }
        ai_context: Gross order value before refunds
  - name: customers
    source: lakehouse.crm.dim_customers
    primary_key: [customer_id]
    fields:
      - name: customer_id
        expression: { sql: customer_id }
        datatype: Integer
relationships:
  - name: orders_to_customers
    from: orders
    to: customers
    from_columns: [customer_id]
    to_columns: [customer_id]
    cardinality: ManyToOne
```

Compare the two versions line by line and four changes stand out.

The `ref('fct_orders')` call became a real table path. The primary entity became `primary_key`. The foreign entity named `customer` became an explicit relationship to a customers dataset with stated cardinality. MetricFlow inferred that join from matching entity names. Ossie writes it down.

The measure and the simple metric collapsed into one Ossie metric. Two objects became one, and nothing was lost because the simple metric only pointed at the measure.

The `agg_time_dimension` default and the day granularity have no direct key, so they moved into a field description. A consuming tool that needs a default time dimension reads it from there, or from your own convention.

The metric gained `ai_context`. MetricFlow never asked for it, and adding it is the cheapest improvement in the whole migration.

## What lands in nonportable_extensions

Every migration produces a pile of logic that the portable spec cannot express. Ossie gives that pile a labeled home: `nonportable_extensions`, attached to any object. The name warns every reader that what is inside will not survive a trip to another tool.

Treat that block as a migration backlog, not a junk drawer. For each item, decide one of three outcomes:

1. **Rewrite it portably.** A MetricFlow filter folded into a `CASE` expression. A LookML dimension reference expanded into raw SQL. A fiscal timeframe written as an explicit field.
2. **Move it to the right layer.** Row-level security moves to the catalog or engine. Formatting moves to the BI tool. Persistent derived tables become pipeline-managed Iceberg tables.
3. **Keep it nonportable on purpose.** Cumulative and conversion metrics stay as extensions until the spec supports them, with a note in the description so consumers know the portable version does not exist yet.

Count the extension entries before and after each review pass. A shrinking count means the model is getting more portable. A growing count means people are adding tool-specific logic faster than you remove it.

## Three migration patterns

There is no single right path. The three patterns below cover most real situations, and each fits a different kind of organization.

### Pattern A: Ossie as an export target

Your source of truth stays in dbt or LookML. A converter generates an Ossie file on every merge, and other consumers read that file.

This is the lowest-risk start. Your analytics engineers keep their tools and their review workflow. Agents and secondary BI tools get a portable copy. If the converter drops something, the source still has it.

The weakness is drift in the export itself. The Ossie file only contains what the converter understands. Every unsupported feature silently becomes either an extension or nothing. Run a diff report on every export that lists what the converter failed to map.

Pick this pattern if dbt is already your system of record and you want portability for new consumers without changing how anyone works.

### Pattern B: Ossie as the source of truth

You write and review definitions in Ossie YAML. Tool-specific configurations, such as MetricFlow YAML or a Snowflake semantic view, get generated from it.

This pattern gives you real neutrality. Business logic lives in a format no single vendor owns. Adding a new consumer means adding a generator, not rewriting definitions.

The cost is tooling maturity. Generators from Ossie into every target do not exist yet, and the spec is pre-1.0. You are betting on the format, and you will write some glue code. You also give up features of the source tool that Ossie cannot express, unless you keep them as extensions and teach your generators to emit them.

Pick this pattern if you run three or more semantic consumers, you have the engineering capacity to own generators, and you are comfortable pinning a pre-1.0 spec version.

### Pattern C: Split by metric tier

You move a small, high-value set of metrics into Ossie as the source of truth and leave everything else where it is. The tier usually covers the twenty to fifty metrics that show up in board decks, financial reporting and agent answers.

This is the pattern I find most practical for 2026. The metrics that cause the most damage when they drift get the most governance. The long tail of exploratory metrics stays in the tool that analysts already use. Over time the governed tier grows as converters and generators mature.

The risk is confusion about which copy is authoritative. Mark governed metrics clearly, for example with a naming prefix or an owner field in the description, and block edits to their tool-specific copies in code review.

## A migration runbook

Here is a sequence that works for any of the three patterns. Adjust the scope to match the pattern you chose.

**Step 1: Inventory.** List every semantic model, measure, metric, dimension and join in the source. For LookML, include explores and derived tables. For MetricFlow, include saved queries and exports. Count them. That number sets your expectations for review effort.

**Step 2: Classify.** Tag each item as clean, rewrite, relocate or nonportable using the concept maps above. Most projects land with a majority clean, a meaningful rewrite group, and a small set of nonportable metrics such as cumulative and conversion types.

**Step 3: Resolve physical sources.** Replace `ref()` calls, Looker connection references and schema variables with real table paths. In a lakehouse, those paths point at Iceberg tables or views in your catalog. This step catches stale references early, because a model that points at a dropped table fails here instead of in production.

**Step 4: Convert.** Run the reference converter where one exists. The Ossie community has merged converters for dbt's semantic layer and several other formats, and the converters are moving into their own repository so they release independently of the spec. For LookML, there is no reference converter in the Apache repositories yet, so expect a scripted mapping or community tooling plus manual review.

**Step 5: Make the implicit explicit.** Add primary keys, relationship cardinality and `ai_context` that the source never stated. This is the step that delivers most of the value. MetricFlow inferred joins from entity names and LookML stored cardinality in explores. Ossie wants both written down, and agents benefit from every sentence of context you add.

**Step 6: Validate.** Run the Ossie JSON Schema validator in CI against your pinned spec version. Schema validity is the floor, not the ceiling. It proves the file is well-formed. It does not prove the numbers are right.

**Step 7: Prove parity.** Generate SQL from both the old and the new definitions and compare results. The next section covers how.

**Step 8: Cut over consumers one at a time.** Point one consumer at the Ossie model, run both paths in parallel for a full reporting cycle, and retire the old path only after the numbers match through a month-end close.

## Proving the numbers match

Parity testing is the part of the migration that teams skip and regret. The method is simple and worth automating.

Pick a set of test queries for each governed metric: the metric alone, the metric by each important dimension, the metric over several time grains, and the metric filtered by the values that matter most to the business. Run each query through the old semantic layer and through a consumer reading the Ossie model. Compare the results row by row.

A comparison query in plain SQL looks like this:

```sql
WITH legacy AS (
  SELECT region, order_month, revenue
  FROM parity.legacy_revenue_by_region_month
),
ossie AS (
  SELECT region, order_month, revenue
  FROM parity.ossie_revenue_by_region_month
)
SELECT
  COALESCE(l.region, o.region)           AS region,
  COALESCE(l.order_month, o.order_month) AS order_month,
  l.revenue                              AS legacy_revenue,
  o.revenue                              AS ossie_revenue,
  ABS(COALESCE(l.revenue, 0) - COALESCE(o.revenue, 0)) AS abs_diff
FROM legacy l
FULL OUTER JOIN ossie o
  ON l.region = o.region
 AND l.order_month = o.order_month
WHERE l.revenue IS NULL
   OR o.revenue IS NULL
   OR ABS(l.revenue - o.revenue) > 0.005
ORDER BY abs_diff DESC;
```

Each part does a specific job. The two CTEs hold the results from each path, materialized into a parity schema so the test is repeatable. The `FULL OUTER JOIN` catches rows that exist on only one side, which is how you spot a lost filter or a changed join type. The `WHERE` clause returns only mismatches, with a small tolerance for rounding in decimal math. Sorting by the absolute difference puts the worst problems at the top of the report.

An empty result means parity for that query. Any rows mean investigation. In practice the mismatches cluster around a few causes:

- **Fan-out joins.** Missing or wrong cardinality duplicates rows on the many side, so sums come back too high.
- **Lost filters.** An inner join or a `sql_always_where` clause in LookML filtered rows that the Ossie path now includes.
- **Time zone and grain differences.** A dimension group in Looker applied a time zone conversion that the Ossie field expression does not.
- **Function semantics.** NULL handling in `GREATEST` or `LEAST`, integer division, or week-start conventions differ between the engine Looker used and the engine your new consumer uses.

Run the full parity suite on every change to a governed metric, not just at cutover. The suite becomes your regression test for business logic.

## Failure modes at scale

Small migrations fail on details. Large ones fail on process. These are the patterns to watch.

**The converter becomes the spec.** When a converter drives the migration, people stop reading the Ossie spec and start treating converter output as correct. Converters have bugs and gaps like any software. Keep a human review step for every governed metric.

**Two sources of truth.** In Pattern A or C, someone edits a governed metric in the old tool, and the Ossie copy goes stale. Enforce ownership in code review and run the parity suite in CI so drift fails a build instead of surfacing in a board meeting.

**Security falls through the gap.** LookML access filters do not move to Ossie. If you cut over a consumer before moving row-level rules to the catalog or engine, that consumer sees data it should not. Move security first, then semantics.

**Spec version churn.** Ossie's first Apache release is 0.3.0-incubating, and pre-1.0 minor versions can change structure. The draft already removed a wrapper key and renamed the extensions key compared with earlier versions. Pin the version, test upgrades in a branch, and budget time for at least one structural migration before 1.0.

**Agent context left empty.** Teams migrate definitions mechanically and skip `ai_context`, then wonder why agents still pick the wrong metric. The context fields are where the agent-facing value lives. Fill them for every governed metric.

## How to decide

Bring the decision down to four questions.

**How many consumers read your definitions?** One means wait or use Pattern A. Two to three means Pattern A or C. More than three means Pattern C now, with Pattern B as the target.

**How much of your logic is nonportable?** Count cumulative metrics, conversion metrics, complex filters and Liquid templating. If they are a small minority, migrate. If they dominate the project, wait for the spec to cover windowing and complex metric logic, or use Pattern C to move only the portable core.

**Are agents on your roadmap?** If yes, the explicit joins and `ai_context` justify the effort on their own, even with only one BI tool today.

**Can you own parity testing?** If nobody owns the parity suite, do not migrate governed metrics yet. A migration without parity tests trades a known problem for an unknown one.

## Where this is heading

The interchange story improves on a predictable schedule. Converters are moving into a separate repository with independent releases, so they can ship fixes faster than the spec. The metric language working group is extending expressiveness toward windowing and complex relationships, which closes the biggest MetricFlow gap. Catalog integration through Apache Polaris lets consumers discover models next to the tables they describe. And the semantic query interface work defines how a tool asks for a metric without generating SQL itself, which removes a whole category of dialect bugs.

Each of those changes shrinks the `nonportable_extensions` block in a typical migrated model. Teams that start with Pattern A or C now, keep their parity suite running, and track extension counts will find each spec release lets them move more logic into the portable core with little extra effort.

## Conclusion

Migrating MetricFlow or LookML to Apache Ossie is a mapping exercise with one hard part. The mapping covers datasets, fields, metrics and relationships, and most of it is mechanical. The hard part is the logic that lived implicitly in the old tool: inferred joins, filters hidden in explores, access rules, time zone handling, and metrics that depend on windowing the portable spec does not cover yet.

Make those implicit rules explicit. Put primary keys and cardinality on every dataset and relationship. Treat `nonportable_extensions` as a backlog with an owner. Pick the migration pattern that matches how many consumers you serve. Then prove parity with automated comparison queries before any consumer cuts over, and keep those queries running afterward.

Done that way, the migration leaves you with something better than a converted file. You end up with a tested, reviewed, portable definition of what your business means by its numbers.

## Keep Going

If this piece was useful, I have written a lot more on semantic layers and the lakehouse architecture underneath them. *Architecting an Apache Iceberg Lakehouse* (Manning) covers how storage, catalog, semantic and AI layers fit together in a production design. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
