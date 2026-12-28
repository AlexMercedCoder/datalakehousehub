---
title: "Migrating a Lakehouse MCP Server From the MCP Python SDK 1.x to 2.x: What 2.4 Changes and When to Stay on 1.30"
description: "Migrating a lakehouse MCP server from MCP Python SDK 1.x to 2.x: what 2.0 broke, what 2.4 adds, and when to stay on the 1.30 line."
date: 2026-12-28T09:00:00Z
author: "Alex Merced"
tags:
  - mcp
  - python
  - ai-agents
  - migration
  - data-platforms
slug: "mcp-python-sdk-1x-to-2x-migration-lakehouse-servers"
draft: false
image: "/images/blog.png"
---

Move a lakehouse MCP server to the MCP Python SDK 2.x line unless it still runs on Python 3.10. Version 2.x is the current stable line. Release 2.4.0 adds a built-in OAuth client and public extension APIs, binds stored tokens to their issuer and drops Python 3.10. The 1.x line, at 1.30.1, receives maintenance fixes only.

This piece is about one decision for one SDK: when and how to move a Python MCP server that fronts a data platform from 1.x to 2.x. It does not cover the protocol's release cadence across SDKs, which [An MCP Upgrade Calendar for Data Platforms](https://datalakehousehub.com/blog/mcp-upgrade-calendar-data-platforms/) covers. It also does not rank SDKs by conformance, which is the job of [The MCP SDK Tier Matrix for Data Teams](https://datalakehousehub.com/blog/mcp-sdk-tier-matrix-data-teams-2026-07-28/). If you are building a lakehouse MCP server from scratch, start with [Implementing MCP in the Lakehouse](https://datalakehousehub.com/blog/mcp-lakehouse-semantic-data-layer-python/) and come back when you have something to migrate.

A short disclosure. I work at Dremio, now part of SAP, and Dremio ships an MCP Server. Nothing below is specific to it. The SDK facts come from the MCP Python SDK's release notes.

## Why This Decision Is Due Now

Three releases in one week make the decision concrete.

On December 19, 2026, the MCP Python SDK shipped 2.4.0. It adds a built-in OAuth client in `mcp.client.oauth`, provisional Agent Skills support, public extension APIs and middleware, and Python 3.15 support. It also drops Python 3.10. On December 21, 2.4.1 followed with hardening fixes. The same day, the maintenance line shipped 1.30.1, which binds stored OAuth tokens to their issuing authorization server and stops forwarding exception text to clients.

The release notes now describe 2.x as the current stable line, with 1.x documentation moved under `/v1/`. That shift matters more than any single feature. New protocol work lands in 2.x. The 1.x line gets fixes.

There is one wrinkle in what "fixes" means. The 2.0.0 notes say 1.x is "in maintenance mode and will only receive security fixes from now on." The same section also says 1.x "continues to receive critical bug fixes and security patches." Those two statements disagree about bug fixes. Plan as if the narrower one is true. Assume 1.x gets security fixes and nothing else you can count on.

## Why Lakehouse MCP Servers Feel This More Than Most

An MCP server that wraps a calculator or a weather API is small. A server that fronts a data platform is not. It usually exposes tools that run SQL, list catalogs and tables, describe schemas, and return result sets. It authenticates users, often through OAuth, and maps them to data permissions. It logs queries for audit. And it sits in front of systems that hold regulated data.

Each of those properties touches something that changed between 1.x and 2.x. Authentication changed most, with a new client, new token fields and removed providers. Error handling changed, which affects what an agent sees when a query fails. Request size limits changed, which affects tools that accept large inputs. Logging changed, which affects audit records that carry long SQL text.

So the migration for a data server is not a rename and a test run. It is a review of how the server handles identity, errors, payload size and audit.

## The Decision in One Table

Start by placing your server in this table.

| Your situation | Recommendation | Why |
|---|---|---|
| Python 3.11 or newer, server on 2.x already | Upgrade to 2.4.1 | Gets issuer binding, OAuth client, hardening |
| Python 3.11 or newer, server on 1.x | Migrate to 2.x, in stages | 1.x gets maintenance only |
| Python 3.10, cannot upgrade Python soon | Stay on 1.x, pin `mcp>=1.28,<2`, upgrade to 1.30.1 | 2.4.0 requires 3.11. On 3.10, pip resolves to 2.3.0, which stops getting updates |
| Python 3.10, can upgrade Python | Upgrade Python first, then migrate | Two changes, two windows |
| Server depends on `RFC7523OAuthClientProvider` | Stay on 1.x until you replace it | Removed in 2.0 |

The Python 3.10 row deserves attention. If you run `pip install --upgrade mcp` on Python 3.10, pip keeps installing 2.3.0, the last 2.x release that supports 3.10. That looks like being on the current line. It is not. You are frozen on 2.3.0 without the 2.4 security work. On 3.10, the honest choices are 1.30.x with a pin, or a Python upgrade.

## What Stays the Same

Before the list of breaking changes, it helps to know what does not move, because that bounds the work.

The wire protocol your clients see stays compatible. A 2.x server negotiates the protocol revision with each client and serves older revisions from the same process. A client that connected to your 1.x server with the 2025 revision connects to your 2.x server the same way. You do not need to coordinate a client rollout with the server migration.

Your tool contracts stay the same too. Tool names, descriptions and input schemas are your code, not the SDK's. If you keep them stable, agents that learned to call `run_query` with a `sql` argument keep doing so. That is worth protecting. Agents often carry tool usage patterns in prompts, skills and cached plans, and a renamed tool breaks all of them at once. Treat tool names and argument names as a public API during the migration, and change them in a separate release if you must change them at all.

Your data access layer stays the same. The SDK sits between the agent and your query code. The engine client, connection pool, row limits and permission checks behind each tool do not care which SDK version calls them. Keep that code untouched in the migration branch, so any behavior change you see traces back to the SDK.

## Gateways and Clients: The Other Side of the Move

Many lakehouse MCP servers do not face agents directly. They sit behind a gateway that handles authentication, routing and policy, or they are called by an agent runtime your team hosts. Those components are MCP clients, and if they are written in Python, they have their own 1.x to 2.x migration.

The client side has the larger security payoff. Issuer binding, the new OAuth client and the token storage change all live on the client side. A gateway that holds tokens for many users against many downstream servers is exactly the component token mix-up attacks target. Migrate it with the same care as the server, and test the storage round trip with a real restart.

Sequence matters when you own both sides. Upgrade the server first, because a 2.x server still serves your current clients over the protocol revisions they already speak. Then upgrade the client. Server-first keeps each step independently reversible, since rolling back the server does not strand a client that has already moved.

## What 2.0 Broke

The 2.0 line went stable on July 28, 2026, alongside the 2026-07-28 protocol revision. A 2.x server speaks that revision and also serves earlier revisions from the same process, so old clients keep working. The breaking changes are in the Python API, not the wire protocol.

Here is the list from the release notes, with what each one means for a data server.

**`FastMCP` is now `MCPServer`.** The high-level server class was renamed. Starting with v2.0.1 on August 26, 2026, imports from `mcp.server.fastmcp` point you at the migration guide instead of silently working. Every server that started from the FastMCP examples hits this first. Follow the migration guide for the new import path.

**`Client(cache=False)` became `cache=None`.** A small signature change. It matters if you wrote integration tests with the SDK's client, which most server teams do.

**`Context.client_id` was removed.** If your tools read the client ID from the request context, for example to tag audit records with which agent made a call, that code breaks. Find another source for the identity you log, such as the authenticated user from your auth layer.

**`RFC7523OAuthClientProvider` was removed.** RFC 7523 defines JWT bearer assertions for OAuth client authentication. Some enterprise setups use it so a service authenticates with a signed JWT instead of a client secret. If your MCP client side relied on this provider, 2.x has no drop-in replacement in that class. This is the one change that can block a migration outright.

**`scopes=` became `scope=` on the client-credentials providers.** A rename that matches OAuth's own parameter name. It is easy to miss because the old keyword fails at construction time, not at token time, so it surfaces in startup logs.

**`FileResource(is_binary=...)` became `encoding`.** Servers that expose files as resources, such as query results exported to Parquet or CSV, need the new parameter.

**`MCP_*` environment variables no longer configure settings.** This one is silent. If your deployment set server options through `MCP_` environment variables in a container spec or Helm chart, 2.x ignores them. The server starts with defaults. Move every such setting into code or an explicit config file, and verify each one after the upgrade.

**Request bodies over 4 MiB get HTTP 413.** For a data server, this lands on tools that accept large inputs. An ingest tool that takes rows inline, a tool that accepts a long SQL script, or a tool that takes a document to embed. A 4 MiB cap is generous for SQL. It is not generous for inline data. Design such tools to accept a reference, such as an object storage path, instead of the payload.

**The Tasks extension is not in 2.0.0.** Tasks, defined in SEP-2663, let a server run a long operation and let the client poll for its result. Long-running queries are the classic use case, covered in [MCP Tasks for Long-Running Lakehouse Queries](https://datalakehousehub.com/blog/mcp-tasks-long-running-lakehouse-queries/). If you need Tasks, check which 2.x release adds it before you plan around it.

## What 2.4.0 Adds

The 2.4.0 release on December 19, 2026, brings four changes that matter for data servers, and two behavior changes to test.

### A built-in OAuth client

2.4.0 adds a built-in OAuth client in `mcp.client.oauth`. The older `OAuthClientProvider` in `mcp.client.auth` is deprecated. This affects you if your code acts as an MCP client, for example a gateway that calls downstream MCP servers on a user's behalf, or an agent runtime you host. A deprecation is not a removal, but plan to move in this migration rather than carry deprecated code into the next one.

### Issuer-bound tokens

`OAuthToken` gains two fields, `bound_issuer` and `bound_client_id`. A stored token now records which authorization server issued it and which client registration it belongs to. The client discards a stored token when it does not match the server it is talking to.

This defends against token mix-up. Picture a client that talks to two MCP servers, each protected by a different authorization server. Without binding, a bug or a malicious server can trick the client into sending a token issued for server A to server B. Server B now holds a credential for server A. Binding the token to its issuer makes the client refuse that send. For a data platform, where a token grants query access to real data, this is the most important security change in the release.

The release notes flag a cost. Custom `TokenStorage` implementations should persist both new fields. A storage class that saves only the access token, refresh token and expiry silently drops the binding. The next load produces a token with no issuer, and the protection does nothing.

### Extension and middleware APIs

2.4.0 makes extension APIs and middleware public, following SEP-3371. Middleware is code that wraps every request. For a data server it is the natural home for cross-cutting concerns: audit logging of every tool call, rate limits per user, and injecting the authenticated identity into the query context. Before 2.4.0, teams built these with decorators on every tool or by patching internals. Public middleware gives them a supported seam.

### Provisional Agent Skills support

2.4.0 adds provisional support for Agent Skills over MCP, defined in SEP-2640. A skill is a packaged set of instructions a server offers for loading on demand. For a data platform, that means shipping a "how to query our sales schema correctly" skill alongside the tools. The design trade-offs are covered in [Events and Skills Over MCP](https://datalakehousehub.com/blog/events-and-skills-over-mcp-data-platforms/). Provisional means the API can change. Do not build a production dependency on it yet.

### Behavior changes to test

**Session termination on cancel.** Cancelling an `async with` block that holds a client session now terminates the session, unless you pass `terminate_on_close=False`. Agent runtimes that cancel tasks on timeout now end the server session too. That is usually what you want. It is not what you want if you reuse sessions across cancelled tool calls.

**Legacy-session errors return -32603.** -32603 is the JSON-RPC code for internal error. Clients that branched on a different code for legacy-session failures need updating.

## What 2.4.1 and 1.30.1 Add

The December 21 releases are hardening releases. Both are worth taking immediately on whichever line you run.

On 2.x, 2.4.1 decodes Streamable HTTP request bodies with `pydantic_core.from_json()`, so deeply nested JSON gets rejected before validation runs. That closes a resource exhaustion path where an attacker sends a small, deeply nested body that is expensive to validate. It caps multi-select elicitation lists at 1,000 items. And it truncates log messages to 4,096 characters, with RichHandler keyword highlighting disabled.

On 1.x, 1.30.1 changes what an unhandled server exception looks like. The client now receives -32603 with the message "Internal server error," instead of the exception text. It binds stored OAuth tokens to their issuing server and discards them on mismatch. It also speeds up scope validation and bounds logging.

## Errors: What the Agent Sees When a Query Fails

The error change in 1.30.1, and the matching behavior in 2.x, needs its own section, because data servers throw a lot of exceptions.

A query engine error message carries detail. It names tables, columns, file paths, sometimes the SQL itself, and sometimes internal hostnames. Forwarding raw exception text to an MCP client sends all of that to the agent, and from there into a model's context and possibly a chat transcript. Replacing it with a generic "Internal server error" stops that leak.

But agents need error detail to recover. An agent that writes SQL against your platform relies on the error to fix its query. "Column `order_dt` not found" lets it try `order_date`. "Internal server error" leaves it guessing.

The fix is to stop relying on exceptions for expected failures. MCP tool results carry an `isError` flag. A tool that catches a query error, decides what detail is safe to share, and returns it as an error result gives the agent what it needs without leaking internals. Reserve uncaught exceptions for real bugs.

```python
from mcp.server.fastmcp import FastMCP  # 1.x import. In 2.x the class is MCPServer.
from mcp.types import CallToolResult, TextContent

mcp = FastMCP("lakehouse-query")

SAFE_ERROR_PREFIXES = ("Column", "Table", "Syntax error", "Permission denied")

@mcp.tool()
async def run_query(sql: str) -> CallToolResult:
    """Run a read-only SQL query and return up to 500 rows as CSV."""
    try:
        rows_csv = await execute_readonly(sql, limit=500)
        return CallToolResult(content=[TextContent(type="text", text=rows_csv)])
    except QueryError as e:
        msg = str(e)
        detail = msg if msg.startswith(SAFE_ERROR_PREFIXES) else "Query failed. Check table and column names."
        return CallToolResult(
            content=[TextContent(type="text", text=detail)],
            isError=True,
        )
```

Read it from the top. The import is the 1.x path, with a comment noting the 2.x rename, so you can see the migration point in context. `SAFE_ERROR_PREFIXES` lists the error families you are willing to show an agent, the ones it can act on. The tool runs the query through your own `execute_readonly` helper, which enforces a row limit. A `QueryError` from your engine client is caught. If its message starts with an allowed prefix, the agent sees it. Otherwise the agent sees a generic hint. Either way the result carries `isError=True`, which tells the client this is a tool failure, not a protocol failure. Anything other than a `QueryError` stays uncaught and becomes the SDK's generic -32603.

`execute_readonly` and `QueryError` stand in for your platform's client library. The pattern is the point: classify errors on purpose instead of letting the SDK decide.

## Custom Token Storage: Persisting the Binding

If your code acts as an MCP client and stores tokens, this is the change to get right. The safe pattern is to serialize the whole token model rather than chosen fields. New fields then persist without code changes.

```python
import json
from pathlib import Path
from mcp.shared.auth import OAuthToken, OAuthClientInformationFull

class FileTokenStorage:
    def __init__(self, path: Path):
        self.path = path

    def _load(self) -> dict:
        return json.loads(self.path.read_text()) if self.path.exists() else {}

    async def get_tokens(self) -> OAuthToken | None:
        data = self._load().get("tokens")
        return OAuthToken.model_validate(data) if data else None

    async def set_tokens(self, tokens: OAuthToken) -> None:
        data = self._load()
        data["tokens"] = tokens.model_dump(mode="json")
        self.path.write_text(json.dumps(data))

    async def get_client_info(self) -> OAuthClientInformationFull | None:
        data = self._load().get("client_info")
        return OAuthClientInformationFull.model_validate(data) if data else None

    async def set_client_info(self, info: OAuthClientInformationFull) -> None:
        data = self._load()
        data["client_info"] = info.model_dump(mode="json")
        self.path.write_text(json.dumps(data))
```

The class implements the four methods the SDK's token storage interface expects: get and set for tokens, and get and set for client registration info. The key lines are `model_dump(mode="json")` and `model_validate`. They round-trip the full Pydantic model, so `bound_issuer` and `bound_client_id` survive a restart on 2.4.0 without any field-by-field code. A storage class that builds its own dict of `access_token`, `refresh_token` and `expires_in` is the bug the release notes warn about.

Two production notes. A plain file is fine for a developer tool. A server-side gateway needs encrypted storage keyed by user. And after you deploy the 2.4.0 client, tokens stored by older versions have no binding fields. Expect users to re-authenticate once, and announce it.

## Payload Size, Elicitation and Logging Limits

Three limits in 2.x affect data tools specifically.

**The 4 MiB request cap.** Audit every tool's input schema. Any tool that accepts free-form data, file contents or arrays of rows is a candidate for 413 errors. Change those tools to take a reference, such as an object storage URI the server reads with its own credentials, or a staging table name. SQL text and filter parameters fit easily.

**The 1,000-item elicitation cap.** Elicitation lets a server ask the user a question mid-tool-call, such as "which of these tables did you mean?" with a multi-select list. A data platform with thousands of tables in a namespace exceeds 1,000 options. Filter the list on the server first, for example by the user's recent tables or by a search term, and offer a short list.

**The 4,096-character log cap.** If your audit trail relies on SDK log messages, long SQL statements get truncated at 4,096 characters. Audit logs that lose the end of a query are not audit logs. Write query audit records through your own logger, or through 2.4.0 middleware, to a sink that keeps full text. Treat SDK logs as operational logs only.

## A Staged Migration Plan for a Query-Tool Server

Here is a plan for a typical lakehouse MCP server: a handful of tools for listing, describing and querying, OAuth in front, deployed in containers.

**Stage 1: Get to Python 3.11 or newer.** Do this on 1.x first, as its own release. Python upgrades break things unrelated to MCP, such as database drivers and Arrow builds. Isolate that risk.

**Stage 2: Take 1.30.1.** Upgrade within the 1.x line and pin `mcp>=1.28,<2` in your requirements. Ship it. You now have issuer binding and generic exception responses on the old API. Watch agent behavior for a week. If agents start failing to recover from query errors, add the `isError` pattern from above before moving on.

**Stage 3: Inventory breaking changes.** Grep for each removed or renamed API.

```bash
grep -rnE 'mcp\.server\.fastmcp|FastMCP\(' src/
grep -rnE 'Context.*client_id|\.client_id\b' src/
grep -rnE 'RFC7523OAuthClientProvider|OAuthClientProvider' src/
grep -rnE 'scopes=' src/
grep -rnE 'is_binary=' src/
grep -rnE 'cache=False' src/ tests/
grep -rnE '\bMCP_[A-Z_]+' deploy/ charts/ .env* docker-compose*.yml
```

Each line targets one change. The class rename, the removed context field, the removed and deprecated OAuth providers, the renamed scope keyword, the file resource parameter, the client cache argument in tests, and environment variables that 2.x ignores. The last line searches deployment files, not code, because that is where environment variables live.

**Stage 4: Migrate on a branch.** Switch the dependency to `mcp>=2.4.1,<3`. Fix every hit from Stage 3. Move each `MCP_*` setting into explicit configuration. Run your integration tests with the 2.x client, including one test per tool that triggers an expected error.

**Stage 5: Test with real clients.** Your users connect with agent runtimes and desktop clients you do not control. A 2.x server serves older protocol revisions, but test that claim with each client your users run. Test a long query, a cancelled query, a query that fails, and an authentication refresh.

**Stage 6: Add middleware.** Once stable on 2.4.x, move audit logging and per-user rate limiting into the public middleware API. This is optional for the migration and valuable after it.

**Stage 7: Remove the 1.x pin and watch.** Track 2.x patch releases. Hardening releases like 2.4.1 arrive between feature releases, and data servers want every one.

## Failure Modes After the Migration

**The server starts with default settings.** Cause: configuration lived in `MCP_*` environment variables, which 2.x ignores. Symptom: wrong ports, wrong transport, missing auth settings. Fix: move them to explicit configuration and assert key settings at startup.

**Agents loop on failed queries.** Cause: errors now arrive as generic -32603. Symptom: an agent retries the same bad SQL. Fix: return classified errors as tool results with `isError=True`.

**Users re-authenticate repeatedly.** Cause: custom token storage drops `bound_issuer` and `bound_client_id`, so every loaded token fails the binding check. Fix: persist the full token model.

**Large tool inputs fail with 413.** Cause: the 4 MiB cap. Fix: pass references instead of payloads.

**Audit records lose query text.** Cause: SDK log truncation at 4,096 characters. Fix: write audit records through your own logger or middleware.

**Startup fails on import.** Cause: the FastMCP rename. Fix: follow the migration guide's import path.

**Sessions end unexpectedly.** Cause: cancelling an `async with` block now terminates the session. Fix: pass `terminate_on_close=False` where you intend to keep the session.

**pip installs 2.3.0.** Cause: Python 3.10. Fix: upgrade Python or pin to 1.x deliberately.

## Where the SDK Is Heading

The 2.x line is moving fast. Extensions are now a public API, Skills support is provisional, and the TypeScript SDK already shipped an Events extension, defined in SEP-3415, in its 2.6.0 release on December 17, 2026. Expect Python to follow with Events and Tasks as those extensions settle. Each will arrive in 2.x only.

The next protocol revision is planned for March 2027. A server on 2.x will get support for it through a minor release. A server on 1.x will not. That is the strongest argument for migrating before spring. Moving off 1.x in January is a planned project. Moving off it in April, under pressure to support a new revision, is a rushed one.

The security direction is also clear. Issuer binding, generic error responses, nesting limits and log bounds all shipped within one week. These are the changes a data platform needs most, and they show the maintainers treat MCP servers as security boundaries. Staying current is part of running one.

## Conclusion

For most lakehouse MCP servers, the decision is simple. Get to Python 3.11, take 1.30.1 now, then migrate to 2.4.1 in stages. The breaking changes are manageable, and the 2.x line is where every new security fix and protocol feature lands.

The parts that need real attention are the ones specific to data servers. Classify query errors on purpose so agents can recover without leaking internals. Persist the full token model so issuer binding works. Move large payloads to references. Keep audit logs out of truncated SDK logging. Get those right, and the rename from FastMCP to MCPServer is the easy part.

## Keep Going

If this piece was useful, I have written a lot more on connecting AI agents to lakehouse data. My books on the lakehouse and AI cover MCP, semantic layers and the governance an agent-facing data platform needs. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
