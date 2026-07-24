# Migration checklist for existing servers

> Written 2026-07-24 against the 2026-07-28 release candidate. The final spec lands 2026-07-28; if the final changes anything below, this file will be updated. Verify against the published final before shipping migration work that depends on exact field names.

Everything in files 01 through 05 condenses here into one question: you run an MCP server today, what do you actually do? The honest answer has three tiers. Some things break, some things degrade on a twelve-month clock, and a surprising amount is optional. Sort your server into those tiers first, then work the ordered checklist.

One framing fact before anything else, straight from the official SDK beta announcement: existing servers continue functioning, and July 28 is the specification publication date, not a cutoff. Nobody's server stops working on July 29. The pressure is directional, not immediate.

## Tier 1: what breaks

These are hard incompatibilities. They only bite when a "modern" (2026-07-28) implementation meets code that assumes the old behavior, but when they bite, they bite.

| If you rely on this | What happens | Fix |
| --- | --- | --- |
| `initialize` handshake against a modern-only server | Rejected; on HTTP the request fails validation with 400, on stdio it errors as an unknown method. Legacy clients have no fall-forward mechanism. | Serve dual-era (answer both `initialize` and per-request `_meta`) until your client population moves. |
| `Mcp-Session-Id` or any protocol-level session state | The header and the session are gone in modern mode. | Move state to server-minted handles passed as tool arguments, or key it off the authenticated principal. |
| Matching the literal error code `-32002` for missing resources | Modern servers return `-32602` (JSON-RPC Invalid Params). | Match both during transition. |
| The 2025-11-25 experimental Tasks API (`tasks/result` blocking, `tasks/list`, per-request opt-in) | Redesigned; `tasks/result` and `tasks/list` no longer exist in the extension. | Migrate to `tasks/get` polling, `tasks/update`, client-persisted task IDs. See [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md). |
| `notifications/elicitation/complete` or `elicitationId` (both added 2025-11-25) | Removed. | Correlate via your own identifier inside MRTR `requestState`. |
| SSE resumability (`Last-Event-ID`, event IDs) | Removed. A broken stream loses the in-flight request; clients MUST re-issue with a new request ID. | Make long tools idempotent or back them with tasks; do not design around stream resumption. |
| `ping`, `logging/setLevel`, `notifications/roots/list_changed` | Removed from the modern protocol. | Health-check at the transport level; take log level per-request from `_meta`. |
| Server-initiated `roots/list`, `sampling/createMessage`, `elicitation/create` mid-call | Replaced by the MRTR pattern. | Return `InputRequiredResult` and handle the retry. See [02 - The stateless core](02-the-stateless-core.md). |
| The standing HTTP GET notification stream, `resources/subscribe`, `resources/unsubscribe` | Replaced by `subscriptions/listen` with opted-in notification types. | Move change notifications to `subscriptions/listen`; rely on `ttlMs` caching for discovery freshness. |
| Gateways that strip unknown headers | Modern POSTs require `Mcp-Method` and `Mcp-Name`; a modern server rejects requests without them. | Update gateway config to pass (and ideally route on) the MCP headers. |

## Tier 2: what degrades

Deprecated under the new feature lifecycle policy: fully functional now, guaranteed for a minimum twelve-month window, removal only via a future SEP. New implementations should not adopt them. The spec maintains a public registry of deprecated features; check it each revision.

| Deprecated | Official replacement |
| --- | --- |
| Roots | Tool parameters, resource URIs, or server configuration |
| Sampling | Direct integration with LLM provider APIs |
| Logging | `stderr` for stdio transports; OpenTelemetry for structured observability |
| HTTP+SSE transport (deprecated since 2025-03-26, now formally in the lifecycle) | Streamable HTTP |
| `includeContext` values `"thisServer"` / `"allServers"` | Omit the field or use `"none"` |
| Dynamic Client Registration (RFC 7591) | Client ID Metadata Documents; DCR stays as a compatibility path. See [05 - Authorization hardening](05-authorization-hardening.md). |

Degrades, plural, is the right word: nothing here stops working this year, but every one of these is now technical debt with a countdown attached. The `includeContext` deprecation note in the changelog even ties its removal to the Sampling feature itself, so the pipeline is real.

## Tier 3: what is optional

- **Moving to the stateless core at all, for now.** Dual-era servers are fully specified; legacy clients keep working against them indefinitely per the compatibility matrix.
- **Every extension.** Tasks, MCP Apps, Enterprise-Managed Authorization, OAuth Client Credentials: all opt-in on both sides, all disabled by default in SDKs.
- **Clients calling `server/discover` up front.** Optional for clients; implementing it is mandatory for modern servers.
- **`x-mcp-header` custom headers** surfaced from tool parameters.
- **Trace context keys** (`traceparent`, `tracestate`, `baggage`) in `_meta`. SHOULD-level, cheap, and worth doing.
- **Deterministic `tools/list` ordering.** Also SHOULD-level, and it directly improves your users' prompt cache hit rates.
- **Richer JSON Schema.** SEP-2106 lets tool schemas use composition, conditionals, and references. Nothing forces you to use any of it.

## Choosing your posture: dual-era, modern-only, or wait

Before the checklist, make the one strategic decision explicitly. The spec's compatibility matrix (covered in [02 - The stateless core](02-the-stateless-core.md)) gives you three viable postures:

| Posture | What it means | Choose it when |
| --- | --- | --- |
| Stay legacy for now | Keep your current SDK line; change nothing on the wire | Your clients are pinned and known (an internal deployment, one desktop client), and you take the auth hardening separately |
| Dual-era | Answer both `initialize` and per-request `_meta` on the same endpoint | You serve clients you do not control. This is the default recommendation and what the beta SDKs do out of the box |
| Modern-only | Reject `initialize` outright | Greenfield servers, or once telemetry shows zero legacy traffic. Reward: no session code at all. Cost: every legacy client fails, with only your error message to explain why |

Whatever you pick, remember the spec's requirement for the modern-only case: name your supported protocol versions in the error you return to an `initialize` request, because that message may be the only diagnostic a legacy client can show its user.

## Self-audit: find your exposure

Before touching anything, grep your codebase for the markers of old behavior. Every hit maps to a row in the tables above:

```
Mcp-Session-Id
initialize
notifications/initialized
tasks/result
tasks/list
elicitationId
notifications/elicitation/complete
Last-Event-ID
logging/setLevel
notifications/roots/list_changed
resources/subscribe
sampling/createMessage
roots/list
includeContext
-32002
```

Not every hit is a problem (a dual-era server legitimately handles `initialize`), but every hit is a decision you should be able to defend.

## The ordered checklist

Work top to bottom. Steps 1 through 4 are safe before the final spec even ships; the rest you do on the stable SDKs.

1. **Inventory your exposure.** Run the self-audit grep above over server and client code. The result is your personal diff against the release.
2. **Do the auth hardening now.** None of it depends on the stateless core:
   - Protected Resource Metadata (RFC 9728) served and referenced from 401 challenges.
   - Audience validation (RFC 8707) enforced; no token passthrough.
   - Correct 403 `insufficient_scope` challenges with the full scope set.
   - `iss` emission and validation if you touch the authorization server.
   - Full list in [05 - Authorization hardening](05-authorization-hardening.md).
3. **Fix the cheap incompatibilities.** Accept both `-32002` and `-32602` in clients; stop depending on `ping` for liveness; make anything long-running idempotent.
4. **Design your state migration.** For each piece of session state, choose one:
   - An explicit handle returned by a tool and threaded back by the model (the spec's preferred pattern).
   - Storage keyed by the authenticated principal.
   - Deletion, because it was accidental state.
   This is the real engineering work of the migration; start it before touching SDKs.
5. **Pick up the new SDK line for your language.** Python v2 (`mcp[cli]==2.0.0b1`, `FastMCP` becomes `MCPServer`), TypeScript v2 (split packages, ESM-only, Node 20+, codemod available), Go v1.7.0-pre.1 (`StreamableHTTPOptions.Stateless = true`), C# v2.0.0-preview.1 (watch the `[Obsolete]` warnings). During the RC window pin exact beta versions; the maintainers say public APIs may still move before stable.
6. **Go dual-era, not modern-only.** The beta SDKs already answer both `server/discover` and legacy `initialize`. Keep both until your client telemetry says legacy traffic is gone; the spec explicitly supports serving both eras concurrently on one endpoint, selecting behavior from how each client opens.
7. **Adopt MRTR** for anything that used server-initiated elicitation or sampling mid-call: return `InputRequiredResult`, carry correlation data in `requestState`, and handle retries on any instance.
8. **Set `ttlMs` and `cacheScope` deliberately** on list and read results, and make `tools/list` ordering deterministic. These are required fields under the RC, and the values you pick are now part of your performance surface: a generous `ttlMs` with `cacheScope: "public"` can take discovery traffic off your origin entirely.
9. **Update your gateway.** Pass `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`; consider routing and rate-limiting on them, which is the payoff the headers exist for.
10. **Migrate off deprecated features** (Tier 2 table) as ordinary scheduled work within the window. Migrate experimental Tasks usage immediately if you have it, since that is Tier 1, not Tier 2.
11. **Decide on extensions last.** Tasks if you have long-running work, Apps if text genuinely is not enough, Enterprise-Managed Authorization if you sell into orgs with an IdP. Verify client support in the official client matrix before committing; declare fallback behavior either way, as [03 - The extensions framework](03-the-extensions-framework.md) requires.

## How to test against the new spec

- **Test with the official beta SDKs on both sides.** The beta announcement's explicit request is to run them against real workloads, especially behind gateways, and that is also the highest-yield test for your own migration: a modern beta client against your dual-era server, and your client against a modern-only beta server.
- **Walk the compatibility matrix.** The versioning spec defines the outcome of every client-era against server-era pairing. Reproduce at least these four locally:
  - Modern client against your server (should work statelessly).
  - Legacy client against your server (should negotiate legacy semantics if you are dual-era).
  - Your client against a modern-only server (should fail deterministically or work, never hang).
  - Your client against a legacy server (should fall back to `initialize` if you are dual-era).
  The legacy-to-modern-only pairing should fail with a diagnosable error naming supported versions, which the spec says modern-only servers SHOULD provide, since it may be the only diagnostic a legacy client can surface to its user.
- **Kill connections mid-request.** Resumability is gone; verify your client re-issues cleanly with a new request ID and your server tolerates the duplicate.
- **Test through your real gateway**, not just localhost: header passthrough, 400-body inspection for the HTTP fallback probe, and caching behavior against your `cacheScope` choices.
- **Exercise the version-mismatch path.** Send a request with a bogus protocol version and confirm you get `UnsupportedProtocolVersionError` (`-32022`) with a `supported` list, and that your client retries with a version from that list.
- **Watch the conformance work.** Under SEP-2484, Standards Track SEPs only reach Final once conformance suite scenarios exist, and official SDKs get scored under a tier system. As those conformance scenarios land in the spec repository, they become your acceptance tests; prefer them over home-grown assertions.
- **Report what you find.** SDK bugs to the relevant SDK repository, protocol issues to the modelcontextprotocol specification repository. During an RC window, reports are the mechanism by which the final gets fixed.

## Failure modes to expect

Predictable places migrations of this shape go wrong, based on the mechanics above:

- **The gateway eats the new headers.** Symptom: modern requests that work on localhost return 400 in staging. Cause: a proxy allowlist that drops `Mcp-Method` and `Mcp-Name`.
- **Era detection cached wrong.** The spec says clients cache the era per server process or origin. If you flip a server from dual-era to modern-only in place, clients holding a stale legacy determination will fail until they re-probe; version the change or expect a re-probe window.
- **Non-idempotent tools plus mandatory retries.** With resumability gone, a dropped stream means the client re-issues the request. If the tool charged a card or sent an email the first time, that is now your bug, not the network's.
- **A shared cache serving `cacheScope: "private"` data.** The field is only as good as your intermediary config; audit what your gateway actually caches against what your results declare.
- **Trailing-slash drift in the resource URI** breaking audience validation, per [05 - Authorization hardening](05-authorization-hardening.md).
- **Missing `resultType` handling in clients.** Modern servers always send it, but a client updated halfway may see legacy servers omit it; the spec's rule is to treat an absent field as `"complete"`, and clients that instead error on the missing field will reject every legacy response.
- **Returning tasks to clients that never opted in.** The Tasks extension forbids it, and clients without the capability will treat a `CreateTaskResult` as a malformed tool result. Gate on the per-request capability check, every time.

## Timeline sanity check

- March 9, 2026: the 2026 roadmap names the priorities.
- May 21, 2026: release candidate locked.
- June 18, 2026: Enterprise-Managed Authorization extension stable.
- June 29, 2026: beta SDKs for Python, TypeScript, Go, C#.
- July 28, 2026: final specification publishes. Not a cutoff.
- Deprecation window: minimum twelve months from deprecation to earliest possible removal, and removal requires its own SEP.

The maintainers' stated expectation is that implementers targeting `2026-07-28` will be able to adopt future revisions without rewriting transport or lifecycle code. That is the trade on offer: one genuinely disruptive migration now, in exchange for a core that is finally shaped like the infrastructure people actually run it on.

Back to the start: [01 - What is changing and why](01-what-is-changing-and-why.md).
