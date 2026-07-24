# The extensions framework

> Written 2026-07-24 against the 2026-07-28 release candidate. Extension identifiers and repository names below are from the official extensions documentation and the modelcontextprotocol GitHub org; anything that changes in the final will be updated here.

Before this release, MCP had exactly two speeds for new capability: land it in the core spec, or leave it out. That is how the core accumulated features with very different adoption levels, and it is why every spec revision was high-stakes. `2026-07-28` adds a third speed: extensions, made first-class by SEP-2133.

This file covers what an extension is, how negotiation works now, what moved out of core, and what the framework means for you as a server operator.

## What an extension is

An extension is an optional, named, independently versioned addition to the protocol. The official docs give three motivating categories:

- **Modular** features, such as distinct authentication mechanisms.
- **Specialized** features, such as industry-specific logic.
- **Experimental** features being incubated for potential core inclusion.

The important properties:

- **Optional.** Extensions are always disabled by default and require explicit opt-in from the developer. SDKs are not required to implement any extension to be protocol-conformant, and SDK maintainers have full autonomy over which extensions they support.
- **Additive.** Extensions do not modify or break core behavior; a server that uses one must still work (or fail cleanly) against a client that does not.
- **Composable.** Extensions are designed to work together without conflicts; an implementation can adopt several at once.
- **Independently versioned.** Extension updates are managed by the extension repository maintainers and do not require core maintainer review or a spec revision.

## Identifiers

Every extension has a unique identifier of the form `{vendor-prefix}/{extension-name}`, following the same naming rules as `_meta` keys, with a mandatory prefix. Official extensions use the `io.modelcontextprotocol` prefix:

| Identifier | Extension |
| --- | --- |
| `io.modelcontextprotocol/tasks` | Tasks |
| `io.modelcontextprotocol/ui` | MCP Apps |
| `io.modelcontextprotocol/oauth-client-credentials` | OAuth client credentials flow |

Third parties use a reversed domain name they own, Java-package style: a company that owns `example.com` publishes `com.example/my-extension`. This matters more than it looks: it makes vendor extensions collision-proof without a central registry, which is the same trick the `_meta` namespace uses.

## How negotiation works now

Clients and servers advertise extensions in an `extensions` field added to `ClientCapabilities` and `ServerCapabilities`. The field is a map from extension identifier to a per-extension settings object. Each extension defines the schema of its own settings object, and an empty object means "supported, no settings."

Under the stateless core (see [02 - The stateless core](02-the-stateless-core.md)), the client's side of this rides in `_meta` on every request, inside `io.modelcontextprotocol/clientCapabilities`:

```json
{
  "params": {
    "_meta": {
      "io.modelcontextprotocol/clientCapabilities": {
        "tools": {},
        "extensions": {
          "io.modelcontextprotocol/tasks": {},
          "io.modelcontextprotocol/ui": {
            "mimeTypes": ["text/html;profile=mcp-app"]
          }
        }
      }
    }
  }
}
```

The server's side is advertised in its `server/discover` result:

```json
{
  "capabilities": {
    "tools": {},
    "extensions": {
      "io.modelcontextprotocol/tasks": {},
      "io.modelcontextprotocol/ui": {}
    }
  }
}
```

On legacy protocol versions the same `extensions` map rides in the `initialize` request and response instead, which means the extension mechanism itself is usable from clients and servers that have not yet moved to the 2026 core. That is deliberate: extensions were designed to work across protocol versions, and the official examples show negotiation over `initialize` with `protocolVersion` set to `2025-06-18`.

### Graceful degradation is mandatory

If one party supports an extension and the other does not, the supporting party MUST either revert to core protocol behavior or reject the request with an appropriate error. Extensions SHOULD document their expected fallback behavior.

The docs give the two canonical postures:

| Posture | Example | When to choose it |
| --- | --- | --- |
| Fall back to core behavior | A server offering UI-enhanced tools still returns meaningful text content for clients without the UI extension | The extension enriches an interaction that works without it |
| Reject the request | A server whose security model depends on an auth extension refuses clients that lack it | The extension is load-bearing and silent fallback would be unsafe or misleading |

Decide which posture each of your extension dependencies takes, and write it down in your server docs.

## Where extensions live

Official extensions live in the modelcontextprotocol GitHub org, in repositories with an `ext-` prefix, with delegated maintainers:

| Repository | Contents |
| --- | --- |
| `ext-auth` | Authorization extensions: OAuth Client Credentials, Enterprise-Managed Authorization |
| `ext-apps` | MCP Apps: interactive UI elements in conversational clients |
| the Tasks extension repository | MCP Tasks: asynchronous execution for long-running operations |

Experimental extensions get their own incubation lane: repositories with an `experimental-ext-` prefix (the docs cite `experimental-ext-interceptors` as an example). Ground rules, quoted from the official docs:

- Every experimental extension must be associated with a Working Group or Interest Group.
- Repositories and published packages must clearly indicate experimental status, in the README and the package name.
- Core Maintainers retain oversight, including the ability to archive or remove experimental repos.

Note the wording on Tasks: as of the RC window, the official docs point at the Tasks specification via both an `ext-tasks` card and the `experimental-ext-tasks` repository. That inconsistency in the docs is itself a maturity signal; see the honest assessment in [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md).

## The Extensions Track

New extensions go through a SEP-based process with its own track:

1. **Propose**: file a SEP in the main MCP repository, type Extensions Track.
2. **Implement**: build at least one reference implementation in an official SDK. This is required before the SEP can even be reviewed, which is a quietly excellent rule: no paper standards.
3. **Review**: Core Maintainers review and have final authority over inclusion.
4. **Publish**: on approval, the extension is added to the extension repository via PR.
5. **Adopt**: other clients, servers, and SDKs implement it.

Extension specifications must use RFC 2119 language (MUST, SHOULD, MAY) and must have an associated working group or interest group. Experimental extensions graduate to official through this same process, referencing the incubation repo and its reference implementations as evidence of practicality.

## Versioning and breaking changes

Extensions evolve independently of the core protocol, but the framework has explicit backwards-compatibility rules.

Preferred: evolve within the extension using capability flags or versioning inside the settings object. If a breaking change is unavoidable, mint a new identifier, for example `io.modelcontextprotocol/my-extension-v2`.

The definition of a breaking change is spelled out in the official docs:

- Removing or renaming fields.
- Changing field types.
- Altering the semantics of existing behavior.
- Adding new required fields.

If you publish your own extension, hold yourself to that list. If you depend on someone else's, it tells you exactly what you can safely assume between versions of the same identifier.

## What moved out of core, and what starts here

The framework changes the shape of the core spec in both directions:

- **Out of core:** the experimental Tasks feature from `2025-11-25` leaves the core protocol and re-lands as the official `io.modelcontextprotocol/tasks` extension, redesigned along the way (SEP-2663). This is the template for how experimental core features get handled from now on: incubate, learn from production, re-land as an extension.
- **Born as extensions:** MCP Apps (SEP-1865) and the auth extensions (Enterprise-Managed Authorization, OAuth Client Credentials) ship as extensions from day one and may never enter the core. The Enterprise-Managed Authorization extension reached stable on June 18, 2026, entirely on its own schedule, which is exactly the decoupling the framework was built for.
- **Core stays smaller:** with Roots, Sampling, and Logging deprecated in this release (see [06 - Migration checklist](06-migration-checklist.md)), the core protocol is converging on the primitives with universal adoption, with everything else negotiable.

## What this means for server operators

Practical consequences, in rough priority order:

1. **Check the `extensions` map before using extension behavior.** Under the stateless core the client's capabilities arrive on every request; the Tasks extension, for example, requires the server to verify the client declared support before returning a task handle. Never assume.
2. **Expect capability to arrive faster than spec revisions.** Extension updates do not wait for a protocol release. If you maintain client tooling or a server registry, extension support becomes a per-implementation matrix, not a single version number. The official docs maintain a client support matrix for exactly this reason; consult it before depending on an extension in production.
3. **Your own vendor features get a legitimate home.** If your server has custom behavior negotiated through ad hoc `_meta` keys or tool naming conventions, a `com.yourdomain/feature` extension with a documented settings schema is now the standard-conformant way to ship it.
4. **Opt-in is real.** SDKs ship with extensions disabled by default. If your deployment depends on one, that dependency belongs in your deployment docs and your config validation, or users will hit silent fallback behavior and file bugs that are actually configuration.
5. **Version extension dependencies separately from the protocol.** An extension can make a breaking change (under a new identifier) while the core protocol version stays put, and vice versa. Pin and track both.

The two extensions most likely to matter to you, Tasks and MCP Apps, get a full treatment next.

Next: [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md).
