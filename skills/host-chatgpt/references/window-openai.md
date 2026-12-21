# `window.openai` (optional bridge)

OpenAI's guidance (O1, O5): its reference page now calls this API legacy and points new work at the MCP Apps and MCP extensions specs (S29); start with the open MCP Apps bridge; use `window.openai` only for ChatGPT-specific capabilities, and **feature-detect each one**. mcp-use's hooks (`mcp-use/react`) cover the standard parts, so most views never touch `window.openai`.

| Need | Standard / mcp-use | `window.openai` extension |
|---|---|---|
| Tool arguments and result | `useToolContext` | `toolInput`, `toolOutput`, `toolResponseMetadata` (widget-only result metadata: `status`, `call_tool_result`, `mcp_tool_result`, the full result envelope including hidden `_meta`) |
| Call another tool | `useCallTool` | `callTool(name, args)` |
| Post a follow-up message | `useSendFollowUp` | `sendFollowUpMessage({ prompt, scrollToBottom })` |
| UI state across renders | `useViewState` | `widgetState`, `setWidgetState(state)` (synchronous; a per-instance snapshot, not a source of truth or durable storage) |
| Theme, locale, size, safe area | `useViewTheme`, `useHostContext` | `theme`, `locale`, `maxHeight`, `safeArea`, `view`, `userAgent` |
| Display mode | `useDisplayMode` | `requestDisplayMode({ mode })` (on mobile PiP may become fullscreen) |
| Open a link | `useOpenExternal` | `openExternal({ href, redirectUrl })`; redirect targets need `redirect_domains` |
| Files | `useFiles` | `uploadFile(file, { library? })`, `selectFiles()` (feature-detect: the library may be unavailable), `getFileDownloadUrl({ fileId })` |
| Modal, close, height | — | `requestModal({ params?, template? })` (omit `template` for the current one, or pass another `ui://` template registered by the same server), `requestClose()`, `notifyIntrinsicHeight(...)`, `setOpenInAppUrl({ href })` |
| Checkout | — | `requestCheckout` is a private beta for select marketplaces (O1); commerce rules are in `submission.md` |

Navigation needs no API: the sandbox mirrors the iframe's history into ChatGPT's own controls, so ordinary routing (for example React Router) works (O5, read 2026-12-21; not run).

Rules:
1. `window.openai?.method` or `typeof window.openai?.method === "function"` before use. Never branch on a host or product name.
2. Never make core behavior depend on it; the same view must work on other hosts.
3. `localStorage`/`sessionStorage` are not a place for core state; keep business data on the server (O1).
4. Locale: read `document.documentElement.lang`.
5. To show the model images the user picked, `setWidgetState` takes the structured shape `{ modelContent, privateContent, imageIds }` (model-visible text or JSON, UI-only state, file ids for later turns); only ids from `uploadFile`, `selectFiles`, file params or tool-result file references belong in `imageIds` (O1, S29).
6. For tools that need approval, treat a missing initial `toolInput` as normal; the host delivers it through `ui/notifications/tool-input` after approval (O5). `useToolContext` handles this as `pending`.

Sources: O1, O5, M2, S29, S31.
