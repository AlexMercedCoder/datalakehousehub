---
title: "The Apache Ossie Conformance Levels, a Proposed Interoperability Test for Semantic Models"
description: "Seven proposed conformance levels test whether a tool really supports Apache Ossie: shared fixtures, known-answer tests, scoring and a publication protocol."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-ossie
  - conformance
  - interoperability
  - semantic-layer
  - testing
slug: "apache-ossie-conformance-levels"
draft: false
image: "/images/blog.png"
---

"Supports Apache Ossie" is about to show up on a lot of product pages. More than 50 organizations joined the effort behind the spec, and import and export support is becoming a checkbox in semantic layer evaluations. The phrase will mean very different things from one product to the next.

One product will parse an Ossie file and import the metric names. Another will import metrics but ignore relationship cardinality, so its joins fan out and its sums come back too high. A third will evaluate expressions with its own engine's NULL rules and produce numbers that differ by a fraction of a percent from everyone else. All three will say they support Ossie. Only a test tells you which kind you are buying.

This article proposes that test: the Ossie Conformance Levels, version 0.1. It defines seven levels, from parsing a document to working through a catalog, a shared fixture model, known-answer test cases, a four-way scoring scheme and a protocol for publishing results. The goal is a reusable, versioned benchmark that buyers, vendors and the community can run and argue about in public.

To be clear about status: this is my proposal, not an Apache Ossie project artifact. The Ossie community decides what the spec requires. Conformance levels sit on top of the spec and measure how well tools implement it. If the community adopts or replaces something like this, even better.

A disclosure: I work at Dremio, now part of SAP. Dremio contributes to Ossie and ships a semantic layer that falls under any test like this one. The test design below does not favor any implementation, and the fixtures and runner are meant to be public.

For background on the spec itself, see the DataLakehouseHub explainer on what Apache Ossie is. For current import and export coverage by platform, see the DataLakehouseHub Semantic Model Interchange Matrix and the Semantic Model Portability Scorecard. Those two pages track which platforms claim support. This test measures how good that support is.

## Why claims are not enough

Interchange standards have a long history of partial support. SQL itself is the classic case. Every database claims SQL support, and porting a nontrivial query between two of them still takes work. The SQL standard defines conformance features, but vendors mostly report their own results, and the details live in footnotes.

Semantic models have a worse version of this problem, because errors are quiet. A query that fails to parse tells you something is wrong. A metric that computes 2 percent high because a join fanned out tells you nothing. The dashboard renders. The number looks plausible. Someone presents it.

The open lakehouse community has already seen how a public compatibility test changes behavior. Iceberg REST catalogs made similar claims of compatibility, and testing them against a common set of operations exposed real gaps in commit handling, credential vending and view support. A public test turns vague compatibility claims into a list of specific gaps that implementers can close, and it gives buyers a way to compare products without trusting anyone's marketing. Semantic interchange is ready for the same treatment, and it is better to build the test while the spec is young than to retrofit one after a dozen vendors ship partial support.

## Design principles

The levels follow five principles. Each one exists to prevent a specific kind of misleading result.

**Test behavior, not marketing.** Every level is defined by tests that produce pass or fail results on a shared fixture. No level depends on a vendor's description of its own product.

**Measure numbers, not just structure.** A tool that imports every object but computes the wrong revenue has not conformed in any useful sense. Most levels include known-answer tests where the expected numeric result is fixed in advance.

**Pin the spec version.** Ossie is pre-1.0, and its first Apache release is 0.3.0-incubating. Each test suite version targets one spec version. Results always state which pair was used.

**Score partial support honestly.** Real tools support some features and not others. A four-way score of pass, partial, fail and not claimed captures that better than a single badge.

**Make it reproducible.** Fixtures, test cases, expected results and the runner are public. Anyone can rerun a published result and challenge it.

## The seven levels

The levels are cumulative in spirit. A tool that claims Level 3 is expected to pass Levels 0 through 2 first. Results still report every level separately, so a reader can see a tool that passes Level 4 but fails Level 2.

### Level 0: Parse

The tool accepts valid Ossie documents for the target spec version and rejects invalid ones.

Tests at this level feed the tool a set of valid documents covering every top-level key: `version`, `name`, `description`, `ai_context`, `datasets`, `relationships`, `metrics` and `nonportable_extensions`. They also feed it invalid documents: a missing `datasets` key, an empty datasets list, a field without an expression, a relationship with mismatched column list lengths, and a document using renamed keys from earlier drafts, such as `custom_extensions`.

A pass means every valid document loads and every invalid one produces an error that names the problem. A tool that silently accepts invalid documents fails, because silent acceptance hides broken models.

### Level 1: Structural round trip

The tool imports a document and exports it again with no loss of portable structure.

Tests import the fixture model, export it, and compare the export to the original after normalizing key order and whitespace. Every dataset, field, datatype, primary key, unique key, metric, relationship, cardinality and description must survive. Dataset-scoped metrics must stay dataset-scoped, and model-scoped metrics must stay model-scoped.

This level catches the most common converter failure: flattening. A tool that turns every metric into a model-scoped metric, or drops unique keys because its native format has no place for them, fails here.

Tools that only import or only export get a not claimed score for this level. That is a legitimate position, and the score makes it visible.

### Level 2: Expression fidelity

The tool evaluates OSSIE_SQL_2026 expressions with the semantics the spec defines.

This is the hardest level and the most important. The fixture includes metrics and fields whose results depend on function behavior that differs across engines. The tests check the computed values against expected results.

The test cases cover the areas where engines disagree most:

- NULL handling in `GREATEST`, `LEAST`, `COALESCE` and arithmetic
- Integer division versus decimal division
- Day-of-week numbering and week start conventions
- Date truncation and date arithmetic across month ends and leap days
- String comparison and case sensitivity
- Decimal precision and rounding in sums and averages
- `COUNT` versus `COUNT(DISTINCT ...)` with NULLs present

The Ossie community is settling these function semantics one by one on the dev list, and I track the decisions on IcebergLakehouse.com in a recurring function semantics ledger. Each Level 2 test case cites the spec section or decision it relies on. If the spec has not settled a function yet, the test case gets marked as provisional and does not count toward the score.

### Level 3: Join correctness

The tool honors primary keys, relationships and cardinality when it computes metrics that cross datasets.

Tests at this level use model-scoped metrics in the fixture that span two or three datasets. The fixture data deliberately includes one-to-many relationships where a naive join inflates sums. It also includes orphan rows on the many side, so tests can check whether the tool's join behavior matches the expected result.

A pass means every cross-dataset metric matches its expected value at several grains: the metric alone, by one dimension from each side of the relationship, and by a time dimension. A tool that ignores cardinality and lets one-to-many joins duplicate rows fails, even if its single-dataset metrics are perfect.

I wrote a separate piece on DataLakehouseHub about why engines guess cardinality differently when a model leaves it out. Level 3 exists because those guesses produce real numeric differences.

### Level 4: Context passthrough

The tool exposes `ai_context` and descriptions to the people and agents that consume its metrics.

Tests check that the text attached to the model, datasets, fields, metrics and relationships appears wherever the tool shows metadata: its catalog browser, its API responses, and its agent interface if it has one, such as a Model Context Protocol (MCP) server.

This level matters because `ai_context` is where a model tells agents which metric to use and which ambiguities to avoid. A tool that imports metrics but drops their context gives agents the names without the guidance, and agents go back to guessing.

Scoring here is structural, not numeric. Each context string in the fixture either appears through the tool's interfaces or it does not.

### Level 5: Extension hygiene

The tool handles `nonportable_extensions` the way the spec intends.

The spec lets tools ignore extensions they do not understand. Level 5 checks three behaviors around that rule:

1. The tool preserves foreign extensions on a round trip, so a model that passes through it does not lose another vendor's settings.
2. The tool does not apply foreign extensions it does not understand.
3. The tool tells the user when it ignores an extension that is attached to a metric, so nobody assumes a vendor-specific behavior carried over.

A tool that strips foreign extensions on export earns a partial score. A tool that silently drops extensions and silently changes a metric's behavior fails.

### Level 6: Catalog integration

The tool reads and writes semantic models through a catalog, with the catalog's access control and concurrency rules intact.

Apache Polaris added semantic models as a catalog entity in 2026, behind a feature flag and with a beta label. Models live in namespaces next to tables, and Polaris exposes create, list, load, update and drop operations with optimistic concurrency based on an entity version. Level 6 tests run against that interface, and against any other catalog that adopts a comparable one.

Tests check that the tool can load a model from a namespace, respects the catalog's permissions so a principal without read access gets a clear denial, publishes an update with the correct entity version, and handles a concurrent update conflict without overwriting someone else's change.

This level is provisional in version 0.1 of the test, because the catalog interface is still beta. Results get published but do not count toward an overall level claim until the catalog interface stabilizes.

## The fixture model

Every level runs against one shared fixture, so results compare cleanly across tools. The Ossie repository already ships reference semantic models, including examples built on the TPC-DS benchmark schema. The conformance fixture builds on that idea: a small retail model with known data and known answers.

The fixture has three datasets. `sales` holds one row per line item. `orders` holds one row per order. `customers` holds one row per customer. The data includes a handful of rows designed to trip common mistakes: line items with NULL discounts, an order with no line items, a customer with no orders, a Sunday order and a Monday order around a week boundary, and a leap day.

A portion of the fixture looks like this:

```yaml
version: 0.3.0.dev0
name: conformance_retail
description: Fixture model for the Ossie Conformance Levels v0.1
datasets:
  - name: orders
    source: conformance.retail.orders
    primary_key: [order_id]
    fields:
      - name: order_id
        expression: { sql: order_id }
        datatype: Integer
      - name: customer_id
        expression: { sql: customer_id }
        datatype: Integer
      - name: order_date
        expression: { sql: order_date }
        datatype: Date
  - name: sales
    source: conformance.retail.sales
    primary_key: [order_id, line_number]
    fields:
      - name: order_id
        expression: { sql: order_id }
        datatype: Integer
      - name: line_number
        expression: { sql: line_number }
        datatype: Integer
      - name: amount
        expression: { sql: amount }
        datatype: Decimal
      - name: discount
        expression: { sql: discount }
        datatype: Decimal
    metrics:
      - name: gross_sales
        expression: { sql: SUM(amount) }
      - name: net_sales
        expression: { sql: SUM(amount - COALESCE(discount, 0)) }
      - name: max_line_value
        expression: { sql: MAX(GREATEST(amount, discount)) }
        description: Level 2 probe for NULL handling in GREATEST
relationships:
  - name: sales_to_orders
    from: sales
    to: orders
    from_columns: [order_id]
    to_columns: [order_id]
    cardinality: ManyToOne
metrics:
  - name: average_order_value
    expression: { sql: SUM(sales.amount) / COUNT(DISTINCT orders.order_id) }
    description: Level 3 probe, crosses a one-to-many relationship
```

Each probe metric carries a description that names the level it tests. That keeps the fixture readable and makes failures easy to trace. The `max_line_value` metric exists to expose NULL handling in `GREATEST`, because some engines return NULL when any argument is NULL and others ignore NULL arguments. The `average_order_value` metric exists to expose fan-out, because a tool that joins sales to orders and counts orders without `DISTINCT`, or sums amounts after duplicating rows, gets the wrong answer.

The fixture data ships as Parquet files and as Iceberg tables with fixed snapshot IDs. Any engine that reads Iceberg can load the data, and tests always query the same snapshot.

## Test case format

Each test case is a small YAML file that states the level, the request, the expected result and the spec reference. A runner reads these files and drives the tool under test through whatever interface the tool exposes.

```yaml
id: L2-greatest-null-001
level: 2
status: provisional
spec_ref: OSSIE_SQL_2026 GREATEST and LEAST NULL semantics
request:
  metric: max_line_value
  group_by: [orders.order_date]
  filter:
    orders.order_date: "2024-02-29"
expected:
  columns: [order_date, max_line_value]
  rows:
    - ["2024-02-29", 120.00]
tolerance: 0.005
notes: >
  The leap-day order has one line with a NULL discount.
  Expected value assumes GREATEST ignores NULL arguments.
  Marked provisional until the spec decision is final.
```

The fields do specific jobs. `id` gives every test a stable name for reporting. `level` ties it to the scoring table. `status` separates settled tests from provisional ones whose spec basis is still under discussion. `spec_ref` points at the rule being tested, so disputes over a result turn into disputes over the spec, which belong on the Ossie dev list. `request` describes the metric query in tool-neutral terms. `expected` holds the answer computed independently from the fixture data. `tolerance` allows for decimal rounding. `notes` explains why the test exists.

## The runner

The runner is a thin test driver with one adapter per tool. The adapter knows how to load an Ossie model into the tool and how to ask the tool for a metric. The driver does everything else.

```python
import json
import sys
from pathlib import Path

import yaml

def load_cases(case_dir: Path):
    for path in sorted(case_dir.glob("*.yaml")):
        with path.open() as handle:
            yield yaml.safe_load(handle)

def compare(expected_rows, actual_rows, tolerance):
    if len(expected_rows) != len(actual_rows):
        return False
    for exp, act in zip(expected_rows, actual_rows):
        for e, a in zip(exp, act):
            if isinstance(e, (int, float)) and isinstance(a, (int, float)):
                if abs(e - a) > tolerance:
                    return False
            elif e != a:
                return False
    return True

def run(adapter, model_path: Path, case_dir: Path):
    adapter.load_model(model_path)
    results = []
    for case in load_cases(case_dir):
        try:
            actual = adapter.query(case["request"])
            ok = compare(case["expected"]["rows"], actual, case.get("tolerance", 0))
            outcome = "pass" if ok else "fail"
        except NotImplementedError:
            outcome = "not_claimed"
        except Exception as err:
            outcome = "fail"
            actual = str(err)
        results.append({"id": case["id"], "level": case["level"],
                        "status": case.get("status", "settled"),
                        "outcome": outcome})
    return results

if __name__ == "__main__":
    from adapters import get_adapter
    adapter = get_adapter(sys.argv[1])
    output = run(adapter, Path(sys.argv[2]), Path(sys.argv[3]))
    print(json.dumps(output, indent=2))
```

The structure keeps the hard parts out of the driver. `load_cases` reads every test file in order, so runs are deterministic. `compare` checks row counts first, then compares numbers within the tolerance and everything else exactly. `run` loads the model once, then executes each case, and treats a `NotImplementedError` from the adapter as an explicit "not claimed" instead of a failure. The entry point picks an adapter by name, so adding a tool means writing one adapter class with two methods, `load_model` and `query`.

Adapters are where vendor knowledge lives. An adapter for a tool with a REST API calls that API. An adapter for an engine-native semantic layer generates or calls a view and runs SQL. An adapter for an agent interface sends a structured request over MCP. Publishing every adapter alongside the results lets vendors fix an adapter that misuses their product, which keeps the test fair.

## Scoring

Each test produces one of four outcomes: pass, fail, not claimed, or provisional pass and fail for tests whose spec basis is not settled.

Each level then gets a four-way score:

- **Pass:** every settled test at that level passes.
- **Partial:** at least half of the settled tests pass.
- **Fail:** fewer than half pass.
- **Not claimed:** the vendor declines that level, or the tool has no interface for it.

A tool's headline claim is the highest level at which it passes and every lower level passes too. Results always show the full table, so a reader sees a tool that claims Level 2 but scores partial on Level 4 context passthrough, which matters a lot for agent use cases.

A sample results row looks like this:

| Tool | Spec | Suite | L0 | L1 | L2 | L3 | L4 | L5 | L6 | Claim |
|---|---|---|---|---|---|---|---|---|---|---|
| Example Tool A | 0.3.0 | 0.1 | Pass | Pass | Partial | Pass | Pass | Partial | Provisional | Level 1 |

That row tells a buyer more than any product page. Tool A parses and round-trips cleanly, handles joins, passes context to agents, and has some expression fidelity gaps that block a Level 2 claim. A buyer who cares about agents and joins and runs one engine is probably fine. A buyer who needs identical numbers across two engines knows where to look.

## Publication protocol

A test only builds trust if the results are handled fairly. The protocol below borrows from how the lakehouse community has published catalog compatibility results.

**Versioned suites.** Each release of the test suite gets a version number and targets one Ossie spec version. Suite 0.1 targets Ossie 0.3.0. When the spec moves, the suite moves, and old results stay published under their original versions.

**Public fixtures and adapters.** The fixture model, the fixture data, every test case, the runner and every adapter live in a public repository under the Apache 2.0 license.

**Pre-publication review.** Before a result is published, the vendor of each tested tool receives the raw output and the adapter code, with a fixed window, such as 30 days, to fix the adapter or contest a test case. Contested test cases with a real spec ambiguity move to provisional, and the ambiguity goes to the Ossie dev list.

**Right of reply.** Each published result includes space for a short vendor statement.

**Regular cadence.** Results get republished on a fixed schedule, for example twice a year, plus on request when a vendor ships a release that changes its score.

**No overall ranking.** Results show the level table, not a single ranked list. Different buyers weigh levels differently, and a ranking hides that.

## How buyers should use the results

Map the levels to your use case before you read any results.

If you only want to move definitions between tools during a migration, Levels 0 and 1 matter most. Structural round trip tells you what survives.

If you run the same metrics in two or more engines and need identical numbers, Levels 2 and 3 decide everything. Expression fidelity and join correctness are where cross-engine numbers diverge.

If you are building agents, Levels 3 and 4 come first. Agents need correct joins and the context that tells them which metric to pick.

If you run a multi-vendor stack where models pass through several tools, Level 5 matters, because extension loss compounds with every hop.

If your catalog is the system of record for semantic models, watch Level 6 as the catalog interface matures.

Then ask vendors for their results, or run the suite yourself in a proof of concept with your own data added to the fixture. A vendor that declines to run a public test tells you something too.

Private additions make the public suite far more useful. Take three or four of your own certified metrics, write them into a copy of the fixture with a sample of your real data, compute the expected answers from your current trusted reports, and add them as test cases. Run every shortlisted tool against the combined set. The public cases tell you how a tool handles the spec. Your private cases tell you how it handles your business, which is the result that decides the purchase.

## Failure modes of the test itself

Any benchmark creates incentives. These are the ways this one can go wrong, with the guardrails that address them.

**Teaching to the test.** Vendors optimize for the fixture and nothing else. Guardrail: rotate a portion of the test cases each suite release and encourage buyers to add their own cases in private evaluations.

**Spec disputes disguised as failures.** A tool fails a test because the spec is ambiguous, not because the tool is wrong. Guardrail: provisional status for unsettled rules, and a requirement that every test cite its spec basis.

**Adapter bias.** A badly written adapter makes a good tool look bad. Guardrail: public adapters, vendor review before publication, and vendor-contributed adapters accepted on equal terms.

**Stale results.** A published result from last year misrepresents a tool that has since improved. Guardrail: every result shows its date, tool version, spec version and suite version, and vendors can request a rerun at any time.

**False precision.** A partial score on Level 2 hides whether the failures are trivial or serious. Guardrail: publish per-test outcomes, not just level scores, so readers can see exactly which functions or joins failed.

## Where this goes next

Version 0.1 of the levels covers what the Ossie spec defines today. Three spec developments will add levels or change existing ones.

The semantic query interface, once the community defines it, will need its own level, because it changes how tools request metrics. Tests will move from tool-specific adapters to a single standard request format, which makes the runner simpler and the results more comparable.

Richer metric logic, such as windowing and period-over-period calculations, will extend Level 2 with new known-answer tests once those constructs enter the portable spec.

Catalog discovery features, such as finding the models that describe a given table, will extend Level 6 and probably move it out of provisional status.

The bigger goal is for something like this to become a community-owned artifact rather than one author's proposal. A conformance suite maintained alongside the spec, with results published by the project or by a neutral party, does more for Ossie adoption than any single vendor announcement.

## Conclusion

"Supports Ossie" will mean everything and nothing unless someone tests it. The Ossie Conformance Levels proposal gives that test a shape: seven levels from parsing to catalog integration, a shared fixture with traps for the most common errors, known-answer tests tied to spec rules, a four-way score that shows partial support honestly, and a publication protocol that gives vendors a fair hearing.

The levels that matter most are the ones that measure numbers. Expression fidelity and join correctness decide whether two tools reading the same model produce the same revenue. Context passthrough decides whether agents get the guidance the model carries.

If you build a semantic tool, run the suite and publish your table. If you buy one, ask for the table before you sign. And if you work on Ossie, take the parts of this that are useful and make them better on the dev list, where spec decisions belong.

## Keep Going

If this piece was useful, I have written a lot more on open standards for the lakehouse and how to test whether tools really implement them. *Apache Iceberg: The Definitive Guide* (O'Reilly) covers the table format and catalog layer that Ossie models sit on top of, including how engines and catalogs interoperate. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
