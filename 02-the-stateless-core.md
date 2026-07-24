# The stateless core

> Written 2026-07-24 against the 2026-07-28 release candidate. Method names, `_meta` keys, and error codes below are from the RC changelog and spec pages; anything that changes in the final will be updated here.

The single biggest change in `2026-07-28`: the protocol no longer has sessions. No `initialize` handshake, no `Mcp-Session-Id` header, no protocol-level state pinning a client to a server instance. Every request is self-describing, and any server instance can answer it.

This file explains exactly what was removed, what carries the load now, and why this matters if you run (or want to run) MCP servers on serverless platforms or behind ordinary load balancers.

## What "stateless" means here

Stateless refers to the protocol, not your application. Before this release, an MCP connection began with an `initialize` request that negotiated a protocol version, exchanged client and server info, and (on Streamable HTTP) produced an `Mcp-Session-Id` header that every subsequent request had to carry. The server held per-session state: which protocol version this client speaks, what it is capable of, which subscriptions it holds.

`2026-07-28` (SEP-2575 and SEP-2567) removes all of that:

- The `initialize`/`notifications/initialized` handshake is removed.
- The `Mcp-Session-Id` header is removed from the Streamable HTTP transport.
- List endpoints (`tools/list`, `resources/list`, `prompts/list`) no longer vary per connection. The same request gets the same answer regardless of who asks or when they connected.
- Servers that need cross-call state use explicit, server-minted handles passed as ordinary tool arguments.

Your application can still be stateful. The spec's position is that state should be visible to the model as data (a handle the model threads back into the next call) rather than hidden in a transport session.

## What replaces the handshake

Everything the handshake used to establish now travels on every request, inside `_meta`:

| `_meta` key | Carries | Requirement |
| --- | --- | --- |
| `io.modelcontextprotocol/protocolVersion` | The protocol version this request speaks | Required |
| `io.modelcontextprotocol/clientCapabilities` | The client's capabilities, including extensions | Required |
| `io.modelcontextprotocol/clientInfo` | Client name and version | SHOULD |
| `io.modelcontextprotocol/logLevel` | Per-request log level (replaces `logging/setLevel`) | Optional |

Servers identify themselves in the other direction: each result SHOULD carry `io.modelcontextprotocol/serverInfo` in its `_meta`.

A minimal modern `tools/call` looks like this:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "lookup_order",
    "arguments": { "orderId": "A-1001" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": { "tools": {} },
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" }
    }
  }
}
```

No prior request had to happen for this to be valid. That is the whole point.

## server/discover

The handshake's discovery role moves to a dedicated RPC. Servers MUST implement `server/discover`, which advertises the server's supported protocol versions, capabilities, and identity. Clients MAY call it before anything else to pick a version up front, but they are not required to: a client can fire any RPC directly and handle a version error if its preferred version is unsupported.

`server/discover` also doubles as the backward-compatibility probe on stdio: a modern client sends it first, and if it gets back anything other than a recognized modern response or modern error, it concludes the server is legacy and falls back to `initialize` (if the client supports the legacy path at all).

## Version negotiation without a handshake

There is no negotiation round-trip anymore. Every request declares its version; the server accepts or rejects each request independently. If the server does not implement the requested version, it MUST respond with `UnsupportedProtocolVersionError`, which lists the versions it does support:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": ["2026-07-28", "2025-11-25"],
      "requested": "1900-01-01"
    }
  }
}
```

The client picks a mutually supported version from the list and retries. Note the error code: the RC renumbered the new error codes into a reserved range (see the error code section below).

## The HTTP headers

On Streamable HTTP, three headers become load-bearing (SEP-2243 plus the version header):

- `MCP-Protocol-Version`: mirrors the protocol version for infrastructure that cannot parse bodies.
- `Mcp-Method`: the JSON-RPC method of the request, for example `tools/call`. Required on POST requests.
- `Mcp-Name`: the specific target name (for a tool call, the tool name). Required on POST requests.

The reason is routing and observability. Before this, a gateway that wanted to route or rate-limit by method had to do deep packet inspection on JSON bodies. Now a plain load balancer or WAF can route on headers. Tools can also surface parameters as custom headers via `x-mcp-header` for the same reason.

If you operate a server behind a gateway, this cuts both ways: your gateway can now do smart things with cheap header matching, and it must also not strip these headers, because a modern server rejects POSTs that lack them.

## Notifications: subscriptions/listen

The old model had a standing HTTP GET endpoint delivering an SSE stream of server-initiated notifications, plus `resources/subscribe` and `resources/unsubscribe`. All three are replaced by a single method: `subscriptions/listen`, a long-lived POST whose response stream carries only the notification types the client opted into: `toolsListChanged`, `promptsListChanged`, `resourcesListChanged`, and `resourceSubscriptions`. The server acknowledges the subscription and tags notifications with `io.modelcontextprotocol/subscriptionId`.

Request-scoped notifications, such as `notifications/progress` and `notifications/message`, did not move: they continue to flow on the response stream of the request they relate to.

Also removed outright in the core (SEP-2575):

- `ping`
- `logging/setLevel` (replaced by per-request `io.modelcontextprotocol/logLevel`; servers MUST NOT emit `notifications/message` for requests that did not include that field)
- `notifications/roots/list_changed`
- SSE stream resumability and message redelivery. The `Last-Event-ID` header and SSE event IDs are gone. If a response stream breaks, the in-flight request is lost and the client MUST re-issue it as a new request with a new request ID.

That last one is a real behavioral change: resumability used to paper over flaky networks, and now retry responsibility sits with the client, which is only safe if your tools are idempotent or your server hands out handles for anything that is not. Factor that into tool design.

## Server-to-client requests: the MRTR pattern

Legacy MCP let servers initiate requests back to the client mid-operation: `roots/list`, `sampling/createMessage`, `elicitation/create`. That requires a live bidirectional channel and a server that remembers which client conversation it is in the middle of, which is exactly the state this release removes.

The replacement is Multi Round-Trip Requests, MRTR (SEP-2322). Instead of calling the client, the server returns an interim result:

1. Client sends `tools/call`.
2. Server needs user input, so it returns an `InputRequiredResult` with `resultType: "input_required"`, an `inputRequests` field carrying what it needs, and a `requestState` blob.
3. Client gathers the answers and re-issues the original call with `inputResponses` (and the `requestState` threaded back).
4. Any server instance can handle the retry, because everything needed to resume is in the request.

To make this work, every result now carries a required `resultType` field: `"complete"` for ordinary results, `"input_required"` for MRTR interim results (and `"task"` under the Tasks extension, see [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md)). Clients MUST treat results from earlier-protocol servers that omit the field as `"complete"`.

A related cleanup: `notifications/elicitation/complete` and the `elicitationId` field of URL-mode elicitation, both added in `2025-11-25`, are removed. Under MRTR the client learns the outcome of an out-of-band interaction by retrying the original request, so a server-initiated completion signal no longer fits. Servers that need to correlate an elicitation across retries encode their own identifier inside `requestState`.

Note that SEP-2260 constrains the window: server-initiated interaction only happens while the server is actively processing a client request. There is no channel for a server to spontaneously message an idle client.

## Caching: ttlMs and cacheScope

With the standing notification stream gone as the default discovery mechanism, discovery results become cacheable instead (SEP-2549). Results from `tools/list`, `prompts/list`, `resources/list`, `resources/read`, and `resources/templates/list` now require two fields via the `CacheableResult` interface:

- `ttlMs`: a freshness hint in milliseconds; clients may cache the response that long instead of re-polling.
- `cacheScope`: `"public"` or `"private"`, controlling whether shared intermediaries may cache it. Modeled on HTTP `Cache-Control` semantics.

Alongside this, servers SHOULD return tools from `tools/list` in a deterministic order. The stated reason is worth internalizing: stable ordering improves client-side caching and LLM prompt cache hit rates. A server that shuffles tool order is invisibly burning its users' token budgets.

## Error codes: one fix, one policy

Two changes here. First, the resource-not-found error moves from the MCP-custom `-32002` to the JSON-RPC standard `-32602` (Invalid Params). If your client code matches the literal `-32002`, it breaks.

Second, the RC defines an allocation policy for the JSON-RPC server-error range: `-32000` to `-32019` stays implementation-defined (existing SDK usage is grandfathered), and `-32020` to `-32099` is reserved for the MCP specification. The new errors were renumbered to comply: `HeaderMismatch` is `-32020`, `MissingRequiredClientCapability` is `-32021`, `UnsupportedProtocolVersion` is `-32022`.

## Observability

W3C Trace Context propagation is now documented as a convention (SEP-414): the `_meta` keys `traceparent`, `tracestate`, and `baggage` carry trace context so OpenTelemetry spans correlate across client, gateway, and server regardless of SDK. If you run MCP in production, this is quietly one of the best changes in the release: distributed traces across an MCP hop stop being a per-SDK adventure.

## Why this matters for serverless and scale

Put it together and the operational story changes completely:

- **No sticky sessions.** Any instance answers any request, so a plain round-robin load balancer works. No session affinity, no shared session store.
- **Serverless becomes a first-class home.** A function invocation can serve a `tools/call` cold with zero warmup handshake. The request carries everything.
- **Gateways route on headers**, not JSON bodies.
- **Caching is explicit.** `ttlMs` lets clients stop hammering `tools/list`, and `cacheScope: "public"` lets a shared cache absorb discovery traffic entirely.
- **Failure handling is honest.** A dropped stream is a retry, not a resumption protocol.

The cost is that anything you were keeping in session state needs a new home: an explicit handle, a database keyed by the authenticated principal, or a rethink. That work is the bulk of the migration and is laid out in [06 - Migration checklist](06-migration-checklist.md).

Next: [03 - The extensions framework](03-the-extensions-framework.md).
