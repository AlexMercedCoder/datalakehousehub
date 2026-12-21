---
title: "The Apache Polaris Ecosystem in 2026, Which Vendors and Engines Build On Polaris"
description: "A 2026 map of the Apache Polaris ecosystem: engines that connect, managed services built on it, integrations it supports, and how to judge a claim of support."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-polaris
  - ecosystem
  - iceberg-rest-catalog
  - catalogs
  - market
slug: "apache-polaris-ecosystem-2026"
draft: false
image: "/images/blog.png"
---

Two years ago, picking an Iceberg catalog meant picking a vendor. Each platform had its own catalog, and the catalog decided which engines got to read and write your tables. That made the catalog the new lock-in point, even after open table formats removed lock-in at the storage layer.

Apache Polaris changed that. In 2026 it graduated to a top-level Apache project, kept a monthly release train, and picked up commercial adoption from several of the largest data platforms. By the end of the year, the question for many teams was no longer "should we use Polaris" but "which way of running Polaris fits us, and which engines and tools around it actually work well."

This article maps the Polaris ecosystem as it stands in December 2026. It covers the project itself, the engines and clients that connect to it, the managed services and platforms built on it, the integrations it supports for identity, authorization, federation and events, and how to judge any vendor's claim of Polaris support. I plan to update it once a year, so treat it as a dated snapshot rather than a permanent reference. For the cost question of running Polaris yourself versus using a managed service, see the DataLakehouseHub guide on self-hosting Polaris versus managed Polaris services. For how a catalog shows up across platforms that mount each other's catalogs, see the DataLakehouseHub Iceberg Catalog Federation Matrix.

A disclosure: I work at Dremio, now part of SAP. Dremio co-created Polaris, offers a catalog built on it, and I co-authored *Apache Polaris: The Definitive Guide*. I list every vendor in this article in neutral, factual terms, and I avoid ranking them.

## The core: the Apache Polaris project

Polaris is an open source catalog for Apache Iceberg tables. It implements the Iceberg REST catalog protocol, the standard HTTP interface engines use to list, load, create and commit tables. Any engine that speaks that protocol works with Polaris without a custom connector.

Snowflake and Dremio co-created Polaris and donated it to the Apache Software Foundation in 2024. After roughly eighteen months in the Apache Incubator, Polaris graduated to a top-level project on February 18, 2026.

The project kept a fast cadence after graduation. Releases in 2026:

- 1.3.0 in January, the last release under the incubator
- 1.4.0 in April, followed by the 1.4.1 patch in May
- 1.5.0 in May
- 1.6.0 in July
- 1.7.0 in August
- 1.8.0 in September
- 1.9.0 on November 14, followed by 1.9.1 at the end of November

Development throughput stayed high. The project's board report covering May through July 2026 counted 761 pull requests opened and 651 merged on the main repository. The committer base kept growing through the year, and contributors came from many companies, which is the point of Apache governance. No single vendor controls the roadmap.

### What the project shipped in 2026

The feature list for the year shows where the community put its effort.

**Generic tables.** Polaris reached general availability for generic tables in 1.3.0, letting the catalog register non-Iceberg formats such as Delta Lake and Hudi alongside Iceberg tables. Later in the year, the community worked on commit coordination for generic tables, which matters for formats such as Lance.

**Federation.** Version 1.4.0 added federation to Hive Metastore, AWS Glue and other Iceberg REST catalogs. Version 1.5.0 added federation to the Google BigQuery metastore. Federation lets a Polaris instance expose tables that another catalog manages, so engines connect to one endpoint.

**Authorization.** Open Policy Agent (OPA) integration arrived in 1.3.0. An Apache Ranger external authorizer landed as a beta in 1.5.0. Chain-aware authorization for views, which checks access through every table a view reads, also came together during the year.

**Storage and credentials.** Releases through 2026 tightened credential vending, added AWS STS session tags for audit correlation, supported S3 KMS encryption, unified the credential vending payload, added multiple named storage configurations per catalog, and brought Cloudflare R2 credential vending as a beta in 1.9.0.

**Persistence.** CockroachDB support for the Relational JDBC backend arrived in 1.4.0. A DynamoDB persistence backend arrived as a beta in 1.9.0.

**Events and metrics.** Iceberg metrics reporting landed in 1.3.0, letting engines push scan and commit reports to the catalog. Event listeners gained support for multiple listeners in 1.5.0, a dedicated executor in 1.6.0 and a Kafka listener in 1.7.0.

**Semantic models.** The community added semantic models as a catalog entity, storing Apache Ossie documents in namespaces next to the tables they describe. The feature sits behind a flag with a beta label.

**Operations.** The CLI gained setup options, a summarize command, find and tables options, and a REPL. The Helm chart picked up more deployment options. Version 1.9.0 required a JDBC schema migration to version 6, which is a reminder that a fast-moving project needs a disciplined upgrade practice.

### 2025 versus 2026 at a glance

A quick comparison shows how far the project moved in one year.

| Area | End of 2025 | End of 2026 |
|---|---|---|
| Status | Incubating | Top-level Apache project since February 18, 2026 |
| Releases | 0.9.0 in March, 1.0.0 in July, then 1.1.0 and 1.2.0 | 1.3.0 through 1.9.1, roughly monthly |
| Formats | Iceberg, generic tables in progress | Iceberg plus generic tables, with commit coordination work under way |
| Federation | Early external catalog support | Hive Metastore, Glue, other REST catalogs, BigQuery metastore |
| Authorization | Built-in roles, external identity providers | Plus OPA, Ranger beta, chain-aware view authorization |
| Persistence | Relational JDBC on PostgreSQL | Plus CockroachDB, NoSQL, DynamoDB beta |
| Events | Basic event listeners | Multiple listeners, dedicated executor, Kafka |
| Semantics | None | Ossie semantic models as a beta catalog entity |

The common thread is that Polaris spent 2026 growing from a solid Iceberg REST catalog into a broader control plane that fits into enterprise identity, policy, storage and streaming systems.

## Ring 1: Engines and clients

The innermost ring of the ecosystem is everything that reads and writes tables through Polaris.

Because Polaris speaks the Iceberg REST protocol, the list of compatible engines is the list of engines with an Iceberg REST client. In 2026 that includes:

- **Apache Spark**, through the Iceberg Spark runtime, plus a Polaris Spark client that adds generic table support
- **Apache Flink**, for streaming writes
- **Trino**
- **Dremio**
- **StarRocks**
- **Apache Doris**
- **Snowflake**, which reads and writes Iceberg tables through its Polaris-based catalog services
- **PyIceberg**, the Python client, plus clients in Rust and Go
- **DuckDB**, through its Iceberg extension's REST catalog support

Connecting an engine follows the same pattern everywhere: point the client at the Polaris REST endpoint, give it a warehouse name that matches a Polaris catalog, supply OAuth client credentials for a principal, and ask for vended credentials so the engine never holds permanent storage keys.

In Spark, that looks like this:

```properties
spark.sql.catalog.polaris=org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.polaris.type=rest
spark.sql.catalog.polaris.uri=https://polaris.example.com/api/catalog
spark.sql.catalog.polaris.warehouse=prod
spark.sql.catalog.polaris.credential=${CLIENT_ID}:${CLIENT_SECRET}
spark.sql.catalog.polaris.scope=PRINCIPAL_ROLE:ALL
spark.sql.catalog.polaris.header.X-Iceberg-Access-Delegation=vended-credentials
```

In Python with PyIceberg, the same settings look like this:

```python
from pyiceberg.catalog import load_catalog

catalog = load_catalog(
    "polaris",
    **{
        "type": "rest",
        "uri": "https://polaris.example.com/api/catalog",
        "warehouse": "prod",
        "credential": "client-id:client-secret",
        "scope": "PRINCIPAL_ROLE:ALL",
        "header.X-Iceberg-Access-Delegation": "vended-credentials",
    },
)

table = catalog.load_table("commerce.curated.orders")
print(table.schema())
```

Each setting does a specific job. `type` or the catalog class selects the REST protocol. `uri` points at the Polaris catalog API. `warehouse` names the Polaris catalog to use. `credential` holds the principal's client ID and secret, which the client exchanges for a token. `scope` asks for the principal's roles, here all of them. The access delegation header asks Polaris to vend short-lived storage credentials with each table load, so the engine reads data files without any long-lived cloud keys.

The shared protocol is what makes this ring so wide. It is also why "works with Polaris" is a low bar. Every REST client works for basic reads. The differences show up in commits under concurrency, view support, credential vending for every cloud, and newer protocol features such as remote scan planning. I covered those differences on IcebergLakehouse.com in the Iceberg REST Catalog Compatibility Report.

## Ring 2: Managed services and platforms built on Polaris

The second ring is commercial products that run Polaris for you or build their catalog on it.

**Snowflake Open Catalog.** Snowflake's managed service for Apache Polaris, hosted in Snowflake-managed infrastructure. It provides an Iceberg REST endpoint for externally managed Iceberg tables, with read and write access from any REST-compatible engine. In April 2026, Snowflake also stated that its Horizon Catalog uses Apache Polaris as its catalog engine for interoperability.

**Dremio Open Catalog.** Dremio's catalog, powered by Apache Polaris, comes built into every Dremio project. Dremio extends the Polaris core with fine-grained access controls, automatic table optimization and maintenance, and integration with its query engine and AI Semantic Layer.

**SAP Business Data Cloud.** SAP completed its acquisition of Dremio in July 2026 and has announced a universal open catalog built on Polaris for SAP Business Data Cloud.

**Fivetran Managed Data Lake Service.** Fivetran's managed data lake offering uses Polaris as its default catalog, so data that Fivetran lands in a customer's object storage gets registered in a Polaris catalog that other engines read.

Several other platforms connect to Polaris as a client or offer it as a deployment option. Those relationships change quickly, so check each vendor's current documentation before you rely on a specific integration.

Two patterns stand out in this ring. First, the companies building on Polaris compete with each other in other markets, which is evidence that the project's neutrality holds. Second, each managed service adds its own features around the core, such as governance, maintenance or semantic integration. Those additions are where vendors differentiate, and they are also what you give up if you move to a different Polaris deployment later.

## Ring 3: Integrations around the catalog

The third ring is the set of systems Polaris connects to for identity, policy, federation, events and metadata.

| Integration area | What Polaris connects to in 2026 |
|---|---|
| Identity | Built-in principals with OAuth client credentials, plus external identity providers such as Okta and Google |
| Authorization | Built-in role-based access control, Open Policy Agent, Apache Ranger (beta) |
| Federation sources | Hive Metastore, AWS Glue, other Iceberg REST catalogs, Google BigQuery metastore |
| Storage | Amazon S3 and S3-compatible stores, Azure storage, Google Cloud Storage, Cloudflare R2 (beta) |
| Persistence | PostgreSQL, CockroachDB, NoSQL persistence, DynamoDB (beta) |
| Events | Multiple event listeners, including Kafka |
| Metrics | Iceberg scan and commit metrics reporting |
| Semantic models | Apache Ossie documents as a catalog entity (beta, behind a flag) |

A few of these deserve more context.

**Identity and authorization.** Large organizations rarely want to manage catalog identities separately from their corporate identity provider, and many already run a policy engine. The 2026 additions let Polaris fit into those existing systems instead of standing apart from them. The built-in role model still applies when you use an external authorizer, but the decision about whether a request is allowed can move to OPA or Ranger.

**Federation.** Federation is how Polaris acts as a single front door for tables managed in several places. An organization with a legacy Hive Metastore, some tables in AWS Glue and new tables in Polaris can give engines one endpoint. It does not merge the catalogs. Each federated catalog keeps its own source of truth.

**Events.** Event listeners let catalog changes drive automation. A commit to a table publishes an event. A downstream system picks it up to trigger a pipeline, refresh a cache, update a lineage graph or record an audit entry. The Kafka listener in 1.7.0 makes that easy to plug into existing streaming infrastructure.

**Semantic models.** Storing Ossie semantic models in the catalog puts business definitions next to the data under the same access control. I cover the design on IcebergLakehouse.com in the article on putting semantic models in the open catalog.

## How the community works

Behind the code is a governance model worth understanding, because it decides how the ecosystem evolves.

As an Apache top-level project, Polaris is run by a Project Management Committee (PMC) that reports to the Apache board. Committers earn write access through sustained contribution, not through employer membership. Design decisions happen on the public dev mailing list, and changes to APIs or release contents go through votes. Anyone can read the archive, propose a change or vote, although only PMC votes are binding for releases.

That structure has practical effects for buyers and vendors. A vendor that wants a feature in Polaris has to propose it in public, convince contributors from other companies and maintain it in the open. That slows some changes down, and it is exactly what keeps the project neutral. Features that only one vendor wants tend to stay in that vendor's product, around the core, rather than inside it.

For a platform team, the dev list is the best early warning system available. Breaking changes, such as the JDBC schema migration in 1.9.0, get discussed on the list weeks before the release. Teams that skim the list, or follow a weekly digest of it, rarely get surprised by an upgrade. I publish one of those digests every week as Apache Data Lakehouse Weekly, which covers the Polaris list alongside Iceberg, Arrow, Parquet and Ossie.

Participation is also the most direct way to influence the ecosystem. Organizations that report bugs with reproductions, review pull requests and test release candidates against their own engines shape what ships. Release candidate testing in particular helps everyone, because it catches engine compatibility problems before they reach production deployments.

## Choosing your place in the ecosystem

The ecosystem gives you many entry points. The right one depends on what your organization looks like.

**A startup or small team on one cloud.** Start with a managed Polaris-based catalog that comes with the platform you already use, or the simplest managed service you can buy. Spend your engineering time on pipelines and products, not on running a catalog. Keep your catalog configuration as code so you can move later.

**An enterprise standardized on one large platform.** Use that platform's Polaris-based catalog for its own workloads, and expose the same tables to other engines through the Iceberg REST endpoint. Test write paths from every external engine before you promise them to teams.

**A multi-cloud organization.** Look closely at credential vending support for each cloud, federation sources and private networking. Polaris's multi-cloud features improved a lot in 2026, and the details decide whether one catalog can serve all clouds cleanly.

**A regulated or air-gapped organization.** Self-host open source Polaris inside your network, with an external authorizer that matches your policy tooling and a persistence backend your team already operates.

**A software vendor building a product.** Embed or integrate open source Polaris, contribute the features you need upstream, and run public compatibility tests so customers can trust your integration.

In every case, the shared protocol means your engines connect the same way, so the choice of entry point stays reversible.

## Agents and the Model Context Protocol

A growing part of the ecosystem is AI agents that need catalog access. Agents connect to catalogs in two ways.

The first is indirect. An agent talks to a query engine through the Model Context Protocol (MCP), and the engine talks to Polaris. The agent never sees the catalog directly. Access control happens in the engine and the catalog, based on the principal the engine uses for the agent.

The second is direct. An MCP server exposes catalog operations to the agent, such as listing namespaces, describing tables and reading semantic models. I walked through a working setup on IcebergLakehouse.com in the article on wiring an AI agent to Apache Polaris with MCP.

Either way, the catalog's role-based access control becomes the guardrail for what an agent can see. Giving each agent its own principal and narrow principal roles is the most important design choice in this part of the ecosystem.

## How to evaluate a claim of Polaris support

With this many products saying they support Polaris, buyers need a way to tell deep support from shallow support. Ask these questions of any engine, platform or managed service.

**Which Polaris version?** For managed services, ask which open source release the service runs and how soon it adopts new ones. For engines, ask which Iceberg client version they ship, because client features decide what the engine can do with the catalog.

**Read only or read and write?** Many integrations start read only. Write support with correct commit handling under concurrency is the harder part.

**Credential vending on every cloud you use?** An engine that supports vended credentials on S3 but not on Azure or Google Cloud Storage forces you back to long-lived keys for those clouds.

**Views?** Iceberg views stored in the catalog only help if every engine that matters reads and writes them. View support varies widely.

**Generic tables?** If you plan to register Delta Lake or other formats in Polaris, check which engines read generic tables through the catalog.

**Federation?** If a platform says it works with Polaris federation, ask which sources it has tested.

**Authorization pass-through?** Ask how the engine maps its users to Polaris principals. An engine that uses one shared principal for all users bypasses the catalog's role model.

**Tested scenarios?** Ask for the test matrix. Vendors that run public compatibility tests against Polaris give you much better information than vendors who only list it on a logo slide.

## How to read a Polaris release

With a release roughly every month, platform teams need a fast way to decide whether a release matters to them. Polaris release notes follow a consistent structure, and reading them in a fixed order saves time.

**Upgrade notes first.** This section lists actions you must take, such as schema migrations, configuration key changes or new defaults. The JDBC schema version 6 migration in 1.9.0 appeared here. If this section is empty, the upgrade is usually routine.

**Breaking changes second.** This section lists behavior that changes for clients or operators, such as removed endpoints, changed response codes or renamed headers. Check each item against your engines, scripts and monitoring.

**New features third.** Look for the word beta and for feature flags. Many new capabilities, such as the DynamoDB backend, R2 credential vending and semantic models, ship off by default or marked beta. That is a good practice, and it means a new feature in the notes is not necessarily a feature you should turn on in production yet.

**Changes and fixes last.** Scan for fixes to problems you have reported or seen. Security fixes deserve special attention, and the project publishes advisories for them separately.

A simple rule works for most teams: read every release's upgrade notes and breaking changes on the day it ships, and schedule an upgrade every second or third release, or sooner when a security fix applies to your configuration. Teams that follow that rhythm keep each upgrade small and avoid stacking several breaking changes into one risky migration.

## Failure modes in a mixed ecosystem

Running several engines and services around one Polaris deployment introduces its own problems.

**Client version skew.** Spark ships one Iceberg client version, Flink another, Trino a third. Features such as new commit semantics or remote scan planning work for some engines and not others. Track the client version per engine and test new catalog features against each.

**Shared principals.** Every engine connects with the same powerful principal for convenience. Audit logs cannot tell engines apart, and one misconfigured job can write anywhere. Give each engine and each major workload its own principal.

**Federation surprises.** A federated catalog exposes tables with permissions that differ from the source system's intent. Apply Polaris's role model to federated catalogs as carefully as to internal ones.

**Managed and self-hosted drift.** A team runs open source Polaris in development and a managed service in production. A feature that works in development is not yet enabled in production. Check feature availability in every environment you deploy to.

**Upgrade order.** Catalog servers embed the Iceberg Java library and need their own release before they fully support new client features. Upgrading engines ahead of the catalog, or the catalog ahead of engines, produces confusing partial failures. Plan upgrades as a coordinated set.

## Where the ecosystem is heading in 2027

Several threads from 2026 point at what comes next.

**Data sharing across organizations.** Proposals for sharing Iceberg tables between separate Polaris deployments, and between organizations, were active on the dev list. I cover the design on IcebergLakehouse.com in the article on how Polaris plans to share Iceberg tables across organizations.

**Lineage and metrics.** Proposals for OpenLineage support and for REST endpoints that expose table metrics and events were under discussion. Those proposals aim to make the catalog a source of lineage and operational metadata, not just table locations.

**A broader catalog directory.** A proposal for a Polaris directory that catalogs more than tables was also on the list. Combined with generic tables and semantic models, it points toward Polaris as a general metadata control plane for the lakehouse.

**Fine-grained authorization.** Row and column level authorization at the catalog layer remained a roadmap goal. Today most engines enforce row and column rules themselves. Catalog-level enforcement aims to make those rules consistent across engines.

**More managed services.** With SAP building on Polaris and other platforms adopting it, expect more managed choices and more competition on the features that sit around the open source core.

**Tighter Ossie integration.** As Apache Ossie moves toward its first release, the semantic model entity in Polaris is likely to mature beyond beta, with better discovery, such as finding the models that describe a given table.

## Conclusion

The Apache Polaris ecosystem in 2026 has three rings. At the center, an Apache top-level project with a monthly release train and a fast-growing feature set covering generic tables, federation, external authorization, multi-cloud credential vending, events and semantic models. Around it, a wide ring of engines and clients that connect through the standard Iceberg REST protocol. Around that, a ring of commercial services and platforms, including Snowflake, Dremio, SAP and Fivetran, that run Polaris or build their catalogs on it.

The width of the ecosystem is the main reason to choose Polaris. A catalog that every major engine speaks to, that several competing vendors build on, and that you can also run yourself gives you options at every layer. The depth of each integration is where you need to look closely. Ask about versions, writes, credential vending on every cloud, views, generic tables, federation and authorization pass-through before you trust any logo slide.

Treat the release train as part of the ecosystem too. A project that ships every month rewards teams that read upgrade notes promptly and upgrade in small steps, and it punishes teams that let a year of breaking changes pile up.

I will update this map next December. If your engine, platform or integration belongs in it, the best way to get it there is to publish a public compatibility result.

## Keep Going

If this piece was useful, I have written a lot more on Apache Polaris and the catalogs that tie the open lakehouse together. *Apache Polaris: The Definitive Guide* (O'Reilly) covers the project's architecture, access control, credential vending, federation and operations in depth. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
