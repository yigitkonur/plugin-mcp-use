# Skills over MCP (SEP-2640)

An mcp-use server can serve agent skills (instructions plus reference files) next to its tools. Use a skill when a multi-step procedure or a policy would overload a tool description. Tools act, resources expose read-only content, prompts return message templates, skills teach the agent how to combine them.

## Layout
```text
my-server/
├── skills/
│   └── process-refund/
│       ├── SKILL.md          # YAML frontmatter with name and description, then the procedure
│       └── references/policy.md
├── index.ts
└── package.json
```
`SKILL.md` must begin with YAML frontmatter containing `name` and `description`. Keep it procedural; put long policies in `references/`.

## Enable and validate
- A `skills/` directory is discovered by default. `skills: true`, `skills: { directory: "custom-skills" }` or `skills: false` on `new MCPServer({...})` control it.
- `mcp-use build` fails (exit 1) on a malformed skill. Observed on 2.14.0 with `@mcp-use/cli` 5.7.0 (S31): a `SKILL.md` without frontmatter gives `SKILL.md frontmatter: line 1: SKILL.md must begin with a "---" line (skill skipped)`.
- **Since 2.14.0 `metadata` values must all be strings** (`version: "1"`, not `version: 1`): otherwise `frontmatter metadata must map strings to strings (skill skipped)` and the build fails, so a project that built on 2.13 can stop building. `dev` validates too. Defaults: 512 files and 16 MiB per skill; hidden entries and symbolic links are skipped (changelog 5.7.0).

## What a client sees (2.11.0, 2026-10-20; re-observed on 2.14.0, 2026-12-21)
- Capability: `extensions["io.modelcontextprotocol/skills"] = { "directoryRead": true }`.
- Every skill file is a resource with URI `skill://<skill-name>/<path>` (for example `skill://process-refund/SKILL.md`, `skill://process-refund/references/policy.md`), readable with `resources/read`.
- `skills/list` returns `{ skills: [{ uri, frontmatter: { name, description, metadata? }, resources: [{ uri, digest, size }] }], resultType: "complete" }`, plus `ttlMs` and `cacheScope` on `2026-07-28` (`size`, `ttlMs`, `cacheScope` since 2.14.0).
- `skills/get` takes `{ uri }` (not `name`).
- Over raw HTTP the 2026 protocol requires the `Mcp-Method` header matching the body (`Mcp-Method: skills/list`), `mcp-protocol-version: 2026-07-28`, and the `_meta` client envelope in `params` (S17); the legacy `initialize` handshake also works. `mcp-use-probe` and `mcp-use client` do this for you.
- mcp-use 2.11 to 2.13 emit `digest` without `size`, `ttlMs` or `cacheScope`, which the official Skills schema requires: a strict client (the official `SkillsClient`, or `mcpc` 0.7.0's `skills-list`) may reject their list (S27). Upgrade to 2.14.0, or read `skill://…` URIs with `resources-read`. The strict clients were not re-run against 2.14.0.
- `@mcp-use/client` 2.6.0 adds `connection.skills`, which checks static files against the manifest's sizes and SHA-256 digests (changelog; not run).

## Verify
`mcp-use client <name> resources list` shows the `skill://` entries; `resources read skill://<name>/SKILL.md` returns the body.

Sources: M1, M2, S17, S27, S31.
