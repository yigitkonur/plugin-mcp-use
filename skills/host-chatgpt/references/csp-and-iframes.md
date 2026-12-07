# CSP and iframes for ChatGPT

Basis: OpenAI build guide (O1), plugin guidelines (O4), reference (O5), security guide (O11), widget-origin migration guide (S29). mcp-use produces the standard `_meta.ui.csp` (`${CLAUDE_PLUGIN_ROOT}/skills/mcp-apps/references/csp.md`).

- **Declare exact domains.** `connectDomains` for fetch/XHR/WebSocket, `resourceDomains` for images, fonts, scripts, styles. OpenAI reviews compare the declared CSP with what the UI actually does.
- **Nested frames are blocked by default.** The normal case for `frameDomains` is the server's **own registrable domain** (for example `api.example.com` may embed `app.example.com`); shared hosting is not ownership. Third-party origins are limited to cases where the embedded experience is essential. Submission requires a written justification, and iframe use can trigger extra review (O4 "Iframes and embedded pages", O5).
- **`redirect_domains`** for `window.openai.openExternal` is not part of `_meta.ui.csp`. Set it on the legacy `_meta["openai/widgetCSP"]` (snake_case: `connect_domains`, `resource_domains`, `frame_domains`, `redirect_domains`). mcp-use does not emit this key; add it through the resource's `_meta` if you use `openExternal` with redirects, or use `useOpenExternal()` for plain external links.
- **`_meta.ui.domain`** is required for plugin UI submission; it is your app's domain, used for Open in app and link handling, not the sandbox origin (`metadata.md`, and the widget origins section below).
- **Production origin.** mcp-use adds the server origin to `connectDomains`/`resourceDomains` from `MCP_URL`/`MCP_ASSETS_URL`. Without them the resource points at `http://127.0.0.1:<port>` (observed in the resource metadata), which a host that is not on the same machine as the server (ChatGPT in the cloud) cannot load.
- **`CSP_URLS` feeds connect and resource domains only** on mcp-use 2.12.2 and later (observed on 2.13.1, S29); on 2.11 it also filled `frame-src` and `base-uri`, which review reads as an embed request. Declare frame origins explicitly (`CSP_FRAME_DOMAINS`, `view.csp`).
- **Widgets run in an isolated iframe and cannot use the privileged browser APIs `window.alert`, `window.prompt`, `window.confirm` or `navigator.clipboard`** (O11). Build the confirmation or the copy button into the view; for destructive actions use the host's own confirmation prompt (tool annotations). Rule CG-U20 flags these calls.
- **An embedded page keeps its own CSP.** The widget's `connectDomains` and `resourceDomains` do not restrict requests made inside a page you embed through `frameDomains`; keep iframe origins specific and include the embedded experience in your security review (O11).
- Avoid `<iframe>` inside views (CG-U16).

## Widget origins (S29, announced deadline 15 December, year inferred 2026)
For remote MCP apps registered with ChatGPT the widget iframe is moving from a subdomain derived from your declared domain (or, without one, from connection details) to `https://mcp-endpoint-<hash>.web-sandbox.oaiusercontent.com`, where `<hash>` is the first 32 lowercase hex characters of the SHA-256 of the exact configured MCP server URL (UTF-8, no normalization: a trailing slash, other path or query gives a different origin). Servers configured directly in Codex Desktop use registration-based origins instead. Consequences to check:
- **CORS and third-party allowlists** must accept the new origin; the full `https://...` origin, no path.
- **Embedded pages** need `frame-ancestors` (an HTTP header, not a `<meta>` tag) that allows the widget origin and `https://chatgpt.com`; `_meta.ui.csp.frameDomains` only controls what the widget may embed and does not touch it. Keep the old origin allowed during the transition.
- **Browser storage** (`localStorage`, IndexedDB) under the old origin is not visible at the new one: start empty and reload state from the server.
- **Do not** replace `_meta.ui.domain` with the generated origin, and do not hard-code either origin (rule CG-R09). If you later change the MCP server URL, allow its new origin first.
- Find it with DevTools: the `data-mcp-app-origin-generated` attribute on the widget's host wrapper (outside the iframe) holds the full generated origin, and may differ from the iframe's active origin until the app migrates.

Sources: O1, O4, O5, O11, O13, M2, S29.
