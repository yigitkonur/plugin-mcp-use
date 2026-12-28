# Versions, removed APIs, and drift

**Use the latest versions.** A new project installs `mcp-use`, `@mcp-use/cli` and `@mcp-use/client` at npm `latest` and upgrades them when they move (`/mcp-use:upgrade`); pin only when the user deploys to an environment that needs it. `data/versions.json` `known_good` is what these references were **last verified** against, not a pin: `mcp-use` 2.14.0 (support floor 2.8.0), `@mcp-use/cli` 5.7.0, `@mcp-use/inspector` 20.5.0, `@mcp-use/client` 2.6.0, `create-mcp-use-app` 2.2.0, `@openai/apps-sdk-ui` 0.2.2, `@modelcontextprotocol/ext-apps` 2.2.0 (as of 2026-12-28). Pages that say "2.11.0" were written against it; the 2.11.0 and 2.11.2 `.d.ts` files are byte-identical (all 120, S27), 2.12.2 changed 5 (S28), 2.13.1 changes 17 and adds 6 (events), none removed (S29), 2.13.3 changes none (S30), and 2.14.0 changes 17 and adds 2 (extensions, view registry; S31), so they hold for 2.14.0 except where a page says otherwise. mcp-use published 2.8.2 to 2.14.0 between 2026-10-09 and 2026-12-18; check the installed version first (`mcp-use-detect` reports it).

## Removed or changed from v1 (verified absent or deprecated in 2.11.0)
| Old | Now |
|---|---|
| `import … from "mcp-use/server"` | `from "mcp-use"` (no `./server` export key) |
| CommonJS, Node < 22.22.2 | ESM, Node `>=22.22.2` |
| `server.getHandler()` | `server.fetch`; `toNodeHandler(server)` from `mcp-use/node` for Node/Express (`getHandler` still exists, `@deprecated`) |
| `text()`, `object()`, `array()`, `error()`, `mix()`, `widget()` … | raw `CallToolResult` (all still exported, `@deprecated` in `response-helpers.d.ts`) |
| `widget({ props, output })` (deprecated helper), tool `widget: { name }`, `resources/<n>/widget.tsx`, `ui://widget/<n>.html` | `view: { name }` on the tool, `views/<n>/view.tsx`, `ui://views/<n>.html`; return `structuredContent` directly |
| `useWidget()`, `useWidgetProps()`, `<McpUseProvider>` | `useToolContext<"tool">()`; no aggregate provider (not exported) |
| `ctx.elicit()`, `ctx.sample()` | `inputRequired` round trip (`elicitation.md`); no server-side sampling |
| `ctx.req` | `ctx.request` (`ctx.req` still exists as a deprecated alias) |
| `ctx.log(...)` | `ctx.sendLog(...)` |
| `ctx.client.supportsApps()` | `ctx.client.supportsViews()` |
| tool `schema` | `inputSchema` (`schema` is still accepted on tools; prompts use only `schema`) |
| `server.listen({ stdio: true })` | not available; Streamable HTTP only |

## Added after 2.8.2 (from the changelog; present in 2.11.0 types)
`server.mentions()` (2.9.0), `oauthProxy`/`upstreamToken`, `isBuilding()`, `mcp-use deploy --no-github` (2.10.0), view `description` → `openai/widgetDescription` (2.10.1).

## Changed in 2.12 and 2.13 (released; S28, S29)
- **2.12.2:** `view.domain` is normalized to its origin; the Claude `*.claudemcpcontent.com` host is derived from the public MCP endpoint (`MCP_URL` origin + `/mcp`, or `MCP_URL` verbatim when it has a path), not from the authored `view.domain` (`${CLAUDE_PLUGIN_ROOT}/skills/mcp-apps/references/csp.md`, `deploy.md`). `CSP_URLS` now feeds only `connectDomains` and `resourceDomains`; `frameDomains` and `baseUriDomains` come only from `CSP_FRAME_DOMAINS`, `CSP_BASE_URI_DOMAINS` or `view.csp` (2.12.5 also omits them when empty). Observed on 2.13.1 (S29).
- **2.12.3:** `@mcp-use/cli` 5 (Manufact Cloud commands, new command layout: `cli.md`, `deploy.md`) and middleware on `resources/read` for view reads: `ctx.view?: { name }`, which can arrive with `auth` undefined on a `mixedAuth` server (`ran` on 2.13.1: `{"name":"my-view"}`; `context-and-middleware.md`).
- **2.12.4 to 2.12.10:** production view URIs carry the build id. 2.12.4 put it in the path (`ui://views/<name>-<16 hex>.html`); 2.12.10 moved it to a `?v=<16 hex>` cache key. On 2.13.1 `tools/list` and `resources/list` show `ui://views/<name>.html?v=<build id>` from `mcp-use start` and the bare `ui://views/<name>.html` from `mcp-use dev`; the id changes on every build, and reads ignore it (bare, any `?v=`, and the path-versioned form all resolve). Landing pages link a mounted Inspector (`getInstallTargets({ inspectorUrl })`).
- **2.13.0:** MCP Events, experimental (`server.event()`, `events` server option, `mcp-use/events` stores): `events.md`. `@mcp-use/client` 2.5.0 adds `@mcp-use/client/events` and `useMcpEvent`.
- **2.13.2 and 2.13.3 (S30):** no `.d.ts` change. The bundled official SDK (`@modelcontextprotocol/server`, `core`, `client`, pinned exactly) moves from 2.3.1 to 2.5.0 for a `fast-uri` security fix, which changes tool results: a result with `structuredContent` and no `content` gets a text block holding the JSON (`content: []` stays empty), and a root-`$ref` `outputSchema` (zod `.meta({ id })`) now carries `type: "object"` (`ran` on 2.13.3). Hono moves to ^4.13.23. `create-mcp-use-app` 2.2.0 adds the `lane-payments` template (`${CLAUDE_PLUGIN_ROOT}/skills/new/references/templates.md`).
- **2.13.4:** `@mcp-use/client` 2.5.2 follows a custom protected-resource metadata URL through the OAuth proxy (Cloudflare Access Managed OAuth; changelog).
- **2.14.0 (S31):** experimental `extensions` option (`advanced.md`); servers with views advertise `io.modelcontextprotocol/ui`; skills are validated (string-only `metadata`) and listed with `size`, `ttlMs`, `cacheScope` (`skills-over-mcp.md`); the Inspector API is same-origin only (`cli.md`); Events run as an extension. The bundled official SDK stays at 2.5.0 and `ext-apps` at 2.0.3, behind npm `latest` (2.6.0, 2.2.0): a direct dependency on either installs a second copy.
- **Upcoming, not in `latest` (S32):** `canary` `2.14.1-canary.0` moves the bundled official SDK from 2.5.0 to 2.6.0 (mcp-use PR #3328: resource reads for URIs that URL parsing rewrites; malformed `resources/read` and `prompts/get` answer `-32602`). No `.d.ts` change; not run.

## Drift procedure
The full method is `AGENTS.md`, "Keeping up with upstream"; the weekly job (`scripts/weekly-update.sh`) runs it.
1. `node scripts/drift.mjs`: npm latest against `known_good`, vendor pages against `data/doc-hashes.json`.
2. Compare the two tarballs (`npm pack mcp-use@<old> mcp-use@<new>`): `.d.ts` bytes, `package.json` exports, dependencies and engines. Release notes are often empty stubs; the tarball is the evidence.
3. Run `sh scripts/typecheck-fixtures.sh --latest` and `sh scripts/migration-workspace.sh --check --latest`. A failing fixture means a reference is stale; fix it, then set `known_good` to what you verified.
4. Rules that name an API carry `min_mcp_use`/`max_mcp_use` in `data/guard-rules.tsv` (unused until a rule needs a bound).

Sources: M1, M2, S27, S28, S29, S30, S31, S32.
