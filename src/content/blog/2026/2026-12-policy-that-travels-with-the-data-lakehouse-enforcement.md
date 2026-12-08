---
title: "Policy That Travels With the Data: Storage-Layer and Engine-Layer Enforcement for Lakehouse Access"
description: "Where lakehouse access policy should live: engine, catalog, storage or split, compared against AWS Data Grants and a two-tier setup you can build today."
date: 2026-12-07T09:00:00Z
author: "Alex Merced"
tags:
  - Data Lakehouse
  - Governance
  - Security
slug: "policy-that-travels-with-the-data-lakehouse-enforcement"
draft: false
image: "/images/blog.png"
---

Lakehouse access policy usually lives in the engine or the catalog, so a second engine can bypass it. AWS Data Grants, described in the December 2, 2026, re:Invent keynote, stores the policy with the data instead: storage enforces coarse checks, a trusted engine enforces row and column rules. This piece compares that two-tier model with catalog-centric and engine-centric enforcement.

The promise of an open lakehouse is that any engine can read your tables. Spark for pipelines, Trino or Dremio for BI, DuckDB on a laptop, Flink for streaming, and now AI agents with their own query tools. That promise is also the governance problem. Every engine that can read the data is an engine that has to enforce the rules.

Most teams discover this the hard way. They define a row filter in one engine so the EMEA sales team only sees EMEA rows. Then someone points a different engine at the same files. No row filter. The policy lived in the first engine, and the second never heard of it.

Andy Warfield made this point on stage at re:Invent. Access control at the storage layer covers everything but can say little. Access control in an engine or catalog can say a lot but only covers that engine. His question was the one every lakehouse architect has asked: why can't you say who is allowed to access what data, in one place?

AWS's answer, an early construct called Data Grants, is not a shipping product. It is a useful prompt to step back and look at the four places lakehouse policy can live, what each one can enforce, and what each one lets a second engine skip. That is what this article does.

Disclosure: I work at Dremio, which builds a lakehouse query engine with its own access controls and contributes to Apache Polaris.

## The Bypass Problem in Multi-Engine Lakehouses

The core issue is simple to state. A policy only protects data from requests that pass through the component enforcing it.

In a single warehouse, everything passes through one engine, so engine-level policy covers everything. In a lakehouse, data sits in object storage as Parquet files described by Iceberg metadata. Any process with storage credentials can read those files directly. If the policy lives above storage, any path that reaches storage without passing through the policy layer bypasses it.

There are three common bypass paths:

- **A second engine.** A team adds a new engine that reads the same catalog but does not implement the first engine's policies.
- **Direct file access.** A notebook or script with storage credentials reads Parquet files without going through any engine or catalog.
- **Exports and copies.** Data copied into another system arrives without the policy that governed it at the source.

AI agents make all three more likely. An agent with a generic SQL tool and storage access does not know which engine a human analyst is supposed to use. It uses whatever its tools reach. For how to design agent access so it goes through the governed path, see [Guardrails for AI on Company Data](https://iceberglakehouse.com/posts/guardrails-ai-company-data/).

## Four Places Policy Can Live

Every lakehouse access policy is enforced in one of four places, or a combination.

### 1. Engine-centric enforcement

The query engine evaluates policy at query time. Row filters, column masks and grants are defined in the engine and applied as it plans each query. Warehouses and many lakehouse engines have rich policy models of this kind, and plugin frameworks like Apache Ranger extend the same idea across several engines.

**What it can enforce:** Almost anything. Row filters based on user attributes, dynamic masking, policies on views, purpose-based access.

**What a second engine bypasses:** Everything. Policy defined in engine A does not exist in engine B unless both read it from a shared source and both implement it the same way.

### 2. Catalog-centric enforcement

The catalog decides who can see which tables, and it controls access to storage through credential vending. In an Iceberg REST catalog like Apache Polaris, an engine asks the catalog to load a table. The catalog checks the principal's privileges, then returns metadata and, optionally, short-lived storage credentials scoped to that table's location. Engines without the right privileges never get credentials.

**What it can enforce:** Table-level and namespace-level access, for every engine that goes through the catalog. Catalogs increasingly carry richer policy too, including integrations with external policy engines. Polaris's approach to identity federation and external policy decisions is covered in [Polaris External Credential Mode](https://iceberglakehouse.com/posts/polaris-external-credential-mode-identity/).

**What a second engine bypasses:** Nothing at table level, as long as storage itself only trusts the catalog's vended credentials. Row and column rules are the gap. A vended credential grants access to files, and files contain all rows and columns. The catalog can tell an engine "apply this row filter," but it cannot make an untrusted engine comply.

### 3. Storage-centric enforcement

Object storage permissions, such as IAM policies and bucket policies, decide who can read which objects and prefixes.

**What it can enforce:** Object-level and prefix-level access, for everything, because every read touches storage. Nothing bypasses storage.

**What a second engine bypasses:** Nothing at object level. But object level is coarse. A Parquet file holds many rows and columns. Storage cannot say "only rows where region equals EMEA" because it does not understand what is inside the file.

### 4. Split enforcement

Policy is stored in one place and enforced in two tiers. Storage handles what it can understand, whole-object access. For finer rules, storage refuses direct access and sends the client to an engine trusted to apply the fine-grained rules and return only permitted data.

This is the model AWS showed as Data Grants. It is also the logic behind several existing designs where a central service authorizes, storage only trusts certain engines, and those engines apply row and column filters on everyone's behalf.

**What it can enforce:** Coarse rules everywhere, fine rules through trusted engines.

**What a second engine bypasses:** Nothing, if storage is configured to refuse every untrusted path for data under fine-grained rules. The cost is that untrusted engines lose direct access to that data entirely.

## How AWS Data Grants Works, as Shown

The details come from the keynote recaps by AWS's Builder Center and by attendees who covered the stream live. AWS has not published a product page for it, and the recaps all describe it as early.

- A grant is stored as policy at the data in Amazon S3, which Andy Warfield compared to a file permission.
- When a grant allows full access to an object, S3 serves the read directly. The demo showed DuckDB reading a Parquet file from S3 as a coworker, with S3 checking a grant of "all columns" and admitting the read.
- When a grant is finer, such as one column, S3 refuses the direct read and points the client to the engines the data owner trusts. In the demo that was Amazon Athena, which returned only what the grant allowed.
- Andy summarized it as "storage is the data perimeter."
- AWS plans to open-source the policy language as a reference in early 2027 and roll grants into its services gradually during 2027.
- It is distinct from the existing data grants feature in AWS Data Exchange.

The interesting design choice is the redirect. Storage does not need to understand the fine-grained rule. It only needs to know whether a request can be served whole. If not, it sends the client to someone who can serve it safely. That keeps storage simple and lets the policy itself stay in one place.

The open question is the policy language. A policy stored with the data only helps multi-engine lakehouses if every engine and catalog can read it. AWS's plan to publish the language as an open reference is the part to watch. If it becomes a shared standard, other storage systems and engines can adopt it. If it stays tied to one provider's services, it becomes another engine-specific policy model with a storage-layer front door.

## What Each Placement Can and Cannot Enforce

Here is the comparison in one table. "Covers all engines" means the rule holds no matter which engine or tool the request comes through.

| Capability | Engine-centric | Catalog-centric with vended credentials | Storage-centric | Split (storage plus trusted engine) |
|---|---|---|---|---|
| Table and namespace access | Yes, in that engine | Yes, all engines through the catalog | Yes, by prefix | Yes |
| Row filters | Yes, in that engine | Only through engines that honor them | No | Yes, through trusted engines |
| Column masking | Yes, in that engine | Only through engines that honor them | No | Yes, through trusted engines |
| Covers all engines | No | Yes for tables, no for rows and columns | Yes, coarse only | Yes |
| Direct file access by untrusted tools | Bypasses it | Blocked without vended credentials | Governed by object permissions | Blocked for fine-grained data |
| Policy defined in one place | No, per engine | Yes | Yes, but coarse | Yes |
| Cost to untrusted engines | None | None for permitted tables | None | Lose direct access to fine-grained data |

Two lessons come out of that table.

First, no single placement covers everything. Engine-centric is expressive but not universal. Storage-centric is universal but not expressive. Catalog-centric with vended credentials gets table-level access right across engines, which handles a large share of real requirements, but row and column rules still depend on engines cooperating.

Second, the split model is not new in principle. It is what you get when you combine catalog-centric table access with a rule that fine-grained data is only reachable through trusted engines. What Data Grants adds is a proposal to store that policy at the data and have storage itself do the routing.

## Trust: Which Engines Count, and Who Decides

Every split model depends on a list of trusted engines. That list is a policy decision with real consequences.

A trusted engine is one the data owner relies on to apply row and column rules correctly and to return only permitted data. To earn that trust, an engine needs:

- **Correct policy evaluation.** It reads the same policy language and evaluates it identically. That includes edge cases like NULL handling in filter predicates.
- **Isolation.** A user cannot bypass the filters through engine features such as direct file reads, user-defined functions, or reading spilled intermediate data.
- **Identity propagation.** The engine knows who the end user is, not just which service account the engine runs as.
- **Audit.** It records what it returned and to whom.

In practice, the trusted list tends to be short. Managed engines from the storage provider are on it by default. Self-hosted open source engines are only trusted if you control their configuration and deployment. A user's laptop is never trusted for fine-grained data.

That is the trade a split model forces. The more engines you trust, the more flexible your lakehouse and the larger your attack surface. The fewer you trust, the more fine-grained data funnels through a small set of services. For multi-engine lakehouses built on open formats, the question to ask of any split design is whether the trusted list can include engines from more than one vendor. A design that only trusts the storage provider's own engines for fine-grained data trades the openness of the format for the convenience of the policy.

Views add one more layer. If a view hides columns from its consumers, every engine that resolves the view must check permissions on the underlying tables the right way. How that works in an open catalog is covered in [Chain-Aware View Authorization in Apache Polaris](https://datalakehousehub.com/blog/iceberg-view-authorization-polaris-chain-aware/).

## Identity Propagation: The Requirement Under Every Model

Every placement above assumes the enforcing component knows who is asking. That assumption fails more often than any policy rule does.

A typical lakehouse request passes through several hops. A user opens a dashboard. The BI tool queries an engine with a service account. The engine loads a table from the catalog with its own credentials. If the end user's identity is lost at the first hop, every later layer sees the service account. Row filters keyed on the user's region then apply the service account's region, or none at all.

AI agents add a hop. An agent acts for a user, but it often holds its own credentials. If the agent's identity reaches the catalog instead of the user's, the agent gets whatever the agent's role allows, which is usually more than any single user is allowed.

Three practices keep identity intact:

1. **Pass the end user through, not just the service.** Engines that support per-user sessions, such as Iceberg REST clients with a session context, should carry the user's token or a delegated token to the catalog. OAuth 2.0 token exchange exists for this pattern.
2. **Give agents delegated identities.** An agent acting for a user should present a credential that says "this agent, acting for this user," and the policy should evaluate the user's rights, narrowed by what the agent is allowed to do.
3. **Log both identities.** Audit records should capture the service or agent and the end user. Without both, an investigation cannot tell whether a rule failed or the identity did.

Data Grants, catalogs and policy engines all depend on this. A policy stored perfectly at the data still applies to the wrong person if identity drops at the BI tool.

## A Two-Tier Setup You Can Build Today

You do not need to wait for Data Grants to get most of the benefit. Here is a pattern that works now with an Iceberg REST catalog, vended credentials and an external policy engine.

**Tier 1: storage trusts only the catalog.** Raw table locations are not readable by human or service identities directly. Only the catalog's role can read and write them, and engines get access only through short-lived credentials the catalog vends per table. On AWS, a bucket policy enforces it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyDirectAccessExceptCatalogVending",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::lake-warehouse/finance/*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::111122223333:role/catalog-vending-role",
            "arn:aws:iam::111122223333:role/table-maintenance-role"
          ]
        }
      }
    }
  ]
}
```

The statement denies object reads and writes under the `finance/` prefix to every principal except two roles: the role the catalog assumes to mint vended credentials, and a maintenance role for compaction. Vended credentials are session credentials of the catalog's role, scoped down to one table's prefix, so they pass the condition. A notebook with its own IAM role does not. That closes the direct-file bypass for this prefix.

**Tier 2: fine-grained rules through trusted engines.** For tables with row or column rules, the catalog only vends credentials to engines on the trusted list. Those engines ask a policy engine what to filter. Here is a minimal decision in Open Policy Agent's Rego language:

```rego
package lakehouse.finance

import rego.v1

default allow_full_table := false

# Full-table reads only for the finance admins group.
allow_full_table if {
    "finance-admins" in input.user.groups
}

# Everyone else in finance gets a row filter by region.
row_filter := sprintf("region = '%s'", [input.user.region]) if {
    not allow_full_table
    "finance" in input.user.groups
}

# Mask salary for anyone outside HR.
masked_columns contains "salary" if {
    not "hr" in input.user.groups
}
```

The catalog or trusted engine sends the user's identity and the requested table as `input`. The policy returns whether full access is allowed, a row filter to apply otherwise, and columns to mask. The trusted engine applies the filter and masks before returning results. Untrusted engines never get credentials for this table, so they never see the files.

That is a split model built from parts available today. What it lacks, compared with the Data Grants vision, is a policy stored at the data itself and storage that routes requests by policy. Here, the catalog and the bucket policy together do the routing. For governance patterns that keep these policies versioned and reviewed like code, see [Policy as Code for Lakehouse Governance](https://iceberglakehouse.com/posts/2026-05-24-policy-as-code-governance/) and [Governance-as-Code for the Lakehouse](https://iceberglakehouse.com/posts/governance-as-code-lakehouse-rest-catalog/).

## A Decision Table by Organization Shape

Which placement fits depends on how many engines you run and how sensitive your data is.

**One primary engine, low sensitivity.** Engine-centric policy is fine. Keep it simple. Make sure storage access is restricted to that engine so it stays the only path.

**Several engines, mostly table-level rules.** Catalog-centric with vended credentials. Lock storage to the catalog. This covers most analytics organizations, because most access rules are really table and namespace rules. The Iceberg access control model is covered in the [Iceberg Access Control knowledge base entry](https://iceberglakehouse.com/iceberg/iceberg-access-control/), and credential scoping per cloud in [How Iceberg Catalogs Hand Engines Storage Access](https://iceberglakehouse.com/posts/iceberg-vended-credentials/).

**Several engines, real row and column rules.** Split enforcement. Catalog-centric for tables, plus a trusted-engine path for fine-grained data, with a shared policy engine so rules are defined once. Accept that untrusted engines lose direct access to the sensitive tables.

**Regulated data with strict audit.** Split enforcement, a short trusted list, and remote signing or similar controls instead of vended credentials where policy requires that storage never hands out credentials at all.

**Heavy AI agent usage.** Split enforcement, with agents treated as untrusted clients that must go through a trusted engine or a governed semantic layer. Agents should not hold storage credentials. For how agent traffic can be controlled at the gateway, see [The Agent Gateway Control Matrix](https://datalakehousehub.com/blog/agent-gateway-control-matrix/).

## A Migration Path From Engine-Centric to Split

Most teams start engine-centric, because that is where the first policies get written. Moving to a split model does not require a big rewrite. Here is an order that keeps risk low.

1. **Inventory the rules.** Export every grant, row filter and mask from every engine. Group them into table-level rules and fine-grained rules. In most estates, table-level rules are the large majority.
2. **Move table-level rules to the catalog.** Recreate them as catalog grants on namespaces and tables. Turn on credential vending for those tables.
3. **Lock storage to the catalog.** Apply bucket or container policies that deny direct access except through the catalog's vending role, one prefix at a time. Start with the least-used prefix so you find broken jobs early.
4. **Pick the trusted engines.** For tables with fine-grained rules, choose which engines are allowed to receive credentials. Configure the catalog to vend only to them for those tables.
5. **Centralize the fine-grained rules.** Move row filters and masks into a shared policy engine that the trusted engines call, so each rule exists once.
6. **Remove the old engine rules.** Only after the new rules are verified, delete the per-engine copies. Two copies of a rule drift apart.
7. **Test the bypass paths.** Try to read a protected table from an untrusted engine, from a notebook with direct storage credentials, and through an agent tool. Each attempt should fail or return filtered data.

Each step is reversible on its own, and each one closes a specific bypass. Teams that stop after step 3 have already removed the most common leak, direct file access around the catalog.

## Failure Modes

These are the ways each placement fails in practice.

**Engine-centric drift.** The same rule is defined in three engines and edited in two. Users get different answers depending on which engine they ask. The fix is a single source of policy that engines read, not copies.

**Leaky storage.** A catalog-centric design where storage still trusts broad roles, such as an analyst role with read access to the whole bucket. Vended credentials do not help if users have their own direct access. Audit bucket policies and IAM roles for paths around the catalog.

**Filter predicates with gaps.** A row filter like `region = 'EMEA'` silently excludes rows where region is NULL. Whether that is intended depends on the policy. Test filters with NULLs and unexpected values.

**Trusted engine misconfiguration.** A trusted engine that allows user-defined functions or direct file reads undermines the trust. Review what users can do inside trusted engines, not just whether the engine is on the list.

**Policy language lock-in.** Rules written in one vendor's policy language only work where that language is supported. Prefer open policy languages and catalogs that can call external policy engines.

**Exports.** Every design breaks when data leaves. A trusted engine returns filtered rows to a user, who exports them to a spreadsheet. Policy enforcement ends at the boundary of the systems that implement it. Data classification and downstream controls handle the rest.

## Questions to Ask of Any Policy Design

Whatever you build or buy, these questions expose the gaps fast:

1. If someone adds a new engine tomorrow, which rules does it enforce on day one?
2. Can any human or service identity read table files without going through the catalog?
3. Where is each row filter defined, and how many copies exist?
4. Which engines are trusted for fine-grained data, and who approved that list?
5. Does the end user's identity reach the component that evaluates policy?
6. Can the policy language be read by engines from more than one vendor?

## What to Watch

Three developments will shape this area in 2027.

**AWS's open policy language.** If AWS publishes the Data Grants policy language as an open reference in early 2027, as planned, look at whether it can express what your current engine policies express, and whether catalogs and engines outside AWS adopt it.

**Catalog-level policy in open catalogs.** Open catalogs are moving toward carrying richer policy and passing it to engines. The direction of Apache Polaris on policy, from role-based access control toward policy engines and portable policy, is covered in [The State of Apache Polaris in July 2026](https://iceberglakehouse.com/posts/state-of-apache-polaris-july-2026/).

**Standards for policy exchange.** The missing piece across the lakehouse is a shared way for catalogs to describe row and column policy so any compliant engine can enforce it. Whoever defines that in the open, whether through a catalog spec, a policy language or a semantic layer standard, decides how portable governance becomes.

## Conclusion

Lakehouse access policy has four possible homes. Engines can express any rule but only enforce it on their own queries. Storage covers every request but only understands whole objects. Catalogs with vended credentials enforce table-level access across every engine, which covers most real requirements, but row and column rules still depend on engines cooperating. Split enforcement stores policy once, lets storage handle coarse checks, and routes fine-grained requests to trusted engines.

AWS's Data Grants preview is an early version of the split model with the policy stored at the data and storage doing the routing. It is not shipping, and its value for open lakehouses depends on whether its policy language becomes a real shared standard. You can build most of the same protection today: lock storage to your catalog, vend scoped credentials, keep a short list of trusted engines for fine-grained data, and define rules once in a shared policy engine. Then test the bypass paths, because a policy only protects the requests that pass through it.

## Keep Going

If this piece was useful, I have written a lot more on lakehouse governance, catalogs and access control. *Apache Polaris: The Definitive Guide* covers catalog-level access control, credential vending and how an open catalog fits into a multi-engine governance design. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [AWS Builder Center: re:Invent 2026 Data & AI keynote, what was announced](https://builder.aws.com/content/3MxF6Q3oUMigIelb03zsXYkaIxB/aws-reinvent-2026-data-and-ai-keynote-what-was-announced), December 3, 2026
- [re:Invent 2026 Data & AI Keynote, live notes](https://schristoph.online/blog/reinvent-2026-data-ai-keynote-live/), December 2, 2026
- [Classmethod: AWS re:Invent 2026 Data & AI keynote summary](https://dev.classmethod.jp/en/articles/reinvent-2026-data-and-ai-keynote/)
- [Open Policy Agent: Rego policy language](https://www.openpolicyagent.org/docs/latest/policy-language/)
