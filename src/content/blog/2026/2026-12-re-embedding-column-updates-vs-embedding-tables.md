---
title: "Re-Embedding on the Lakehouse: When Column-Level Updates Beat a Separate Embedding Table"
description: "When an embedding model changes: rewrite files, keep a side table, or use Iceberg V4 column updates. A decision framework by width, cadence, and engine support."
date: 2026-12-16T09:00:00Z
author: "Alex Merced"
tags:
  - embeddings
  - apache-iceberg
  - iceberg-v4
  - vector-search
  - lakehouse-architecture
  - cost
slug: "re-embedding-column-updates-vs-embedding-tables"
draft: false
image: "/images/blog.png"
---

When an embedding model changes, you can rewrite whole data files, keep vectors in a side table joined by row ID, or, once Iceberg V4 engines support column files, replace only the embedding column. The right choice depends on table width, refresh frequency, and which engines must read the result.

That is the decision this article works through. The trigger is real and recent. On December 8, 2026, the Apache Iceberg community passed a vote adding column files to the V4 spec, which lets a writer replace one column of an existing data file without rewriting the rest of the row. Three days later, on December 11, a separate vote added a native `vector(E, D)` type to V4 with 26 +1 votes and no objections. Together, those two votes change the math for every team that stores embeddings next to the data they describe.

This piece is about the decision: where re-embedded vectors should live, what each option costs, and what to do while engine support catches up. It does not explain how column files work inside the format. That mechanism lives on IcebergLakehouse.com in [Iceberg V4 Column Files: How a Column Update Rewrites One Column Without Rewriting the Row](https://iceberglakehouse.com/posts/iceberg-v4-column-files/). It also does not cover how to encode vectors, which [Storing Quantized Embeddings in Apache Iceberg](https://iceberglakehouse.com/posts/quantized-embeddings-iceberg-sq8-pq/) handles.

## Why Re-Embedding Is a Write Amplification Problem

Embeddings have an unusual life cycle compared to other columns. Most columns in a table describe the row, and they change when the row changes. An embedding describes the row through the lens of a specific model. When you switch models, upgrade to a new version, change chunking, or change dimensions, every embedding in the table goes stale at once, even though no source row changed.

That produces a write pattern with two properties at the same time. Every row changes, so there is no small delta to apply. Only one column changes, so most of the bytes you rewrite are unchanged.

The embedding column is also usually the largest column in the table. A 1,024-dimension vector of 32-bit floats is 4 KB per row before compression, and floating-point embeddings compress poorly. A table of documents with an ID, a title, some metadata, a text chunk, and an embedding often has more bytes in the embedding than in everything else combined. That cuts both ways. Rewriting the whole row to replace the embedding wastes less than you expect when the embedding dominates the row. It wastes far more when the table is wide with many other columns, such as a product catalog with hundreds of attributes plus one embedding.

Write amplification is the ratio of bytes written to bytes changed. For a re-embed, the bytes changed are the new embedding column. The bytes written depend on the layout you chose. That ratio is the first number to compute for your own tables, and you get it from table metadata, not guesswork. Iceberg tracks per-column sizes in its file statistics, so you can sum the embedding column size and compare it to total file size across the table.

Re-embedding frequency matters just as much. A team that changes models once a year can tolerate a heavy rewrite. A team that re-embeds a rolling slice of documents nightly, or runs A/B tests across two embedding models, pays the write cost over and over.

## Layout One: Rewrite the Embedding Inside the Main Table

The simplest layout keeps the embedding as a column in the same table as the source data. A re-embed is an `UPDATE` or a `MERGE` that sets the new vector for every row.

In Iceberg V2 and V3, that statement rewrites every data file in full under copy-on-write, or writes deletion vectors plus new full-width data files under merge-on-read. Either way, every column of every row gets written again.

The advantages of this layout are real and easy to undervalue:

- Queries read one table. There is no join at search time, which keeps vector search pipelines simple.
- The embedding and the text it came from are always in the same snapshot. Time travel to a past snapshot returns rows and embeddings that match each other.
- Governance is in one place. Row filters and column masks on the table cover the embedding too.

The cost is the rewrite. For narrow tables where the embedding is most of the row, the waste is small and this layout is the right default. For wide tables, it means rewriting large amounts of unchanged data on every refresh. It also produces a burst of new files and snapshots that maintenance jobs then have to clean up.

There is a scheduling cost too. A full-table rewrite is a large job. It competes with other writers for commit slots, and a long-running rewrite on a table with streaming ingest runs into commit conflicts when other writers touch the same files.

## Layout Two: A Side Table Keyed by Row Identity

The second layout moves embeddings out of the source table into their own table, keyed by the source row's identity. The source table holds the data. The embedding table holds `(id, model_version, embedding)` and maybe a few columns needed for filtering. A re-embed writes a new set of rows to the embedding table and leaves the source table untouched.

This is the most common pattern in production today, and the reason is flexibility. Here is a minimal version in Spark SQL against Iceberg tables.

```sql
-- Source data stays where it is.
-- Embeddings live in their own table, one row per (doc_id, model_version).
CREATE TABLE lake.search.doc_embeddings (
  doc_id         BIGINT,
  model_version  STRING,
  embedded_at    TIMESTAMP,
  embedding      ARRAY<FLOAT>
)
USING iceberg
PARTITIONED BY (model_version);

-- A re-embed with a new model appends a new partition.
INSERT INTO lake.search.doc_embeddings
SELECT doc_id, 'e5-large-v3', current_timestamp(), embed_v3(chunk_text)
FROM lake.search.docs;

-- Search reads the current model's embeddings and joins back for display.
SELECT d.doc_id, d.title
FROM lake.search.doc_embeddings e
JOIN lake.search.docs d ON d.doc_id = e.doc_id
WHERE e.model_version = 'e5-large-v3';
```

Walk through what each part buys you. Partitioning by `model_version` means a new model writes a new partition and never rewrites the old one. You keep two models side by side for evaluation, then drop the old partition with a metadata-only delete when you are done. The `embed_v3` call stands in for whatever user-defined function or batch job produces vectors in your stack. The `ARRAY<FLOAT>` type is what most teams use today. Once V4's vector type ships in engines, it becomes the better container because it fixes the dimension in the schema.

The side table has real costs:

- **Every query that needs both data and vectors pays a join.** For vector search, the join usually happens after nearest-neighbor retrieval on a small candidate set, so the cost is small. For analytical queries that filter on source columns and then rank by similarity, the join runs over large row counts.
- **Consistency becomes your job.** The source table and the embedding table have separate snapshots. When a source row changes, its embedding goes stale until the next embedding job runs. Time travel on one table does not move the other.
- **Governance splits in two.** A row filter on the source table does not apply to the embedding table unless you write the same policy twice. Embeddings leak information about the text they came from, so a missing policy on the side table is a real exposure.
- **Identity must be stable.** The join key has to survive updates to the source table. A natural key or a stable surrogate works. File positions do not.

For teams that run several embedding models, re-embed often, or need to keep old embeddings for audit, the side table is the most practical layout available today.

## Layout Three: Column Updates in Iceberg V4

The third layout keeps the embedding in the main table, like layout one, but uses V4 column files to write only the new embedding column on re-embed. The source columns stay in their existing files. Each base data file gets a column file holding the new embedding values for its rows, in the same order. Readers that need the embedding read it from the column file. Readers that do not need it never open the column file.

This layout combines the strengths of the first two. Queries read one table with no join. Data and embeddings share snapshots, so time travel stays consistent. Governance lives in one place. The write cost of a re-embed drops to roughly the size of the new embedding column instead of the full row.

It also has costs and constraints:

- **Engine support does not exist yet.** The spec passed its vote on December 8, 2026. Every engine and library that reads the table must support column files before you can use them, because a reader that ignores column files returns old embeddings without raising an error. That risk is covered in detail in the [column files mechanism article](https://iceberglakehouse.com/posts/iceberg-v4-column-files/).
- **One model at a time per column.** The main table holds one current embedding per row per column. Running two models side by side means two embedding columns, each updated through its own column files. That works, but it widens the schema, and dropping a model means dropping a column.
- **Compaction still matters.** Base files keep stale copies of replaced embeddings until compaction folds the column files back in. A table that re-embeds nightly accumulates history until maintenance runs.
- **The base file's old vector bytes stay on storage until compaction.** If storage cost is your concern rather than write cost, column updates help less than you expect in the short term.

## Full Re-Embeds Versus Rolling Refresh

Not every re-embed touches the whole table. There are two patterns, and they favor different layouts.

A **full re-embed** happens when the model changes. Every vector in the table goes stale at once. The job is large, it runs rarely, and it is easy to schedule as a one-time migration. The main cost is the bytes written in one burst.

A **rolling refresh** happens when source rows change. A document gets edited, a product description gets rewritten, a support ticket gets a new comment. Only those rows need new vectors. The job is small, it runs often, and it competes with every other writer on the table.

For a full re-embed, the side table has a clear edge. You write the new model's vectors into a new partition while the old model keeps serving queries. When the new partition is complete and evaluated, you switch the query to the new model version. Nothing in the source table moves, and there is no window where half the table has old vectors and half has new ones. With an in-place layout, either rewrite or column updates, the switch is a single large commit, and you need a plan for queries that run while it is in progress. Iceberg's snapshot isolation helps, since readers see either the old snapshot or the new one, but the job itself has to finish in one commit or you end up with a table that mixes models.

For a rolling refresh, the in-place layouts look better. The changed rows are already being rewritten when the source text changes, so computing a new embedding in the same job and writing it in the same commit keeps data and vectors in step. A side table needs a second job that detects changed source rows and writes new vectors, and the two tables drift apart for as long as that job takes to catch up.

Column updates help rolling refresh less than you expect. When a source row changes, its text column changes too, so the row is not a single-column update anymore. Column files pay off when the only thing changing is the embedding. That is the full re-embed case, and the nightly re-scoring case, not the edited-document case.

The practical pattern for many teams follows from this split. Write the embedding in the same commit as the source row during normal ingestion, so rolling refresh happens for free. Handle model changes as a separate migration, using either a side table for a staged switch or V4 column updates for a one-shot replace on wide tables.

## Migrating Between Layouts

Layouts are not permanent. A team starts with embeddings in place, grows to several models, and moves to a side table. Another team runs a side table, settles on one model, and wants to drop the join. Plan the move before you need it.

**From in-place to a side table.** Create the side table with a stable key and a model version column. Backfill it with `INSERT INTO ... SELECT` from the main table, tagging the current model version. Point queries at the side table and verify results. Once nothing reads the embedding column in the main table, drop it with `ALTER TABLE ... DROP COLUMN`. In Iceberg, dropping a column is a metadata change. The bytes stay in old files until compaction rewrites them, so storage cost falls only after the next rewrite.

**From a side table to in-place.** Add an embedding column to the main table with `ALTER TABLE ... ADD COLUMN`, which is also a metadata change. Fill it with a `MERGE` from the side table on the stable key, filtered to the model version you are keeping. On V3 tables, that `MERGE` rewrites every affected file in full. On V4 tables with column file support, it is the case column files were built for: a new field added to existing files without rewriting the other columns. Switch queries, verify, and then retire the side table.

**From V3 in-place to V4 column updates.** This one depends on your engines. Upgrading a table's format version is a metadata operation, but every reader of the table must support V4 before you do it. Do not upgrade a production table to V4 until each engine in your inventory reads it correctly, including column files. Test on a copy first, using the same engines and versions you run in production.

In each case, keep both layouts live for a short overlap period so you can compare query results before you cut over. The cost of a few days of duplicate storage is small next to the cost of a search system that returns different answers after a migration.

## A Decision Matrix

Use this matrix to pick a layout for each table. The rows are the factors that decide the outcome. The columns describe how each layout behaves.

| Factor | Rewrite in main table | Side table | V4 column updates |
| --- | --- | --- | --- |
| Write cost per re-embed | Full row width | Embedding plus key | Embedding only |
| Join at query time | No | Yes | No |
| Several models at once | One column per model, full rewrite each | Natural, one partition per model | One column per model |
| Snapshot consistency between data and vectors | Same snapshot | Separate snapshots | Same snapshot |
| Policies to maintain | One table | Two tables | One table |
| Engine support today | Every Iceberg engine | Every Iceberg engine | None yet |
| Best fit | Narrow tables, rare model changes | Frequent changes, several models, audit history | Wide tables, one active model, all engines on V4 |

Three rules come out of the matrix.

**If the embedding is most of the row, rewrite in place.** The waste of a full rewrite is small when the other columns are small. Keep the operational simplicity.

**If you run several models or need old embeddings, use a side table.** Column updates give you one current value per column. A side table partitioned by model version gives you as many as you want, cheaply.

**If the table is wide, runs one model, and every reader is on V4, plan for column updates.** This is the case column files were designed for, and the write savings grow with the table's width.

Many teams end up with a mix. Narrow document tables keep embeddings in place. Wide catalog tables move to column updates once their engines are ready. Experimental models live in a side table until one wins, and the winner moves into the main table.

## Governance, Lineage, and Time Travel

Cost is the obvious factor in this decision. Governance is the one teams regret ignoring.

**Embeddings carry information about their source.** Research on embedding inversion, such as [Text Embeddings Reveal (Almost) As Much As Text](https://arxiv.org/abs/2310.06816) by Morris and colleagues in 2023, has shown that text can be partially recovered from its embedding. Treat an embedding column with the same sensitivity as the text it came from. In the main-table layouts, the table's existing access controls apply. In the side-table layout, you need matching policies on the embedding table, and you need to keep them matched as policies change. The [agent authorization and fine-grained access patterns](https://iceberglakehouse.com/posts/fine-grained-security-machine-speed-ai-agents/) that apply to the source table apply to its embeddings too.

**Lineage needs the model version.** When a search result surprises someone, the first question is which model produced the vector. In a side table, `model_version` is a column. In the main-table layouts, record the model version in a sibling column or a table property, and update it in the same commit as the embeddings. Iceberg V4's `_last_updated_time` row metadata column, covered in [Iceberg v4's _last_updated_time Column](https://datalakehousehub.com/blog/iceberg-v4-last-updated-time/), gives you a per-row signal for which rows changed after a given time, which helps incremental re-embedding jobs find work.

**Time travel behaves differently in each layout.** In the main-table layouts, querying the table as of last Tuesday returns last Tuesday's text with last Tuesday's embeddings. In the side-table layout, you have to time travel both tables to the same point, and there is no transaction tying them together. For reproducible evaluation of search quality, that difference matters.

**Retention rules apply to old vectors.** If a user asks for their data to be deleted, their embeddings must go too. In the side table, that means deleting from both tables and expiring snapshots on both. In the column-update layout, it means the delete applies to the row and its column files together, and the old base-file copies disappear when snapshots expire.

## What to Do Before V4 Engines Ship

Column files and the vector type passed their votes, but engines have not shipped support. That gap is likely to last a while, and decisions made now affect how easy the switch is later.

1. **Measure your write amplification.** For each table with embeddings, compute embedding bytes as a fraction of total bytes from Iceberg's column size statistics. This tells you which tables gain the most from column updates.
2. **Use stable row identity.** Every layout benefits from a stable key per row. If your tables do not have one, add it now. It makes the side table possible today and makes migration between layouts possible later.
3. **Store the model version.** Add a model version column or property to every embedding layout so you know which vectors came from which model.
4. **Keep vectors in fixed-length form.** Use arrays of one element type with a fixed dimension, so a later move to `vector(E, D)` is a cast rather than a reshaping job. The [vector type article](https://datalakehousehub.com/blog/iceberg-native-vector-type/) covers what the type promises.
5. **Inventory your readers.** List every engine, library, and tool that reads each embedding table. Column updates are only safe when every one of them supports V4 column files.

Teams on side tables today do not need to move. The side table stays a valid design after V4 ships. The move to column updates only makes sense for tables where the join or the policy duplication hurts.

## A Benchmark Protocol You Can Run

Published numbers for this comparison do not exist yet, because V4 column updates are not available in engines. When they are, run your own comparison on your own data instead of relying on someone else's schema. Here is a protocol that produces numbers you can trust.

1. **Pick three real tables.** Choose one narrow table where the embedding is most of the row, one medium table, and one wide table with many attributes plus an embedding.
2. **Fix the model and the vectors.** Generate the new embeddings once and store them in a staging table. That removes model inference time from the measurement so you compare only storage writes.
3. **Run each layout's re-embed.** Measure bytes written to object storage, files created, wall-clock time, and compute time. For the side table, include the time to append the new partition. For in-place rewrite, include the full update. For column updates, include writing column files and the commit.
4. **Measure query cost.** Run the same three queries against each layout: a vector search that returns ten results with titles, an analytical query that filters on source columns and ranks by similarity, and a query that reads only source columns.
5. **Measure maintenance cost.** Run compaction and snapshot expiration after the re-embed and record their cost too. Column updates move some cost from write time to compaction time, and a fair comparison counts both.
6. **Repeat across refresh cadences.** Run the full cycle once for a yearly model change and then nightly for a week on a rolling slice. The best layout for a one-time migration is often not the best one for continuous refresh.

Publish the schema, the engine versions, and the raw measurements together. A result without the schema does not transfer to anyone else's tables.

## A One-Page Checklist

Before you choose a layout for a table, answer these questions and write the answers down next to the table's definition.

- What fraction of the table's bytes is the embedding column today?
- How often does the embedding model change, and how often do source rows change?
- How many embedding models need to be live at the same time?
- Which engines, libraries, and tools read this table, and which of them support Iceberg V4?
- Which access policies apply to the source table, and do they cover the embeddings?
- Where is the model version recorded, and is it updated in the same commit as the vectors?

If you cannot answer the fourth question, you are not ready for column updates on that table, whatever the write savings look like.

## Conclusion

Re-embedding rewrites every row and changes one column, which makes it the worst case for row-oriented writes. Today the choice is between rewriting the main table and keeping a side table. Iceberg V4 adds a third option with column files, and the vector type passed on December 11 gives embeddings a proper container.

Rewrite in place when the embedding dominates the row and models change rarely. Use a side table when you run several models, re-embed often, or need history. Plan column updates for wide tables with one active model, once every reader supports V4. Whatever you pick, store a stable row key and the model version, keep governance on the embeddings as strict as on the source text, and measure your own write amplification before you migrate.

For how column files work inside the format, read [Iceberg V4 Column Files](https://iceberglakehouse.com/posts/iceberg-v4-column-files/). For searching vectors stored in Iceberg, see [Vector Search Over Iceberg Tables](https://iceberglakehouse.com/posts/vector-search-over-iceberg-tables/).

## Keep Going

If this piece was useful, I have written a lot more on designing lakehouses for AI workloads. *Architecting an Apache Iceberg Lakehouse* covers table design, layout, and maintenance decisions like the ones in this article. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
