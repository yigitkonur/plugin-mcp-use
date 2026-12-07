# Content Security Policy, permissions, domain

Observed on mcp-use 2.11.0 (2026-10-20) by reading `resources/read` metadata from a running dev server and a production build (`mcp-use build` + `start`), and re-observed on 2.13.1 (2026-12-07, S29) where marked.

## The four buckets
`view.csp` accepts (type `McpUiResourceCsp` from `@modelcontextprotocol/ext-apps` 2.0.3):
| Bucket | CSP directive | Use |
|---|---|---|
| `connectDomains` | `connect-src` | `fetch`, XHR, WebSocket, EventSource |
| `resourceDomains` | `img-src`, `script-src`, `style-src`, `font-src`, `media-src` | images, fonts, CDN assets |
| `frameDomains` | `frame-src` | nested iframes (ChatGPT review needs a justification) |
| `baseUriDomains` | `base-uri` | allowed `<base>` URLs |
Empty or omitted means nothing beyond the server's own origin. List every origin the view's code touches and nothing else. Wildcard subdomains (`https://*.example.com`) are allowed by the spec; prefer exact hosts.

## Where domains come from (observed merge)
1. **The tool's `view.csp`**, listed first.
2. **Environment variables** on the server process: `CSP_CONNECT_DOMAINS`, `CSP_RESOURCE_DOMAINS`, `CSP_FRAME_DOMAINS`, `CSP_BASE_URI_DOMAINS`. **`CSP_URLS` is added to connect and resource only** (since 2.12.2; on 2.11 it also filled frame and base-uri, which ChatGPT review reads as a request to embed third-party iframes). Observed on 2.13.1 (`ran`): `CSP_URLS=https://cdn.example.com` appeared in `connectDomains` and `resourceDomains`, and `frameDomains` and `baseUriDomains` were absent.
3. **System defaults:** the server's own origin goes into `connectDomains` and `resourceDomains`. `MCP_URL` replaces the origin used for connect; `MCP_ASSETS_URL` sets where view JS/CSS is served from and goes into `resourceDomains`. With both set to public URLs, the resource's script and stylesheet tags point at `<MCP_ASSETS_URL>/mcp/_mcp-use/views/<name>/assets/…`.
4. Dev mode (`mcp-use dev`) additionally allows the local origin over `ws://` for hot reload and adds `scriptDirectives: ["'unsafe-eval'"]`. Production output has neither.

`frameDomains` and `baseUriDomains` are left out of the metadata when their merged lists are empty (2.12.5; `ran` on 2.13.1: only the variable you set appears). Domains are normalized to origins and de-duplicated. A request from a view to an origin not in the final list is blocked by the host, which shows up as a blank or half-rendered view.

## Production checklist
- Set `MCP_URL` (and `MCP_ASSETS_URL` if assets live elsewhere) to the public origin. Without them the resource points at `http://127.0.0.1:<port>`, which a host that is not on the same machine as the server cannot reach.
- Prefer `view.csp` for origins specific to one view and env vars for deploy-wide ones. To declare frame or base-uri domains, set `CSP_FRAME_DOMAINS`, `CSP_BASE_URI_DOMAINS` or `view.csp` explicitly; `CSP_URLS` no longer does.
- After a change, read the resource metadata back: `mcp-use client <name> resources read ui://views/<name>.html` (copy the exact URI from `resources list`: a production build appends `?v=<build id>`, though reads accept the bare form) (or `mcp-use-probe`, Phase 2) and compare against the origins in the view code.

## Permissions
`view.permissions` is an **object**, not a list: `{ camera: {}, microphone: {}, geolocation: {}, clipboardWrite: {} }`. Hosts may honor it by setting the iframe `allow` attribute; a view must feature-detect and cope with a denial.

## `domain`
`view.domain` sets the app's own domain for hosts that need it (ChatGPT submission requires `_meta.ui.domain`; see `host-chatgpt`). Mcp-use emits it only when you set it. Since 2.12 (observed on 2.12.2, S28; 2.11.2 returned the authored value and hashed it for Claude): a `view.domain` with a path is normalized to its origin for ChatGPT and other hosts (`https://app.example.com/some/path` reads back as `https://app.example.com`), and for a Claude read `_meta.ui.domain` is `<first 32 hex of sha256(public MCP endpoint)>.claudemcpcontent.com`. The endpoint is `MCP_URL` origin + `/mcp`, or `MCP_URL` verbatim when it has a path (CSP domains still use the origin); the authored `view.domain` no longer matters for Claude. Do not overwrite the generated domain in response middleware.

Sources: M2, S11, O1, O5, S25, S27, S28, S29.
