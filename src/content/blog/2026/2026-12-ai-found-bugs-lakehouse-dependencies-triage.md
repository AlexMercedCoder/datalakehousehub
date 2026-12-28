---
title: "AI-Found Bugs in Your Lakehouse Dependencies: How Platform Teams Should Triage Reports Like Specular's 65 Iceberg Findings"
description: "How platform teams should triage AI-generated bug reports against lakehouse dependencies, from the December 2026 Specular Iceberg findings."
date: 2026-12-28T09:00:00Z
author: "Alex Merced"
tags:
  - ai
  - apache-iceberg
  - open-source
  - dependencies
  - risk-management
slug: "ai-found-bugs-lakehouse-dependencies-triage"
draft: false
image: "/images/blog.png"
---

An AI bug-hunting report against a dependency is a lead, not a verdict. When Specular reported 65 reproduced bugs in Apache Iceberg core in December 2026, maintainers asked for human review and evidence of reachability through real engines. Platform teams should triage such reports by reproduction quality, reachability, upstream status and the operations they actually run.

This piece is the decision half of a two-part treatment. It covers what a platform team does when a machine-generated bug report lands against something it depends on: how to weigh it, when to change operations, and what to ask vendors. The mechanism half lives on IcebergLakehouse.com in [The Iceberg Concurrent Maintenance Hazard Register](https://iceberglakehouse.com/posts/iceberg-concurrent-maintenance-hazard-register/), which explains each Specular finding and gives an operating rule per maintenance job. Read the register for what to change in your schedules. Read this for how to decide whether to change them.

## What Happened in December

On December 19, 2026, Jack Vanlightly published [the results of a Specular run against Apache Iceberg's core module](https://jack-vanlightly.com/blog/2026/12/19/what-i-found-running-specular-on-apache-iceberg-core). Specular is an automated bug finder that uses AI models to derive formal specifications, written in TLA+, from source code. It model-checks those specifications for violations, then turns each violation into a runnable JUnit test against the real code. A finding counts as confirmed when its test reproduces the bug.

The run took 7.5 hours. It reported 65 confirmed bugs: 9 already known upstream and 56 new. One security finding was withheld from the public report for private disclosure. The report rated 39 bugs critical by impact and 4 "risk critical," meaning critical impact plus high likelihood. All 65 affect Iceberg format v3 tables. The worst examples include rows silently coming back after deletion, tables that become permanently unreadable, and a race on REST catalogs where snapshot expiration deletes live data files.

The report was posted to the Iceberg dev list the same day. The maintainer responses over the next two days are as instructive as the report itself.

## How the Maintainers Responded

Three responses on [the dev-list thread](https://www.mail-archive.com/dev@iceberg.apache.org/msg16311.html) frame the problem.

Gianluca Graziadei put the numbers in context. Only 4 findings rate critical once likelihood is factored in. 24 concern liveness or hygiene, such as orphaned files and spurious aborts, rather than wrong data. Around 14 cluster around REST requirements and caching. Whether the findings are reachable through Spark, Flink or Trino is unknown, because the run analyzed core only. And one of the most severe findings, the expiration race, looks more like a gap in the REST specification than a bug in core code.

Russell Spitzer was blunter. In his reply he wrote that he generally finds AI-generated reports "not very worthwhile unless a human has actually reviewed them." He said that in past AI-contributed security reports, 95 to 100 percent of the bugs fell outside the project's security boundary. He has triaged about 80 such reports by hand, and none reached the level of a CVE, a Common Vulnerabilities and Exposures record.

Prashant Singh agreed with Spitzer and said he was hesitant to dig in without evidence that a human expert had reviewed the formal models.

None of this says the report is wrong. Vanlightly's own write-up says triage was ongoing, that Specular's duplicate detection has bugs, and that the tally will change after triage. What the responses say is that a machine-generated report shifts work onto the people who have to verify it, and those people are scarce.

## Why This Is a Platform Team Problem, Not Just a Maintainer Problem

It is tempting to treat this as the Iceberg project's business. The maintainers triage, fixes ship, you upgrade. That model breaks for three reasons.

First, the report is public. Your security team, your auditors and your leadership can read "65 bugs, 39 critical" in a headline. Someone will ask whether your lakehouse is affected. You need an answer more precise than "upstream is looking at it."

Second, triage takes time, and you run the software in the meantime. Some of these findings describe data loss under concurrent maintenance. If a finding is real and reachable in your stack, the weeks between report and fix are when it hurts you. If it is not reachable, changing your operations costs you for nothing.

Third, this will happen again. Automated bug finding is getting cheaper, and every popular open source dependency is a target. The Specular run on Iceberg followed one on Kafka. Platform teams need a repeatable policy, not a one-time scramble.

## The Reviewer Capacity Behind the Problem

The maintainer skepticism makes more sense with one more data point. The Iceberg project's [December 2026 board report discussion](https://lists.apache.org/thread/6q63jfxz76jpxxyxp6nls5ggkv55795s) noted new contributors up 80 percent while distinct reviewers on the main repository fell 2 percent. More people are sending work. The number of people reviewing it is flat.

Other Apache data projects saw the same pressure in December. The Arrow dev list ran an 18-message thread on its pull request backlog, where Jean-Baptiste Onofré backed a "vouch" system over auto-closing stale pull requests and proposed a cap of 10 open pull requests per contributor. A vouch system means an existing contributor vouches for a newcomer before the newcomer's work enters the review queue. Polaris and Ossie saw vouch proposals too. On the Ossie list, Parviz Shariff noted that 47 of 60 first-time pull requests had been merged, which is the kind of number that argues for keeping the door open.

The Iceberg list also discussed AI contributions directly that month. Fokko Driesprong started the conversation, and Eduard Tudenhöfner merged agent review skills and proposed a triage-issues skill in [PR 19472](https://github.com/apache/iceberg/pull/19472). Ryan Blue judged the review skill useful but not a replacement for a committer.

So the picture is consistent. AI tools generate findings and contributions faster than humans review them. Projects are building gates and using AI to help triage. A large AI-generated report lands on the same small group of reviewers. Your triage policy should assume upstream verification will be slow, and plan for that gap.

## A Four-Question Triage

Here is a triage that a platform team can run in an afternoon per report. It asks four questions, in order. Each answer narrows what you need to do.

### Question 1: Is it reproduced, and how?

A finding with a runnable reproduction against unmodified code is strong evidence. A finding that needed injected code changes to reproduce is weaker, because the injected change can reach a state that real code never reaches. A finding with no reproduction is a hypothesis.

Specular grades reproductions from level 0 to level 4. Level 0 runs against completely unmodified code. Level 1 adds timing support, such as delays, to line up a race. Level 4 injects code changes to reach a hard state, with the requirement that the state be provably reachable. In the Iceberg run, 59 bugs reproduced at level 0 and 6 at level 1. That is a high-quality reproduction profile. Most findings happen on stock code when operations interleave the right way.

Reproduction answers "can this happen." It does not answer "does this happen to me." That is the next question.

### Question 2: Is it reachable through the way you use the software?

The Iceberg run analyzed core only. Your engines do not call core in arbitrary ways. Spark, Flink and Trino each wrap Iceberg's core APIs with their own logic, choose which validations to run, and set isolation levels. A bug in a core code path matters only if your engine takes that path.

For each finding that survives question 1, map it to the engine operations that reach it. The hazard register does this for the detailed findings. For example, the duplicate deletion vector finding needs a row-level delete racing a delete-file compaction on a table that still holds old-style position deletes. The expiration race needs a REST catalog and a rollback overlapping an expiration run.

If your engines never perform the triggering combination, the finding is not reachable for you. Record that conclusion and the reasoning. If you cannot tell, treat it as reachable until upstream says otherwise.

### Question 3: What is the upstream status?

Check whether the finding has an upstream issue, whether a maintainer has confirmed it, whether a fix has merged, and in which release the fix ships. Vanlightly notes that some "new" findings already had open issues or pull requests that Specular's duplicate detection missed. Searching the tracker for the affected class or operation often finds prior discussion.

Upstream status sets your timeline. A confirmed bug with a fix in the next patch release needs a short-term mitigation and an upgrade plan. A finding that a maintainer has ruled unreachable needs a note in your records and nothing else. A finding with no response needs you to decide on your own evidence.

### Question 4: Is it relevant to the operations you actually run?

This is the question most teams skip. A finding can be reproduced, reachable through your engine in principle, and still irrelevant because you never run the triggering operations together.

Pull your maintenance schedule and your write patterns. Which tables run snapshot expiration, and when? Which run compaction, and does it overlap with streaming writes? Do you ever roll back a production table? Do you mix copy-on-write batch overwrites with merge-on-read streaming deletes on the same table? Which catalogs are REST catalogs?

A finding that needs expiration to race a rollback is irrelevant if you never roll back. It is very relevant if your incident runbook says "roll back the table" and your expiration job runs hourly.

## Turning Answers Into Actions

The four answers sort each finding into one of four actions.

| Reproduced | Reachable in your engines | Relevant to your operations | Action |
|---|---|---|---|
| Yes, stock code | Yes or unknown | Yes | Mitigate now, track upstream, upgrade when fixed |
| Yes, stock code | Yes or unknown | No | Record, add a guard so the operations do not start overlapping |
| Yes | No, with reasoning | Any | Record the reasoning, recheck on engine upgrades |
| No or injected-only | Any | Any | Track upstream, no operational change |

"Mitigate now" rarely means a code change on your side. For maintenance-race findings, it means scheduling. Make expiration and rollback take the same lock. Stop running delete compaction during row-level writes on affected tables. Split expiration into a metadata-only pass and a later file-deletion pass, so a bad decision is recoverable. The hazard register lists the specific rules.

"Add a guard" is cheap insurance. If you do not mix two operations today, encode that in your orchestration so a future pipeline does not start mixing them without anyone noticing.

## Three Worked Examples From the Specular Report

Here is the triage applied to three findings, for a hypothetical platform that runs Spark batch jobs and a Flink streaming job against tables in a REST catalog, with nightly snapshot expiration. Your answers will differ. The reasoning is what transfers.

### MC-30: Snapshot expiration racing a rollback on a REST catalog

**Reproduced?** Yes. The report describes it as a race between expiration and rollback, branch creation or tag creation, and the run's reproductions are level 0 or level 1. **Reachable?** Yes. The platform uses a REST catalog, and the report says the race is specific to REST catalogs. Spark exposes both expiration and rollback as procedures. **Upstream status?** Reported. On the dev list, it was suggested to be a REST spec gap. **Relevant?** The platform's incident runbook includes rolling back a table after a bad load. Nightly expiration runs on a fixed schedule with no awareness of rollbacks. So the two can overlap.

**Action:** mitigate now. The finding describes physical data loss, it survives all four questions, and the mitigation is reversible. Make expiration and rollback share a lock in the orchestrator, and switch expiration to a metadata-only pass with file deletion moved to a later orphan-file cleanup. Review when upstream responds.

### CR-D-15: Duplicate deletion vectors after a concurrent rewrite

**Reproduced?** Yes, as a concurrent race between two writers. **Reachable?** It needs a row-level delete racing a delete-file compaction, on a v3 table that still holds v2 position delete files. Spark runs both operations. **Upstream status?** Reported. **Relevant?** The platform upgraded its tables to v3 in the fall. Some still carry position delete files from before the upgrade. Delete-file compaction runs weekly. Row-level deletes from a GDPR erasure job run daily. They overlap on the weekend.

**Action:** mitigate now. Unreadable tables are a severe outcome, and the fix is a scheduling change plus a one-time migration. Finish converting remaining position deletes to deletion vectors during a write pause, then the race has nothing to race over.

### A liveness finding from the deadlock and spurious-abort group

**Reproduced?** Yes. **Reachable?** Probably, through ordinary concurrent commits. **Upstream status?** Reported. **Relevant?** Yes, the platform runs concurrent writers. But the outcome is wasted work, such as a commit that aborts and retries without need. No data is lost or wrong.

**Action:** record and wait. Watch commit retry rates in the meantime. If retries spike, the finding moves up the list. Otherwise the upstream fix arrives in a normal upgrade.

Notice that the same report produced two "act now" verdicts and one "wait" verdict for this platform. A different platform, one with no rollback runbook and no v2 history, gets a different split from the same 65 findings. That is the point of triaging against your own operations instead of against the headline.

## Talking to Leadership and Auditors

Someone outside the platform team will ask about a report like this. A headline that says "65 bugs, 39 critical" invites the question. A short, accurate answer has four parts.

1. **What the report is.** An automated analysis of one component, Iceberg core, that found reproducible bugs under concurrent operations. It is unreviewed by the project, and it did not analyze the engines we use.
2. **What we did.** We checked each finding with detail against how our engines and schedules use Iceberg, and recorded the verdicts.
3. **What we changed.** For example: two scheduling changes that prevent the operations behind the data-loss findings from overlapping. Both are reversible.
4. **What happens next.** We track upstream fixes and recheck when they ship or when our stack changes.

Avoid two mistakes. Do not say "we are not affected" before you have triaged, because some findings are probably reachable for most Iceberg users. And do not repeat the headline severity counts as if they describe your risk. They describe the library's worst cases, not your exposure. The dated triage record is what an auditor wants to see, and it answers both questions at once.

## The Cost of Acting Early Versus Waiting

Every mitigation costs something. Serializing maintenance stretches maintenance windows. Two-phase expiration delays storage reclamation. Banning mixed write modes forces a pipeline redesign. Those costs are real, and they are the reason not to act on every finding.

The asymmetry that decides most cases is reversibility. A scheduling change is reversible. If the finding turns out to be unreachable, you remove the lock and lose nothing but some maintenance throughput for a few weeks. Data loss is not reversible. If the finding is real and you waited, the deleted files are gone.

So the rule is simple. For findings that describe physical data loss or silent wrong results, and that survive questions 1 through 4, take the reversible mitigation now. For findings that describe liveness problems, such as wasted work, deadlocks or orphaned files, wait for upstream. Liveness bugs cost you compute and storage. They do not cost you data.

## Questions to Ask Managed Catalog and Engine Vendors

Many teams do not run Iceberg's core library directly. They use a managed catalog, a managed engine, or both. The vendor's code path decides reachability, and only the vendor can answer for it. Ask these questions in writing.

1. **Have you assessed the Specular findings against your service?** A yes should come with a list of findings and a reachability verdict for each.
2. **Which findings are reachable through your product?** Ask for the operations that trigger each reachable one.
3. **Does your REST catalog enforce requirements that prevent the expiration and rollback race?** The race depends on what the server checks when a commit arrives. A managed REST catalog either checks enough state or it does not.
4. **How does your catalog handle a retried commit after a 429 or 503?** One finding describes retries that replay a successful commit and then delete its files. Server-side idempotency is the structural defense.
5. **Do you run maintenance on my tables, and if so, do your jobs overlap with my writes?** Managed table maintenance is convenient, and it is exactly where concurrent-maintenance races live.
6. **What is your timeline for upstream fixes?** A managed service ships fixes on its own schedule.

A vendor that answers these with specifics has done the work. A vendor that answers with "we take security seriously" has not.

## How This Fits With CVE and SBOM Intake

Most platform teams already have a process for vulnerabilities. A CVE is published, a scanner flags an affected component, someone checks exposure, and an upgrade gets scheduled. [Lakehouse Dependency CVE Ledger, December 2026](https://datalakehousehub.com/blog/lakehouse-dependency-cve-ledger-december-2026/) shows that process applied to six Apache Polaris advisories, with a five-question CVE triage.

AI-generated bug reports do not fit that pipeline cleanly, for three reasons. They have no CVE identifier, so scanners never flag them. Most are not security bugs at all. They are correctness and durability bugs. And they are unconfirmed when they arrive, while a CVE has usually been confirmed by the project before publication.

Run AI-generated findings through a parallel track that shares the same owners and the same record-keeping. Use the four questions above in place of a CVSS score. Record your verdict per finding, the reasoning and the date. When a finding gets a CVE, which can happen with the withheld security item, it moves into the normal vulnerability pipeline with your earlier analysis attached.

SBOMs help with one part of this. A software bill of materials tells you exactly which version of Iceberg core sits inside each engine image, each connector and each service you run. Without it, question 2 starts with an inventory hunt. With it, question 2 starts with a list. [Verifying Lakehouse Release Artifacts](https://datalakehousehub.com/blog/verifying-lakehouse-release-artifacts-atr-sbom-vex/) covers how to read SBOMs and VEX documents for lakehouse software. VEX, the Vulnerability Exploitability eXchange format, is designed for exactly the "affected but not exploitable" verdicts that question 2 produces. It is worth using for non-CVE findings too, if your tooling accepts custom identifiers.

## Writing a Triage Record

A triage record that holds up in an audit has six fields per finding.

1. **Finding ID and source.** For example, "MC-30, Specular report of December 19, 2026."
2. **Claim, in one sentence.** What the report says happens.
3. **Reproduction evidence.** Level and whether it ran against stock code.
4. **Reachability verdict.** Reachable, not reachable or unknown, with the engine operations considered.
5. **Relevance verdict.** Whether your operations combine the triggering conditions, with the schedule or job names that you checked.
6. **Action and review date.** Mitigation taken, or none, and when to recheck.

The review date matters most. Upstream status changes. Your engines change. A finding that was unreachable last quarter becomes reachable when you add Flink or move a catalog to REST. A dated record tells the next reviewer what assumptions to recheck.

## A Policy Template

Here is a short policy a platform team can adopt as is or adapt.

> **Machine-generated bug reports against platform dependencies.** When a credible public report of automatically discovered bugs affects a dependency we run in production, the owning team triages it within five business days. Triage uses four questions: reproduction quality, reachability through our engines, upstream status, and relevance to our operations. Findings that describe data loss or silent wrong results, and that survive triage, receive a reversible operational mitigation within ten business days. Liveness and hygiene findings wait for upstream fixes. Every finding gets a dated triage record. Records are reviewed when upstream status changes, when we add or upgrade an engine, and quarterly.

The numbers in that template are starting points. Pick ones that match your team's capacity. The important parts are the fixed questions, the split between data-loss and liveness findings, and the dated record.

## Giving Back to the Project

Your triage produces evidence upstream needs. If you determined that a finding is unreachable through Spark's integration, that is useful to the people deciding priority. If you reproduced a finding through a real engine, that is more useful still, because it answers the reachability question Graziadei raised.

Post that evidence on the upstream issue, referencing the finding ID. Keep it short and specific: engine, version, operations, result. That kind of contribution costs reviewers little and saves them a lot. It is the opposite of adding another unreviewed report to the queue.

Do not post anything about the withheld security finding, or about any security-relevant reproduction, in public. Apache projects take security reports privately, through the Apache Software Foundation's security team. Follow that process.

## What a Report Worth Your Time Looks Like

Not every automated report deserves the four-question treatment. Use a quick screen first. A report earns triage when it has most of these properties.

- **A named scope.** It says which module, commit or version it analyzed, and what it left out. The Specular report named Iceberg core on main at a specific commit and said engine adaptors were out of scope.
- **Runnable reproductions.** Each finding ships with a test you can run. Prose descriptions of possible races are not enough.
- **Reproduction grading.** It distinguishes stock-code reproductions from ones that needed injected changes.
- **Severity separated from likelihood.** It does not present worst-case impact as expected risk.
- **Responsible handling of security findings.** It withholds security-relevant items for private disclosure.
- **Stated limitations.** It says what the tool gets wrong, such as known problems with duplicate detection.

The Specular report on Iceberg scores well on all six, which is why it deserves careful triage despite the maintainer skepticism. A report that scores poorly, for example a list of hundreds of "potential issues" with no reproductions, goes to the bottom of the queue. Record that you screened it and why it did not pass.

## Where This Is Heading

Automated bug finding will keep improving and getting cheaper. The Specular run took 7.5 hours of model time against one module. Runs against engine integrations, managed services and other formats will follow. Some will be high quality, like this one. Others will be noise.

Projects will respond with process. Expect more vouch systems, more AI-assisted triage like Iceberg's proposed triage-issues skill, and probably norms for how large automated reports get submitted, such as requiring a human-reviewed summary or batching by subsystem. The maintainers' reaction in December reads less like hostility to the tools and more like a request for reports that respect reviewer time.

Platform teams will respond by building the triage capacity described here. The teams that do it well will treat these reports as free, imperfect testing of their dependencies, and will turn them into scheduling rules and vendor questions rather than headlines.

## Conclusion

The Specular report on Iceberg core is a high-quality example of a new kind of input. It is reproducible, specific and large. It is also unreviewed, scoped to core only, and silent on reachability through real engines. Both of those things are true at once.

The right response is neither panic nor dismissal. Ask the four questions. Take reversible mitigations for data-loss findings that survive them. Wait for upstream on the rest. Write down what you decided and why, with a date. And send the evidence you produce back upstream, where it helps the people who have to fix the code.

## Keep Going

If this piece was useful, I have written a lot more on running an open lakehouse responsibly. *Architecting an Apache Iceberg Lakehouse* (Manning) covers platform design, table operations and governance for Iceberg-based platforms. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
