# `create-mcp-use-app` templates (observed 2026-10-20 on 2.1.0, re-checked on 2.1.1, 2.1.2 and, 2026-12-14, on 2.2.0)

`npx create-mcp-use-app@latest <name> --template <t> --npm --install [--skills|--no-skills]`. Run without `--skills` or `--no-skills` it still copies the official skill (non-interactive default). `npx create-mcp-use-app --list-templates` lists the templates.

| Template | Contents | Fix after scaffolding |
|---|---|---|
| `blank` | a minimal server, no tools | add a tool |
| `mcp-server` | tool `fetch-weather` (annotations: `readOnlyHint`, `openWorldHint` only), prompt `review-code`, `landing.tsx`, `public/` | add `destructiveHint: false` to the tool (ChatGPT review needs all three); replace the demo |
| `mcp-apps` | tools `show-app` (bound to view `my-view`) and `say-hello`, both with all three annotations; `views/my-view/` (React, icons, tooltip, mesh gradient); `view.csp` for Google Fonts | replace the demo tool and view; keep the three annotations |
| `lane-payments` (2.2.0) | tool `generate_report` priced at $5 through Lane (`@getonlane/mcp-payments ^0.1.0`), Better Auth sign-in served by the same server (`oauthBetterAuthProvider`, `auth.ts`, `/sign-in`, `/consent`), `env.ts`, `.env.example` with `LANE_API_KEY` and `BETTER_AUTH_SECRET`, `landing.tsx` | add the three annotations (the tool declares none; it also uses `schema`, write `inputSchema`); copy `.env.example` to `.env` and fill it; use it only when the user wants paid tools: it needs a Lane account and a sign-in. Typecheck and build pass; the checkout flow was not run (S30) |

`blank`, `mcp-server`, `mcp-apps` and `lane-payments` all ship a `landing.tsx` (S27, S30).

Every template: `package.json` pins `mcp-use` exactly, to **npm latest at scaffold time** (the scaffolder rewrites the template's `workspace:*`; 2.14.0 on 2026-12-21, whatever the scaffolder's own version is, S27, S28, S29, S30, S31), `typescript ^7.0.2` and `@types/node ^22.20.0` as devDependencies (`mcp-server`, `mcp-apps` and `lane-payments` also `zod ^4.6.6`; `lane-payments` adds `react ^19.2.7`, `better-auth ^1.7.6`), `"type": "module"`, `engines.node >=22.22.2`, scripts `dev`, `build`, `start`, `deploy`, `typecheck`; `tsconfig.json`; generated `mcp-env.d.ts`; `.gitignore` (ignores `.mcp-use/`, `node_modules/`; not `.manufact/`, the Cloud project link, S29).

With skills copied: `.claude/skills/mcp-apps-builder/`, `.agents/skills/mcp-apps-builder/`, `.cursor/skills/mcp-apps-builder/` (a 3.7 KB router plus seven short references). It tells the agent to treat installed types as the source of truth, which matches this plugin; both can coexist.

Not installed by the template: `@mcp-use/client` (needed by `mcp-use client` and `mcp-use screenshot`) and `@openai/apps-sdk-ui` (ChatGPT styling).

Sources: S13, S16, S27, S28, S29, S30, S31.
