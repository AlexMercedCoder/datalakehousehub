---
title: "The Iceberg Implementation Compatibility Report, December 2026: Theta Sketch NDV in Puffin Across Implementations"
description: "Which Iceberg implementations write and read apache-datasketches-theta-v1 blobs in Puffin files, where their NDV values disagree, and a repeatable test."
date: 2026-12-16T09:00:00Z
author: "Alex Merced"
tags:
  - apache-iceberg
  - puffin
  - statistics
  - ndv
  - compatibility-report
  - cost-based-optimization
slug: "iceberg-implementation-compatibility-report-theta-sketch-2026-12"
draft: false
image: "/images/blog.png"
---

Iceberg stores distinct-value estimates as Apache DataSketches Theta blobs in Puffin files. Every engine that reads them must decode the same bytes and round the estimate the same way. This December 2026 report covers which implementations write and read these blobs, and where their NDV values disagree.

This is the second edition of a monthly report on how Iceberg implementations agree, or fail to agree, on one feature at a time. The November edition covered name mapping and is at [The Iceberg Implementation Compatibility Report, November 2026](https://datalakehousehub.com/blog/iceberg-implementation-compatibility-report-name-mapping-2026-11/). This edition takes on the number of distinct values (NDV) statistic, because on December 7, 2026, Hyeonho Kim proposed shared interoperability fixtures for Theta sketch blobs on the Iceberg dev list. The proposal came out of Theta sketch work in iceberg-cpp, and it raised specification questions about NDV rounding and about which sketch family writers must use.

This report does not explain the Puffin format itself. For the byte layout, the footer, and how table metadata points at Puffin files, read [Inside the Puffin File Format](https://iceberglakehouse.com/posts/inside-the-puffin-file-format/).

## Why NDV Agreement Matters

NDV is one of the inputs a cost-based optimizer uses to plan joins and aggregations. When the planner knows a column has 50 distinct values instead of 50 million, it picks different join orders, different join strategies, and different memory budgets. A wrong NDV produces a valid plan that runs slower than it should, sometimes by a wide margin.

In a single-engine world, a slightly wrong NDV is a local problem. In a lakehouse, the same Iceberg table is read by Spark, Trino, Impala, Athena, Redshift Spectrum, and native libraries in Rust, Go, Python, and C++. The NDV statistic lives in the table, not in any one engine. One engine computes it and writes it into a Puffin file, and every other engine reads it.

That sharing only works if every engine reads the same number from the same bytes. If one engine writes a sketch another engine cannot decode, the second engine plans without statistics. If two engines decode the same sketch to different integers, they plan differently on the same data. And if two writers build sketches with different hashing inputs, combining their sketches produces a number that is wrong for both.

None of these failures raise errors. They show up as query plans that differ between engines for no visible reason. That is why the dev list proposal to share fixtures across implementations is worth paying attention to.

## What the Spec Says

The [Puffin specification](https://iceberg.apache.org/puffin-spec/) defines the `apache-datasketches-theta-v1` blob type. Here is what it requires, in plain terms.

**The blob holds a serialized compact Theta sketch.** The spec's words are "A serialized form of a 'compact' Theta sketch produced by the Apache DataSketches library." A compact sketch is the read-only, serialized form of a sketch, as opposed to the updatable form used while values stream in.

**The sketch comes from the Alpha family with the default seed.** The spec says the sketch is built by "constructing Alpha family sketch with default seed." The Apache DataSketches default seed is 9001. The seed matters because Theta sketches store hashes, and the hash depends on the seed.

**Values are hashed from Iceberg's single-value serialization.** Each distinct value is "converted to bytes using Iceberg's single-value serialization" before it enters the sketch. Iceberg's single-value serialization defines the bytes for each type, such as little-endian fixed-width bytes for integers and UTF-8 bytes for strings.

**The `ndv` property is optional.** A blob can carry an `ndv` property, described as an "estimate of number of distinct values, derived from the sketch," stored "as non-negative integer value represented using decimal digits." Writers also commonly repeat blob properties in the `statistics` section of table metadata, so a reader can get NDV without opening the Puffin file at all. The Apache Impala issue [IMPALA-13370](https://issues.apache.org/jira/browse/IMPALA-13370) describes exactly this: Trino writes NDV both into the Theta sketch blob and as an `ndv` property in table metadata, and readers that only need the number can use the metadata property.

Three things in that list leave room for disagreement. The spec names the Alpha family, but not every DataSketches library offers it. The spec says the `ndv` property is derived from the sketch, but not how to round the floating-point estimate to an integer. And the spec depends on every writer using identical value serialization. The December 7 proposal named the first two as open questions.

## Who Writes and Who Reads, December 2026

This table combines the Iceberg project's own [implementation status page](https://iceberg.apache.org/status/) with public documentation from engines and services. "Plan with Puffin statistics" means the implementation uses Puffin statistics during query planning, not just that it can open Puffin files.

| Implementation or engine | Puffin file support | Writes Theta NDV | Plans with Puffin statistics | Source |
| --- | --- | --- | --- | --- |
| Iceberg Java | Yes | Yes, through the Spark compute table stats action | Yes | Iceberg status page, Iceberg Javadoc |
| PyIceberg | No | No | No | Iceberg status page |
| iceberg-rust | Yes | Not stated | No | Iceberg status page |
| iceberg-go | Yes | Not stated | No | Iceberg status page |
| iceberg-cpp | Yes | In progress, source of the Dec 7 proposal | No | Iceberg status page, dev list |
| Trino | Through Iceberg Java | Yes, through `ANALYZE` | Yes, for its own optimizer | IMPALA-13370 description |
| Apache Impala | Through Iceberg Java | Not stated | Reads NDV from metadata | IMPALA-13370 |
| AWS Glue Data Catalog | Not applicable | Yes, column statistics job | Not applicable | AWS Big Data Blog, 2024 |
| Amazon Athena and Redshift Spectrum | Not stated | No | Yes, cost-based optimizer reads NDV | AWS Big Data Blog, 2024 |

A few things stand out.

**Java is the only library that plans with Puffin statistics.** The status page marks "Plan with puffin statistics" as supported in Java only. Rust, Go, Python, and C++ do not use these statistics in planning yet. Engines built on those libraries plan without NDV from Puffin unless they add their own reader.

**PyIceberg does not support Puffin files at all.** The status page marks Puffin as unsupported in PyIceberg. Python-based tools that read Iceberg through PyIceberg see no NDV from Puffin.

**Writers come from several codebases.** The Spark action in Iceberg Java, Trino's `ANALYZE`, and the AWS Glue column statistics job each write Theta blobs. A table that has been analyzed by more than one of them over its life has sketches from more than one writer. That is where the agreement questions start to matter.

The Spark action, `ComputeTableStatsSparkAction`, "computes the statistics of the given columns and stores it as Puffin files," with options to choose columns and a snapshot. The AWS Glue job uses the Theta sketch algorithm from Apache DataSketches, writes the results to a Puffin file in the table's location, and links it to a snapshot ID. The [AWS post](https://aws.amazon.com/blogs/big-data/accelerate-query-performance-with-apache-iceberg-statistics-on-the-aws-glue-data-catalog) says Redshift Spectrum and Athena use those statistics in their cost-based optimizers.

## Disagreement One: Alpha Versus QuickSelect

Apache DataSketches offers more than one family of Theta update sketch. The two that matter here are Alpha and QuickSelect. Both produce Theta sketches that serialize to the same compact format, and a compact sketch from either family deserializes in any DataSketches library. The difference is in how the sketch decides which hashes to keep while values stream in, which changes the estimate slightly.

The spec names Alpha. The DataSketches Java library offers Alpha, so Java writers can follow the spec exactly. The C++ library, which native implementations and Python bindings build on, centers on QuickSelect. A writer built on the C++ library cannot construct an Alpha sketch without implementing it, so it produces a QuickSelect sketch instead.

What does that difference cost? In exact mode, when the number of distinct values is below the sketch's capacity, both families keep every hash and both report the exact count. In estimation mode, when there are more distinct values than the sketch keeps, the two families report slightly different estimates for the same input. Both are within the sketch's error bounds. Neither is wrong in a statistical sense. But a reader comparing a Java-written NDV to a C++-written NDV for the same column will see different numbers.

The open question on the dev list is whether the spec should require Alpha strictly, allow QuickSelect as equivalent, or define the property as "any Theta update sketch with the default seed." Each answer has consequences. Requiring Alpha strictly makes every non-Java writer non-compliant until it implements Alpha. Allowing QuickSelect makes estimates differ by writer. A clear statement either way is better than the current text, which most native writers cannot follow.

## Disagreement Two: Rounding the Estimate

A Theta sketch returns its estimate as a floating-point number. The `ndv` property is an integer. The spec does not say how to get from one to the other.

Here are real estimates from the Apache DataSketches Python library, version 5.2.0, which wraps the C++ library and uses a QuickSelect update sketch. Each run uses `lg_k=12` and the default seed 9001, with the integers 0 through n minus 1 as input.

| Distinct values (n) | Sketch mode | Estimate | Rounded | Floor | Ceiling |
| --- | --- | --- | --- | --- | --- |
| 1,000 | Exact | 1000.0 | 1,000 | 1,000 | 1,000 |
| 4,096 | Exact | 4096.0 | 4,096 | 4,096 | 4,096 |
| 10,000 | Estimation | 10013.157 | 10,013 | 10,013 | 10,014 |
| 100,000 | Estimation | 97891.786 | 97,892 | 97,891 | 97,892 |
| 1,000,000 | Estimation | 1002714.745 | 1,002,715 | 1,002,714 | 1,002,715 |

In exact mode, every rounding rule gives the same answer. In estimation mode, round-to-nearest, floor, and ceiling give answers that differ by one. A difference of one distinct value does not change a query plan. But it does break a compatibility test that compares integers, and that is the point of the dev list question. Shared fixtures need a defined rounding rule, or every implementation's test suite will fail on someone else's output for reasons that have nothing to do with correctness.

The fix is a sentence in the spec. Round to nearest is the most common choice, since `Math.round` in Java and `round` in Python both do it, but any rule works if it is written down.

## Disagreement Three: Value Serialization and Seeds

The third source of disagreement is the one most likely to produce numbers that are actually wrong, not just different.

A Theta sketch never stores values. It stores hashes of values. Two sketches agree on which values are the same only if they hashed the same bytes with the same seed. The spec handles this by requiring Iceberg's single-value serialization and the default seed. A writer that hashes a different byte representation of the same value produces a sketch that looks normal on its own but disagrees with every other writer's sketch.

Here is what that looks like when two sketches are combined. Using the same Python library, one sketch received the integers 0 through 4,999 as integers, and another received the same 5,000 identifiers as strings. Each sketch on its own reports about 5,000 distinct values. A Theta union of the two reports 9,878.09, close to double the true count, because the two encodings of each identifier hash to different values.

Unions of sketches are how engines combine statistics across files, partitions, or snapshots. A writer that serializes a type differently from the spec poisons every union it takes part in.

Seeds fail more loudly. Deserializing a compact sketch with a seed other than the one it was built with raises an error in the DataSketches library. The Python library reports a seed hash mismatch, because compact sketches store a short hash of the seed and check it on read. A reader that hardcodes a non-default seed cannot read any spec-compliant blob. That failure at least surfaces as an error.

## A Repeatable Test

Shared fixtures are the right long-term answer, and the iceberg-verification proposal aims to provide them. Until they exist, here is a test any team can run against the writers and readers in its own stack.

The test has two parts. Part one checks writers by comparing what each one produces for the same data. Part two checks readers by feeding them the same blob. Here is the reference side of part one in Python, using the DataSketches library to produce expected values.

```python
import math
from datasketches import update_theta_sketch, compact_theta_sketch

DEFAULT_SEED = 9001  # Apache DataSketches default seed, required by the Puffin spec

def reference_ndv(values, lg_k=12):
    """Build a Theta sketch from Python values and return (estimate, blob bytes)."""
    sketch = update_theta_sketch(lg_k=lg_k, seed=DEFAULT_SEED)
    for v in values:
        sketch.update(v)          # ints hash as 64-bit values, strings as UTF-8 bytes
    blob = sketch.compact().serialize()
    return sketch.get_estimate(), blob

def check_blob(blob, expected_ndv_property):
    """Decode a blob written by another engine and compare its estimate to its ndv property."""
    sketch = compact_theta_sketch.deserialize(blob, seed=DEFAULT_SEED)
    estimate = sketch.get_estimate()
    return {
        "estimate": estimate,
        "rounded": round(estimate),
        "ndv_property": expected_ndv_property,
        "matches_rounded": round(estimate) == expected_ndv_property,
        "exact_mode": not sketch.is_estimation_mode(),
    }

# Fixture: a BIGINT column with 10,000 distinct ids and a STRING column with 500 values.
ids_estimate, _ = reference_ndv(range(10_000))
names_estimate, _ = reference_ndv(f"name-{i}" for i in range(500))
print(round(ids_estimate), round(names_estimate))
```

The `reference_ndv` function builds a sketch the way the spec describes for two common types and returns the estimate along with the serialized blob. Python integers hash as 64-bit values, which lines up with Iceberg's 8-byte little-endian serialization for `long` columns on little-endian machines. Python strings hash as UTF-8 bytes, which matches Iceberg's serialization for `string`. Other Iceberg types, such as `int`, `date`, or `decimal`, have their own byte rules and need explicit byte encoding, which this Python API does not expose directly. For those, use the Java library.

The `check_blob` function takes a blob that another engine wrote, decodes it with the default seed, and compares the estimate to the `ndv` property the writer stored. That catches seed mismatches, which raise an error on decode, and rounding disagreements, which show up as a mismatch between the rounded estimate and the stored property.

To run the full test:

1. Create a small Iceberg table with a `bigint` column of 10,000 distinct values and a `string` column of 500 distinct values. Repeat each value a few times so NDV differs from row count.
2. Run each writer you use, such as the Spark compute table stats action, Trino `ANALYZE`, or a Glue statistics job, on the same snapshot.
3. For each writer, read the `ndv` properties from table metadata and extract the Theta blobs from the Puffin file.
4. Run `check_blob` on every blob. Record the estimate, the stored property, and whether they match.
5. Compare writers to each other. In exact mode, every writer must produce identical NDVs. In estimation mode, record the spread.
6. Take a Theta union of blobs from different writers for the same column and confirm the union estimate stays near the true NDV. A union near double the true value means two writers serialize values differently.
7. Run `EXPLAIN` on a join query in each engine you use and check whether the plan reflects the NDV.

Record the implementation, version, and date for every run.

## How Planners Use NDV

To see why small disagreements are tolerable and large ones are not, it helps to look at what a planner does with the number.

**Join ordering.** For a join between a fact table and several dimension tables, the planner estimates the size of each intermediate result. The estimate for an equality join between two columns uses the NDV of each side. If a dimension key has 1,000 distinct values and the fact table's foreign key has 1,000 distinct values, the planner expects each fact row to match about one dimension row. If one NDV is off by a factor of 1,000, the planner's size estimates are off by the same factor, and it picks a join order that builds large intermediate results.

**Join strategy.** Planners choose between broadcasting a small table to every worker and shuffling both sides by key. That choice depends on estimated row counts after filters and joins, which depend on NDV. A wrong NDV turns a cheap broadcast into a large shuffle, or worse, broadcasts a table too large for worker memory.

**Aggregation sizing.** A `GROUP BY` on a column produces one output row per distinct value. Planners use NDV to size hash tables for aggregation and to decide whether to pre-aggregate before a shuffle. An NDV that is far too low leads to hash tables that spill to disk.

**Filter selectivity.** For an equality filter such as `WHERE status = 'open'`, a planner without other information estimates the fraction of matching rows as one divided by NDV. That estimate feeds every decision downstream of the filter.

In each case, a difference of one or a few percent in NDV changes nothing. A difference of a factor of two, which is what the serialization union failure produces, changes estimates noticeably. A missing NDV, which is what a reader that cannot decode the blob sees, forces the planner back to default guesses. That is why the decode and serialization questions matter more than rounding, even though rounding is the one that breaks test suites.

## The Statistics Lifecycle

Theta statistics in Iceberg are tied to snapshots, and that shapes how they age.

A statistics file entry in table metadata names the snapshot it was computed for. When a writer commits new data, the table gets a new snapshot, and the existing statistics still describe the older one. Planners differ in how they handle that gap. Some use the latest available statistics even if they are older than the current snapshot, on the theory that NDV changes slowly. Others ignore statistics that do not match the current snapshot. Check which behavior each of your engines has, because it decides how often you need to recompute.

Snapshot expiration interacts with statistics files too. When the snapshot a statistics file describes expires, the statistics file becomes a candidate for cleanup. Maintenance tools that know about Puffin statistics remove the file and its metadata entry together. Tools that do not know about it leave a metadata entry pointing at a deleted file, or delete the file as an orphan while metadata still references it. Either one breaks readers that try to open the blob.

A practical schedule follows from this. Recompute statistics after large loads and after compaction, since those are the points where NDV changes most and where you already pay for a full read. Run statistics refresh as part of the same maintenance window that expires snapshots, so the newest statistics always describe a live snapshot. And test your maintenance tools on a table with statistics files before you trust them in production.

## What to Do Until the Spec Settles

Teams that rely on NDV statistics across engines can take a few steps now.

**Use one writer per table.** Pick one engine to compute statistics for each table and stick with it. That avoids mixed Alpha and QuickSelect estimates and removes serialization differences from unions.

**Recompute after changing writers.** If you switch from one statistics writer to another, recompute statistics for the whole table instead of merging old and new sketches.

**Prefer the metadata `ndv` property for display, and the sketch for merging.** The property is cheap to read and good enough for planning. The sketch is what you need to combine statistics across snapshots or partitions.

**Check which engines plan with these statistics.** Only Java-based engines plan with Puffin statistics today, according to the Iceberg status page. If most of your queries run through a native engine, computing Theta statistics does less for you than you expect.

**Watch the iceberg-verification fixtures.** When shared fixtures land, run them against your writers and readers. They turn this report's manual test into an automated one.

## Failure Modes and Warning Signs

- **Different plans for the same query in two engines.** One engine reads NDV from Puffin and the other does not, or they read different numbers. Check both engines' plans and their statistics sources.
- **NDV close to double the true count after a statistics refresh.** Two writers with different value serialization were merged. Recompute with one writer.
- **Seed hash mismatch errors.** A reader uses a non-default seed. Fix the reader. Spec-compliant blobs use 9001.
- **NDV present in metadata but no Puffin file.** Snapshot expiration or orphan cleanup removed the statistics file while metadata still references it. Check that maintenance tools handle statistics files.
- **NDV stuck at an old value.** Statistics are tied to a snapshot. Writes after the snapshot do not update them, so a planner keeps using old numbers until statistics are recomputed. Schedule statistics refresh with your compaction jobs.

## Three Clarifications That Close the Gaps

The open questions reduce to three sentences the spec can add. Each one is small, and together they make shared fixtures possible.

1. **Sketch family.** State whether QuickSelect sketches with the default seed are acceptable, or whether writers must produce Alpha sketches. If both are acceptable, say that readers must not assume either.
2. **Rounding.** State how the `ndv` property is derived from the floating-point estimate, for example by rounding to the nearest integer.
3. **Serialization by example.** Add a small table of reference values with their exact serialized bytes for each primitive type, so implementers can check their hashing input byte for byte.

The third one matters most for correctness, and fixtures in iceberg-verification are a natural home for it.

## Changelog

- **December 16, 2026.** Second edition. Covered Theta sketch NDV blobs in Puffin, prompted by the December 7, 2026 iceberg-verification fixtures proposal. Added producer and planner status from the Iceberg implementation status page, Trino and Impala behavior from IMPALA-13370, and AWS Glue, Athena, and Redshift Spectrum from AWS documentation. Added estimates and a union test from the DataSketches Python library 5.2.0.

## Conclusion

Theta sketch NDV is a shared statistic in a multi-engine lakehouse, and it only works when writers and readers agree on three things: which sketch family builds the sketch, how the estimate rounds to the `ndv` integer, and which bytes get hashed for each value. The spec defines the third precisely and leaves the first two open, which the December 7 proposal flagged.

Today, Java is the only Iceberg library that plans with Puffin statistics, PyIceberg does not read Puffin at all, and several engines and services write Theta blobs. Use one writer per table, recompute when you change writers, test unions for serialization drift, and watch for shared fixtures in iceberg-verification. For the format underneath, see [Inside the Puffin File Format](https://iceberglakehouse.com/posts/inside-the-puffin-file-format/) and [Iceberg Table Statistics](https://iceberglakehouse.com/iceberg/iceberg-statistics/), and for the wider set of implementations, see [Iceberg Is Escaping the JVM](https://iceberglakehouse.com/posts/iceberg-is-escaping-the-jvm/).

## Keep Going

If this piece was useful, I have written a lot more on Iceberg metadata and how engines use it to plan queries. *Apache Iceberg: The Definitive Guide* covers manifests, statistics, and Puffin files in depth. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
