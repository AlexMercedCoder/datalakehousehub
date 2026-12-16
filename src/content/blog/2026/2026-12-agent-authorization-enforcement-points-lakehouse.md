---
title: "Agent Authorization for the Lakehouse: On-Behalf-Of Roles vs In-Database Purpose Checks vs Catalog Policy"
description: "Agent authorization can sit in a governance layer issuing on-behalf-of roles, in the database via purpose checks, or in the catalog before it vends access."
date: 2026-12-16T09:00:00Z
author: "Alex Merced"
tags:
  - ai-agents
  - authorization
  - governance
  - iceberg-rest-catalog
  - security
  - agentic-analytics
slug: "agent-authorization-enforcement-points-lakehouse"
draft: false
image: "/images/blog.png"
---

Agent authorization can be enforced in three places. A governance layer can issue task-scoped, on-behalf-of roles. The database or query engine can check each operation against the agent's declared purpose. The catalog can evaluate policy before vending table access. Many lakehouses will need more than one, chosen by where agents actually read data.

Two product launches in the second week of December 2026 made this question concrete. On December 8, EDB made its Agent Governance feature generally available, which checks agent operations against a declared purpose inside Postgres, and it previewed Lakekeeper+, an Iceberg REST catalog that evaluates Cedar policy before granting table access. On December 10, Immuta announced Autonomous Authorization, which creates temporary roles for an agent acting on behalf of a specific person. Each one puts the authorization decision in a different layer.

This article compares those layers as a decision. It does not cover how agents get identities in the first place or how tokens are exchanged between services. Those mechanics are in [Securing Agent Identities in the Lakehouse](https://datalakehousehub.com/blog/securing-agent-identities-lakehouse-token-exchange/) and [Agent Name Service for Lakehouse Access](https://datalakehousehub.com/blog/agent-name-service-lakehouse-access/). The products named here are examples of patterns. The patterns are what transfer.

A note on affiliation: I work at Dremio, which builds a lakehouse query engine with an MCP Server for agents and a catalog powered by Apache Polaris. Query engines and catalogs both appear below as enforcement points, and I have tried to describe each layer by what it can and cannot see, not by who sells it.

## Why Agents Change the Authorization Problem

Human users and service accounts have been authorized against lakehouse data for years. Agents break three assumptions that those models rely on.

**An agent acts for someone, and the someone changes.** A service account represents one application with one set of needs. An agent deployed in a company assistant acts for whoever is talking to it right now. Its access should be the intersection of what the agent is allowed to do and what the person is allowed to see. A single static role for the agent either grants too much, because it covers every user's needs, or too little, because it covers none of them.

**An agent's task is narrower than its role.** A person in the claims department has access to all claims. An agent helping that person file one claim needs access to one customer's records for a few minutes. Authorization based on role alone gives the agent everything the role allows for as long as the session lasts.

**An agent's instructions are not a control.** Telling an agent "only read the rows you need" in a prompt does not limit what it reads. Prompt injection, tool misuse, and plain model error all lead agents to request data outside their task. Authorization has to live somewhere the model cannot talk its way past.

All three launches respond to these assumptions. They differ in where they place the check.

## Three Launches, Three Patterns

**Immuta Autonomous Authorization, December 10, 2026.** According to the [announcement](https://www.storagenewsletter.com/2026/12/10/immuta-introduces-autonomous-authorization-to-give-ai-agents-the-right-data-for-the-right-person-at-the-moment-they-need-it/), when an agent works for a person, Immuta "creates a temporary role for that person and that agent, based on the organization's policies." The agent "acts for the person, not as the person." When the agent needs more data mid-task, it requests it, and the organization's rules approve routine requests and route others to a human. Data platforms enforce the decision through their own grants, row filters, and masking. "The role is removed when the task ends." Each role ties one person to one agent for audit. This is the **governance layer** pattern: an external policy system issues scoped, short-lived grants that existing platforms enforce.

**EDB Agent Governance, December 8, 2026.** The [press release](https://enterprisedb.com/press-releases/edb-advances-its-sovereign-intelligence-data-system-launching-agent-governance) says an agent's "identity and declared purpose are bound to its permissions and approved tools," and that Postgres checks each operation "before protected data is returned or changed." The checks "run inside the database, independently of the model's instructions," down to rows and columns, and the audit record of identity, purpose, and decision is written in the same transaction as the action. This is the **in-database** pattern: the system that holds the data makes the decision at the moment of access.

**Lakekeeper+ technology preview, December 8, 2026.** In the same release, EDB and Vakamo previewed Lakekeeper+, the enterprise edition of the open source Lakekeeper Iceberg REST catalog. It "evaluates Cedar policy as code in the catalog before granting access to a table" and keeps a per-decision audit trail. Because it implements the Iceberg REST standard, any compatible engine reads through it. This is the **catalog** pattern: the catalog decides whether to hand out table metadata and storage credentials at all.

## Enforcement Point One: A Governance Layer Issuing On-Behalf-Of Roles

In this pattern, a policy system sits beside the data platforms. When an agent starts a task for a person, the policy system computes what that person and that agent are allowed to do together, creates a short-lived role or grant on the target platforms, and removes it when the task ends.

**What it sees.** The governance layer sees identity, the person, the agent, the requested data, and organization policy. It often sees the task context passed in by the agent framework. It sees access across several platforms at once, which no single database or catalog does.

**What it does not see.** It does not see the actual queries or rows returned, unless the platforms report them back. It relies on each platform to enforce the grant faithfully. Its decision happens when the role is created, not when each query runs, so it cannot react to what a specific query asks for inside the granted scope.

**Strengths.** One policy definition covers warehouses, lakehouse engines, and SaaS data sources. Task-scoped roles that expire limit how long an over-broad grant lasts. Tying each role to one person and one agent produces clean audit. Approval flows for out-of-scope requests give humans a place to step in.

**Weaknesses.** Enforcement is only as good as each platform's grant model. If a platform cannot express a row filter, the governance layer cannot impose one there. Creating and removing roles at task speed puts load on platforms built for slower-moving grants. And there is a gap between the decision and the access: a role created at task start applies to every query in the task.

This pattern fits organizations with many data platforms and a central governance team that already defines policy in one place.

## Enforcement Point Two: Purpose Checks Inside the Database or Engine

In this pattern, the system executing the query makes the decision on every operation. The agent's identity and declared purpose travel with its session, and the database or engine checks each statement against policy before returning or changing data.

For a lakehouse, the "database" is the query engine that reads Iceberg tables, plus any semantic layer above it. The same idea applies: the component that runs the query enforces row filters, column masks, and purpose rules at execution time.

Here is what a minimal purpose check looks like in plain PostgreSQL, using row-level security and a session setting that the agent runtime sets when it opens a connection.

```sql
-- The agent's connection sets its declared purpose at session start.
-- SET app.agent_purpose = 'claims_processing';

ALTER TABLE claims ENABLE ROW LEVEL SECURITY;

CREATE POLICY claims_agent_purpose
  ON claims
  FOR SELECT
  TO claims_agent
  USING (
    current_setting('app.agent_purpose', true) = 'claims_processing'
    AND assigned_adjuster = current_setting('app.on_behalf_of', true)
  );
```

The first statement turns on row-level security for the table, so no rows are visible to restricted roles unless a policy allows them. The policy applies only to `SELECT` by the `claims_agent` role. Its `USING` clause admits a row only when the session's declared purpose is claims processing and the row's adjuster matches the person the agent is acting for. The `true` argument to `current_setting` returns null instead of an error when the setting is missing, so a session that never declared a purpose sees nothing.

This is a sketch of the pattern, not EDB's implementation. Products built on this idea add tool allow lists, signed purpose claims instead of plain session variables, and audit records written in the same transaction. The core is the same: the decision happens next to the data, on every statement.

**What it sees.** The exact query, the rows touched, the columns requested, and the session context. It can make decisions on individual rows and columns at execution time.

**What it does not see.** Anything outside its own data. It also trusts whatever identity and purpose the session carries, so the session setup has to be trustworthy. A plain session variable that the agent sets for itself is not a control. The purpose claim needs to come from a trusted runtime or a signed token.

**Strengths.** The finest-grained decisions available. No gap between decision and access. Audit records tie decisions to the exact operation.

**Weaknesses.** One policy per system. A lakehouse with several engines reading the same Iceberg tables needs the same policy in each engine, and an engine that does not enforce it becomes the way around it. And engines only control queries that go through them. An agent with direct storage credentials bypasses them entirely.

## Enforcement Point Three: Catalog Policy Before Vending Access

In this pattern, the Iceberg REST catalog decides whether an agent can load a table at all, and with which privileges, before handing out metadata and storage credentials. Every engine that reads through the catalog gets the same answer, because every engine has to ask the catalog first.

Catalogs already do some of this. Apache Polaris has role-based access control on catalogs, namespaces, and tables, and it vends storage credentials scoped to a table's location. What the December preview adds is policy as code: rules evaluated by a policy engine, with conditions on attributes such as the agent's purpose or the person it acts for. Here is what such a rule looks like in Cedar, the open source policy language that Lakekeeper+ evaluates. The entity and action names are illustrative, since each catalog defines its own schema.

```cedar
permit (
  principal in AgentGroup::"claims-assistants",
  action == Action::"LoadTable",
  resource in Namespace::"insurance.claims"
)
when {
  context.purpose == "claims_processing" &&
  context.on_behalf_of in Group::"claims-adjusters"
};
```

The `permit` statement allows the action only when every condition holds. The principal has to belong to the claims assistant agent group. The action is loading a table, which in a REST catalog is the step that returns metadata and vended credentials. The resource has to sit under the claims namespace. The `when` clause adds context: the declared purpose has to be claims processing, and the person the agent acts for has to be a claims adjuster. Cedar denies by default, so anything not permitted is refused.

**What it sees.** Who is asking, for which table, with what context, and which engine is making the request. It sees every engine's access to every Iceberg table it manages.

**What it does not see.** Rows and columns. A catalog decides at table granularity, plus whatever the vended credentials allow on storage. Once an engine has the metadata and credentials, the catalog does not see individual queries. Row filters and masks have to be enforced by the engine, or by a catalog feature that pushes them to engines, which is still emerging.

**Strengths.** One decision point for every engine reading Iceberg tables. Storage credentials are scoped by the same decision, so an agent cannot bypass the engine by reading files directly. Policy as code fits the versioned, reviewed governance workflow described in [Governance-as-Code for the Lakehouse](https://iceberglakehouse.com/posts/governance-as-code-lakehouse-rest-catalog/).

**Weaknesses.** Table-level granularity. And vended credentials outlive the decision, typically for the length of the credential's lifetime, so revoking a decision does not instantly stop reads already in progress.

## A Decision Matrix

| Factor | Governance layer with on-behalf-of roles | In-database or in-engine purpose checks | Catalog policy before vending |
| --- | --- | --- | --- |
| Granularity | As fine as each platform's grants | Rows, columns, statements | Tables and storage prefixes |
| Covers several platforms | Yes | No, one system each | Every engine on that catalog |
| Decision timing | Task start, plus approvals | Every statement | Every table load |
| Blocks direct storage reads | Only if platforms scope credentials | No | Yes, through scoped credentials |
| Sees the person and the agent | Yes | If the session carries both | If the request carries both |
| Audit fidelity | Per role, per task | Per statement | Per table load |
| Main gap | Decision is coarse in time | Policy duplicated per engine | Coarse in data granularity |

Three rules come out of the matrix.

**If agents read Iceberg tables through more than one engine, start at the catalog.** It is the only point every engine passes through, and it controls storage credentials. Without it, the least strict engine sets your effective policy.

**If agents need row and column limits, add engine enforcement.** The catalog cannot filter rows. The engine running the query, or a semantic layer that every agent query goes through, has to apply row filters and masks.

**If agents span warehouses, lakehouses, and SaaS data, add a governance layer.** It is the only point that holds one policy across platforms and ties each grant to a person and a task.

## One Request Through Three Layers

Here is how a single agent request moves through all three layers when they are combined. The scenario: a claims adjuster asks an assistant to summarize open claims for one customer.

1. **The task starts.** The agent runtime authenticates the adjuster and the agent, creates a task ID, and asks the governance layer for a grant. Policy says claims assistants acting for claims adjusters can read the claims namespace for customers assigned to that adjuster. The governance layer creates a temporary role tied to this adjuster, this agent, and this task, set to expire when the task ends or after a fixed limit.
2. **The agent asks the engine for data.** The runtime exchanges the user's token for a scoped token that carries the agent identity, the adjuster's identity, the declared purpose, and the task ID. The agent sends a query through the engine, or through an MCP tool that runs the query on the agent's behalf.
3. **The engine asks the catalog for the table.** Before planning the query, the engine loads the claims table from the Iceberg REST catalog, passing the scoped token. The catalog evaluates its policy: is this principal in the claims assistant group, is the purpose claims processing, is the person a claims adjuster? It permits the load, returns metadata, and vends storage credentials scoped to the claims table's location for a short lifetime.
4. **The engine runs the query with row policy.** The engine applies its row filter, which admits only claims assigned to the adjuster, and masks columns such as the claimant's government ID. It returns the rows for the one customer.
5. **The task ends.** The governance layer removes the temporary role. The vended credentials expire on their own schedule. All three layers have logged their decision with the same task ID.

If any layer says no, the request stops there. If the agent tries to load a table in another namespace, the catalog refuses. If it asks for another adjuster's customers, the engine's row filter returns nothing. If the task ends and the agent tries again, the governance layer has already removed the role.

## Where MCP Servers Fit

Many agents reach lakehouse data through Model Context Protocol (MCP) servers rather than direct SQL connections. MCP is the open protocol for connecting AI applications to tools and data, and its specification includes an authorization model based on OAuth 2.1.

An MCP server sits between the agent and the engine. That position makes it tempting to treat the MCP server as a fourth enforcement point, with its own allow lists and policies. It works better as a carrier of identity than as a separate policy store.

The common mistake is an MCP server that authenticates the agent and then queries data with a single service credential of its own. Every downstream layer then sees the MCP server, not the person or the agent, and all the on-behalf-of context is lost. The catalog authorizes the server's service account. The engine applies the server's row policy. The governance layer sees nothing at all.

The better design has the MCP server exchange the incoming token for a downstream token that keeps the person, the agent, the purpose, and the task ID, then pass that token to the engine and catalog. The server can still limit which tools an agent can call, which is a useful control on its own. But data authorization stays in the layers that own it.

The stateless MCP specification released as 2026-07-28 makes this easier, since each request carries its own context instead of relying on a long-lived session. For how that revision affects data platforms, see [MCP 2026-07-28 Spec: Stateless MCP for Data Platforms](https://iceberglakehouse.com/posts/mcp-2026-07-28-stateless-spec-data-platforms/).

## Combining Layers Without Double-Granting

Most production setups will use two or all three layers. The risk in combining them is not too little control. It is inconsistent control, where each layer believes another one is enforcing a rule.

**Pick a source of truth for each rule.** Write down which layer owns each policy. "Agents load tables only in their assigned namespaces" belongs to the catalog. "Agents see only rows for the customer in the current task" belongs to the engine. "This person and this agent work together on this task until it ends" belongs to the governance layer. When two layers enforce the same rule, they will drift.

**Pass the same context through every layer.** The person the agent acts for, the declared purpose, and the task ID need to reach the catalog, the engine, and the governance layer in the same form. Token exchange, covered in the [agent identity article](https://datalakehousehub.com/blog/securing-agent-identities-lakehouse-token-exchange/), is the usual way to carry this context in signed form. If one layer gets the context and another does not, the second layer falls back to the agent's base role, which is usually broader.

**Deny by default at every layer.** Each layer should refuse access it has no rule for. A governance layer that grants a role, a catalog that permits a table load, and an engine that applies a row filter then combine as an intersection: the agent gets only what all three allow.

**Keep credential lifetimes shorter than task lifetimes.** If the catalog vends storage credentials for an hour and the task lasts five minutes, the credentials outlive the task by 55 minutes. Shorter credential lifetimes, and refresh tied to the task, close that gap.

**Audit across layers with one correlation ID.** A task ID that appears in the governance layer's grant record, the catalog's load decision, and the engine's query log lets you reconstruct what an agent did end to end. Without it, each layer's audit is a separate puzzle.

## Failure Modes

These are the ways layered agent authorization breaks in practice.

- **Credentials vended before policy runs.** A catalog that returns storage credentials for a table and then defers row policy to an engine leaves the agent holding credentials it can use outside the engine. Scope vended credentials as tightly as the catalog's decision, and do not give agents runtimes that can read storage directly.
- **Stale approvals.** An approval granted for one task stays attached to a role that outlives the task. The fix is expiry tied to the task, which is the core idea behind task-scoped roles.
- **Self-declared purpose.** A purpose check that trusts a value the agent sets for itself is decoration. The purpose must come from the orchestration runtime or a signed claim the model cannot change.
- **Untraceable delegation.** An agent that calls another agent, which calls a tool, loses the chain of who it is acting for. Every hop needs to carry the original person and task, or downstream layers authorize the intermediate agent instead.
- **One engine without the policy.** A new engine added for one team reads the same Iceberg tables without the row filters other engines apply. The catalog check stops this only if the catalog refuses engines that do not enforce required policies, or if the policy lives at the catalog in the first place.
- **Policy drift between layers.** The governance layer allows a dataset that the catalog has since restricted, or the reverse. Regular reconciliation between layers, run as a test, catches drift.

The [multi-tenant data agents](https://datalakehousehub.com/blog/multi-tenant-data-agents-lakehouse/) article covers how these failures play out when one agent serves many customers.

## An Adoption Checklist

Before agents get production access to lakehouse data, answer each of these.

1. Which layer is the source of truth for table-level access, row-level access, and task-level grants?
2. Does every Iceberg engine that agents use read through one catalog, and does that catalog decide on every table load?
3. Are vended storage credentials scoped to the table and shorter-lived than a typical task?
4. Does the person the agent acts for reach every layer in a signed form?
5. Is the declared purpose set by a trusted runtime rather than by the agent?
6. Does every layer deny by default?
7. Is there one correlation ID across governance, catalog, and engine logs?
8. Is there a test that checks policies across layers for drift, run on a schedule?
9. Do MCP servers pass the person, agent, purpose, and task ID downstream instead of querying with their own service credential?
10. When a task ends, how long until every grant, token, and vended credential tied to it stops working, and is that number written down?

The last question is the one teams skip most often. The answer is the longest lifetime among the governance role, the downstream token, and the vended storage credentials. If that answer is an hour and tasks take two minutes, shorten the longest one first.

## Conclusion

The December launches show three answers to where agent authorization belongs. A governance layer issues on-behalf-of roles scoped to a person, an agent, and a task. The database or engine checks each statement against a declared purpose next to the data. The catalog evaluates policy before it vends metadata and storage credentials to any engine.

Each layer sees something the others do not. The catalog is the one point every Iceberg engine passes through and the one that controls storage access. The engine is the only one that can filter rows and columns. The governance layer is the only one that spans platforms and ties grants to tasks. Pick the layers that match where your agents read data, assign each rule to one layer, carry the same signed context through all of them, and deny by default everywhere. For the identity mechanics underneath, see [Securing Agent Identities in the Lakehouse](https://datalakehousehub.com/blog/securing-agent-identities-lakehouse-token-exchange/), and for dynamic access control patterns, see [Enforcing Fine-Grained Security at Machine Speed](https://iceberglakehouse.com/posts/fine-grained-security-machine-speed-ai-agents/).

## Keep Going

If this piece was useful, I have written a lot more on governing lakehouse data for AI agents. *Apache Polaris: The Definitive Guide* covers catalog-level access control, credential vending, and how a REST catalog fits into a governance design. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
