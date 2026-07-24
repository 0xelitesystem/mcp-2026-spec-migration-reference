# Tasks and MCP Apps

> Written 2026-07-24 against the 2026-07-28 release candidate and the official extension documentation. Both features described here are extensions, not core protocol; both will be updated here if they change.

Two new surfaces arrive with this release, both shipped as extensions under the framework described in [03 - The extensions framework](03-the-extensions-framework.md): Tasks, for work that outlives a request, and MCP Apps, for interfaces that outgrow text. This file explains how each works and closes with an honest assessment of how mature each one actually is.

## Tasks: the problem

Not every tool call returns in two seconds. CI pipelines, batch jobs, human approval gates. The pre-2026 answer was to block: hold the connection open until the work finishes. The official Tasks docs list exactly why that fails:

- Clients and transport intermediaries impose timeouts that make blocking impractical beyond a few seconds.
- A dropped connection loses the work; there is no durable handle to come back to.
- There is no progress visibility while the call is in flight.
- Mid-flight input (a confirmation, an approval) has no clean path back to the user.

`2025-11-25` shipped an experimental Tasks feature in the core protocol. Production use prompted a redesign, and in `2026-07-28` Tasks re-lands as the official extension `io.modelcontextprotocol/tasks` (SEP-2663), with a changed shape.

## How Tasks work now

The flow, per the official extension docs:

1. **Capability negotiation.** The client includes `io.modelcontextprotocol/tasks` in its per-request capabilities; the server advertises the same extension in its `server/discover` capabilities. Both sides must opt in.
2. **Task creation is server-directed.** The server decides, per request, whether the work warrants a task. If so, it answers the original request (for example `tools/call`) with a `CreateTaskResult`, identified by `resultType: "task"`, containing a `taskId`, an initial status, a `ttlMs`, and a suggested `pollIntervalMs`. The task must be durably created before the response is sent. There is no per-tool warmup and no per-request flag; clients opt in once and handle whichever result shape arrives.
3. **Polling.** The client calls `tasks/get` with the `taskId`, respecting `pollIntervalMs`. The response carries current status, and for terminal states, the final result or error.
4. **Mid-flight input.** If the task needs input, it moves to `input_required` and the `tasks/get` response includes an `inputRequests` map (elicitations and similar). The client answers via `tasks/update` with `inputResponses`, keyed to the outstanding requests. No second connection, no unsolicited server-to-client messages.
5. **Completion.** On `completed`, the `result` field contains exactly what the original request would have returned synchronously. On `failed`, the `error` field carries the JSON-RPC error.
6. **Cancellation.** `tasks/cancel` at any time, but it is cooperative: the server acknowledges the intent and is not obligated to stop the work. A cancelled task may still reach a different terminal status.

The lifecycle statuses:

| Status | Meaning | Terminal |
| --- | --- | --- |
| `working` | Operation in progress | No |
| `input_required` | Server needs client input; see `inputRequests` | No |
| `completed` | Finished; `result` holds the output | Yes |
| `failed` | JSON-RPC error during execution; see `error` | Yes |
| `cancelled` | Cancelled (not always honored) | Yes |

Once a task reaches a terminal state, its state does not change.

Servers can additionally push status updates via `notifications/tasks`, which clients opt into through the `subscriptions/listen` mechanism from the stateless core (see [02 - The stateless core](02-the-stateless-core.md)). Each notification carries the full task state, eliminating an extra `tasks/get` round-trip. Polling remains the default; notifications are an optimization where supported.

## What the wire traffic looks like

A client that supports Tasks declares it inside its per-request capabilities:

```json
{
  "params": {
    "_meta": {
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": {
          "io.modelcontextprotocol/tasks": {}
        }
      }
    }
  }
}
```

A server that decides the call is long-running answers the `tools/call` with a task instead of a result:

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "result": {
    "resultType": "task",
    "taskId": "EXAMPLE-TASK-01",
    "status": "working",
    "ttlMs": 3600000,
    "pollIntervalMs": 5000
  }
}
```

The client then polls `tasks/get` with `taskId: "EXAMPLE-TASK-01"` until it sees a terminal status, at which point the `result` field carries what the synchronous call would have returned. Field names above are from the official extension documentation; treat the exact shape as extension-versioned rather than core-protocol-versioned.

## What changed from the 2025-11-25 experimental version

If you adopted experimental Tasks, migration is required. The changelog is specific:

- The blocking `tasks/result` method is gone, replaced by polling via `tasks/get`.
- `tasks/update` is new, carrying client-to-server input for `input_required` tasks.
- `tasks/list` is removed, which follows from the stateless core: without sessions there is no safe way to scope "list my tasks." Clients must persist task IDs themselves.
- Servers may now return task handles unsolicited, without per-request opt-in (capability-level opt-in is still required).

The task ID is the durable handle: if the client crashes or the network drops, it resumes polling with the same ID. The official client-side implementation guidance says to persist task IDs durably for exactly this reason.

Two server-side rules worth pinning to the wall, both from the official implementation guide:

- Never return a `CreateTaskResult` to a client that did not declare the extension in its per-request capabilities.
- Create the task durably before responding, because the client may poll immediately, possibly against a different instance.

## When to use Tasks

The official docs name the good fits, and they match what you would guess:

- **Long-running operations**: CI pipelines, batch data processing, model training jobs.
- **Human-in-the-loop workflows**: approval gates and review steps, via `input_required`.
- **External job systems**: if your server wraps an API that already uses job IDs, return a task when you create the job and resolve it when the job completes. The mapping is nearly one-to-one.
- **Unreliable connections**: task IDs survive disconnects, which matters for mobile and flaky networks.
- **Batch processing**: status messages give partial-progress visibility for bulk operations.

The inverse also holds: if all your tools return in under a couple of seconds, you can ignore this extension entirely and lose nothing.

## Tasks: honest maturity assessment

Opinions labeled as such:

- **The design is sound and it earned its shape.** This is a second iteration, redesigned after real production feedback rather than promoted untouched. The polling model matches the stateless core, and mapping `result` to "exactly what the synchronous call would have returned" makes adoption mechanical.
- **It is younger than it looks.** As of the RC window, the official docs page for Tasks still points at the `experimental-ext-tasks` repository in one place while presenting an `ext-tasks` card in another. Small thing, but it tells you the official-extension packaging is fresh.
- **Client support is the gating factor.** The docs are explicit that host support varies by client and both sides must opt in. Until the clients your users actually run support the extension, your tasks degrade to whatever your fallback behavior is. Check the official client support matrix before building on it.
- **Anyone on the 2025-11-25 experimental API has real migration work**, and it is listed in [06 - Migration checklist](06-migration-checklist.md).

## MCP Apps: the problem

Text responses can only go so far. A user exploring sales data wants to click regions, not read number lists; a deployment config with dozens of interdependent options is a form, not twenty rounds of questions. MCP Apps (SEP-1865, extension identifier `io.modelcontextprotocol/ui`, maintained in the `ext-apps` repository) let a server return interactive HTML interfaces (visualizations, forms, dashboards, media viewers) that render directly in the conversation.

The official docs also answer the obvious objection, "why not just build a web app and send a link," with four properties a standalone page cannot match:

- **Context preservation**: the UI lives inside the conversation that produced it.
- **Bidirectional data flow**: the app can call tools on the MCP server and the host can push fresh results into the app, without the app building its own API, auth, and state layer.
- **Host-mediated capabilities**: the app can request an outcome ("schedule this meeting") and the host routes it through whatever the user has already connected, subject to consent.
- **Security guarantees**: the sandbox lets hosts render third-party apps without fully trusting the server author.

## How MCP Apps work

The core pattern combines a tool with a UI resource:

1. **Declared ahead of time.** The tool description carries `_meta.ui.resourceUri` pointing at a `ui://` resource. Declaring templates up front is deliberate: the host can prefetch the resource before the tool is even called, enabling things like streaming tool inputs into the app.
2. **Resource fetch.** The host fetches the UI resource, an HTML page typically bundled with its own JavaScript and CSS. A client that supports the extension advertises the accepted media types, for example `text/html;profile=mcp-app`, in its extension settings.
3. **Sandboxed rendering.** Web hosts render the HTML in a sandboxed iframe inside the conversation. The sandbox blocks access to the parent page DOM, host cookies and local storage, parent navigation, and script execution in the parent context. The resource's `_meta.ui` object can request additional `permissions` (microphone, camera) and declare a `csp` controlling which origins the app may load resources from.
4. **Bidirectional communication over JSON-RPC.** The app and host speak a JSON-RPC dialect of MCP over the postMessage API. Some methods are shared with core MCP (`tools/call`), some are similar (`ui/initialize`), and most are new under a `ui/` prefix. The app can request tool calls, send messages, and update model context; the host pushes fresh tool results into the app.

The security property that matters most for operators: UI-initiated actions route through the host's JSON-RPC layer, so a button click that triggers a tool call goes through the same audit and consent path as a direct tool call by the model. The UI does not get a side channel around user consent, and the host controls which capabilities the app can reach, down to restricting which tools an app may call.

Because the transport is standard web primitives, no framework is required. The `App` class in the ext-apps SDK is a convenience, not a requirement; the postMessage protocol can be implemented directly. The ext-apps repository ships starter templates (React, Vue, Svelte, Preact, Solid, vanilla JavaScript) and a large examples directory covering visualization, data exploration, media viewers, and business workflow UIs. For client authors there is an App Bridge module that handles iframe sandboxing, message passing, tool call proxying, and security policy enforcement.

## MCP Apps: honest maturity assessment

Again, opinions labeled as such:

- **This is the most production-real part of the release outside the core.** The official docs list working support in Claude, Claude Desktop, VS Code GitHub Copilot, Microsoft 365 Copilot, Goose, Postman, MCPJam, and Archestra.AI as of the RC window. That is meaningful, shipping host coverage, not a promise.
- **It has its own spec cadence.** The apps specification in the ext-apps repository carries its own version (a `2026-01-26` revision exists), independent of the core protocol, exactly as the extensions framework intends. Track it separately from the core spec version.
- **Fallback content is not optional in practice.** Host support still varies, and the extension docs themselves say UI-enhanced tools should return meaningful text for clients without the extension. If your tool is useless without its UI, it is broken in every non-supporting client.
- **Know when not to use it.** The official docs are refreshingly direct that a standalone web app is simpler when you do not need conversation context, host-mediated capabilities, or the sandbox. An app embedded in a chat is a commitment to someone else's rendering environment; take it on when the interaction genuinely benefits.

## The common thread

Both extensions are answers to the same underlying question: how does a stateless protocol handle interactions that are bigger than one request? Tasks answer it in time (work that outlives the request, resumed by handle), Apps answer it in space (interaction richer than text, sandboxed beside the conversation). Both do it without reintroducing protocol sessions, which is the discipline that makes the rest of the release hold together.

Next: [05 - Authorization hardening](05-authorization-hardening.md).
