---
title: "Open Context Layers for Data Agents Compared: Unity Ontology OSS, Apache Ossie and RDF/OWL"
description: "Unity Ontology OSS, Apache Ossie and RDF/OWL compared: what each models, how agents reach it, how portable it is, and how to test each on your questions."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - ai-agents
  - semantic-layer
  - apache-ossie
  - ontology
  - comparison
slug: "open-context-layers-data-agents-compared"
draft: false
image: "/images/blog.png"
---

An open context layer gives data agents governed business meaning, not just table schemas. Three open options now exist: the initial open-source Unity Ontology in Unity Catalog OSS, released December 16, 2026, then Apache Ossie's semantic model spec, and RDF/OWL ontologies. They differ in what they model, how agents reach them, and how portable their content is.

Start with a failure every team building data agents has seen. An agent gets a question: "What was net revenue for enterprise customers last quarter?" It can see the tables. It can read column names like `amt`, `cust_tier`, and `rev_type`. It writes SQL that runs. The number is wrong, because "net revenue" at this company means gross bookings minus refunds minus channel fees, "enterprise" means a tier code plus a contract flag, and "last quarter" means the fiscal quarter, which starts in February.

None of that lives in the schema. It lives in people's heads, in a wiki, in a BI tool's model, and in a few SQL files someone wrote three years ago. A context layer is the attempt to put that knowledge somewhere an agent can read it, under the same governance as the data.

Until recently, the serious options for that layer were proprietary. This week that changed in a concrete way. On December 16, 2026, Databricks released an initial open-source implementation of Unity Ontology on a branch of Unity Catalog OSS. Apache Ossie has been building an open semantic model spec in public all year. RDF and OWL, the W3C ontology standards, have existed for two decades. This article compares the three on the questions that decide whether an agent gets the right answer.

A disclosure: I work at Dremio, which ships an AI Semantic Layer that competes in this space and participates in the Apache Ossie community. This article compares open options. It does not evaluate commercial products.

## Context Layer, Semantic Model, and Ontology Are Different Things

These three terms get used interchangeably. They describe different layers of meaning, and the difference matters for choosing a tool.

A **semantic model** describes how to compute business quantities from data. It names datasets, dimensions, measures, and metrics, and it defines the joins between datasets. "Net revenue is `SUM(gross) - SUM(refunds) - SUM(fees)` over the `orders` dataset, joined to `customers` on `customer_id`." A semantic model answers "how do I calculate this number?"

An **ontology** describes what things are and how they relate. It names concepts (Customer, Contract, Enterprise Customer), their properties, and their relationships ("an Enterprise Customer is a Customer with an active Contract whose tier is Enterprise"). An ontology answers "what does this term mean, and what is it connected to?"

A **context layer** is the umbrella term for everything an agent needs beyond raw schemas. That includes the semantic model, the ontology, plus documentation, example questions with verified answers, data quality signals, lineage, and usage notes. A context layer answers "what should an agent know before it writes this query?"

Most real deployments need pieces of all three. The options in this article put their weight in different places. Ossie leans toward the semantic model. RDF and OWL lean toward the ontology. Unity Ontology positions itself as a broader context layer with an ontology at its center. For the broader architecture of context layers, see [Lakehouse Context Layers with Atlan and Iceberg v3](https://datalakehousehub.com/blog/atlan-snowflake-iceberg-v3-context-layer/), and for the term itself, the [Ontology glossary entry](https://datalakehousehub.com/knowledgebase/ontology/).

## Why Agents Need More Than Schemas

Large language models are good at writing SQL against a schema they can see. They are poor at guessing business rules that no column name reveals. Three gaps show up again and again.

**Definitions.** Every company has metrics with local definitions. Revenue, active user, churn, and margin all have competing formulas. An agent that picks the textbook formula gets a plausible wrong answer.

**Relationships.** Schemas expose foreign keys when they exist, and many lakehouse tables have none. An agent left to guess joins picks a join that runs but double-counts or drops rows.

**Scope and policy.** Some data should not answer some questions. A context layer that records which datasets are certified for finance reporting, or which columns are sensitive, lets an agent route questions to the right sources.

Each option in this article closes these gaps differently. The test of a context layer is whether an agent that reads it writes better queries than an agent that reads only the schema, under the same access controls.

## Unity Ontology OSS as Released

Databricks published the initial open-source implementation of Unity Ontology on December 16, 2026, as a branch of Unity Catalog OSS. Unity Catalog OSS is the open-source catalog project Databricks released in 2024 and contributed to the LF AI & Data Foundation. The release notes on December 17 also renamed the product feature previously called Genie Ontology to Unity Ontology and described exposing it to agents through the Model Context Protocol (MCP).

Based on the announcement, the open-source release includes these pieces.

**Domains, Pages, and Snippets.** These are the content units of the ontology. A domain groups related concepts, such as Sales or Supply Chain. Pages hold descriptions of concepts and how they map to data. Snippets hold smaller reusable pieces of knowledge, such as a definition or a query fragment.

**A bulk ingestion API.** Teams can load existing knowledge in bulk rather than authoring every page by hand. That matters because most organizations already have definitions scattered across wikis and BI tools.

**MCP tools.** Agents reach the ontology through MCP, the open protocol for connecting AI applications to tools and data. An MCP-capable agent can search and read ontology content as part of answering a question.

**Permissions inherited from source assets.** Ontology content that references a table or view follows that asset's permissions. An agent that cannot read a table cannot use ontology content that exposes it.

**RDF and OWL import and export.** The release uses the W3C ontology standards as its interchange path, so content can move in and out in standard formats.

**Ossie import and export, listed as coming soon.** The announcement lists Apache Ossie support as planned, not shipped.

The strengths are clear from the design. Permission inheritance ties context to the same governance as the data, which addresses one of the hardest problems in this space. MCP access means any MCP-capable agent can use it, not only one vendor's assistant. RDF and OWL interchange avoids inventing yet another export format.

The constraints are also clear. This is an initial implementation on a branch, not a tagged Unity Catalog OSS release. Its API surface will change. Its permission inheritance depends on Unity Catalog OSS as the catalog, so teams on other catalogs get the content model without the governance story. The announcement includes an accuracy figure from Databricks' own evaluation. Treat any number like that as a vendor benchmark until someone reproduces it on independent data.

## Apache Ossie: The Semantic Model as an Open Spec

Apache Ossie takes a different starting point. It is an open specification for semantic models, developed in public at the Apache Software Foundation. Its goal is a vendor-neutral way to define datasets, dimensions, measures, metrics, and relationships, so that a model written once can be read by many engines, BI tools, and agents.

Several design choices define Ossie's place in this comparison.

**It models computation, not just meaning.** An Ossie metric says how to compute a number. That is the piece agents most often get wrong when they work from schemas alone. A metric definition with explicit aggregation, filters, and grain removes the guesswork for those questions.

**It treats agent hints as first-class.** Ossie models carry an `ai_context` area for guidance aimed at AI consumers. Community members testing Ossie models with agents in December described saving human-confirmed questions and their SQL in `ai_context`, so a later agent reuses the confirmed query instead of writing new SQL. A separate discussion on the Ossie list proposes making `verified_queries` a core element of the spec, with a minimal shape of question, SQL, and who verified it and when.

**It describes rather than executes.** An open debate in the project concerns actions, meaning operations an agent can take, not only data it can read. The direction under discussion keeps Ossie descriptive: the spec describes an action, and some other system executes it. I covered that debate in [Should Semantic Models Describe Actions?](https://datalakehousehub.com/blog/ossie-actions-describe-not-execute-agents/).

**It is format-first.** Ossie is a spec and a model format. Where the model lives, and how permissions apply, is up to the catalog or platform that hosts it. Pairing Ossie models with an open catalog is the pattern described in [Apache Ossie and Apache Polaris: Putting Semantic Models in the Open Catalog](https://iceberglakehouse.com/posts/apache-ossie-polaris-semantic-models/).

Ossie's strength is portability of the most error-prone knowledge: metric definitions. A model written in Ossie does not depend on one vendor's runtime. The [Semantic Model Interchange Matrix](https://datalakehousehub.com/blog/semantic-model-interchange-matrix-november-2026/) tracks which platforms can ingest it alongside vendor formats like LookML, MetricFlow, and metric views.

Ossie's constraint is scope. It does not try to be a general ontology. It models the concepts needed to compute metrics, not the full web of business concepts and their relationships. Teams that need "an Enterprise Customer is a Customer with an active Contract" as a formal concept need something beyond a metric model.

## RDF and OWL: Decades of Ontology Tooling

The Resource Description Framework (RDF) and the Web Ontology Language (OWL) are W3C standards. RDF represents knowledge as triples: subject, predicate, object. OWL adds vocabulary for classes, properties, and logical constraints on top of RDF. SPARQL is the standard query language for RDF data. SHACL, the Shapes Constraint Language, validates RDF data against rules.

These standards bring three things the newer options lack.

**Maturity.** Ontology editors, triple stores, reasoners, and validation tools have existed for years. Industries like life sciences, finance, and government have large published ontologies built on them.

**Formal semantics.** OWL can express that one class is a subclass of another, that two properties are inverses, or that membership in a class follows from a set of conditions. A reasoner can infer facts the author never stated. That is more expressive than any metric model.

**Interchange.** RDF serializations such as Turtle and JSON-LD are standard. Moving an ontology between tools is a solved problem. That is why Unity Ontology chose RDF and OWL for import and export.

The constraint is the distance between an ontology and a SQL query. An OWL class like `EnterpriseCustomer` says what the concept means. It does not say which table holds customers, which column holds the tier, or how to join to contracts. The W3C's R2RML standard maps relational data to RDF, which helps, but most lakehouse agents generate SQL against tables, not SPARQL against a graph. Using RDF and OWL as an agent's context layer means building a bridge from concepts to SQL, either through mappings or through prompts that carry both the ontology and the schema.

Here is a small Turtle example that shows the shape of the knowledge OWL captures well:

```turtle
@prefix ex:   <https://example.com/ontology#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

ex:Customer a owl:Class ;
    rdfs:label "Customer" .

ex:Contract a owl:Class ;
    rdfs:label "Contract" .

ex:hasContract a owl:ObjectProperty ;
    rdfs:domain ex:Customer ;
    rdfs:range  ex:Contract .

ex:tier a owl:DatatypeProperty ;
    rdfs:domain ex:Contract ;
    rdfs:range  xsd:string .

ex:EnterpriseCustomer a owl:Class ;
    rdfs:subClassOf ex:Customer ;
    rdfs:comment "A customer with an active contract whose tier is Enterprise." .
```

Each block declares one thing. `ex:Customer` and `ex:Contract` are classes. `ex:hasContract` links a customer to a contract. `ex:tier` is a string property on a contract. `ex:EnterpriseCustomer` is a subclass of `ex:Customer`, with a human-readable comment carrying the business rule. A full OWL definition expresses the rule as a formal restriction. Even this simple form gives an agent a precise vocabulary. What it does not give the agent is the table name, the column name, or the join.

## The Same Definition in a Metric Model

Compare that with how a metric model carries the computable part of the same knowledge. The YAML below is illustrative. It shows the kind of information a semantic model such as Ossie holds, not Ossie's exact field names, which you should take from the current spec.

```yaml
# Illustrative semantic model shape, not exact Ossie syntax
datasets:
  - name: customers
    source: analytics.customers
    primary_key: customer_id
  - name: contracts
    source: analytics.contracts
    primary_key: contract_id

relationships:
  - from: contracts.customer_id
    to: customers.customer_id
    type: many_to_one

dimensions:
  - name: is_enterprise
    dataset: contracts
    expression: "tier = 'Enterprise' AND status = 'active'"

metrics:
  - name: net_revenue
    dataset: orders
    expression: "SUM(gross_amount) - SUM(refund_amount) - SUM(channel_fee)"
    ai_context: >
      Use fiscal quarters, which start in February.
      Net revenue excludes tax.
```

Each part answers a question the ontology left open. `datasets` maps names to real tables. `relationships` states the join and its cardinality, so an agent does not guess. The `is_enterprise` dimension turns the business rule into a SQL expression. The `net_revenue` metric states the formula. The `ai_context` text carries the guidance that no formula captures, such as the fiscal calendar.

Put the Turtle and the YAML side by side and the division of labor is plain. The ontology says what an Enterprise Customer is and how it relates to other concepts. The metric model says how to filter and compute with it in SQL. An agent answering the revenue question needs the second more than the first. An agent explaining the business to a new analyst, or linking concepts across domains, needs the first.

## Asset: The Agent Context Layer Decision Matrix

Here is a decision matrix built only from documented capabilities as of December 21, 2026. Re-check each cell before you rely on it, because two of the three options are moving fast.

| | Unity Ontology OSS | Apache Ossie | RDF / OWL |
| --- | --- | --- | --- |
| Primary model | Ontology plus context content (Domains, Pages, Snippets) | Semantic model (datasets, dimensions, metrics, relationships) | Ontology (classes, properties, logical constraints) |
| Computes metrics | Not its core focus | Yes, metric definitions are central | No, needs a mapping to SQL |
| Agent access | MCP tools in the release | Depends on the hosting catalog or platform | SPARQL endpoints, or custom tools |
| Permission model | Inherits from Unity Catalog source assets | Depends on the hosting catalog | Depends on the triple store |
| Interchange | RDF/OWL import and export, Ossie listed as coming soon | Ossie model format, ingested by a growing set of platforms | Turtle, JSON-LD, and other W3C serializations |
| Governance of the project | Branch of Unity Catalog OSS (LF AI & Data) | Apache Software Foundation | W3C recommendations |
| Maturity | Initial implementation, December 2026 | Spec in active development, 0.3.0 in preparation | Standards stable for many years |

Read the matrix by your bottleneck.

If your agents fail mostly on metric definitions and joins, the semantic model column decides it. Ossie puts its weight exactly there.

If your agents need a governed home for broad business knowledge tied to catalog permissions, and you run Unity Catalog OSS, Unity Ontology's permission inheritance and MCP tools are the deciding features.

If you already have an enterprise ontology in RDF and OWL, or you operate in an industry with a published ontology, keep it as the conceptual source. Feed it into whichever layer your agents query, and map its concepts to tables.

## One Question, Three Paths

Follow the opening question through each option to see where the work lands. The question is "What was net revenue for enterprise customers last quarter?"

**Through Unity Ontology over MCP.** The agent calls an MCP search tool with the question's key terms. The ontology returns pages for Net Revenue and Enterprise Customer, plus a snippet about the fiscal calendar. The agent checks that it has permission to read the referenced tables, which the ontology enforces by inheriting source permissions. It then writes SQL using the page content as guidance. The quality of the answer depends on how precisely the pages describe the formula and the filters. If the Net Revenue page holds a clear formula and the table mapping, the agent gets it right. If it holds prose, the agent still interprets.

**Through an Ossie model.** The agent, or the platform hosting the model, finds the `net_revenue` metric and the `is_enterprise` dimension. The metric states the formula. The dimension states the filter as SQL. The relationship tells the agent how contracts join to customers. The `ai_context` text tells it to use fiscal quarters. The agent assembles the query from definitions instead of interpreting prose. Where the model has no metric for a question, the agent falls back to schema reasoning, and accuracy drops back to baseline.

**Through an RDF/OWL ontology.** The agent queries the ontology, through SPARQL or a custom tool, and learns that EnterpriseCustomer is a subclass of Customer defined by an active Enterprise contract. It learns nothing about tables unless the ontology carries mappings. The agent then needs the schema and its own reasoning to find the tier column, the status column, and the join. The ontology prevents conceptual mistakes, such as treating every customer with a large order as enterprise. It does not prevent formula mistakes.

The pattern across all three is the same. The more of the answer the layer states as computable definitions, the less the agent has to interpret. Interpretation is where wrong answers come from.

## Testing Options on Your Own Questions

Vendor accuracy numbers come from vendor question sets. The only number that matters for your decision comes from your questions on your data. Building that test takes a few days and pays off on every later decision.

**Collect 30 to 50 real questions.** Pull them from analyst tickets, dashboard requests, and Slack threads. Include easy lookups, multi-table joins, metric questions with local definitions, and questions that should be refused because the asker lacks access.

**Record the confirmed answer for each.** Have the owning team write the SQL and sign off on the result. This becomes your golden set. The method is described in more detail in the hub's [golden-question benchmark for data agents](https://datalakehousehub.com/blog/data-agent-golden-question-benchmark/).

**Run the same agent with each context layer.** Hold the model, the prompt template, and the tools constant. Change only where context comes from: schema only, schema plus ontology, schema plus semantic model, schema plus both.

**Score three things per question.** Did the agent produce the confirmed answer? Did it refuse when it should have? Did it reveal anything from data the asker has no access to?

**Repeat when definitions change.** A context layer that scores well today and drifts tomorrow is worse than one that scores lower and stays current. Re-run the set after every major definition change.

This test also settles the combination question. If schema plus semantic model scores the same as schema plus both layers, the ontology is not earning its place for this workload. If adding the ontology fixes a class of conceptual errors, keep both and enforce one owner per definition.

## Combining Layers Without Duplicating Definitions

Most teams end up with more than one of these. The failure mode is defining the same thing twice and letting the definitions drift.

A workable split looks like this.

**One owner per kind of knowledge.** Metric formulas live in the semantic model. Concept definitions and relationships live in the ontology. Documentation and verified examples live wherever your agents read context. Pick one home for each kind and refuse to copy it elsewhere.

**Reference, do not restate.** Ontology pages that discuss net revenue link to the metric definition instead of repeating the formula. Semantic model descriptions cite the ontology concept instead of redefining it.

**Use interchange formats as the bridge.** RDF and OWL export from one tool and import into another moves concepts without retyping them. Ossie as a metric format moves metric definitions between platforms. Planned Ossie import and export in Unity Ontology, once it ships, links the two worlds.

**Keep governance in the catalog.** Whatever holds context should inherit access controls from the data it describes. An agent should never learn from context what it is not allowed to read in data.

## Failure Modes

Context layers fail in predictable ways. Watch for these.

**Stale definitions.** The finance team changes the net revenue formula. The ontology page still describes the old one. Agents follow the page. Tie context content to the same review process as the code that computes the metric.

**Context that leaks data.** An ontology page includes example values from a restricted table. An agent with no table access reads the page and repeats the values. Permission inheritance, as in Unity Ontology's design, addresses this. Content without it needs manual review.

**Too much context.** Agents have finite context windows. A layer that returns every page on every question pushes useful details out. Good layers return targeted snippets for the question at hand. Measure what your agent actually retrieves.

**Conflicting sources.** The semantic model says enterprise means tier plus active contract. A wiki page imported into the ontology says enterprise means tier only. The agent picks one. Run a regular check for conflicting definitions across layers.

**Unverified accuracy claims.** Every vendor in this space publishes agent accuracy numbers on its own benchmark. Build a small golden set of your own questions with confirmed answers and measure each option against it.

**Context without owners.** A context layer that anyone can edit and nobody reviews fills up with contradictory pages within months. Assign an owning team to every domain, the same way data teams assign owners to tables, and route changes through that owner.

## Where This Is Heading

Three trends are visible in this week's news and the surrounding discussions.

**MCP is becoming the default access path.** Unity Ontology exposes its content through MCP tools. Platforms that host Ossie models increasingly expose them through MCP servers. Agents that speak MCP can read context from any of these without custom integration.

**Interchange is the battleground.** Unity Ontology chose RDF and OWL for interchange and lists Ossie as coming. Ossie's value depends on how many platforms read and write it. The more these formats connect, the less a team's context is locked into one tool.

**Verified examples are joining definitions.** The Ossie discussion of `verified_queries` and the broader practice of golden questions point the same way. Agents learn most from confirmed question-and-answer pairs. Expect every context layer to add a place for them.

## Conclusion

The three open options answer different questions. Apache Ossie answers "how do I compute this number?" RDF and OWL answer "what does this concept mean and how does it relate to others?" Unity Ontology OSS answers "where do I keep governed business knowledge that agents can reach through MCP?", with an ontology at its center and permission inheritance from Unity Catalog.

Choose by the failure your agents hit most often. Wrong metrics point to a semantic model. Confused concepts point to an ontology. Context that leaks or drifts points to a layer with catalog-backed permissions. Most teams combine them, and the discipline that makes the combination work is one owner per kind of knowledge, references instead of copies, and interchange through open formats.

Start small. Pick the ten questions your agents get wrong most often, decide which layer owns the knowledge each one needs, and write that knowledge down in an open format before you choose a tool. The news this week makes open context layers concrete. The work that decides whether they help is local: your definitions, your golden questions, and your governance.

## Keep Going

If this piece was useful, I have written a lot more on semantic layers, open catalogs, and agentic analytics on the lakehouse. *Architecting an Apache Iceberg Lakehouse* covers how the semantic and catalog layers fit with storage and engines. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
