# `mcp-use` CLI

Verified against `@mcp-use/cli@4.5.0` (2026-10-20), re-checked on 4.5.2 and 4.5.5 (S27, S28), on **5.6.1** (2026-12-07, S29: `--help` of every command was diffed between 4.5.5 and 5.6.1) and on **5.6.3** (2026-12-14, S30: all 25 commands' `--help` byte-identical to 5.6.1; a fresh `lane-payments` and `mcp-apps` scaffold passed typecheck and build). `dev`, `build`, `start`, `typecheck`, `client` and `screenshot` print identical help in both, and a fresh `mcp-apps` scaffold ran through typecheck, build, start and dev on 5.6.1. What 5 changed is the Cloud half (below). `mcp-use --version` prints the resolved `mcp-use` package version, not the CLI's; there is no `generate-types` command (`typecheck` refreshes `mcp-env.d.ts`). The CLI is installed by `mcp-use`, so `npx mcp-use <command>` works in any project. Boolean flags take no value (`--tunnel`, never `--tunnel=false`; the CLI answers `--tunnel does not take a value`, exit 2).

| Command | Use |
|---|---|
| `mcp-use dev [-p <port>] [--host h] [--entry f] [--path dir] [--mcp-dir d] [--views-dir d] [--tunnel] [--no-open] [--no-inspector]` | dev server with view hot reload and the Inspector. Exit 0 started, 2 bad arguments, 1 startup failure. Prints the MCP endpoint (default `http://localhost:3000/mcp`). |
| `mcp-use typecheck [--path dir] [--entry f] [--mcp-dir d] [-- <tsc options>]` | regenerates `mcp-env.d.ts` and runs the project's TypeScript compiler. |
| `mcp-use build [--source-maps] [--inline] [--no-views-config] [--path dir] [--entry f] [--mcp-dir d] [--views-dir d]` | builds `.mcp-use/build/index.js` and bundles views. Exit 1 on failure (including malformed `skills/`). |
| `mcp-use start [-p] [--host h] [--path dir] [--tunnel] [--with-inspector]` | serves the production build. |
| `mcp-use client connect <name> <url> [-H 'Name: value'…] [--no-oauth] [--auth-timeout ms] [--protocol auto\|legacy\|modern] [--no-open]` | saves a server. Then `mcp-use client <name> tools list`, `tools describe <tool>`, `tools call <tool> key=value key:=<json> [--json]`, `resources list`, `resources read <uri>`, `prompts list`, `prompts get`, `auth login\|status\|logout`. `mcp-use client list` and `remove <name>` manage saved servers. |
| `mcp-use screenshot (--server <name> \| --mcp <url>) --tool <tool> [key=value…] [--theme light\|dark] [--width px] [--height px] [--device-scale-factor n] [--delay ms] [--timeout ms] [--output file.png] [-H 'Name: value'…] [--inspector url] [--cdp-url url] [--json]` | calls a view-backed tool and saves the rendered view as a PNG. |
| `mcp-use deploy [path] [--no-github \| --external-url <url>] [--env K=V] [--yes] [--json] …` | deploys to Manufact Cloud and **waits for the deployment** (`--no-wait` returns its id). It mutates remote state; never run it without the user asking. Flags and the rest of the Cloud commands: `deploy.md`. |
| `mcp-use login`, `logout`, `whoami`, `org`, `link`, `unlink`, `servers`, `deployments`, `env`, `logs`, `events`, `analytics`, `domains`, `github`, `alerts`, `evals`, `checklist`, `feedback` | Manufact Cloud commands (new layout in 5.x; `deploy.md`). Never run them unasked; they use the user's account. |
| `mcp-use skills install` (alias `add`) `[--path dir] [--json]` | copies the CLI's version-matched coding-agent skills (including Manufact Cloud guidance) into `.cursor/skills`, `.claude/skills` and `.agents/skills`, offline. It writes into the project: ask first; it overlaps `create-mcp-use-app --skills`. |

## Things that bite
- `mcp-use client` and `mcp-use screenshot` need the optional package **`@mcp-use/client`** in the project. Without it: `{"error":{"code":"client_install_required",…}}`. Install it as a devDependency (ask first).
- `screenshot --wait-for <selector>` is evaluated in the **outer page**, not inside the view's iframe: `--wait-for body` works, `--wait-for "[data-status='ready']"` times out with `browser_timeout`. Use `--delay 1500` instead.
- A view that paints no background looks black with dark text in the light-theme PNG (the capture host's backdrop shows through). Judge light-mode contrast only for views that paint their own surface.
- Default screenshot width is 768 px (an inline ChatGPT card).
- `mcp-use dev --tunnel` opens a public URL (`https://<name>.tunnel.mcp-use.run/mcp`) to your local server. Do not use it with real credentials or data. The Inspector is not reachable through it (`/mcp/inspector` → 404, verified, S7).
- `create-mcp-use-app` is a separate package: `npx create-mcp-use-app@latest <name> --template mcp-server|mcp-apps|blank|lane-payments [--npm|--pnpm|--bun] [--install|--no-install] [--skills|--no-skills] [--sdk-version <v>]`. Since 2.1.2 it rejects unknown options, extra project names and invalid names before creating files. `lane-payments` (2.2.0) is the paid-tool template (`${CLAUDE_PLUGIN_ROOT}/skills/new/references/templates.md`); `/mcp-use:new` does not offer it. `--skills` copies the official `mcp-apps-builder` skill into `.claude/skills`, `.agents/skills` and `.cursor/skills`.

## Two layers of verification
1. Protocol: tools, resources, prompts and skills through `mcp-use client` (or `mcpc`). Exit codes and JSON, no model involved.
2. Model: does an LLM pick the right tool and does the view render? That needs a host (Inspector chat, ChatGPT developer mode, Archestra). `/mcp-use:verify` walks both.

Sources: M1, S16, S7, S27, S28, S29, S30.
