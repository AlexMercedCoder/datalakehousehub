---
title: "Apache Ossie and Data Contracts, How Semantic Models Relate to ODCS and Data Products"
description: "Data contracts promise what a table looks like; Apache Ossie models say what it means. How ODCS and Ossie divide authority and stay consistent in CI."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-ossie
  - data-contracts
  - odcs
  - governance
  - semantic-layer
slug: "apache-ossie-and-data-contracts-odcs"
draft: false
image: "/images/blog.png"
---

A platform team rolls out data contracts. Every producer now publishes a YAML file that promises a schema, quality checks, freshness targets and an owner for each table. A few months later, the analytics team adopts Apache Ossie and starts writing semantic models in YAML too: datasets, fields, metrics, relationships. Someone opens both files for the orders table side by side and asks the obvious question. Why do we describe the same columns twice, in two formats, owned by two teams?

That question deserves a real answer, because the overlap is real. Both formats list columns and types. Both describe keys. Since version 3.1, the Open Data Contract Standard (ODCS) even describes relationships between tables, which sounds a lot like what an Ossie relationship does. If you let both grow without a plan, they drift, and then you have two sources of truth about the same table that disagree.

The two standards solve different problems, and they fit together well once you assign each one its job. This article explains what a data contract covers, what an Ossie model covers, where they overlap, how to link them, and how to check them against each other in CI so they stay consistent. It also places both inside the broader idea of a data product.

If you need background on Ossie, the DataLakehouseHub explainer on what Apache Ossie is covers the spec. For how to run Ossie models through review and approval, see the DataLakehouseHub operating model for governing Ossie semantic models. This piece is about the boundary between semantics and contracts.

A disclosure: I work at Dremio, now part of SAP. Dremio contributes to Ossie and builds lakehouse tooling that reads both kinds of metadata. Neither standard depends on any vendor.

## Two promises, two audiences

The shortest way to see the difference is to ask who makes each promise and who relies on it.

**A data contract is a producer's promise.** The team that produces a table promises consumers what they will get: these columns, these types, these quality rules, this freshness, this owner to call when something breaks. The contract describes the physical product at its boundary. It answers "can I depend on this table?"

**A semantic model is a shared agreement about meaning.** Analytics engineers, metric owners and consumers agree on how raw columns turn into business concepts: which joins are valid, what net revenue means, which time field counts as the order date. The model answers "what does this data mean, and how do I compute the numbers the business uses?"

Those are different questions, asked by different people, at different layers. The contract sits at the edge of a pipeline. The semantic model sits on top of many tables and many contracts.

## What ODCS covers

The Open Data Contract Standard is maintained by Bitol, a project under the Linux Foundation AI and Data Foundation, and licensed under Apache 2.0. It defines a YAML structure for data contracts. Version 3.0 broadened the schema model beyond relational tables to hierarchical data, streaming messages and unstructured data. Version 3.1.0, announced in December 2025, added relationships, stricter validation and richer metadata. Version 3.2.0 was published in September 2026.

An ODCS contract groups its content into sections. The ones that matter here are:

- **Fundamentals:** an API version, a kind of `DataContract`, a stable `id`, a contract `version`, a `status`, a name and a domain.
- **Schema:** the objects in the contract, such as tables, with their properties, logical and physical types, required flags and primary keys.
- **Quality:** rules that the data must satisfy, written as library checks, SQL checks or custom rules.
- **Service levels:** properties such as latency, freshness, retention and availability.
- **Team and support:** who owns the contract and how to reach them.
- **Servers and infrastructure:** where the data physically lives.
- **Custom properties:** extension points for organization-specific metadata.

A short contract for an orders table looks like this. Check field names against the JSON Schema for the ODCS version you adopt, since minor versions add keys.

```yaml
apiVersion: v3.1.0
kind: DataContract
id: 7f3c2a10-orders-contract
name: orders
version: 2.1.0
status: active
domain: sales
description:
  purpose: Completed customer orders, one row per order
schema:
  - name: orders
    physicalName: lakehouse.sales.orders
    logicalType: object
    properties:
      - name: order_id
        logicalType: integer
        required: true
        primaryKey: true
      - name: customer_id
        logicalType: integer
        required: true
      - name: ordered_at
        logicalType: timestamp
        required: true
      - name: amount
        logicalType: number
        required: true
      - name: refund_amount
        logicalType: number
        required: false
    quality:
      - type: sql
        description: No negative order amounts
        query: SELECT COUNT(*) FROM lakehouse.sales.orders WHERE amount < 0
        mustBe: 0
slaProperties:
  - property: latency
    value: 4
    unit: h
team:
  - username: orders-platform
    role: owner
```

Read that contract and notice what it says and what it leaves out. It says the table exists at a physical path, that `order_id` is unique and never NULL, that amounts are never negative, that new data lands within four hours, and that the orders platform team owns it. It says nothing about revenue. It does not say whether refunds should be subtracted. It does not say how orders relate to customers for reporting, or which timestamp the business treats as the order date.

## What Ossie covers

An Apache Ossie document describes a semantic model. It has datasets that point at physical sources, fields with typed expressions, metrics with aggregate expressions, relationships with column pairs and cardinality, `ai_context` text for agents, and a `nonportable_extensions` block for vendor-specific settings. The spec also defines a SQL dialect, OSSIE_SQL_2026, so that expressions mean the same thing in every tool.

Here is the Ossie view of the same orders table:

```yaml
version: 0.3.0.dev0
name: sales
datasets:
  - name: orders
    source: lakehouse.sales.orders
    primary_key: [order_id]
    fields:
      - name: order_id
        expression: { sql: order_id }
        datatype: Integer
      - name: customer_id
        expression: { sql: customer_id }
        datatype: Integer
      - name: order_date
        expression: { sql: CAST(ordered_at AS DATE) }
        datatype: Date
        ai_context: Business order date, based on order placement time
    metrics:
      - name: net_revenue
        expression: { sql: SUM(amount - COALESCE(refund_amount, 0)) }
        ai_context: Default revenue metric for finance questions
  - name: customers
    source: lakehouse.crm.customers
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

This file says nothing about freshness, ownership of the table or quality rules. It says how to turn the table into business meaning: the order date is the cast placement timestamp, net revenue subtracts refunds and treats a missing refund as zero, and orders join many to one to customers.

The two files describe the same table. They make completely different promises.

## Where they overlap

The overlap sits in four places. Each one is a place where the two files can disagree.

**Physical location.** The contract's `physicalName` and the Ossie dataset's `source` both point at `lakehouse.sales.orders`. If a producer moves the table and updates the contract, the semantic model points at a stale path.

**Columns and types.** The contract lists `amount` as a required number. The Ossie model uses `amount` inside an expression. If the producer renames the column, the contract changes and the model's expression breaks.

**Keys.** Both files declare `order_id` as the primary key. If one file changes the key and the other does not, consumers get conflicting signals about grain.

**Relationships.** ODCS 3.1 and later can describe relationships between schema objects. Ossie relationships describe joins with cardinality. If both describe the orders to customers link, they need to agree on the columns and on cardinality.

Overlap is not a flaw. Both standards need enough structure to stand alone. A contract has to say what columns exist so consumers can validate data. A semantic model has to say what columns it uses so tools can generate SQL. The trick is deciding which file is authoritative for each overlapping fact.

## Assigning authority

Here is a division of authority that keeps the two files from fighting.

| Fact | Authoritative source | The other file |
|---|---|---|
| Physical table location | Data contract | Ossie references it |
| Column names and physical types | Data contract | Ossie expressions use them |
| Nullability and quality rules | Data contract | Ossie metrics can assume them |
| Freshness and service levels | Data contract | Not represented in Ossie |
| Table ownership and support | Data contract | Not represented in Ossie |
| Primary key and grain | Data contract | Ossie mirrors it and CI checks it |
| Business field definitions | Ossie | Not represented in the contract |
| Metrics and aggregations | Ossie | Not represented in the contract |
| Join semantics for analysis | Ossie | Contract relationships are informational |
| Agent guidance | Ossie | Contract descriptions are for producers' consumers |

The rule underneath the table is simple. Facts about the physical product belong to the producer, so the contract wins. Facts about meaning and computation belong to the semantic layer, so Ossie wins. Where both files hold the same fact, such as the primary key, one is authoritative and CI checks that the other matches.

Relationships need one more sentence. An ODCS relationship tells consumers that a foreign key exists. An Ossie relationship tells semantic tools how to join for metrics and with what cardinality. They usually agree, and CI should check that they do. When they disagree, the Ossie relationship governs metric computation, and the disagreement is a signal to fix one of them.

## Linking the two files

Two files about the same table need a durable link, or nobody can find one from the other.

**From the semantic model to the contract.** Ossie has no contract reference key in the current draft. Use a naming convention and a lookup instead. The Ossie dataset `source` and the contract's `physicalName` hold the same table path, so a script can join on that value. If you want an explicit reference inside the Ossie file, put the contract ID in a `nonportable_extensions` entry under an organization-specific name. The extension does not affect metric computation, so its nonportability does not matter.

**From the contract to the semantic model.** Use ODCS custom properties to record which semantic models reference the table. That gives producers a quick answer to "who breaks if I change this column?"

**Through the catalog.** If both artifacts live in the catalog next to the table, discovery happens there. Apache Polaris added semantic models as a catalog entity in 2026, scoped to a namespace like tables and views, behind a feature flag with a beta label. Contracts can live in the catalog as table properties, as entries in a metadata platform, or as files in a predictable storage path next to the table. The goal is that an engineer or an agent who finds a table also finds its contract and the semantic models built on it.

## Checking consistency in CI

The real protection is automated checking. Whenever a contract or a semantic model changes, CI confirms the two still agree. Here is a compact checker in Python that loads both kinds of files and flags the common conflicts.

```python
import sys
from pathlib import Path

import yaml

def load_yaml(path):
    with open(path) as handle:
        return yaml.safe_load(handle)

def contract_tables(contract_dir):
    tables = {}
    for path in Path(contract_dir).glob("**/*.odcs.yaml"):
        doc = load_yaml(path)
        for obj in doc.get("schema", []):
            props = {p["name"]: p for p in obj.get("properties", [])}
            keys = [p["name"] for p in obj.get("properties", []) if p.get("primaryKey")]
            tables[obj["physicalName"]] = {"props": props, "keys": keys, "file": str(path)}
    return tables

def check_model(model_path, tables):
    problems = []
    model = load_yaml(model_path)
    for ds in model.get("datasets", []):
        source = ds["source"]
        contract = tables.get(source)
        if contract is None:
            problems.append(f"{ds['name']}: no contract found for {source}")
            continue
        if sorted(ds.get("primary_key", [])) != sorted(contract["keys"]):
            problems.append(f"{ds['name']}: primary key differs from contract {contract['file']}")
        for field in ds.get("fields", []):
            sql = field.get("expression", {}).get("sql", "")
            if sql.isidentifier() and sql not in contract["props"]:
                problems.append(f"{ds['name']}.{field['name']}: column {sql} not in contract")
    return problems

if __name__ == "__main__":
    tables = contract_tables(sys.argv[1])
    issues = []
    for model in Path(sys.argv[2]).glob("**/*.ossie.yaml"):
        issues.extend(check_model(model, tables))
    for issue in issues:
        print(issue)
    sys.exit(1 if issues else 0)
```

Walk through what it checks and what it skips.

`contract_tables` reads every ODCS file and builds a map from physical table name to its properties and primary keys. Using the physical name as the key is what links the two worlds.

`check_model` walks each Ossie dataset. First it confirms a contract exists for the dataset's source, which catches semantic models built on tables nobody has promised to maintain. Then it compares primary keys. Then, for fields whose expression is a bare column name, it confirms the column exists in the contract.

The checker deliberately skips expressions that are not bare column names, such as `CAST(ordered_at AS DATE)`. Checking those properly means parsing SQL. For a production version, use a SQL parser to extract column references from every expression and metric, then check each reference against the contract. The structure stays the same.

Run this check in two places. Run it in the semantic model repository on every pull request, so stewards cannot reference columns that are not under contract. Run it in the producers' contract repository too, against the published semantic models, so a producer who renames a column sees which models break before merging.

## Where data products fit

A data product, in the sense the data mesh movement made popular, bundles everything a consumer needs to use a dataset: the data, its interfaces, its documentation, its owners, its quality promises and its access policies. Bitol maintains a companion standard, the Open Data Product Standard, for describing products at that level.

Contracts and semantic models both live inside a well-built data product, at different layers.

**The data layer.** Iceberg tables in the lakehouse, registered in a catalog.

**The contract layer.** One ODCS contract per output port, promising schema, quality, freshness and ownership.

**The semantic layer.** An Ossie model that defines the product's business fields and metrics, references the tables through their contracts, and carries `ai_context` for agents.

**The access layer.** Catalog permissions, such as Polaris role-based access control, that govern who reads the tables and the semantic model.

Many data product efforts in recent years stopped at the contract layer. Consumers got reliable tables with promised schemas, and then every consumer built its own metrics on top, which brought back the drift that data products were supposed to remove. Adding an Ossie model to the product closes that gap. The producer publishes not only the table but also the agreed way to compute the numbers that matter. Consumers stop reverse engineering metrics from column names, and the product's documentation becomes executable, because every tool and agent that reads Ossie computes the same result from the same file.

That raises an ownership question. In a pure data product model, the producing domain owns everything in the product, including the semantic model. In practice, cross-domain metrics such as revenue per customer need datasets from several products. The workable pattern gives each product team ownership of the Ossie model for its own datasets and domain metrics, and gives a central or finance-aligned team ownership of cross-domain certified metrics in a separate model that references the others.

## A worked change: renaming a column

Here is how the pieces work together when a producer needs to change something.

The orders platform team wants to rename `refund_amount` to `refunded_amount` to match a new naming standard. Without coordination, the rename breaks the net revenue metric silently. The metric expression still says `refund_amount`, the query fails or, worse, an engine treats the missing column as a NULL through a view layer, and `COALESCE` turns every refund into zero. Net revenue jumps.

With the setup described here, the change goes differently.

1. The producer opens a pull request that updates the contract and bumps its major version, since a rename breaks consumers.
2. The contract repository's CI runs the consistency checker against published semantic models. It reports that `sales.orders.net_revenue` references `refund_amount`.
3. The producer follows an expand and contract approach. The table carries both columns for one release, with the contract listing both and marking the old one as deprecated.
4. The semantic model steward updates the Ossie expression to use the new column, runs parity tests to confirm net revenue does not move, and merges.
5. After the consistency checker shows no models reference the old column, the producer removes it and publishes the final contract version.

No dashboard broke. No agent reported a wrong number. The two files stayed consistent because CI compared them at every step.

## What an agent needs from each file

AI agents make the case for keeping both standards especially clear, because a good agent answer draws on both.

Take the question "What was net revenue in the West region yesterday?" To answer it well, an agent needs five things.

From the Ossie model, it needs the metric definition for `net_revenue`, the field that represents region and the `ai_context` note that region means billing region, and the relationship that joins orders to customers with the right cardinality. That is enough to write correct SQL.

From the data contract, it needs the freshness promise and the quality status. If the contract promises a four-hour latency and the last load finished six hours ago, the agent warns the user that yesterday's number is not complete yet. If the most recent quality check for negative amounts failed, the agent flags the result instead of presenting it as final.

An agent that reads only the semantic model writes correct SQL against stale or broken data and presents the answer with full confidence. An agent that reads only the contract knows the data is fresh and has no idea how to compute net revenue. Reading both gives an answer that is correct and honest about its limits.

A practical way to assemble that context is a small lookup step before the agent writes SQL. Given the metric the agent plans to use, find its datasets in the Ossie model, follow each dataset's `source` to its contract, and pull the latency promise, the last load time and the latest quality results. Hand the agent a compact summary of all three. Agent platforms that connect through the Model Context Protocol (MCP) can expose this as a single tool, so the agent asks once and gets meaning and reliability together.

## A rollout plan

Teams that already run one standard and want to add the other can follow a short sequence.

**If you have contracts and are adding Ossie,** start with the tables that feed certified metrics. Write Ossie datasets that point at contracted tables only. Turn on the consistency checker in the semantic repository from day one, so no model ever references an uncontracted column.

**If you have Ossie models and are adding contracts,** start with the tables your certified metrics depend on. Generate a draft contract for each from the table's current schema in the catalog, then have the producing team add quality rules, service levels and ownership. Turn on the consistency checker in the contract repository once the first contracts merge.

**In both cases,** agree on the authority table before writing anything new, publish it where both teams can see it, and add the CI checks before the second month. The checks are what keep the agreement from eroding.

## Failure modes

These are the problems that show up when contracts and semantic models coexist without a plan.

**Duplicate authority.** Both files declare types and keys, nobody decided which wins, and they diverge. Fix it with the authority table above and a CI check.

**Semantic models on uncontracted tables.** Stewards build metrics on tables that have no contract, so nobody promised to keep them stable. Fix it by failing CI when an Ossie dataset has no matching contract, at least for certified metrics.

**Contracts with business logic.** Producers start writing metric-like rules into contracts, such as "revenue must equal amount minus refunds." That logic belongs in the semantic model. Keep contracts about the product's physical promises. Quality rules about valid values are fine. Definitions of business metrics are not.

**Semantic models with physical promises.** Stewards start describing freshness and ownership in `ai_context`. That information goes stale because the steward does not control it. Let agents read freshness and ownership from the contract or catalog instead.

**Version skew.** ODCS and Ossie version independently. ODCS 3.x is stable and backward compatible within the major version. Ossie is pre-1.0, with 0.3.0-incubating as its first Apache release. Pin both versions in CI and upgrade them as separate changes.

**Type mismatches.** ODCS logical types and Ossie datatypes use different vocabularies. ODCS says `number`. Ossie says Decimal or Float. Build a small mapping table, apply it in the consistency checker, and flag fields where the Ossie datatype is not a valid refinement of the contract type.

## Where this is heading

Several threads point toward tighter integration between the two standards over time.

The communities overlap already. Jochen Christ, known for his work on data contracts, sits on Ossie's initial committer list. People who have spent years on contract tooling are shaping the semantic standard, which makes compatible designs more likely.

Catalogs are becoming the meeting point. As Polaris and other catalogs hold semantic models next to tables, they are natural homes for contract metadata too. A catalog that serves both lets an agent ask one system for the table, its promises and its meaning.

Agents raise the stakes. An agent that answers a revenue question needs the metric definition from Ossie, the freshness promise from the contract so it can tell the user how current the number is, and the quality status so it knows whether to trust today's load. Agent platforms will push for both standards to be readable together, which favors shared conventions for linking them.

None of this requires merging the standards. They answer different questions. What helps most is clear, widely used conventions for linking them, which the community can develop in the open.

## Conclusion

Data contracts and Apache Ossie semantic models both describe your tables in YAML, and that makes them look redundant at first. They are not. A contract is the producer's promise about the physical product: schema, quality, freshness, ownership. A semantic model is the organization's agreement about meaning: fields, metrics, joins and guidance for agents.

Give each fact one authoritative home. Physical facts belong to the contract. Meaning belongs to Ossie. Mirror the few overlapping facts, such as primary keys and table paths, and check them in CI from both sides. Link the files through table paths, custom properties and the catalog. Then put both inside your data products, so consumers get not only a reliable table but also the agreed way to compute the numbers built on it.

Start with one table that matters, such as orders, because a single well-linked table teaches both teams the workflow faster than a policy document does. Make sure it has a contract and an Ossie dataset, run the consistency checker, and fix what it finds. The first run usually turns up at least one disagreement nobody knew about.

## Keep Going

If this piece was useful, I have written a lot more on lakehouse architecture, governance and the open standards that tie it together. *Architecting an Apache Iceberg Lakehouse* (Manning) covers how tables, catalogs, contracts and semantic layers fit together in a production design. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
