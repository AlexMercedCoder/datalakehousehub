---
title: "Where Should Agents Rehearse Changes? Database Branches vs Iceberg Table Branches for Agent Sandboxes"
description: "Database branches, Iceberg table branches or catalog branches: which sandbox an AI agent needs for schema changes, row fixes and multi-table rewrites."
date: 2026-12-07T09:00:00Z
author: "Alex Merced"
tags:
  - AI Agents
  - Apache Iceberg
  - Branching
slug: "agent-sandboxes-database-branches-vs-iceberg-branches"
draft: false
image: "/images/blog.png"
---

AI agents that change schemas or pipelines need a place to rehearse. Aurora PostgreSQL database branching, previewed December 2, 2026, isolates an operational database. Iceberg table branches and catalog-level branches isolate lakehouse tables. The right sandbox depends on where the change lands, how many tables it spans, and who cleans up afterward.

Coding agents changed how fast application code moves. An agent opens a branch in Git, edits files, runs tests and opens a pull request, often several times in an hour. The data underneath did not keep up. A schema migration still needs a database to test against. A pipeline change still needs tables to write into. And the only realistic data usually sits in production.

So teams face a choice every time an agent touches data. Let it test against production and hope. Let it test against a stale copy and miss the problems that only real data reveals. Or give it an isolated copy of real data that it can change freely and throw away.

That third option is what branching provides. At re:Invent on December 2, 2026, AWS previewed database branching for Aurora PostgreSQL, describing it as a way for developers and agents to get isolated, writable copies of production in about a minute. Lakehouse teams already have branches of their own: Iceberg table branches and catalog-level branches.

This article compares the three isolation layers for agent sandboxes and gives a decision table for picking one. The mechanics of Iceberg branches for human developers, including personal and pull-request sandboxes, are covered on IcebergLakehouse.com in [Per-Developer Sandboxes on Apache Iceberg Branches](https://iceberglakehouse.com/posts/iceberg-branch-dev-sandboxes/). This article stays on the decision of which layer an agent should get, and links there for how branches work.

## What an Agent Sandbox Must Guarantee

Start with requirements, because they decide everything else. An agent sandbox needs five properties.

**Isolation.** Nothing the agent does in the sandbox reaches production or other users. That covers writes, schema changes and side effects such as triggers or downstream jobs.

**Realism.** The sandbox reflects production data closely enough that tests mean something. A schema migration that works on ten rows and fails on ten million is the classic case.

**Speed and cost.** Agents iterate quickly. A sandbox that takes an hour to create or costs a full copy of production per attempt does not fit how agents work.

**Bounded lifetime.** Sandboxes must disappear when the agent is done, or soon after. Agents create far more sandboxes than humans do, and they never remember to clean up.

**Controlled promotion.** When an agent's change is good, there must be a reviewed way to move it to production. When it is bad, there must be a way to discard it without leftovers.

Every layer below meets these properties differently. None meets all of them for every kind of change.

## Three Isolation Layers

### 1. Operational database branches

A database branch is a writable copy of a database, created without physically copying the data. Aurora PostgreSQL's preview, as described by AWS and covered by SiliconANGLE and attendees of the keynote, works this way:

- Branches use copy-on-write. A branch shares the parent's storage and stores only the changes made on the branch. AWS says branches are ready in about a minute.
- Each branch has its own serverless compute and connection endpoint, so several agents and developers can test at once without affecting production.
- Compute scales to zero when a branch is idle. Branches are deleted automatically when their time-to-live expires.
- Branches inherit the parent cluster's encryption, IAM controls, database users and roles, and dynamic data masking policies. AWS says they are patched when the production instance is updated.
- AWS supports up to 50 branches per cluster by default, and the limit can be raised.
- Agents can create and manage branches through the AWS Model Context Protocol (MCP) server and AWS's Kiro development environment.
- There is no separate fee for branching. You pay Aurora Serverless rates for the compute a branch uses and for storage of changed data.
- The preview requires Aurora PostgreSQL 17 or later and runs in US East (Ohio), Europe (Frankfurt) and Asia Pacific (Mumbai).

Branching for PostgreSQL is available from other providers too. The AWS preview's distinguishing points are the automatic lifecycle, the inherited security controls and its integration with Aurora's infrastructure.

**Best for:** application schema migrations, changes to stored procedures and constraints, and any test that needs the operational database's exact behavior.

### 2. Iceberg table branches

An Iceberg branch is a named reference to a snapshot in a table's metadata, alongside `main`. Writes to a branch create new snapshots that only that branch points to. Data files are shared until a write changes them, so a branch costs almost nothing to create. Branches can carry their own retention settings.

Spark SQL creates, writes and reads branches directly:

```sql
-- Create a branch for an agent run, kept for 3 days at most
ALTER TABLE lake.sales.orders
  CREATE BRANCH agent_run_4821 RETAIN 3 DAYS;

-- The agent writes to the branch, never to main
INSERT INTO lake.sales.orders.branch_agent_run_4821
SELECT * FROM staging.new_orders;

-- Validation reads the branch
SELECT status, COUNT(*) AS n
FROM lake.sales.orders.branch_agent_run_4821
GROUP BY status;

-- Promote by fast-forwarding main to the branch, if main has not moved
CALL lake.system.fast_forward('sales.orders', 'main', 'agent_run_4821');

-- Or discard it
ALTER TABLE lake.sales.orders DROP BRANCH agent_run_4821;
```

Each statement does one job. `CREATE BRANCH ... RETAIN 3 DAYS` makes the branch and sets how long its snapshots are kept. The `branch_` prefix in the table identifier sends the write to the branch instead of `main`. Reads through the same identifier see the branch's state. `fast_forward` moves `main` to the branch's snapshot, which only works if `main` has not changed since the branch was created. `DROP BRANCH` removes the reference, and snapshot expiration later removes data files nothing else uses. The full set of branch and tag operations is in the [Iceberg Branching and Tagging knowledge base entry](https://iceberglakehouse.com/iceberg/iceberg-branching-tagging/).

**Best for:** changes to one table at a time, such as testing a transformation's output, a backfill or a data fix, where the agent works through an engine that supports branch writes.

### 3. Catalog-level branches

Some catalogs branch the whole catalog, or a group of tables, at once. Project Nessie, an open source transactional catalog, offers Git-like branches across many tables, with commits that change several tables atomically and merges back to `main`. Object-storage versioning layers like lakeFS branch at the level of a whole repository of files. Either way, the branch covers many tables, and a merge promotes all their changes together.

**Best for:** changes that span several tables and must land together, such as a pipeline that rewrites a fact table and two dimensions, or a model change that touches many tables at once. For how catalog-level branches work, see the [Nessie Git-like branching knowledge base entry](https://iceberglakehouse.com/iceberg/nessie-git-like-branching/).

## The Decision Table

Here is how the three layers compare on the properties that matter for agents.

| Property | Database branch (Aurora preview) | Iceberg table branch | Catalog-level branch |
|---|---|---|---|
| What it isolates | One operational database | One table | Many tables in a catalog or repository |
| Creation speed | About a minute, per AWS | Metadata-only, near instant | Metadata-only, near instant |
| Storage cost | Changed data only | New data files only | New data files only |
| Compute | Own serverless endpoint per branch | Whatever engine the agent uses | Whatever engine the agent uses |
| Multi-table atomic promotion | Not applicable, one database | No, per table | Yes |
| Lifetime control | Time-to-live, auto-delete | Branch retention plus snapshot expiration | Depends on catalog, usually manual |
| Inherited security | Encryption, IAM, roles, masking | Table permissions in the catalog | Catalog permissions |
| Agent tooling | AWS MCP server, Kiro | SQL through any branch-aware engine | Catalog API or SQL extensions |
| Promotion path | Re-run the tested migration on production | Fast-forward or cherry-pick | Merge |
| Limits worth knowing | 50 branches per cluster by default, PG 17+, three preview Regions | Engine must support branch writes | Catalog must support branches |

The table points to a simple rule. **Put the sandbox where the change lands.** Application schema changes go in a database branch. Single-table data changes go in an Iceberg branch. Multi-table data changes that must be consistent go in a catalog-level branch.

## Matching Change Types to Layers

Here is the rule applied to the changes agents most often make.

**An agent writes a migration for the orders service.** It adds a column, backfills it and adds an index. This is an operational database change. Give the agent a database branch, let it run the migration, run the application's tests against the branch endpoint, then discard the branch. The migration script, not the branch, goes to production through normal review.

**An agent fixes a bad batch of rows in a lakehouse table.** This is a single-table data change. Create an Iceberg branch, let the agent write the fix there, run validation queries against the branch, and fast-forward `main` if checks pass.

**An agent changes a dbt-style transformation that rewrites three related tables.** This is a multi-table change. A per-table branch leaves a window where one table is promoted and the others are not, and downstream readers see an inconsistent state. Use a catalog-level branch so all three promote together, or run the transformation into branches on each table and promote them in a controlled order while readers are paused.

**An agent tests how a schema change in the source database affects the lakehouse.** This spans both layers. Branch the database to test the source change. Separately, branch the affected Iceberg tables and run the ingestion logic against the branch to see what lands. The two branches are independent, so treat them as one experiment with two sandboxes and clean up both.

**An agent explores data to answer a question.** No sandbox needed. Read-only access to governed data, through a semantic layer or a governed engine, is the right tool. Sandboxes are for changes.

## Agent-Specific Controls

Branching solves isolation. Agents need more than isolation. Here are the controls that matter for every layer.

**Identity.** The agent creates and writes to sandboxes under its own identity, acting for a named user. It should not hold production write access at all. For Iceberg, that means the agent's catalog role can create branches and write to branches but cannot write to `main`. Iceberg catalogs differ in how finely they can express that, so check yours. For databases, branch endpoints get credentials scoped to the branch.

**Lifetime limits.** Every sandbox gets an expiry when it is created, not when someone remembers. Aurora's time-to-live does this by default. For Iceberg branches, set `RETAIN` on creation and run a scheduled job that drops branches past their age. Agents create sandboxes at a rate humans never did, and a sandbox without an expiry is a leak.

**Count limits.** Cap how many sandboxes one agent or one user can hold at once. Aurora's default of 50 branches per cluster is effectively a shared cap across every developer and agent on that cluster. Plan who gets how many.

**Promotion gates.** Agents propose. Something else approves. For database changes, the promoted artifact is the migration script, reviewed like any code. For data changes, the promotion step, fast-forward or merge, should run only after automated checks pass, and for sensitive tables, after a human approves.

**Masking.** Realistic data includes sensitive data. Aurora branches inherit dynamic data masking policies from the parent, which helps. For lakehouse branches, the agent reads through the same governed path as everything else, so column masks and row filters apply to branch reads too. A sandbox that strips governance because "it is just a test" becomes the easiest path to sensitive data in your estate.

**Cost visibility.** Each sandbox consumes compute and storage. Tag sandboxes with the agent, the user and the task, and report spend by tag. For a framework for governing what agents spend, see [Governing What Agents Cost](https://iceberglakehouse.com/posts/agent-cost-governance/).

For agent guardrails more generally, including why enforcement belongs in the data layer rather than the prompt, see [Guardrails for AI on Company Data](https://iceberglakehouse.com/posts/guardrails-ai-company-data/). For controlling which tools agents can reach in the first place, see [The Agent Gateway Control Matrix](https://datalakehousehub.com/blog/agent-gateway-control-matrix/).

## Wiring Sandboxes Into an Agent's Tools

Agents use sandboxes through tools, so the tool design matters as much as the branching technology.

The safest pattern gives the agent three tools per layer, each with narrow permissions:

1. **Create sandbox.** Takes a task ID and returns a sandbox handle: a branch endpoint for a database, a branch name for a table. The tool sets the expiry and tags. The agent cannot choose an expiry longer than policy allows.
2. **Work in sandbox.** Accepts SQL or a migration script, and only ever targets the handle it was given. For Iceberg, the tool rewrites table identifiers to the branch form, so the agent cannot write to `main` by forgetting the prefix.
3. **Request promotion.** Submits the change for checks and approval. It does not promote anything itself.

Drop is automatic through expiry, and also available as a tool so agents can clean up early.

AWS's preview exposes database branching through its MCP server, which gives agents the create and manage operations as tools. That is useful, and it is exactly where the narrow-permission rule matters. An MCP server that exposes branch creation should not, through the same credentials, expose production writes. For lakehouse branches, the same pattern works through any MCP server or tool layer that runs SQL against a branch-aware engine. Wrap the SQL tool so it enforces the branch target rather than trusting the agent to include it.

## Checking a Data Change Before Promotion

A branch only makes promotion safe if something checks the branch before it moves. For Iceberg branches, the checks are ordinary SQL that compares the branch with `main`. Here are three that catch most bad agent changes, in Spark SQL:

```sql
-- 1. Row count drift between main and the branch
SELECT
  (SELECT COUNT(*) FROM lake.sales.orders)                        AS main_rows,
  (SELECT COUNT(*) FROM lake.sales.orders.branch_agent_run_4821)  AS branch_rows;

-- 2. Rows the branch removed that main still has
SELECT COUNT(*) AS removed_rows
FROM (
  SELECT order_id FROM lake.sales.orders
  EXCEPT
  SELECT order_id FROM lake.sales.orders.branch_agent_run_4821
) AS removed;

-- 3. Invariants the table must always satisfy
SELECT COUNT(*) AS violations
FROM lake.sales.orders.branch_agent_run_4821
WHERE amount < 0 OR status IS NULL;
```

The first query gives a quick sense of scale. A fix that was meant to touch 200 rows and changed the total by 2 million needs a person to look. The second finds deletions, which are the hardest agent mistakes to notice and the most expensive to undo after promotion. The third encodes rules the business already knows, such as no negative amounts and no missing statuses, and runs them against the branch only.

Wire these into the "request promotion" tool. Each check returns a number. The tool compares the numbers against thresholds set for the task and either moves to approval or rejects the promotion with the evidence attached. The agent sees the result and can fix its branch and try again, without ever touching `main`.

For a deeper treatment of what to assert on lakehouse pipelines, see [What to Assert When You Test an Iceberg Pipeline](https://iceberglakehouse.com/posts/iceberg-pipeline-assertions/).

## Cleaning Up Iceberg Branches on a Schedule

Retention settings tell Iceberg how long to keep snapshots on a branch. They do not drop the branch itself. A scheduled cleanup job closes that gap, and the `refs` and `snapshots` metadata tables give it what it needs:

```sql
-- Branches whose latest snapshot is more than 3 days old
SELECT r.name,
       s.committed_at
FROM lake.sales.orders.refs AS r
JOIN lake.sales.orders.snapshots AS s
  ON r.snapshot_id = s.snapshot_id
WHERE r.type = 'BRANCH'
  AND r.name LIKE 'agent_run_%'
  AND s.committed_at < current_timestamp() - INTERVAL 3 DAYS;
```

The `refs` table lists every branch and tag with the snapshot it points to. Joining to `snapshots` gives the time of the branch's latest commit. The name filter keeps the job away from branches people created by hand, which is why the naming convention for agent branches matters. For each row, the job runs `DROP BRANCH`, then the table's regular snapshot expiration removes data files that no branch or tag still needs.

Run the job across every table agents can write to, and report how many branches it dropped. A rising count means agents are creating more sandboxes than they finish, which is worth knowing before storage tells you.

## Failure Modes

These are the ways agent sandboxes go wrong in practice.

**Orphaned branches.** Agents create branches and never drop them. Iceberg snapshots referenced by old branches block snapshot expiration, so storage grows and table metadata gets larger. Database branches hold compute and changed-data storage. Expiry on creation and scheduled cleanup are the only reliable fixes.

**Promoting stale state.** An agent's branch was created from `main` an hour ago. Since then, production moved. A fast-forward fails, which is correct. A forced overwrite, or a merge that ignores conflicts, replaces newer production data with the branch's older state. Never give agents a promotion path that bypasses conflict checks.

**Partial multi-table promotion.** An agent promotes three per-table branches one at a time, and the second promotion fails. Production now holds one new table and two old ones. Use catalog-level branches for multi-table changes, or design an explicit rollback for each step.

**Testing on unrealistic data.** A sandbox created from a small sample passes tests that fail on production volume or production edge cases. Copy-on-write branches exist so you can test on real data without copying it. Use them.

**Governance gaps in sandboxes.** A sandbox created with broader permissions than production, to make testing easier, exposes data the agent should not see. Sandboxes inherit production's governance or stricter, never looser.

**Branch limits hit at the wrong time.** With a per-cluster branch cap shared across all users, a burst of agent tasks fills the quota, and a human engineer cannot create a branch during an incident. Reserve capacity for people.

**Side effects outside the branch.** A database branch isolates data, but a migration that calls an external service, sends events or writes to another system does real work outside the sandbox. Review migrations and pipeline code for side effects before agents run them anywhere.

## Sizing the Sandbox Program

Before rolling sandboxes out to every agent, estimate what they will cost and where the limits sit. None of this needs exact numbers up front. It needs the right questions.

**How many concurrent tasks?** Count how many agent tasks touch data at the same time on a busy day. Each needs at least one sandbox. For database branches, compare that number with the per-cluster branch limit, remembering that people share the same cap.

**How much changes per task?** Copy-on-write sandboxes cost storage in proportion to what changes, not to the size of production. A schema migration that rewrites a large table writes a lot of new data on the branch. A fix to a few hundred rows writes very little. Group tasks by how much data they rewrite.

**How long does each sandbox live?** Storage cost is change size times lifetime. Cutting default lifetimes from days to hours is usually the cheapest saving available.

**What compute runs against each one?** Database branches carry their own serverless compute, which scales to zero when idle. Lakehouse branches use whatever engine the agent queries through. In both cases, idle sandboxes should cost close to nothing, and active ones cost what their queries cost.

Start with a small pilot: one agent, one team, one week. Measure sandbox counts, lifetimes and spend by tag. Then set limits from what you saw, not from guesses.

## A Reference Setup

Here is a setup that covers most organizations running agents against both operational and lakehouse data.

1. **Operational changes:** database branches for every agent task that touches an application schema, with a time-to-live of hours, not days. Agents get branch-scoped credentials only.
2. **Single-table data changes:** Iceberg branches created through a wrapped SQL tool that enforces the branch target and sets `RETAIN`. A nightly job drops branches older than their limit.
3. **Multi-table data changes:** a catalog that supports multi-table branches, or a promotion procedure that pauses readers, promotes in order and rolls back on failure.
4. **Promotion:** automated data quality checks on every branch, plus human approval for tables marked sensitive. Database changes promote as reviewed migration scripts, not as branches.
5. **Governance:** sandboxes read and write through the same catalog and policy path as production. Masking and row filters apply everywhere.
6. **Reporting:** sandbox counts, ages and spend per agent and per user, reviewed weekly.

That setup keeps agents fast where they need to be fast and keeps production changes reviewed where they need to be reviewed.

## Where This Is Heading

Branching is becoming a standard capability at every layer of the stack. Operational databases are adding copy-on-write branches with lifecycles designed for agents, as the Aurora preview shows. Iceberg has had table branches in the spec for years, and engines keep adding support for writing to them. Catalogs with multi-table branches give lakehouses the closest equivalent to a Git branch for data.

The missing piece is coordination across layers. A change that spans the operational database and the lakehouse needs two sandboxes today, created and cleaned up separately, with no shared identity or promotion step. Expect tooling to close that gap, likely through agent platforms that manage sandboxes across systems as one experiment. Until then, the discipline is yours: one task ID, every sandbox tagged with it, one cleanup job that finds them all.

## Conclusion

Agents need isolated, realistic, cheap and short-lived places to test changes, with a controlled path to production. Three layers provide that today. Database branches, like the Aurora PostgreSQL preview, isolate an operational database with copy-on-write storage, per-branch serverless compute, inherited security controls and automatic expiry. Iceberg table branches isolate one table with metadata-only branching and fast-forward promotion. Catalog-level branches isolate many tables and promote them together.

Put the sandbox where the change lands. Use database branches for application schema changes, Iceberg branches for single-table data changes, and catalog-level branches for multi-table changes that must be consistent. Around every sandbox, enforce the same controls: agent identities without production write access, expiry on creation, count limits, promotion gates, inherited governance and cost tagging. Branches make it safe for agents to try things. The controls make sure the things they try stay inside the sandbox.

## Keep Going

If this piece was useful, I have written a lot more on lakehouse architecture and AI agents working with data. *Architecting an Apache Iceberg Lakehouse* covers Iceberg branching, catalogs and the governance layers that keep agent access safe. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [SiliconANGLE: AWS adapts its Aurora database to the demands of AI agents](https://siliconangle.com/2026/12/02/aws-adds-four-features-that-adapt-the-aurora-database-to-the-demands-of-ai-agents/), December 2, 2026
- [InfoQ: AWS re:Invent 2026 highlights](https://infoq.com/news/2026/12/aws-reinvent-2026-highlights/), December 6, 2026
- [re:Invent 2026 Data & AI Keynote, live notes](https://schristoph.online/blog/reinvent-2026-data-ai-keynote-live/)
- [Apache Iceberg Spark DDL: branches and tags](https://iceberg.apache.org/docs/latest/spark-ddl/#branching-and-tagging-ddl)
- [Apache Iceberg Spark procedures: fast_forward](https://iceberg.apache.org/docs/latest/spark-procedures/#fast_forward)
