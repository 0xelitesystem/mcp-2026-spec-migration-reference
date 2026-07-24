# What is changing and why

> Written 2026-07-24 against the 2026-07-28 release candidate. The final spec lands 2026-07-28. This file will be updated if the final differs from the RC.

The Model Context Protocol is getting its largest revision since launch. The release candidate for the `2026-07-28` specification was locked on May 21, 2026, announced on the official MCP blog, and the final specification ships July 28, 2026. In between sits a ten-week validation window during which SDK maintainers and implementers were asked to test the RC against real workloads.

This file covers what the release contains at a high level, why the maintainers made these changes, and the verified version history of the spec so you can place this release in context. The rest of the reference goes deep on each area.

## The release at a glance

Five things define this release:

1. **A stateless protocol core.** The `initialize`/`notifications/initialized` handshake and the `Mcp-Session-Id` header are gone. Every request now carries its protocol version and client capabilities in `_meta`, and a new `server/discover` RPC replaces the handshake for capability discovery. Any server instance can handle any request. Details in [02 - The stateless core](02-the-stateless-core.md).

2. **A first-class extensions framework.** Optional capability now ships as named, independently versioned extensions negotiated through an `extensions` map in capabilities, maintained in dedicated `ext-*` repositories under the modelcontextprotocol GitHub org. Details in [03 - The extensions framework](03-the-extensions-framework.md).

3. **Tasks and MCP Apps.** Long-running work gets a redesigned task lifecycle (polling via `tasks/get`, input via `tasks/update`, cooperative `tasks/cancel`), moved out of the core protocol into the official `io.modelcontextprotocol/tasks` extension. Servers can also ship interactive HTML UIs rendered in sandboxed iframes via the MCP Apps extension. Details in [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md).

4. **Authorization hardening.** Six SEPs align MCP authorization with how OAuth 2.0 and OpenID Connect are actually deployed: issuer validation per RFC 9207, credential binding to the issuing authorization server, `application_type` during registration, refresh token guidance, scope accumulation rules, and the deprecation of Dynamic Client Registration in favor of Client ID Metadata Documents. Details in [05 - Authorization hardening](05-authorization-hardening.md).

5. **A formal deprecation policy.** Features now move Active to Deprecated to Removed with a minimum twelve-month window between stages, and a public registry tracks everything currently deprecated. Roots, Sampling, and Logging enter that pipeline in this release. What that means for your server is in [06 - Migration checklist](06-migration-checklist.md).

The official announcement calls this "the largest revision of the protocol since launch." Having read the full changelog, that is not marketing. The wire lifecycle that every MCP implementation was built on since 2024 is replaced.

## The SEP index

MCP changes land as SEPs (specification enhancement proposals). If you want to trace any claim in this reference back to the primary source, these are the ones that make up the release, verified against the RC changelog:

| SEP | Area | What it does |
| --- | --- | --- |
| SEP-2575 | Core | Removes `initialize`/`initialized`; per-request `_meta`; adds `server/discover` and `subscriptions/listen`; removes `ping`, `logging/setLevel`, SSE resumability |
| SEP-2567 | Core | Removes protocol-level sessions and `Mcp-Session-Id`; explicit server-minted handles for cross-call state |
| SEP-2322 | Core | Multi Round-Trip Requests (MRTR); required `resultType` on all results |
| SEP-2260 | Core | Server-initiated requests only while actively processing a client request |
| SEP-2243 | Transport | Required `Mcp-Method` and `Mcp-Name` headers; `x-mcp-header` custom headers |
| SEP-2549 | Transport | `ttlMs` and `cacheScope` on list/read results via `CacheableResult` |
| SEP-414 | Observability | W3C Trace Context conventions in `_meta` (`traceparent`, `tracestate`, `baggage`) |
| SEP-2106 | Schema | Full JSON Schema 2020-12 for tool `inputSchema`/`outputSchema` |
| SEP-2164 | Schema | Resource-not-found error moves from `-32002` to JSON-RPC standard `-32602` |
| SEP-2133 | Extensions | The extensions framework itself |
| SEP-1865 | Extensions | MCP Apps |
| SEP-2663 | Extensions | Tasks redesigned and moved out of core into an official extension |
| SEP-2468 | Auth | `iss` validation per RFC 9207 |
| SEP-837 | Auth | `application_type` during Dynamic Client Registration |
| SEP-2352 | Auth | Credentials bound to the issuing authorization server |
| SEP-2207 | Auth | Refresh token guidance for OpenID Connect |
| SEP-2350, SEP-2351 | Auth | Scope accumulation during step-up; `.well-known` discovery suffix |
| SEP-2577 | Lifecycle | Deprecates Roots, Sampling, Logging |
| SEP-2596 | Lifecycle | The feature lifecycle and deprecation policy; reclassifies HTTP+SSE and `includeContext` values |
| SEP-2484 | Governance | Conformance suite scenarios required before Final status; SDK tier system |
| SEP-1850 | Process | PR-based SEP workflow |

## The design pressures behind it

The changes did not come out of nowhere. The 2026 MCP roadmap, published on the official blog on March 9, 2026, named the problems directly. By early 2026, MCP had grown from a local tool-wiring protocol into production infrastructure inside enterprises, and that growth exposed four pressure points.

**Stateful sessions do not scale horizontally.** The `initialize` handshake plus `Mcp-Session-Id` pinned a client to a server instance. Remote deployments needed sticky routing, shared session stores, and gateways that inspect request bodies to route traffic. That is a poor fit for load balancers and a non-starter for serverless platforms. The roadmap named transport evolution and scalability as its first priority; SEP-2575 and SEP-2567 are the answer.

**Enterprises need audit trails, SSO, and predictable gateway behavior.** Per-user OAuth consent for every server was described by the maintainers as an authorization tax. The Enterprise-Managed Authorization extension (stable as of June 18, 2026) and the auth hardening SEPs are the response.

**Agent workloads need a real task lifecycle.** The experimental Tasks feature shipped in `2025-11-25` and hit problems in production use serious enough that the maintainers redesigned it rather than promote it as-is. The roadmap called out retry semantics and result expiry as open questions at the time.

**Governance was a bottleneck.** SEP review was centralized. The release moves extensions into dedicated repositories with delegated maintainers, each tied to a Working Group or Interest Group, formalizes a contributor ladder, and adds a rule (SEP-2484) that Standards Track SEPs only reach Final status once conformance suite scenarios exist.

The roadmap's own framing: "Production deployments have different needs than the early experiments that got us here, and the roadmap now reflects that." The same post noted that SEPs aligned with the roadmap priorities get expedited review, which is why the 2026-07-28 changelog reads like the roadmap executed line by line.

## Verified version history

Dates below are verified against the releases page of the modelcontextprotocol/modelcontextprotocol GitHub repository. Notes are limited to what the official changelog and release notes confirm.

| Version | Status | Notes |
| --- | --- | --- |
| 2024-10-07 | Stable | Earliest tagged protocol revision, pre-dating the public launch version. |
| 2024-11-05 | Stable | The initial public revision; a later `2024-11-05-final` tag rolled up its backwards-compatible changes. |
| 2025-03-26 | Stable | Introduced the Streamable HTTP transport; the older HTTP+SSE transport has been deprecated since this revision. |
| 2025-06-18 | Stable | Next stable revision; supported version negotiation for backward and forward compatibility. |
| 2025-11-25 | Stable | Added the experimental Tasks feature and URL-mode elicitation (with `elicitationId`), both reworked or removed in 2026-07-28. Shipped with a release candidate first. |
| 2026-07-28 | Release candidate | RC locked May 21, 2026. Final scheduled for July 28, 2026. The subject of this reference. |

Two patterns worth noticing:

- The project has settled into date-stamped revisions with an RC cycle before each stable release, and `2026-07-28` is the second release to get a formal RC.
- The gap between `2025-11-25` and `2026-07-28` is eight months, the longest between revisions so far, which tracks with the size of the rewrite.

## What is not changing

Reading "largest revision since launch" and panicking is the wrong response. The following holds:

- **The primitives survive.** Tools, resources, and prompts remain the core server-side surface. `tools/list`, `tools/call`, `resources/read`, `prompts/list` all still exist.
- **JSON-RPC remains the base.** Messages are still JSON-RPC 2.0. The stdio and Streamable HTTP transports remain.
- **July 28 is not a cutoff.** The official SDK beta announcement is explicit: existing servers continue functioning, and July 28 is the specification publication date, not a deadline. New clients fall back to `initialize` when they reach older servers.
- **Backwards compatibility is specified, not improvised.** The spec defines "modern" (2026-07-28 and later), "legacy" (2025-11-25 and earlier), and "dual-era" implementations, with a full compatibility matrix and transport-specific probing rules. A dual-era server answers `initialize` from old clients and per-request `_meta` from new ones, on the same endpoint.
- **Deprecated is not removed.** Roots, Sampling, Logging, and the HTTP+SSE transport keep working through a minimum twelve-month deprecation window, and removal requires its own SEP.

The maintainers also put a forward promise in writing: their expectation is that implementers targeting `2026-07-28` will be able to adopt future revisions without rewriting transport or lifecycle code. This release is positioned as the disruptive one that buys stability afterward.

## SDK support status

As of the RC window, official beta SDKs implementing the release candidate exist for four languages, announced June 29, 2026 on the MCP blog.

**Python v2.**

- Install with `pip install "mcp[cli]==2.0.0b1"`.
- The API renames `FastMCP` to `MCPServer`; decorator patterns carry over.
- Beta servers answer both the new `server/discover` and legacy `initialize`.

**TypeScript v2.**

- The monolithic package splits into `@modelcontextprotocol/server` and `@modelcontextprotocol/client`.
- ESM-only, Node.js 20 or later.
- Tool schemas move to Standard Schema, and a codemod assists migration.
- The v1.x line gets at least six more months of updates.

**Go v1.7.0-pre.1.**

- Gentler path, no API restructuring.
- The new protocol is enabled via `StreamableHTTPOptions.Stateless = true`.

**C# v2.0.0-preview.1.**

- Also no restructuring; deprecated features are marked `[Obsolete]`.

The betas are betas: the announcement tells you to pin exact versions because public APIs may still change before stable. Practical guidance on using them to test your migration is in [06 - Migration checklist](06-migration-checklist.md).

## Who feels this release, and how hard

Not everyone is affected equally. A rough sorting:

- **Local stdio servers wired into one desktop client**: least affected. Your SDK upgrade eventually flips you to the modern lifecycle, and dual-era support in the betas means nothing breaks in the meantime. The deprecations (Roots, Sampling, Logging) are your main to-do list.
- **Remote Streamable HTTP servers behind load balancers or gateways**: most affected, and most rewarded. The session removal deletes your sticky-routing problem, but you own the state migration, the new required headers, and the caching fields.
- **Server authors using experimental Tasks or server-initiated elicitation and sampling**: real code changes, detailed in [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md) and [02 - The stateless core](02-the-stateless-core.md).
- **Client authors**: the biggest surface: era detection, retry-on-version-error, MRTR handling, `resultType` handling, and the auth validation duties in [05 - Authorization hardening](05-authorization-hardening.md).
- **Registry and tooling maintainers** (this org included): extension support becomes a per-implementation matrix rather than a single version number, and metadata about which era a server speaks becomes something worth tracking.

## The primary sources

Everything in this reference traces to these, and they are worth having open while you migrate:

- The release candidate announcement: `blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/` (May 21, 2026).
- The SDK beta announcement: `blog.modelcontextprotocol.io/posts/sdk-betas-2026-07-28/` (June 29, 2026).
- The Enterprise-Managed Authorization announcement: `blog.modelcontextprotocol.io/posts/enterprise-managed-auth/` (June 18, 2026).
- The 2026 roadmap: `blog.modelcontextprotocol.io/posts/2026-mcp-roadmap/` (March 9, 2026).
- The RC changelog and spec pages: `modelcontextprotocol.io/specification/draft/` until the final publishes under its own version path.
- The spec repository and releases: `github.com/modelcontextprotocol/modelcontextprotocol`.
- The extension repositories: `github.com/modelcontextprotocol/ext-auth`, `ext-apps`, and the Tasks extension repository.

## How to read this reference

Files 02 through 05 each cover one area of the release in depth, in plain language, with the SEP numbers so you can trace every claim back to the spec repository. File 06 turns all of it into an ordered migration checklist.

Every technical claim in this reference comes from the official sources listed above. Where the RC and the final could plausibly diverge, that is flagged inline. Where something is an opinion about maturity or migration priority, it is labeled as one.

Next: [02 - The stateless core](02-the-stateless-core.md).
