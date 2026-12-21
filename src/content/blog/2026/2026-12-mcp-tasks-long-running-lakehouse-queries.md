---
title: "MCP Tasks for Long-Running Lakehouse Queries: Polling, Cancellation and Result Handles"
description: "MCP Tasks let a tool call return a handle the client polls, cancels and collects. How to map engine job states, return large results and configure a gateway."
date: 2026-12-21T09:00:00Z
author: "Alex Merced"
tags:
  - mcp
  - ai-agents
  - lakehouse
  - tooling
  - protocol
slug: "mcp-tasks-long-running-lakehouse-queries"
draft: false
image: "/images/blog.png"
---

MCP Tasks let a tool call return a handle instead of a result. The client polls for status and fetches the output once it is ready. For lakehouse queries that run longer than a client timeout, this replaces holding a connection open. TypeScript SDK 2.6.0, released December 17, 2026, added task polling for tools as an experimental extension.

Here is the failure that makes Tasks worth learning. An analyst asks an AI agent for a year of order history broken down by region and product line. The agent calls a `run_query` tool on a lakehouse MCP server. The query scans a few billion rows across hundreds of Parquet files. It takes four minutes. The agent's client gives up at sixty seconds. The query keeps running on the engine, burns compute, and finishes for nobody. The agent retries. Now two copies of the same scan are running.

Synchronous tool calls assume the tool finishes while the caller waits. That assumption holds for a catalog lookup or a schema read. It breaks for full scans, compaction, table maintenance, model scoring over a large table, and any query that waits in an engine's queue behind other work.

Tasks fix the shape of the interaction. The tool call returns quickly with a task ID. The client asks for status on its own schedule. When the work is done, the client fetches the result. If the user changes their mind, the client cancels the task and the server can stop the engine job.

This article explains how Tasks work at the protocol level, how to map a query engine's job lifecycle onto them, what to do with large results, and what a gateway in front of an MCP server needs to allow. It sticks to Tasks. Server-pushed notifications and reusable instructions are a different topic, covered in [Events and Skills Over MCP: What the Beta Extensions Change for Data Platform MCP Servers](https://datalakehousehub.com/blog/events-and-skills-over-mcp-data-platforms/).

## Why Synchronous Tool Calls Fail for Lakehouse Work

The Model Context Protocol (MCP) is an open protocol for connecting AI applications to tools and data. A server exposes tools. A client, usually inside an AI application, discovers them and calls them with JSON-RPC requests. The default pattern is request and response: the client sends `tools/call`, the server runs the tool, and the server replies with the result.

That pattern puts three limits on lakehouse tools.

**Timeouts.** Clients, proxies, and load balancers all have timeouts. A request that runs longer than the shortest timeout on the path fails, even if the server is still working. Lakehouse queries routinely exceed common HTTP timeouts.

**No visibility.** While the request is open, the client knows nothing. It cannot show the user "queued," "scanning," or "40 percent done." Users and agents both treat silence as failure.

**No clean cancel.** If the client gives up, the server often keeps running the job. MCP has a general cancellation notification, but it is tied to an open request. Once the connection is gone, the link between the client's intent and the engine job is gone too.

Server authors have worked around this for a while. A common pattern is two tools: `start_query` returns a job ID, and `get_query_result` takes the job ID. That works, but every server invents its own names, its own states, and its own retention rules. Agents have to learn each one. Tasks standardize the pattern so clients handle it the same way for every server.

## Where Tasks Came From and Where They Stand

Tasks first appeared as an experimental feature in the 2025-11-25 revision of the MCP specification. The design adds a way for a client to ask that a request run as a task, a small set of methods to check and collect tasks, and a defined set of task states.

The December 2026 SDK releases moved the work forward. The TypeScript SDK 2.6.0 release on December 17, 2026, lists experimental Events (SEP-3415) and task polling for tools, with server, client, and core packages shipping the experimental Events and Tasks extensions. The Python SDK 2.4.0 followed on December 19.

The word "experimental" matters. Field names and method shapes in this article follow the 2025-11-25 specification design. Extensions can rename fields or change defaults before they stabilize. Before you ship, read the extension documentation for the SDK version you pin, and treat this article as the model, not the reference.

## How Tasks Work: The Protocol in Five Steps

The flow has five steps. Each one is a JSON-RPC message or a field on one.

**Step 1: the server says it supports tasks.** During initialization, the server declares a tasks capability that says which requests it can run as tasks. For lakehouse servers, the interesting one is tool calls. Individual tools can also declare whether they support task execution: required, optional, or forbidden. A `run_query` tool marks task support as optional. A `start_compaction` tool marks it as required. A `describe_table` tool forbids it, because it always returns quickly.

**Step 2: the client asks for a task.** The client sends a normal `tools/call`, with an extra `task` field in the parameters. That field can carry a requested time to live, meaning how long the server should keep the task and its result after it finishes.

**Step 3: the server returns a task, not a result.** Instead of the tool's output, the server replies right away with a task object: a task ID, a status of `working`, timestamps, the time to live the server granted, and a suggested poll interval.

**Step 4: the client polls.** The client calls `tasks/get` with the task ID whenever it wants status. The server replies with the current status and an optional status message. The client respects the suggested poll interval rather than hammering the server.

**Step 5: the client collects the result.** Once the status is `completed`, the client calls `tasks/result` with the task ID. The server returns the same output a synchronous tool call returns. If the status is `failed`, the result carries the error.

Two more methods round out the set. `tasks/cancel` asks the server to stop a task. `tasks/list` lets a client see its tasks, which helps after a client restarts and needs to find work it started.

The defined statuses are `working`, `input_required`, `completed`, `failed`, and `cancelled`. The last three are terminal. Once a task reaches one of them, it does not change again.

## What the Messages Look Like

Here is the exchange for a long query, trimmed to the fields that matter. Treat field names as following the 2025-11-25 design and confirm them against the extension docs you build on.

The client asks for a task:

```json
{
  "jsonrpc": "2.0",
  "id": 41,
  "method": "tools/call",
  "params": {
    "name": "run_query",
    "arguments": {
      "sql": "SELECT region, product_line, SUM(amount) AS revenue FROM sales.orders WHERE order_date >= DATE '2025-12-01' GROUP BY region, product_line"
    },
    "task": { "ttl": 3600000 }
  }
}
```

The server accepts and returns a task:

```json
{
  "jsonrpc": "2.0",
  "id": 41,
  "result": {
    "task": {
      "taskId": "q-7f3a91",
      "status": "working",
      "statusMessage": "Queued behind 2 jobs",
      "createdAt": "2026-12-21T15:02:11Z",
      "ttl": 3600000,
      "pollInterval": 5000
    }
  }
}
```

The client polls:

```json
{ "jsonrpc": "2.0", "id": 42, "method": "tasks/get", "params": { "taskId": "q-7f3a91" } }
```

The server reports progress:

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "result": {
    "taskId": "q-7f3a91",
    "status": "working",
    "statusMessage": "Scanning 412 of 1,280 files",
    "createdAt": "2026-12-21T15:02:11Z",
    "lastUpdatedAt": "2026-12-21T15:03:40Z",
    "ttl": 3600000,
    "pollInterval": 5000
  }
}
```

When the status turns `completed`, the client asks for the result:

```json
{ "jsonrpc": "2.0", "id": 57, "method": "tasks/result", "params": { "taskId": "q-7f3a91" } }
```

The server returns the same tool result a synchronous call produces, with the usual `content` array.

Walk through what each piece gives you. The `ttl` in the request is the client asking the server to keep the result for an hour. The `ttl` in the response is what the server granted, which can be shorter. The `pollInterval` tells the client how often to check. The `statusMessage` is free text, and a good lakehouse server fills it with something a user understands, such as queue position or files scanned. The task ID is the only thing the client needs to hold on to. If the client restarts, it can call `tasks/get` with that ID and pick up where it left off, as long as the time to live has not expired.

## Mapping a Query Engine's Job Lifecycle to Task Status

Every query engine has its own job states. A lakehouse MCP server's main job with Tasks is translating those states into the five task statuses.

| Engine job state | Task status | Status message to show |
| --- | --- | --- |
| Submitted, queued | `working` | Queue position or wait reason |
| Planning | `working` | "Planning scan" with table names |
| Running | `working` | Files, rows, or stages completed |
| Waiting for approval or a missing parameter | `input_required` | What is needed and why |
| Finished successfully | `completed` | Row count and result location |
| Failed (syntax, permission, resource) | `failed` | The engine error, cleaned up |
| Cancelled by user or admin | `cancelled` | Who cancelled and when |
| Timed out by the engine | `failed` | The timeout and the limit hit |

Three rows deserve attention.

**`input_required` is the approval hook.** Lakehouse servers often want a human or a policy to approve expensive work before it runs. A server can plan the query, estimate the scan size, and set the task to `input_required` with a message like "This query scans 2.1 TB. Approve to continue." The client surfaces the request, gets an answer through the protocol's normal input mechanisms, and the task moves back to `working`. This is a cleaner pattern than rejecting the call and asking the agent to retry with a flag.

**Engine timeouts are failures, not cancellations.** Reserve `cancelled` for someone choosing to stop the task. A query that hits a resource limit failed, and the status message should say which limit.

**Progress belongs in the status message, not in new statuses.** Clients only understand the five statuses. Stage names and percentages go into `statusMessage`.

## A Minimal Server-Side Task Store

The protocol tells the client what to expect. The server needs somewhere to keep task state. Here is a small, SDK-independent sketch in Python of the bookkeeping a lakehouse MCP server needs. Plug it into the task hooks of whichever SDK you use.

```python
import time
import uuid

TERMINAL = {"completed", "failed", "cancelled"}

class TaskStore:
    """Task state keyed by task ID. Back this with Redis or a database
    in production so any server replica can answer tasks/get."""

    def __init__(self, engine, max_ttl_ms=3_600_000):
        self.engine = engine          # wraps your query engine's job API
        self.max_ttl_ms = max_ttl_ms
        self.tasks = {}

    def create(self, principal, sql, requested_ttl_ms):
        job_id = self.engine.submit(sql, run_as=principal)
        task_id = f"q-{uuid.uuid4().hex[:8]}"
        now = time.time()
        self.tasks[task_id] = {
            "principal": principal,
            "job_id": job_id,
            "status": "working",
            "message": "Queued",
            "created": now,
            "updated": now,
            "ttl_ms": min(requested_ttl_ms or self.max_ttl_ms, self.max_ttl_ms),
            "result": None,
        }
        return task_id

    def get(self, principal, task_id):
        task = self.tasks.get(task_id)
        if task is None or task["principal"] != principal:
            raise KeyError("unknown task")      # never reveal other users' tasks
        if task["status"] not in TERMINAL:
            state = self.engine.status(task["job_id"])
            task["status"], task["message"] = map_engine_state(state)
            task["updated"] = time.time()
            if task["status"] == "completed":
                task["result"] = self.engine.result_handle(task["job_id"])
        return task

    def cancel(self, principal, task_id):
        task = self.get(principal, task_id)
        if task["status"] not in TERMINAL:
            self.engine.cancel(task["job_id"])
            task["status"], task["message"] = "cancelled", f"Cancelled by {principal}"
        return task

    def expire(self):
        now = time.time()
        for task_id, task in list(self.tasks.items()):
            age_ms = (now - task["updated"]) * 1000
            if task["status"] in TERMINAL and age_ms > task["ttl_ms"]:
                self.engine.release(task["job_id"])   # drop cached results
                del self.tasks[task_id]
```

Each method maps to one protocol method or one housekeeping job.

`create` submits the engine job under the caller's identity, mints a task ID, and caps the time to live. The cap is the server's defense against clients that ask to keep results forever.

`get` checks that the caller owns the task before doing anything else. Task IDs are bearer-like handles. If one user can poll another user's task by guessing its ID, results leak. The check refreshes status from the engine only while the task is still running, and it records a result handle once the job finishes.

`cancel` forwards the cancel to the engine. This is the piece that stops wasted compute. A cancel that only updates the task record and leaves the engine job running solves nothing.

`expire` runs on a schedule. It removes terminal tasks past their time to live and tells the engine to release any cached result. Without it, result storage grows forever.

The `map_engine_state` function, left out for space, is the table from the previous section turned into code.

## Results: Inline Rows or a Handle

A long query often produces a large result. Returning a million rows inside a JSON-RPC response is a bad idea for the agent, the client, and the network. Tasks make the size question more visible, because the client is now explicitly fetching a result.

A lakehouse server has three reasonable options.

**Inline small results.** If the result is a few hundred rows, return it in the tool result's content, as text or structured content. Agents work best with small, focused results.

**Return a summary plus a link.** For larger results, return the row count, the schema, a sample of rows, and a link to the full result. MCP tool results can carry resource links, which point to resources the client can read separately. The full result can be a temporary Iceberg table, a set of Parquet files, or an endpoint that streams Apache Arrow record batches.

**Write the result to the lakehouse.** For results meant for downstream work, write them to a named Iceberg table and return the table identifier. The agent's next step can query it, and the result outlives the task.

The choice interacts with time to live. A task's result handle only works while the task exists. If the server writes results to a temporary location, the expire job has to clean that location too. If the server writes to a named table, the table's lifecycle is separate from the task, and the agent or a human owns cleanup.

## Cancellation Done Right

Cancellation is where most homegrown job-ID patterns fall apart. Tasks give it a defined method, and a lakehouse server should honor it fully.

**Propagate to the engine.** `tasks/cancel` should cancel the engine job, not just mark the task. Check that the engine actually stopped. Some engines cancel at stage boundaries, so a cancel can take seconds to land.

**Make cancel idempotent.** A client that cancels twice, or cancels a task that already finished, should get the current task back without an error. Terminal tasks stay terminal.

**Cancel on abandonment, with care.** If a client never polls again, the server has no way to know whether the user left or the client crashed. A policy that cancels running tasks with no poll for several poll intervals saves compute. Make it configurable, because some workflows start a task and come back much later on purpose.

**Record who cancelled.** For audit, put the principal and the time in the status message and in server logs. "Cancelled by admin during incident" is useful context for the user who started the query.

## What a Gateway in Front of an MCP Server Has to Allow

Many teams put an MCP gateway in front of their servers for authentication, rate limits, and audit. Tasks change the traffic pattern a gateway sees, and a gateway configured for synchronous calls gets in the way. The [Agent Gateway Control Matrix](https://datalakehousehub.com/blog/agent-gateway-control-matrix/) covers gateway controls in general. Here is what changes specifically for Tasks.

**Polling traffic.** A single long query produces one `tools/call` and dozens of `tasks/get` calls. Rate limits tuned for tool calls will throttle polling. Give `tasks/get` its own limit, sized to the server's suggested poll interval.

**Request timeouts get shorter, not longer.** With Tasks, no call should run long. A gateway can drop its timeout for task-augmented calls and catch servers that block instead of returning a task.

**Task scoping.** The gateway authenticates callers. The server checks task ownership. Both matter. A gateway that rewrites identities, for example by forwarding all calls under a service account, breaks the server's ownership check. Pass the end user's identity through.

**Stateless replicas.** Gateways often spread calls across server replicas. A `tasks/get` call can land on a different replica than the one that created the task. Task state has to live in a shared store. This is the same design constraint that applies to stateless MCP gateways in general, described in [MCP Stateless Gateways for Data Agents](https://iceberglakehouse.com/posts/mcp-stateless-specifications-scalable-data-gateways-ai-agents/).

**Audit.** Log the task ID on the original call and on every follow-up. Without it, an audit trail shows a tool call that "returned" in 200 milliseconds and a stream of unrelated polls.

## Designing Lakehouse Tools Around Tasks

Tasks change how you split a lakehouse server's tools. A few design choices make them work better for agents.

**Keep fast tools fast.** Catalog browsing, schema reads, and table statistics should stay synchronous and forbid task execution. Agents call these tools many times while they reason. Adding a task round trip to each one slows the whole conversation down.

**Offer an estimate before an execute.** An `estimate_query` tool that plans the query and returns the scan size, the number of files, and the partitions touched gives the agent a cheap way to check its work before it starts a long task. Iceberg metadata makes this cheap, because planning reads manifests and column statistics rather than data. Agents that estimate first start fewer runaway scans.

**Put maintenance behind required tasks.** Compaction, snapshot expiration, orphan file cleanup, and manifest rewrites all run long and change the table. Mark them as requiring task execution so no client can call them synchronously and time out halfway.

**Make task creation idempotent where you can.** Agents retry. If a client sends the same `run_query` twice because the first response was lost, the server starts two engine jobs. Accept an optional client-supplied key in the tool arguments, and return the existing task when the key repeats within the time to live.

**Name results for the next step.** When a task writes a result table, return its identifier in a predictable form. The agent's follow-up question ("now break that down by month") then becomes a fast query against the result instead of another full scan.

## A Worked Agent Flow

Here is how the opening example plays out with Tasks in place.

The analyst asks for a year of order history by region and product line. The agent calls `estimate_query`. The server plans the SQL against the Iceberg table and reports 1,280 files and an estimated 2.1 TB scan. The agent tells the analyst the query is large and asks whether to continue. The analyst says yes.

The agent calls `run_query` with a task request and a one-hour time to live. The server submits the engine job under the analyst's identity and returns task `q-7f3a91` with status `working` and a five-second poll interval. The agent tells the analyst the query is queued.

Every five seconds the client polls. The status message moves from "Queued behind 2 jobs" to "Planning scan" to "Scanning 412 of 1,280 files." The agent relays progress when the analyst asks.

Three minutes in, the analyst realizes they only need the last quarter. They tell the agent to stop. The agent calls `tasks/cancel`. The server cancels the engine job, confirms it stopped, and marks the task `cancelled` with the analyst's name. The agent starts a new task with the narrower date filter. It finishes in forty seconds, and the server returns 240 rows inline.

Compare that with the synchronous version: a timeout at sixty seconds, a retry, two scans running, and no answer. Nothing about the engine changed. Only the shape of the conversation between client and server did.

## Failure Modes

A few problems show up as soon as Tasks hit production.

**Polling storms.** Clients that ignore `pollInterval` and poll every 100 milliseconds multiply load. Enforce the interval at the gateway or the server, and return the same suggested interval on every response.

**Orphaned engine jobs.** Tasks expire, but the engine job keeps running because nobody forwarded the cancel. The symptom is engine utilization that does not match active tasks. Reconcile engine jobs against the task store on a schedule.

**Lost tasks after restarts.** A server that keeps task state in memory forgets every task when it restarts. Clients poll, get "unknown task," and retry the whole query. Persist task state.

**Results that outlive permissions.** A user starts a query, loses access to the table an hour later, and still fetches the result. Decide whether results inherit permissions at fetch time or at creation time, and document it. Fetch-time checks are safer.

**Experimental drift.** The extension changes between SDK releases. A server built against one version and a client built against another disagree on field names. Pin SDK versions on both sides and test upgrades together.

**Tasks for everything.** Some teams turn on task execution for every tool once it works for queries. Agents then pay a polling round trip for a schema lookup that took 30 milliseconds. Keep task support to tools that can actually outrun a client timeout.

## Operational Checklist

- Mark each lakehouse tool's task support: required for maintenance jobs, optional for queries, forbidden for metadata lookups.
- Cap time to live on the server, regardless of what clients request.
- Store task state in a shared, persistent store.
- Check task ownership on every `tasks/get`, `tasks/result`, and `tasks/cancel`.
- Forward cancels to the engine and confirm the job stopped.
- Fill `statusMessage` with queue position, files scanned, or stage.
- Use `input_required` for scan-size or cost approvals.
- Return small results inline and large ones as links or tables.
- Give polling its own rate limit at the gateway.
- Reconcile engine jobs against tasks daily.
- Pin SDK versions and track the extension's changelog.

## Where This Is Heading

Tasks fill a gap every data platform MCP server has hit. The fact that SDKs now ship them as an extension, alongside Events, signals that the protocol is moving from "tools that answer quickly" toward "tools that do real work."

Two directions follow naturally. The first is Tasks plus Events, where a server pushes a notification when a task finishes so clients stop polling. The second is standard progress semantics, so clients can render progress bars for any server without parsing free-text status messages.

For lakehouse servers, the immediate step is simpler. Any tool that can run longer than your shortest client timeout should support Tasks, and every engine job should map to a task the user can see and cancel.

## Conclusion

Long-running lakehouse queries and synchronous tool calls do not fit together. Timeouts kill work that is still running, users see nothing while they wait, and cancels do not reach the engine. MCP Tasks replace that with a handle the client can poll, cancel, and collect.

A good lakehouse implementation maps engine job states onto the five task statuses, puts real progress in the status message, uses `input_required` for approvals, forwards cancels to the engine, keeps task state in a shared store, checks ownership on every call, and returns large results as links or tables instead of giant payloads. Gateways need separate limits for polling and must pass end-user identity through.

The extension is still experimental. Build on it with pinned versions and a short list of tests, and your agents stop giving up on the queries that matter most.

## Keep Going

If this piece was useful, I have written a lot more on agentic analytics and the lakehouse. *Architecting an Apache Iceberg Lakehouse* covers how engines, catalogs, and access layers fit together under AI workloads. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
