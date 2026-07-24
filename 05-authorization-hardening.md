# Authorization hardening

> Written 2026-07-24 against the 2026-07-28 release candidate authorization spec. RFC numbers and MUST/SHOULD levels below are quoted from the RC; anything that changes in the final will be updated here.

Authorization is where MCP's growth showed the most strain. The pre-2026 model worked, but it left gaps that only show up when the protocol meets real OAuth deployments: identity providers with quirks, clients registering dynamically at scale, tokens crossing trust boundaries they should not cross. `2026-07-28` closes those gaps with a set of focused SEPs, and separately, the ecosystem shipped an enterprise SSO story as an extension.

This file covers the baseline model (briefly), what each change fixes, and then the part you came for: what server operators must actually do.

## The baseline, in one section

The fundamentals did not change, so this is a recap; [mcp-basics-reference](https://github.com/0xelitesystem/mcp-basics-reference) covers the pre-2026 model in full.

- Authorization is OPTIONAL and defined for HTTP transports. stdio servers keep getting credentials from the environment and SHOULD NOT follow the HTTP authorization spec.
- The roles are pure OAuth 2.1: the MCP server is a resource server, the MCP client is an OAuth client, and an authorization server (co-hosted or separate) issues tokens.
- The spec builds on a named stack: OAuth 2.1 (draft), RFC 6750 (bearer tokens), RFC 8414 (AS metadata), RFC 8707 (resource indicators), RFC 9728 (protected resource metadata), RFC 9207 (issuer identification), OpenID Connect Discovery, and the Client ID Metadata Documents draft.

The non-negotiables carried forward, per the RC spec:

- MCP servers MUST implement OAuth 2.0 Protected Resource Metadata (RFC 9728), and clients MUST use it to discover the authorization server.
- Authorization servers MUST provide RFC 8414 metadata or OpenID Connect Discovery; clients MUST support both discovery mechanisms.
- Clients MUST send the RFC 8707 `resource` parameter (the canonical URI of the MCP server) in both authorization and token requests, whether or not the authorization server supports it.
- MCP servers MUST validate that access tokens were issued specifically for them as the intended audience, MUST reject invalid or expired tokens with HTTP 401, and MUST NOT accept or transit any other tokens. No token passthrough, full stop.
- Tokens travel only in the `Authorization: Bearer` header, never in the URI query string.

The entry point of the whole flow is still the 401 challenge:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                         scope="files:read"
```

The client extracts the metadata URL, discovers the authorization server, registers or presents its identity, and runs the OAuth 2.1 code flow with PKCE and the `resource` parameter.

## What changed and what each change fixes

### Issuer validation (SEP-2468, RFC 9207)

**The gap:** an OAuth client talking to multiple authorization servers can be tricked into delivering an authorization code to the wrong one, the classic mix-up attack. Nothing in the earlier spec forced MCP clients to check who actually answered.

**The fix:** authorization servers SHOULD include the `iss` parameter in authorization responses (including error responses), and those that do MUST advertise it via `authorization_response_iss_parameter_supported` in their metadata. Clients MUST record the expected issuer from validated metadata before redirecting, alongside the PKCE verifier, and MUST validate against it before redeeming the code. The RC specifies the exact decision table:

| AS advertises `iss` support | `iss` present in response | Client action |
| --- | --- | --- |
| `true` | yes | Compare to recorded issuer, exact string comparison |
| `true` | no | Reject the response |
| `false` or absent | yes | Compare to recorded issuer anyway |
| `false` or absent | no | Proceed |

Comparison is exact: no case folding, no default-port elision, no trailing-slash or percent-encoding normalization. On a mismatch the client MUST NOT act on or even display the error fields. The spec states that a future revision is expected to upgrade issuer inclusion from SHOULD to MUST, so build for that now.

### Client identity: application_type (SEP-837)

**The gap:** during Dynamic Client Registration, MCP clients (which are very often desktop apps and CLIs) did not say what kind of application they were, and OpenID Connect servers defaulted them to `"web"`, producing redirect URI conflicts for native apps using loopback redirects.

**The fix:** clients are required to declare an appropriate `application_type` during registration.

### Credential binding (SEP-2352)

**The gap:** clients persisted registered credentials and could reuse them against a different authorization server than the one that issued them, for example after a server migrated to a new identity provider. That turns a routine migration into a credential confusion problem.

**The fix:** client credentials are bound to the issuing authorization server. Clients MUST key persisted credentials by the issuer identifier, MUST NOT reuse them with a different authorization server, and MUST re-register when the authorization server changes.

### Refresh tokens (SEP-2207)

**The gap:** requesting refresh tokens from OpenID Connect servers was undocumented folklore.

**The fix:** documented. Clients that want refresh tokens MUST keep them confidential in transit and storage, SHOULD declare `refresh_token` in their `grant_types`, MAY request `offline_access` when the authorization server advertises it in `scopes_supported`, and MUST NOT assume a refresh token will be issued; the authorization server retains discretion. Notably for operators: MCP servers SHOULD NOT include `offline_access` in their advertised scopes or `WWW-Authenticate` challenges, because refresh behavior is a client-to-AS concern, not a resource requirement.

### Scope accumulation and step-up (SEP-2350, SEP-2351)

**The gap:** what happens when a client holding a token gets challenged for more scope was underdefined, and clients could lose previously granted permissions by re-authorizing with only the newly challenged scopes. The `.well-known` discovery suffix handling also needed clarification.

**The fix:** a fully specified step-up flow. Servers respond to insufficient scope like this:

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope",
                         scope="files:write",
                         resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                         error_description="File write permission required for this operation"
```

The `scope` parameter carries everything needed for the current operation in a single challenge; the spec explicitly warns against dribbling out one missing scope per retry, which forces multiple authorization rounds for one operation. Scope accumulation is a client-side responsibility: on step-up, the client computes the union of previously requested scopes and the new challenge, re-authorizes with that set, retries a bounded number of times, and treats further failure as permanent. This division lets servers stay stateless about client scope sets, which fits the rest of the release. Clients MUST also treat challenged scopes as authoritative and assume no particular relationship between them and `scopes_supported`.

### Registration: Client ID Metadata Documents replace DCR (PR #2858)

**The gap:** RFC 7591 Dynamic Client Registration means every client that ever connects registers itself into the authorization server's database, with self-asserted metadata. At MCP scale that is unbounded registration churn with weak identity.

**The fix:** the RC deprecates Dynamic Client Registration as a registration mechanism in favor of Client ID Metadata Documents, an IETF draft in which the client's ID is an HTTPS URL it controls and the authorization server fetches the client's metadata from that URL at authorization time, validating it and the redirect URIs. Authorization servers and clients SHOULD support Client ID Metadata Documents; DCR drops to MAY, retained for backwards compatibility with authorization servers that do not yet support the new mechanism. Registration now has three mechanisms with a defined selection priority: Client ID Metadata Documents, pre-registration, and Dynamic Client Registration.

## A note on canonical resource URIs

Audience binding only works if everyone agrees on what the resource is called. The RC defines the canonical URI of an MCP server per RFC 8707 and gives concrete examples worth copying into your config validation.

Valid canonical URIs:

- `https://mcp.example.com/mcp`
- `https://mcp.example.com`
- `https://mcp.example.com:8443`
- `https://mcp.example.com/server/mcp` (when the path is needed to identify one server among several)

Invalid:

- `mcp.example.com` (missing scheme)
- `https://mcp.example.com#fragment` (contains a fragment)

Clients SHOULD send the most specific URI they can, and the spec recommends consistently using the form without a trailing slash unless the slash is semantically significant. If your server, your gateway, and your authorization server disagree about the trailing slash, audience validation fails in ways that look like random 401s; pick one form and enforce it everywhere.

## The enterprise story: an extension, not core

Alongside the core hardening, the Enterprise-Managed Authorization extension went stable on June 18, 2026, announced on the official MCP blog and maintained in the `ext-auth` repository (see [03 - The extensions framework](03-the-extensions-framework.md)).

The problem it solves: in an enterprise, every user consenting to every MCP server individually is an authorization tax, and IT has no central control over which servers get organizational access.

The mechanism: during single sign-on, the client obtains an Identity Assertion JWT Authorization Grant (ID-JAG, a draft IETF standard) from the enterprise identity provider and exchanges it at the MCP server's authorization server for an access token. Users authenticate once through corporate identity; access to provisioned MCP servers follows from organizational groups and roles. Okta's Cross App Access (XAA) is the first supported identity provider implementation.

If you sell into enterprises, this extension is the difference between "every employee clicks consent for every server" and "IT provisions it once." It composes with the core flow rather than replacing it, which is the extension framework working as designed.

## What server operators must do

Concrete actions, ordered by how likely they are to bite:

1. **Serve Protected Resource Metadata (RFC 9728).** This was already required and is now the anchor of the whole discovery flow. Your 401 responses should carry a `WWW-Authenticate` header with the `resource_metadata` URL and SHOULD include a `scope` parameter guiding the client's first request.
2. **Enforce audience binding.** Validate that every token was issued for your canonical resource URI (RFC 8707). Reject everything else with 401. Never forward a token upstream. If you are behind a gateway that terminates auth, confirm the gateway enforces audience, not just signature validity.
3. **Get your 403s right.** Insufficient scope is 403 with `error="insufficient_scope"` and a complete `scope` parameter for the operation, plus `resource_metadata` for consistency. Emit all missing scopes in one challenge, and be consistent about your scope inclusion strategy so clients see predictable behavior.
4. **If you run the authorization server too:** emit `iss` in authorization responses and advertise it in metadata now, ahead of the expected SHOULD-to-MUST upgrade; support Client ID Metadata Documents; keep DCR only as a compatibility path; and expect clients to declare `application_type`.
5. **If your server migrates identity providers**, expect clients to re-register: their credentials are bound to your old issuer by spec. Plan the migration comms accordingly instead of debugging mystery auth failures for a month.
6. **Do not advertise `offline_access`** in `scopes_supported` or challenges. Refresh tokens are between the client and the authorization server.
7. **Client-side, if you also maintain one:** record the expected issuer before every redirect, validate `iss` per the table above, key stored credentials by issuer, implement union-of-scopes step-up with a retry cap, and send the `resource` parameter always.

None of this requires the stateless core; the auth hardening applies wherever you are on the migration path in [06 - Migration checklist](06-migration-checklist.md). It is the part of the release you can and should adopt first.

## Quick reference: the normative table

The requirements above, compressed for review meetings. "RS" is your MCP server acting as resource server, "AS" is the authorization server, "C" is the client.

| Who | Level | Requirement |
| --- | --- | --- |
| RS | MUST | Implement RFC 9728 Protected Resource Metadata |
| RS | MUST | Validate token audience against the canonical resource URI; 401 on invalid or expired tokens |
| RS | MUST NOT | Accept or transit tokens issued for anything else |
| RS | SHOULD | Include `scope` in `WWW-Authenticate` on 401; full scope set on 403 `insufficient_scope` |
| RS | SHOULD NOT | Advertise `offline_access` in scopes or challenges |
| AS | MUST | Implement OAuth 2.1; provide RFC 8414 metadata or OpenID Connect Discovery |
| AS | SHOULD | Support Client ID Metadata Documents; include `iss` in authorization responses (advertised in metadata) |
| C | MUST | Use Protected Resource Metadata for discovery; support both discovery mechanisms |
| C | MUST | Send the RFC 8707 `resource` parameter in authorization and token requests |
| C | MUST | Validate a present `iss` against the recorded issuer, exact comparison, before redeeming the code |
| C | MUST | Key persisted credentials by issuer; re-register when the AS changes |
| C | MUST NOT | Put tokens in query strings, or assume refresh tokens will be issued |
| C | SHOULD | Declare `application_type`; accumulate scopes as a union on step-up, with a retry cap |

Next: [06 - Migration checklist](06-migration-checklist.md).
