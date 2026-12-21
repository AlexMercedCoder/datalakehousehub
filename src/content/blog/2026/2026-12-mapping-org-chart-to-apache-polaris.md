---
title: "Mapping Your Org Chart to Apache Polaris Catalogs, Namespaces and Roles"
description: "How to map a company onto Apache Polaris realms, catalogs, namespaces and two role types, with four org patterns and the mistakes that cause role explosion."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-polaris
  - access-control
  - governance
  - teams
  - catalog-design
slug: "mapping-org-chart-to-apache-polaris"
draft: false
image: "/images/blog.png"
---

The first Apache Polaris deployment at most companies starts with one catalog called something like `analytics`, one admin principal and a handful of grants made by hand. It works for the pilot. Then finance asks for its own area, the security team wants personal data separated, a second business unit arrives with its own cloud account, and someone wants to give an AI agent read access to three namespaces but not a fourth. The single catalog turns into a tangle of one-off grants nobody can explain.

That tangle is a design problem, not a Polaris problem. Polaris gives you a clean set of building blocks: realms, catalogs, namespaces, principals, principal roles, catalog roles and privileges. The hard part is deciding which building block represents which part of your organization. Get that mapping right and access control stays readable as the company grows. Get it wrong and every reorganization turns into a permissions migration.

This article walks through that mapping. It explains what each Polaris building block is good for, gives four organization patterns with a recommended layout for each, shows a complete setup with the Polaris command line interface (CLI), and lists the mistakes that cause role explosion. It focuses on design decisions. For a reference on Polaris's access control model at the level of individual privileges, see the Polaris role and principal pages in the IcebergLakehouse.com knowledge base.

A disclosure: I work at Dremio, now part of SAP. Dremio offers a catalog built on Apache Polaris, and I co-authored *Apache Polaris: The Definitive Guide*. Everything below applies to open source Polaris and to managed services built on it.

## The building blocks and what each one is for

Polaris arranges its objects in a hierarchy and attaches access control at specific points. Knowing what each level is good at makes the mapping decisions easier.

**Realm.** The top-level isolation boundary in a Polaris deployment. Each realm has its own catalogs, principals and roles, and nothing crosses between realms. Think of a realm as a separate tenant of the server.

**Catalog.** A container for namespaces and tables, with its own storage configuration. A catalog defines where its tables are allowed to live in object storage, such as an S3 bucket prefix, and which cloud identity Polaris uses to vend credentials for that storage. Catalogs come in two kinds. Internal catalogs are managed by Polaris. External catalogs mirror or federate tables managed elsewhere.

**Namespace.** A folder inside a catalog. Namespaces nest, so `finance.reporting.monthly` is a valid path. Tables, views and other entities live in namespaces.

**Table and view.** The data objects. Polaris also supports generic tables for non-Iceberg formats, and in 2026 it added semantic models as a catalog entity, behind a feature flag and with a beta label.

**Principal.** An identity that calls Polaris. A principal can be a human, a service such as a Spark job, or an AI agent.

**Principal role.** A role assigned to principals. Principal roles exist across the realm. They represent who someone is, such as "finance analyst" or "ingestion pipeline."

**Catalog role.** A role defined inside one catalog. Catalog roles hold privileges on that catalog's objects. They represent what someone can do in that catalog, such as "read the reporting namespace."

**Privilege.** A specific permission, such as `TABLE_READ_DATA`, `TABLE_WRITE_DATA`, `TABLE_CREATE`, `NAMESPACE_CREATE`, `TABLE_LIST` or `CATALOG_MANAGE_CONTENT`. Privileges get granted to catalog roles on a catalog, namespace, table or view. Privileges granted at a higher level apply to the objects below it.

The access chain always runs the same way: a principal holds principal roles, principal roles are granted catalog roles, and catalog roles hold privileges on objects. That two-role design is the most important thing to understand, because it separates identity from capability.

## The two-role design is the whole trick

New Polaris users often ask why there are two kinds of roles. The answer is that they model two different things that change at different speeds.

**Principal roles model people and services.** "Finance analyst," "data engineer on the orders team," "nightly ingestion job," "revenue agent." They change when people join, leave or move teams.

**Catalog roles model capabilities on data.** "Read finance reporting tables," "write to orders raw," "manage the marketing catalog." They change when data layout changes.

You connect the two with grants. The finance analyst principal role gets the "read finance reporting" catalog role. When a new analyst joins, you assign one principal role. When finance adds a new reporting namespace, you update one catalog role. Neither change touches the other side.

Without that separation, you end up granting privileges directly to identities, and every personnel change becomes a privilege change. With it, most access changes become a single assignment.

## Map to data domains, not reporting lines

Here is the most important design rule in this article. Name catalogs and namespaces after stable data domains, not after teams or managers.

Org charts change constantly. A team gets renamed, a director's group splits in two, the analytics function moves from engineering to finance. If your catalog is named after a team, every reorganization means renaming catalogs, moving tables, rewriting engine configurations and repointing every dashboard. Table names appear in thousands of queries, so moving them is expensive.

Data domains change slowly. Orders, customers, payments, inventory and marketing campaigns exist no matter who manages them. A catalog named `commerce` with namespaces `orders` and `payments` survives every reorganization. When the team that owns payments changes, you change which principal role holds the write capability. You do not move a single table.

Principal roles are the right place to model the org chart, because they are cheap to change. Catalogs and namespaces are the right place to model the data, because they are expensive to change.

## Choosing between a realm, a catalog and a namespace

Every new boundary request raises the same question: should this be a new realm, a new catalog or a new namespace? Use these tests.

**Create a new realm when you need hard isolation.** Separate tenants of a software product, separate legal entities that must never share identities, or separate environments that must not share administrators. Realms do not share principals or roles, so cross-realm access requires separate credentials. That is a feature when isolation is the goal and a burden when it is not.

**Create a new catalog when storage or administration differs.** Each catalog carries its own storage configuration. If a business unit stores data in a different cloud account, bucket or region, it needs its own catalog, or a catalog configured with multiple storage configurations. Polaris added support for named storage configurations and namespace mappings within a catalog during 2026, which I cover on DataLakehouseHub in the article on multiple storage configurations per catalog. A new catalog also makes sense when a group needs its own administrators who should not manage anyone else's tables.

**Create a new namespace for everything else.** Domains, subdomains, layers such as raw and curated, and project areas all fit as namespaces. Namespaces cost nothing to create, nest freely and support privileges at any level.

When in doubt, start with a namespace. Splitting a namespace into its own catalog later is a migration. Creating a namespace you later decide was unnecessary is a rename.

## Pattern 1: A central platform team

**Organization shape.** One data platform team builds and runs pipelines for the whole company. Business teams consume curated data and build their own reports.

**Recommended layout.**

- One realm.
- One catalog per environment: `prod` and `dev`. Some teams also add `staging`.
- Top-level namespaces by data domain: `commerce`, `customer`, `finance`, `marketing`.
- Second-level namespaces by layer: `raw`, `curated`, `reporting`.

**Catalog roles in `prod`.**

- `platform_writer`: write and create privileges on every namespace.
- `curated_reader`: read privileges on every `curated` and `reporting` namespace.
- One `<domain>_reporting_reader` per sensitive domain, such as `finance_reporting_reader`, for data that not everyone should see.

**Principal roles.**

- `platform_engineer`, `pipeline_service`, `analyst`, `finance_analyst`, `bi_service`.

**Grants.** `platform_engineer` and `pipeline_service` get `platform_writer`. `analyst` and `bi_service` get `curated_reader`. `finance_analyst` gets `curated_reader` and `finance_reporting_reader`.

This layout stays small. A company with dozens of analysts and hundreds of tables runs on fewer than ten catalog roles. Raw data stays restricted to the platform team, which keeps analysts on curated tables.

## Pattern 2: Domain teams in a data mesh

**Organization shape.** Each business domain has its own data team that builds and owns its pipelines and publishes data products for other domains to use.

**Recommended layout.**

- One realm.
- One catalog per domain per environment, such as `commerce_prod` and `customer_prod`, when domains have separate storage or separate administrators. Otherwise one catalog per environment with a top-level namespace per domain.
- Inside each domain, namespaces for `internal` and `published`.

**Catalog roles in each domain catalog.**

- `domain_admin`: manage content in the catalog.
- `domain_writer`: write to every namespace.
- `published_reader`: read the `published` namespace only.

**Principal roles.**

- One per domain team, such as `commerce_engineer`, plus `commerce_pipeline` for that domain's services.
- Consumer roles for people and services in other domains.

**Grants.** Each domain's engineers get `domain_admin` or `domain_writer` in their own catalog. Every other domain's principal roles get `published_reader` in that catalog. Nobody outside a domain gets the internal namespace.

The `published` namespace is the domain's public interface. Promoting a table from `internal` to `published` is the act of releasing a data product. That keeps the ownership rules of a data mesh visible in the catalog itself, instead of in a wiki page nobody reads.

## Pattern 3: Business units with separate clouds

**Organization shape.** A holding company or a large enterprise with business units that run separate cloud accounts, sometimes on different clouds, with their own platform teams. A central group needs consolidated reporting.

**Recommended layout.**

- One realm, unless legal separation requires more.
- One catalog per business unit, each with storage configuration pointing at that unit's own buckets and cloud identity.
- A `group` catalog for consolidated, cross-unit reporting tables built by the central team.

**Catalog roles.**

- Per unit catalog: `unit_admin`, `unit_writer`, `unit_reader`, and `group_extract_reader` for the specific namespaces the central team needs.
- In the `group` catalog: `group_writer`, `group_reader`.

**Principal roles.**

- Per unit: `unit_a_engineer`, `unit_a_analyst`, and so on.
- Central: `group_engineer`, `group_analyst`, `group_pipeline`.

**Grants.** Each unit's roles get the matching catalog roles in their own catalog. The central pipeline role gets `group_extract_reader` in each unit catalog and `group_writer` in the `group` catalog. Group analysts get `group_reader` only.

Credential vending is what makes this work across clouds. Each catalog vends short-lived credentials scoped to its own storage, so the central pipeline reads from three business units' buckets without anyone handing out long-lived keys. I go deeper on that mechanism on IcebergLakehouse.com in the article on cross-cloud credential vending in Polaris.

## Pattern 4: A software company serving tenants

**Organization shape.** A company that runs a lakehouse for its own customers, where each customer's data must stay isolated.

**Recommended layout.**

- One realm per tenant when tenants need their own administrators, identities and strict isolation. Polaris 1.4 improved multi-tenancy support for exactly this shape.
- Inside each realm, a standard catalog and namespace layout generated from a template.

**Roles.** Identical role names in every realm, created by automation, so support and operations tooling works the same way everywhere.

The key here is automation. Nobody hand-builds a realm per tenant. A provisioning job creates the realm, catalogs, roles and grants from code whenever a tenant signs up, and tears them down when a tenant leaves.

If tenants do not need separate identities, one realm with a catalog per tenant is simpler to operate. Choose based on whether tenant administrators exist and whether your contracts promise hard separation.

## A complete setup with the Polaris CLI

Here is Pattern 1 built with the Polaris CLI. The commands follow the syntax in the Polaris documentation. Run them against a test deployment first, and check the CLI reference for your release, since options get added over time.

```bash
# 1. Create the production catalog with S3 storage and a role for credential vending
polaris catalogs create \
  --storage-type s3 \
  --default-base-location s3://acme-lakehouse-prod/warehouse \
  --role-arn arn:aws:iam::123456789012:role/polaris-prod-vending \
  prod

# 2. Create principal roles that model people and services
polaris principal-roles create platform_engineer
polaris principal-roles create pipeline_service
polaris principal-roles create analyst
polaris principal-roles create finance_analyst
polaris principal-roles create bi_service

# 3. Create catalog roles that model capabilities in the prod catalog
polaris catalog-roles create --catalog prod platform_writer
polaris catalog-roles create --catalog prod curated_reader
polaris catalog-roles create --catalog prod finance_reporting_reader

# 4. Attach privileges to catalog roles
polaris privileges catalog grant \
  --catalog prod \
  --catalog-role platform_writer \
  CATALOG_MANAGE_CONTENT

polaris privileges namespace grant \
  --catalog prod \
  --catalog-role curated_reader \
  --namespace commerce.curated \
  TABLE_READ_DATA

polaris privileges namespace grant \
  --catalog prod \
  --catalog-role curated_reader \
  --namespace commerce.curated \
  TABLE_LIST

polaris privileges namespace grant \
  --catalog prod \
  --catalog-role finance_reporting_reader \
  --namespace finance.reporting \
  TABLE_READ_DATA

# 5. Connect capabilities to identities
polaris catalog-roles grant platform_writer --catalog prod --principal-role platform_engineer
polaris catalog-roles grant platform_writer --catalog prod --principal-role pipeline_service
polaris catalog-roles grant curated_reader --catalog prod --principal-role analyst
polaris catalog-roles grant curated_reader --catalog prod --principal-role bi_service
polaris catalog-roles grant curated_reader --catalog prod --principal-role finance_analyst
polaris catalog-roles grant finance_reporting_reader --catalog prod --principal-role finance_analyst

# 6. Create principals and assign them roles
polaris principals create nightly_ingest
polaris principal-roles grant --principal nightly_ingest pipeline_service

polaris principals create jordan_lee
polaris principal-roles grant --principal jordan_lee finance_analyst
```

Walk through it in order.

Step 1 creates the catalog and ties it to storage. The base location limits where tables in this catalog live. The role ARN is the cloud identity Polaris assumes to vend short-lived credentials to engines. Engines never receive permanent storage keys.

Step 2 creates identity roles. Notice that none of them mention a namespace or a table. They describe who someone is.

Step 3 creates capability roles inside the `prod` catalog. They describe what someone can do. Nothing here mentions a person.

Step 4 attaches privileges. `platform_writer` gets `CATALOG_MANAGE_CONTENT`, which covers creating, writing and dropping content across the catalog. `curated_reader` gets read and list privileges on the curated namespace. In a real deployment you repeat those grants for each domain's curated and reporting namespaces, which is a good reason to generate them from code. `finance_reporting_reader` gets read access to finance reporting only.

Step 5 is where identity meets capability. Each grant links one catalog role to one principal role. The finance analyst role gets two catalog roles, one general and one specific.

Step 6 creates principals and assigns them. The ingestion job is a principal with the pipeline role. A human analyst is a principal with the finance analyst role. In production, humans usually authenticate through your identity provider with groups mapped to principal roles, rather than as individually created principals. Polaris supports external identity providers and external authorizers such as Open Policy Agent (OPA) for that setup.

When a new finance analyst joins, the only change is one principal role assignment. When finance adds a `finance.forecasts` namespace, the only change is one more privilege grant on `finance_reporting_reader`. That is the two-role design paying off.

## Naming conventions that keep this readable

Consistent names do more for long-term maintainability than any other single habit.

**Catalogs:** `<scope>_<environment>`, such as `prod`, `commerce_prod`, `unit_a_prod`. Environment always last, so sorting groups by scope.

**Namespaces:** domain first, then layer, then any subarea, in lowercase with no team names: `commerce.curated.orders`.

**Principal roles:** describe the identity, ending in a type suffix for services: `finance_analyst`, `orders_pipeline_service`, `revenue_agent`.

**Catalog roles:** describe the capability, with scope and verb: `curated_reader`, `finance_reporting_reader`, `orders_raw_writer`, `domain_admin`.

**Principals for services:** name after the workload, not the person who built it: `nightly_ingest`, `orders_cdc_stream`, `exec_dashboard`.

A reader should be able to tell from the name alone whether something is an identity or a capability, and what it covers.

## Roles for AI agents

Agents deserve their own treatment. An agent is a service principal that writes queries a human did not review in advance, so its access should be narrower and more visible than a human analyst's.

Give each agent its own principal and its own principal role, such as `revenue_agent`. Do not reuse a human role or a shared BI service role. Separate identities make the agent's activity easy to find in audit logs and easy to revoke.

Grant agents read access only to the namespaces they need, usually curated or reporting namespaces with well-documented tables. If you publish Ossie semantic models in the catalog, grant read access to the namespaces holding those models as well, so the agent finds metric definitions next to the tables.

Avoid write privileges for agents unless a specific workflow requires them, and then scope writes to a dedicated namespace, such as `sandbox.agents`, that nothing else depends on.

## Handling a reorganization

A worked scenario shows why the domain-first naming rule matters. Start with Pattern 1: one `prod` catalog, domain namespaces, and a `finance_analyst` principal role that holds `curated_reader` and `finance_reporting_reader`.

Now the company reorganizes. Finance analytics moves under a new strategy and planning group, which also absorbs part of the marketing analytics team. The new group needs finance reporting, marketing reporting and a new namespace for planning models.

Here is everything that changes:

1. Create a principal role called `strategy_analyst`.
2. Grant it `curated_reader`, `finance_reporting_reader` and a new `marketing_reporting_reader` catalog role.
3. Create a `planning` namespace with `planning.curated` and `planning.reporting`, and a `planning_writer` catalog role for the group's pipeline.
4. Move the affected people from `finance_analyst` or `analyst` to `strategy_analyst` in your identity provider's group mapping.
5. After a transition window, remove `finance_analyst` if nobody holds it anymore.

Here is everything that does not change: every table name, every namespace path, every engine configuration, every dashboard query and every agent tool definition. The data stayed where it was. Only identity mappings moved.

Compare that with a layout where the catalog was named `finance_team`. The reorganization then raises an uncomfortable choice. Either keep a catalog named after a team that no longer exists, which confuses everyone who joins later, or rename it and break every query that references it. Many companies end up living with the stale name for years, which is a quiet tax on everyone who reads the catalog.

The same logic handles acquisitions. An acquired company's data lands in a new catalog if it has separate storage, or in new domain namespaces if it does not. Its people get principal roles that grant the access they need. Nothing in the existing layout moves.

## Managing all of this as code

Every command in the CLI walkthrough should live in a repository, not in someone's shell history. Treat the catalog layout and grants as configuration, reviewed in pull requests and applied by automation.

A practical setup stores the desired state in a small file per catalog: namespaces, catalog roles with their privileges, and grants from catalog roles to principal roles. A reconcile job compares that file with the live catalog and applies the difference. The Polaris CLI, the Polaris management REST API and infrastructure-as-code tools all work as the apply mechanism.

Configuration as code gives you three things. Access changes go through review. You can rebuild a catalog's access model in a new environment or a new realm in minutes. And you can answer the auditor's question "who can read finance reporting?" by reading a file instead of querying a live system.

Run the reconcile job in report mode on a schedule, even when nobody has changed the file. If the live catalog differs from the repository, someone made a change outside the process. That drift report is one of the cheapest security controls you can add, because it catches emergency grants that were never cleaned up and manual changes made during incidents. Pair it with Polaris event listeners, which publish catalog events such as grants and table changes to a destination like Kafka, so you can see who made an out-of-band change and when.

## Failure modes

These are the patterns that turn a clean design into a tangle.

**Role explosion.** One catalog role per table, or one principal role per person. Hundreds of roles, none reusable. Fix it by granting at the namespace level, grouping tables by sensitivity into namespaces, and using principal roles for job functions instead of individuals.

**Catalogs named after teams.** A reorganization forces table moves. Fix it by naming catalogs and namespaces after data domains and keeping team structure in principal roles.

**Catalog sprawl.** A new catalog for every request. Each one needs its own storage configuration and administration, and engines need to be configured for each. Fix it by defaulting to namespaces and creating catalogs only when storage or administration differs.

**Shared service principals.** Every pipeline uses one principal called `etl`. A compromised job has write access to everything, and audit logs cannot tell jobs apart. Fix it with one principal per workload and narrow principal roles.

**Humans with pipeline power.** Engineers get the same write role their pipelines use, so manual writes to production tables go unnoticed. Fix it by giving humans read access in production by default and granting elevated roles temporarily when needed.

**Grants by hand.** Roles and grants created through ad hoc commands with no record. Six months later nobody knows why a role exists. Fix it with configuration as code and a reconcile job.

**Ignoring external catalogs.** Federated or external catalogs get created for convenience with broad grants, and they become a back door to data that is locked down elsewhere. Apply the same role design to external catalogs as to internal ones.

## Where this is heading

Polaris's access model keeps growing. During 2026 the project added external authorizer integrations with OPA and a beta Apache Ranger integration, chain-aware authorization for views, stronger storage location checks, and multiple storage configurations per catalog. Proposals for data sharing across organizations and for a broader catalog directory were under discussion on the dev list as of mid-2026.

Each of these adds options, not new principles. The two-role design stays the same. Domains still map to catalogs and namespaces. People and services still map to principal roles. What changes is the set of objects you can govern, from Iceberg tables to generic tables, views, semantic models and shared data, and the set of places where policy decisions can be made, from Polaris's own role-based access control to external policy engines.

The organizations that handle those additions easily are the ones that already keep their catalog layout and grants in code, named after data domains, with principal roles that mirror the org chart. New capabilities slot into that structure without a redesign.

## Conclusion

Mapping an organization onto Apache Polaris comes down to a few decisions made carefully. Use realms for hard isolation, catalogs when storage or administration differs, and namespaces for everything else. Name catalogs and namespaces after data domains so reorganizations do not move tables. Use principal roles to model people and services and catalog roles to model capabilities on data, and connect them with grants. Give agents and pipelines their own narrow identities. Keep the whole thing in code.

Pick the pattern that matches your organization, whether a central platform team, domain teams, business units on separate clouds or a multi-tenant product, and start with the smallest set of roles that covers it. You can always add a role later. Removing one that hundreds of grants depend on is a much harder job.

## Keep Going

If this piece was useful, I have written a lot more on Apache Polaris and catalog design. *Apache Polaris: The Definitive Guide* (O'Reilly) covers realms, catalogs, the principal and catalog role model, credential vending and operations in depth. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
