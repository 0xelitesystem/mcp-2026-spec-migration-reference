# mcp-2026-spec-migration-reference

A plain-language walkthrough of the MCP 2026-07-28 specification release and what it changes for anyone running an existing MCP server, written against the release candidate.

**Status: written 2026-07-24 against the release candidate.** The final 2026-07-28 specification lands on July 28, 2026. Everything here is sourced from the official release candidate spec, the official MCP blog, and the modelcontextprotocol GitHub org. If anything changes between the RC and the final, this reference will be updated. Nothing here pretends the final is already out.

This is the largest revision of the Model Context Protocol since launch: the session and the `initialize` handshake are gone, extensions become the official way to ship optional capability, Tasks and MCP Apps arrive as extensions, and authorization gets a hard alignment with deployed OAuth practice. If you run an MCP server today, some of this breaks you, some of it degrades you on a 12-month clock, and a lot of it is optional. This reference sorts out which is which.

## Contents

- [01 - What is changing and why](01-what-is-changing-and-why.md) - the release at a glance, the design pressures behind it, and the verified version history of the spec.
- [02 - The stateless core](02-the-stateless-core.md) - what stateless means here, what replaced the handshake and the session header, and why serverless deployments just got much easier.
- [03 - The extensions framework](03-the-extensions-framework.md) - what an extension is, what moved out of core, and how capability negotiation works now.
- [04 - Tasks and MCP Apps](04-tasks-and-mcp-apps.md) - the redesigned task lifecycle, the server-rendered UI surface, and an honest maturity assessment of both.
- [05 - Authorization hardening](05-authorization-hardening.md) - the six-SEP auth cleanup, what each change fixes, and what server operators must actually do.
- [06 - Migration checklist for existing servers](06-migration-checklist.md) - what breaks, what degrades, what is optional, an ordered checklist, and how to test against the new spec.

## Who this is for

People who already run MCP servers, or maintain tooling around them, and need to know what the 2026-07-28 release means in practice: what to change, in what order, and what can safely wait. It assumes you know pre-2026 MCP basics (tools, resources, prompts, transports). If you do not, start with [mcp-basics-reference](https://github.com/0xelitesystem/mcp-basics-reference), which covers the pre-2026 fundamentals; this reference covers only what is new.

This reference is maintained alongside the rest of an MCP toolchain in this org: [mcp-public-servers-directory](https://github.com/0xelitesystem/mcp-public-servers-directory) (a curated registry of MCP servers), [mcp-server-config-builder](https://github.com/0xelitesystem/mcp-server-config-builder) (client config generation), and [mcp-server-minimal-templates](https://github.com/0xelitesystem/mcp-server-minimal-templates) (a minimal server starting point). Keeping those accurate against a moving spec is why this document exists.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. See [LICENSE](LICENSE).
