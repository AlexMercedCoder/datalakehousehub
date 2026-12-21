---
title: "Who Owns the Metric? An Operating Model for Governing Apache Ossie Semantic Models"
description: "An operating model for governing Apache Ossie semantic models: four roles, three metric tiers, repository layout, CI rules, publishing and breaking changes."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - apache-ossie
  - governance
  - semantic-layer
  - metrics
  - teams
slug: "governing-apache-ossie-semantic-models"
draft: false
image: "/images/blog.png"
---

Two vice presidents walk into a quarterly review with different numbers for active customers. Sales counts anyone with an open contract. Product counts anyone who logged in during the last 30 days. Both numbers come from the same lakehouse. Both are defensible. The meeting spends 40 minutes on which one is right and zero minutes on what to do about churn.

Apache Ossie does not fix that meeting. Ossie gives you a portable, machine-readable way to write down a metric definition. It does not decide which definition wins, who gets to change it, or how a change reaches every tool and agent that depends on it. Those are organizational questions, and they need an operating model.

This article lays out one. It covers the roles you need, how to tier metrics so governance effort goes where it matters, how to lay out the repository, what CI should check, how to publish models to a catalog such as Apache Polaris, and how to change or retire a metric without breaking a hundred dashboards. It assumes you know what an Ossie document contains. If not, read the DataLakehouseHub explainer on what Apache Ossie is first. For the technical side of storing models in Polaris, see the IcebergLakehouse.com article on putting semantic models in the open catalog. This piece stays on the people and process.

A disclosure: I work at Dremio, now part of SAP. Dremio contributes to Ossie and Polaris and sells a semantic layer. Nothing in this operating model depends on any vendor's product.

## Why the format does not solve agreement

A portable format solves transport. Once a metric lives in an Ossie file, every tool that reads Ossie gets the same definition. That removes a whole class of drift: the copy in the BI tool that someone forgot to update, the agent prompt with a hand-typed formula, the notebook with its own version of revenue.

Transport was never the only problem. Most metric disputes come from three other sources.

**Legitimate disagreement.** Sales and product both have good reasons for their definition of active customer. The answer is often two metrics with clear names, not one winner.

**Unclear authority.** Nobody knows who can approve a change to net revenue. So either nobody changes it and it goes stale, or everybody changes it and it drifts.

**Invisible impact.** A small change to a filter shifts a metric by two percent. Nobody knows which reports, models or agents depend on it until a finance analyst notices at month end.

An operating model answers those three problems with names, rules and automation. Ossie makes the automation part far easier, because the definitions are now plain text that CI can validate and diff.

## The roles

Keep the roles few and the responsibilities sharp. Four roles cover most organizations.

**Metric owner.** A business leader accountable for what a metric means. The CFO's team owns net revenue. The head of customer success owns churn. The owner decides definition disputes and approves semantic changes. Owners do not write YAML.

**Model steward.** An analytics engineer who maintains one domain's Ossie model. The steward translates the owner's decisions into datasets, fields, metrics and relationships, writes the `ai_context`, and keeps parity tests passing. Each domain has one primary steward and one backup.

**Platform owner.** The data platform team that runs the repository, CI, the catalog and the publishing pipeline. The platform owner does not decide what metrics mean. It decides how changes flow, enforces the checks, and keeps the catalog and the repository in sync.

**Consumers.** BI developers, data scientists, application teams and agent builders who read models. Consumers propose changes and new metrics. They do not merge changes to governed metrics.

Here is how those roles split the work on the common tasks.

| Task | Metric owner | Model steward | Platform owner | Consumer |
|---|---|---|---|---|
| Propose a new metric | Consulted | Responsible | Informed | Responsible |
| Approve a definition change | Accountable | Responsible | Informed | Consulted |
| Write and review YAML | Informed | Responsible | Consulted | Consulted |
| Maintain parity tests | Informed | Responsible | Consulted | Informed |
| Run CI and publishing | Informed | Consulted | Responsible | Informed |
| Deprecate a metric | Accountable | Responsible | Responsible | Informed |

The split that matters most is between owner and steward. Business people decide meaning. Engineers encode it. When those two jobs blur, either engineers make business decisions they should not make, or business people edit YAML they do not understand.

## Tier your metrics

Governing every metric the same way fails in both directions. Too heavy, and nobody can add a metric without a committee. Too light, and the board deck runs on unreviewed logic. Tiering fixes this.

**Tier 1: Certified.** The metrics that appear in financial reporting, board materials, regulatory filings and customer-facing numbers. Usually 20 to 50 of them. Every change needs owner approval, steward review, passing parity tests and a published change note. Agents should prefer these by default.

**Tier 2: Domain.** Metrics a single team relies on for its own decisions. Marketing's cost per lead. Support's first response time. Changes need steward review and passing validation. The domain's owner is informed, not required to approve each change.

**Tier 3: Exploratory.** New or experimental metrics. Anyone on the team can add them with a basic validation pass. They expire after a set period, such as 90 days, unless someone promotes them to Tier 2.

Ossie does not have a tier key, and it does not need one. Encode the tier in your repository structure and in a small registry file, which the next section describes. You can also mention the tier in `ai_context` so agents know how much to trust a metric. A line such as "Certified finance metric, prefer this over similar metrics" changes agent behavior in a useful way.

## Repository layout

Put Ossie models in git. One repository for all governed models works for most organizations, with directories per domain.

```text
semantic-models/
  registry.yaml
  CODEOWNERS
  finance/
    finance.ossie.yaml
    tests/
      net_revenue_by_region.sql
      net_revenue_by_region.expected.csv
  customer/
    customer.ossie.yaml
    tests/
      active_customers_by_month.sql
      active_customers_by_month.expected.csv
  marketing/
    marketing.ossie.yaml
  exploratory/
    growth-experiments.ossie.yaml
  ci/
    lint_rules.py
```

Each file and folder has a job.

**One model per domain.** Ossie documents hold one model each, with datasets, relationships and metrics. A domain-sized model stays readable and keeps ownership clear. Cross-domain metrics live in the domain of their owner and reference datasets from the shared tables they need.

**A tests folder per domain.** Each certified metric gets at least one parity test: a SQL query and its expected result on a frozen snapshot. Iceberg's time travel makes frozen snapshots easy, because the test can query a table as of a specific snapshot ID and get the same rows every time.

**An exploratory folder.** Tier 3 metrics live apart from governed ones. That keeps review rules simple. Anything in `exploratory/` gets light checks. Anything elsewhere gets full checks.

**CODEOWNERS.** Git hosting platforms use this file to require approval from specific people for specific paths. Map each domain folder to its stewards, and map certified models to the owner's delegate as well.

```text
/finance/        @finance-stewards @finance-metric-owners
/customer/       @customer-stewards @cs-metric-owners
/marketing/      @marketing-stewards
/exploratory/    @analytics-engineering
/ci/             @data-platform
```

**registry.yaml.** Ossie describes metrics, not their governance. A small registry file holds the governance metadata Ossie leaves out: owner, steward, tier, review date and consumers.

```yaml
metrics:
  finance.net_revenue:
    tier: certified
    owner: vp-finance-operations
    steward: finance-stewards
    review_by: 2027-06-30
    known_consumers:
      - exec-dashboard
      - revenue-agent
      - board-pack
  customer.active_customers_contract:
    tier: certified
    owner: vp-sales-operations
    steward: customer-stewards
    review_by: 2027-03-31
  customer.active_customers_usage:
    tier: certified
    owner: vp-product
    steward: customer-stewards
    review_by: 2027-03-31
```

Notice the two active customer metrics. The dispute from the opening gets resolved by naming both, giving each an owner, and writing `ai_context` that tells agents when to use which. That is usually the right answer to legitimate disagreement.

## The change lifecycle

Every change to a governed model follows the same path. Write it down and make CI enforce it.

**1. Propose.** Anyone opens an issue or a draft pull request describing the change: the metric, the reason, the expected impact. For certified metrics, the proposal names the owner.

**2. Encode.** The steward writes the change in the Ossie file and updates `ai_context`, descriptions and tests to match.

**3. Validate.** CI checks the file against the Ossie JSON Schema for your pinned spec version, then runs your own lint rules.

**4. Test.** CI runs parity tests for every metric in the changed model. For an intended change in a number, the steward updates the expected result in the same pull request, so the diff shows the business impact in plain numbers.

**5. Approve.** CODEOWNERS rules require the right approvals for the path. Certified metrics need the owner's delegate.

**6. Publish.** On merge, the platform pipeline publishes the model to the catalog and regenerates any tool-specific configurations.

**7. Announce.** The pipeline posts a change note listing the metrics that changed, the expected numeric impact from the tests, and the known consumers from the registry.

Step four is the one that makes this work. When a pull request shows that net revenue for the third quarter moves from 41.2 million to 40.9 million because of a refund rule change, the owner approves or rejects a number, not a YAML diff.

### What a good change note looks like

The announce step is easy to skip and costly to lose. Consumers who learn about a change from a broken dashboard stop trusting the process. A generated change note fixes that. Here is the shape of one.

```text
Semantic model change: finance (merged 2027-01-14)

Changed metric: finance.net_revenue (certified)
Owner: vp-finance-operations    Steward: finance-stewards
Change: marketplace fees now subtracted from revenue
Reason: aligns with revised revenue recognition policy

Measured impact on frozen test snapshot:
  Q3 2026 net revenue   41.2M -> 40.9M  (-0.7%)
  Q4 2026 net revenue   43.8M -> 43.4M  (-0.9%)

Known consumers notified: exec-dashboard, revenue-agent, board-pack
Spec version: Ossie 0.3.0
```

Everything in that note comes from data the pipeline already has: the git diff, the registry, and the parity test results. Nobody writes it by hand. A consumer reading it learns what changed, why, by how much, and who to ask, in under a minute.

## What CI should check

Schema validation is the floor. It proves the file is well-formed Ossie. Your own lint rules turn the operating model into code. Here is a practical set.

**Every dataset has a primary key.** The spec makes `primary_key` optional. Your rules should not. Without keys, consuming tools cannot detect fan-out joins.

**Every relationship states cardinality.** The spec defaults to ManyToOne when cardinality is missing. A wrong default inflates sums silently. Require it explicitly.

**Every certified metric has `ai_context` and a description.** Agents read `ai_context`. Humans read descriptions. Certified metrics need both.

**Certified metrics use no nonportable extensions.** A certified metric that depends on one vendor's extension is not portable, which defeats the purpose of certifying it in Ossie. Allow extensions on Tier 2 and Tier 3, and flag them.

**Every certified metric has a parity test.** Check the registry against the tests folder and fail the build if a certified metric has no test.

**Every metric in the model appears in the registry.** Unregistered metrics in governed folders have no owner. Fail the build or move them to exploratory.

**Exploratory metrics have not expired.** Compare the creation date to the expiry window and fail or warn when a Tier 3 metric outlives it.

A minimal pipeline definition in GitHub Actions format looks like this.

```yaml
name: semantic-models
on:
  pull_request:
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install tools
        run: pip install pyyaml jsonschema
      - name: Validate against pinned Ossie schema
        run: python ci/validate.py --schema ci/ossie-schema-0.3.0.json semantic-models
      - name: Lint governance rules
        run: python ci/lint_rules.py --registry semantic-models/registry.yaml semantic-models
      - name: Run parity tests
        run: python ci/run_parity.py --catalog "$CATALOG_URI" semantic-models
        env:
          CATALOG_URI: ${{ secrets.CATALOG_URI }}

  publish:
    if: github.ref == 'refs/heads/main'
    needs: validate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Publish models to catalog
        run: python ci/publish.py --catalog "$CATALOG_URI" semantic-models
        env:
          CATALOG_URI: ${{ secrets.CATALOG_URI }}
          CATALOG_CLIENT_ID: ${{ secrets.CATALOG_CLIENT_ID }}
          CATALOG_CLIENT_SECRET: ${{ secrets.CATALOG_CLIENT_SECRET }}
```

Walk through the parts. The workflow runs on every pull request and on merges to main. The validate job pins the Ossie schema file for the spec version you support, so a spec upgrade becomes an explicit change to that file instead of a surprise. The lint step encodes the rules above. The parity step queries frozen snapshots through your engine and compares results to the expected files. The publish job runs only on main, only after validation passes, and uses catalog credentials stored as secrets. The scripts themselves are short Python programs. The Ossie project ships a Pydantic-based Python SDK that parses documents into typed objects, which keeps lint rules readable.

## Publishing to the catalog

The repository is where people review definitions. The catalog is where tools and agents find them. Keep the two in sync with one direction of flow: git to catalog, never the reverse.

Apache Polaris added semantic models as a first-class catalog entity during 2026. A model lives in a namespace, alongside the tables it describes, and Polaris exposes create, list, load, update and drop operations under a Polaris-specific REST path. Updates carry an entity version for optimistic concurrency, so two publishers cannot overwrite each other without noticing. The feature sits behind a configuration flag and carries a beta label as of late 2026, so check the docs for your Polaris release before you build on it.

That design gives governance three useful properties.

**One access model.** Polaris applies its existing role-based access control to semantic models. The catalog roles that grant read access to finance tables also grant read access to the finance model. You do not maintain a second permission system for definitions.

**Co-location.** An agent that lists tables in the `finance` namespace finds the finance model in the same place. Discovery follows data.

**Controlled writers.** Only the publishing pipeline's service principal gets permission to create or update models. Humans and agents get read access. That makes git the only path to change a published model, which is exactly what the operating model needs.

If your catalog does not support semantic models yet, publish the Ossie files to object storage next to your tables, with a predictable path per namespace, and point consumers there. The flow stays the same: git, CI, publish, read.

## Resolving definition disputes

Disputes like the active customer fight in the opening need a written protocol, or they get settled by whoever is most senior in the room. A short protocol works better.

**Step 1: State both definitions in SQL.** The stewards for each side write their version as an Ossie metric expression in a draft pull request. Prose definitions hide disagreements. SQL exposes them. Half of disputes end here, because the two sides discover they disagree about a filter nobody had written down.

**Step 2: Show the numbers.** Run both versions over the last eight quarters and put the results in the pull request. If they differ by a fraction of a percent, the dispute probably does not matter for decisions, and the owners pick one. If they differ by 20 percent, the two metrics measure different things.

**Step 3: Decide between one metric and two.** When both definitions answer real but different questions, keep both with precise names. `active_customers_contract` and `active_customers_usage` beat a single `active_customers` that half the company misreads. Write `ai_context` for each that says which question it answers.

**Step 4: Escalate only real conflicts.** When two owners claim the same name for different logic and neither accepts a rename, escalate to a named tiebreaker, usually the chief data officer or the CFO for financial metrics. Name the tiebreaker in the operating model document before the first dispute, not during it.

**Step 5: Record the decision.** Put a one-paragraph summary of the reasoning in the metric's description. A future steward who wonders why the usage metric uses 30 days instead of 28 finds the answer next to the definition.

This protocol takes days, not months, and it turns a political argument into a pull request with numbers attached.

## Onboarding a new domain

Rolling the operating model out to the whole company at once overwhelms everyone. Onboard one domain at a time with a fixed sequence.

**Week one: inventory and owners.** List the metrics the domain reports on regularly. Name an owner and a steward. Pick the five to ten metrics that matter most and mark them as candidates for certification.

**Week two: encode.** The steward writes those metrics into the domain's Ossie model with datasets, fields, relationships, primary keys and cardinality. Every candidate gets a description and `ai_context`.

**Week three: test.** The steward writes parity tests against frozen Iceberg snapshots and compares results with the numbers the domain reports today. Mismatches here are valuable. They reveal places where current reports already disagree with each other.

**Week four: certify and publish.** The owner reviews the numbers, approves the definitions, and the pipeline publishes the model to the catalog. Consumers switch to the certified metrics. The registry records the known consumers.

After the first domain, the second goes faster, because the CI rules, scripts and templates already exist. Finance usually goes first, because finance metrics carry the most risk and finance teams already think in terms of controls.

## Versioning and breaking changes

Consumers need to know when a change can break them. Define what counts as breaking and handle it differently.

**Non-breaking changes:** adding a new metric, adding a field, improving a description or `ai_context`, adding a relationship.

**Breaking changes:** renaming or removing a metric or field, changing a metric's expression in a way that changes its value, changing a relationship's columns or cardinality, changing a dataset's source to a table with different grain.

For non-breaking changes, merge and publish. For breaking changes, use an expand and contract approach.

1. **Expand.** Add the new metric next to the old one, for example `net_revenue_v2`, with its own tests. Mark the old one as deprecated in its description and `ai_context`, and name the replacement.
2. **Migrate.** Notify the known consumers listed in the registry. Give them a window, such as one full reporting cycle, to switch.
3. **Contract.** Remove the old metric after the window closes and after usage logs show nobody still queries it.

Ossie has no deprecation key in the current draft, so the `ai_context` text does the work for agents. A line such as "Deprecated. Use net_revenue_v2, which excludes marketplace fees" stops an agent from picking the old metric even before you remove it.

Track the Ossie spec version separately from your model versions. A spec upgrade, such as moving from one pre-1.0 release to the next, is a platform change owned by the platform team. It runs in a branch, updates the pinned schema, fixes any structural changes across every model, and passes every parity test before merge.

## Measuring the governance program

If you cannot measure the program, it degrades quietly. Track a handful of numbers.

**Time to merge for certified changes.** If certified changes take weeks, people route around the process and build shadow metrics. Aim for days.

**Parity failures caught in CI.** A healthy number is above zero. It means the tests catch real problems before they reach dashboards.

**Nonportable extension count.** The total number of extension entries across governed models. A falling count means models are getting more portable.

**Metrics past their review date.** Certified metrics need periodic review because business rules change. A growing backlog means owners are disengaged.

**Certified coverage of top questions.** Take the 50 questions executives and agents ask most often and check how many a certified metric answers directly. Low coverage means the certified tier is missing metrics people actually use, and the gap gets filled with ad hoc SQL.

**Agent metric choice.** If your agent platform logs which metrics agents use, compare that against certified metrics. If agents keep choosing exploratory metrics for financial questions, your `ai_context` needs work.

## Failure modes

Governance programs fail in a few predictable ways. Watch for these.

**The committee bottleneck.** Every change needs a meeting. Requests pile up. Teams create metrics in their BI tools instead, and you are back to drift. Fix it by tiering harder, keeping certified small, and letting stewards approve Tier 2 changes without owners.

**The rubber stamp.** Owners approve every pull request without reading it, because a YAML diff means nothing to them. Fix it by putting numeric impact from parity tests in the pull request description. People read numbers.

**Shadow metrics.** A consumer defines a metric locally because the governed one does not fit. Fix it by making it easy to propose a new metric in the exploratory tier, and by having agents and tools prefer certified metrics through `ai_context`.

**Orphaned models.** A steward leaves the company and nobody maintains the domain. Fix it by requiring a backup steward for every domain in the registry and failing CI when a steward account no longer exists.

**Catalog drift.** Someone updates a model directly in the catalog through an API, bypassing git. Fix it with permissions. Only the publishing pipeline gets write access to semantic models in the catalog.

**Spec churn fatigue.** Ossie is pre-1.0, and its first Apache release is 0.3.0-incubating. Structural changes between minor versions are allowed. Teams that upgrade casually break models. Fix it by pinning the schema and treating spec upgrades as planned platform work.

## Where this is heading

Two areas of Ossie and Polaris work will change this operating model over the next year.

**Better catalog discovery.** Today a client lists models in a namespace or loads one by name. Lookups such as "which models describe this table" are on the community's list of open questions. When they land, impact analysis gets easier, because the catalog can tell you every model that depends on a table you plan to change.

**A semantic query interface.** Once agents and BI tools request metrics through a standard interface instead of generating SQL, usage logging moves into the semantic runtime. That gives you real consumer lists for every metric, which replaces the hand-maintained `known_consumers` field in the registry.

Neither change alters the core of the model. Owners decide meaning. Stewards encode it. CI enforces rules. The catalog publishes. Consumers read.

## Conclusion

Apache Ossie turns metric definitions into portable, reviewable text. That is a big step, and it does not settle arguments by itself. The organization still has to decide who owns each metric, how changes get approved, and how a change reaches every consumer.

A small operating model handles that. Four roles: owner, steward, platform, consumer. Three tiers: certified, domain, exploratory. One repository with a registry for the governance data Ossie leaves out. CI that validates the schema, enforces your own rules, and shows the numeric impact of every change. A catalog such as Polaris that publishes models next to tables under the same access control. And an expand and contract process for breaking changes.

Start with your certified tier. Pick the 20 metrics that cause the most arguments, write them in Ossie with owners, tests and `ai_context`, and run them through this process for one quarter. The arguments do not disappear. They move from the quarterly review into a pull request, where they belong.

## Keep Going

If this piece was useful, I have written a lot more on catalogs and governance in the open lakehouse. *Apache Polaris: The Definitive Guide* (O'Reilly) covers Polaris's access control model, catalog design and operations in depth, which is the foundation for publishing governed semantic models. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
