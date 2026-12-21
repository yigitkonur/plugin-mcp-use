# ChatGPT extensions in mcp-use

Spec: OpenAI MCP extensions (O6, re-read 2026-12-21, S31: commit d596980b of 2026-12-15; the table reflects each client's latest release and names no version) and the "Plugin Extensions" overview (O2); mcp-use API from its 2.11.0 types, re-checked by grep of the 2.14.0 `dist` (S31). **Platform support is O6's Platform Support table ("Web" is hosted Work in the browser): a snapshot to re-check, not a guarantee.** Use the `openai-docs` MCP server for current status.

| Extension | What it does | mcp-use | Platforms (O6 table) |
|---|---|---|---|
| Global entrypoint | launches the app from ChatGPT's top-level launcher; the tool must accept `{}`; opens fullscreen | `view.entrypoints: [{ type: "global" }]` | all |
| Thread entrypoint | launches in a conversation; accepts `{}`; one instance per thread | `{ type: "thread" }` | all |
| File entrypoint | opens as the viewer for files with given extensions; the tool receives `{ file: { name, resourceUri, … } }`; `resourceUri` is opaque, intercepted by ChatGPT | `{ type: "file", extensions: [".csv"] }` (the spec writes extensions with a leading "."; O2's example omits it: use the dot) | desktop only |
| Structured settings | native settings screen from a read tool and an update tool; a tool action button on Desktop and Web must be runnable without extra input | `server.settings({...})` | all |
| Deep links | `https://chatgpt.com/plugins/<plugin-id>/app/<tool-name>?path=<encoded-app-relative-url>`; the app reads it from `hostContext["openai/deepLink"]` | `useDeepLink()` → `{ url }` | no table row: the `codex` scheme (Desktop), `chatgpt` (iOS and Android) and the web link |
| Deep link entrypoint | opens matching `http(s)` links clicked in local threads; the tool receives `{ url }` (next section) | no typed option: raw `_meta` | desktop only* |
| Annotations | users annotate elements of the app through the Browser Annotation API and share them as context | nothing to declare | desktop only |
| Composer @-mentions | search tool backing mentions in the composer | `server.mentions({...})` (mcp-use ≥ 2.9.0) | desktop, web; iOS and Android* (app resource search is unavailable in device-connected Codex Remote sessions) |
| Extended model context | `ui/update-model-context` extensions; each call replaces the app instance's prior context; `openai/title` and `openai/description` on text, image and resource blocks (mobile does not show `openai/description`) | `useModelContext()` (`${CLAUDE_PLUGIN_ROOT}/skills/mcp-apps/references/hooks.md`) | all (mobile*) |
| Extended forms | `OpenAIForm` through elicitation; OpenAI-registered servers need multi-round-trip requests (MRTR); web supports only explicit resource choices in hosted MCP App forms | `inputRequired.elicit` (`${CLAUDE_PLUGIN_ROOT}/skills/mcp-use-server/references/elicitation.md`) | desktop; web*; no mobile |
| Extended message sending | `ui/message` metadata: `target` `"active"` or `"new"`, `send: false` (draft only; Desktop and Web reject the whole draft if any block is visible only to the assistant); same content blocks and presentation metadata as model context | none in mcp-use (use `useSendFollowUp()` for the plain form) | all (mobile*) |
| WebMCP | agents discover and call tools a view registers through `document.modelContext`; the 2026-10-21 spec said ChatGPT does **not** support the MCP Apps SDK's `App.registerTool()`, the 2026-12-14 page no longer says it (do not rely on it either way) | none | desktop only |
| Tab label | `document.title` overrides the tab title, a loading `<link rel="icon">` overrides the icon (default: tool title and tool or server icon) | write them in the view's HTML | desktop, web |
| Extended sandbox permissions | `_meta["openai/ui"].permissions` `localNetwork` and `loopbackNetwork` (`{}`), next to standard `_meta.ui.permissions` (`camera`, `microphone`, `geolocation`, `clipboardWrite`); a loopback app also needs a matching `connectDomains` entry; users manage them under Device access | none in mcp-use: set the key on the view resource's `_meta` yourself | desktop only |
| Occluding rects | `hostContext["openai/occludingRects"]`: CSS-pixel rectangles (`x`, `y`, `width`, `height`) covered by the floating composer, sent again through `ui/notifications/host-context-changed`; empty outside fullscreen; older hosts omit it | none in mcp-use (read `hostContext` yourself) | desktop, web |
| Plugin onboarding | `extensions["com.openai"].onboardingSkill` in the plugin manifest (shown in the submission page, S30); the O6 spec no longer has a section or table row for it | n/a (plugin packaging) | not stated |

The deep-link format is `?path=`, not `?route=`; the app-open scheme is `codex` on Desktop and `chatgpt` on iOS and Android (the `?path=` web link is unchanged). Entrypoint tools are invoked without model-chosen arguments, and `visibility` is ignored when a tool is invoked as an entrypoint.

## Entrypoints
<!-- fixture: chatgpt-entrypoints -->
```ts
import { MCPServer } from "mcp-use";
import { z } from "zod";

const server = new MCPServer({ name: "viewer", version: "1.0.0" });

// Global/thread entrypoints: the input schema must accept {}.
export const openDashboard = server.tool(
  {
    name: "open-dashboard",
    title: "Open dashboard",
    description: "Open the dashboard. Read-only.",
    inputSchema: z.object({}),
    outputSchema: z.object({ ready: z.boolean() }),
    annotations: { readOnlyHint: true, destructiveHint: false, openWorldHint: false },
    view: { name: "dashboard", entrypoints: [{ type: "global" }, { type: "thread" }] },
  },
  async () => ({ content: [{ type: "text", text: "Dashboard ready." }], structuredContent: { ready: true } }),
);

// File entrypoint: the input is { file: { name, resourceUri } }.
export const openCsv = server.tool(
  {
    name: "open-csv",
    title: "Open CSV",
    description: "Show a CSV file as a table. Read-only.",
    inputSchema: z.object({ file: z.object({ name: z.string(), resourceUri: z.string() }) }),
    outputSchema: z.object({ file: z.object({ name: z.string(), resourceUri: z.string() }) }),
    annotations: { readOnlyHint: true, destructiveHint: false, openWorldHint: false },
    view: { name: "csv-viewer", entrypoints: [{ type: "file", extensions: [".csv", ".tsv"] }] },
  },
  async ({ file }) => ({ content: [{ type: "text", text: `Opened ${file.name}` }], structuredContent: { file } }),
);

export default server;
```

## Deep link entrypoint (website links, spec of 2026-12-15)
A `deepLink` entrypoint lets Desktop open matching website links in your app. `patterns` are URL patterns with `http` or `https` and a fully qualified host (a leading `*.` is allowed; IP addresses and `localhost` are ignored). A site can skip the permission prompt by serving `/.well-known/openai-deep-link-association.json` with `{ "targets": [{ "mcpUrl": "https://mcp.example.com/mcp" }] }` (or `{ "appId": … }`). A tab can claim later links with the `openai/deepLink/setReusePatterns` request and then receives `openai/notifications/deepLink`.

mcp-use 2.14.0 has no `deepLink` type in `view.entrypoints`. Write it in the tool's `_meta` and **leave `view.entrypoints` off that tool: it replaces the raw list** (`ran`, S31). Not run in ChatGPT.

<!-- fixture: chatgpt-deeplink-entrypoint -->
```ts
import { MCPServer } from "mcp-use";
import { z } from "zod";

const server = new MCPServer({ name: "docs", version: "1.0.0" });

export const openDoc = server.tool(
  {
    name: "open-doc",
    title: "Open document",
    description: "Open a document from its web link. Read-only.",
    inputSchema: z.object({ url: z.string() }),
    outputSchema: z.object({ url: z.string() }),
    annotations: { readOnlyHint: true, destructiveHint: false, openWorldHint: false },
    view: { name: "doc-viewer" },
    _meta: { "openai/ui": { entrypoints: [{ type: "deepLink", patterns: ["https://docs.example.com/doc/*"] }] } },
  },
  async ({ url }) => ({ content: [{ type: "text", text: `Opened ${url}` }], structuredContent: { url } }),
);

export default server;
```
Check the URL on the server before fetching anything it names: it is input.

## Settings (`server.settings`)
Fields are `{ schema, title, description? }` (a primitive Standard Schema: boolean, string, string enum, number or integer). `read(ctx)` and `update(set, ctx)` **both return every effective value**. `layout` groups use `kind: "group"` with items of `{ kind: "property", property }` or `{ kind: "tool", tool }` (a `title` on a tool item is deprecated and ignored: the label comes from the referenced tool's own `title`, O6). There is no `type`, `label`, `default`, `secret`, or `void` return. Persistence and authorization are yours. mcp-use registers the read and update tools (named `settings.read` and `settings.update`): observed on 2.11.0 (S26), the read tool carries only `readOnlyHint: true`, the update tool carries no annotations, and neither has a description, so the CG-T01 and CG-T05 probes flag them as warnings.
**Never put credentials here** (API keys, passwords, one-time codes are restricted data, O4).

<!-- fixture: chatgpt-settings -->
```ts
import { MCPServer } from "mcp-use";
import { z } from "zod";

const server = new MCPServer({ name: "prefs", version: "1.0.0" });

let current = { units: "metric" as "metric" | "imperial", notifications: true };

server.settings({
  fields: {
    units: { schema: z.enum(["metric", "imperial"]), title: "Units", description: "How to show measurements" },
    notifications: { schema: z.boolean(), title: "Notifications" },
  },
  layout: [
    {
      kind: "group",
      title: "Preferences",
      items: [
        { kind: "property", property: "units" },
        { kind: "property", property: "notifications" },
      ],
    },
  ],
  read: () => current,
  update: (set) => {
    current = { ...current, ...set };
    return current;
  },
});

export default server;
```
(The module-level `current` is for the example only; real settings belong in per-user storage keyed by `ctx.auth`.)

### Wrong: the older note's shape (rejected by the compiler)
<!-- fixture-bad: chatgpt-settings-old-shape -->
```ts
import { MCPServer } from "mcp-use";

const server = new MCPServer({ name: "bad", version: "1.0.0" });

server.settings({
  fields: { apiKey: { type: "string", label: "API key", secret: true } },
  read: async () => ({ apiKey: "" }),
  update: async () => {},
});

export default server;
```

## Mentions
The search tool is read-only and visible to the app (mcp-use sets `ui.visibility` to `["app"]`). Arguments `{ query }`, result `{ items: ResourceLink[] }`. The capability form is `openai/mentions: { searchTool, searchHint? }` (`searchHint` names the kind of results, for example `"parts"`, new in the 2026-12 spec); mcp-use 2.14.0 emits neither key (grep of `dist`, S31). Observed on 2.11.0 (S26): the tool carries the **deprecated** form `_meta["openai/extensions"]["mentions/search"]: {}` and `initialize` advertises no `openai/mentions` capability; O6 says the old form keeps working while that capability is absent, so mentions work today but may need an mcp-use update when ChatGPT drops it.
<!-- fixture: chatgpt-mentions -->
```ts
import { MCPServer } from "mcp-use";

const server = new MCPServer({ name: "notes", version: "1.0.0" });

export const searchNotes = server.mentions({
  name: "search-notes",
  title: "Search notes",
  description: "Find notes to mention in the composer.",
  search: async ({ query }) => ({
    items: [{ type: "resource_link", uri: `notes://${encodeURIComponent(query)}`, name: query }],
  }),
});

export default server;
```

## Deep links
<!-- fixture: chatgpt-deeplink -->
```tsx
import { useDeepLink } from "mcp-use/react";

export default function Router() {
  const { url } = useDeepLink(); // app-relative URL, e.g. "/items?tag=hardware"; undefined without a link
  return <main data-route={url ?? "/"}>{url ?? "home"}</main>;
}
```
mcp-use normalizes older host `path`/`query` payloads to the same URL shape. Route parsing and authorization stay in the app.

**Changed 2026-12-15 (S31):** for a link that changes an already open app, Desktop and web now send `openai/notifications/navigate` (`params.url`, app-relative); the old `host-context-changed` update is still sent there but deprecated, and handling both navigates twice. iOS and Android keep using host context. mcp-use 2.14.0 reads host context only, so `useDeepLink()` relies on the deprecated path on Desktop and web: do not add a second handler for the notification next to it.

## Added in the 2026-10-21 spec revision (S27)
- **Groups in model context.** A content block in `ui/update-model-context` may carry `_meta["openai/group"] = { title }` (non-empty string); blocks without a usable title fall into the "Context" group. `useModelContext()` has no typed option for it: pass the block `_meta` through.
- **Numeric answers.** Hosts submit `integer` and `number` form fields as JSON numbers. Collect an exact value (an id, a long number) with a `string` field plus `pattern`.
- **Display modes.** If `_meta["openai/ui"]` is omitted entirely, ChatGPT uses legacy behavior and defaults to `inline`. `pip` is still not listed (CG-R07).
- **Deprecated (per the 2026-10-21 revision):** `x-openai-input` with `type: "file"` and `x-openai-preview`. The 2026-12-14 page no longer lists them; resource options carry `_meta["openai/thumbnail"]` and `_meta["openai/preview"]: { target }` instead.

## Added in the 2026-12 spec revision (S30; none of it is typed in mcp-use 2.14.0, pass it through the resource or request `_meta`)
- **Form steps.** `x-openai-groups: [{ properties: [...] }]` on the requested schema splits a form into steps in array order (properties not in a group form a final step; invalid groups reject the form; a group must not contain the property named by `x-openai-accept-options-property`).
- **Accept options.** `x-openai-accept-options-property` names a single-select enum property whose options become the accept actions (for example Allow once and Always allow); if that property is required its options replace the primary Accept button; an invalid reference rejects the form.
- **Multi-select resource inputs** use `MultiSelectResourceInput` (`selection` `"explicit"` or `"implicit"`; single-select fields take no `selection`).
- **Desktop file resources.** Read a file entrypoint's opaque `resourceUri` with the standard MCP resource methods and write with `openai/resources/write` only when the file was read with `writable`; file tool calls to a local server carry `_meta["openai/resource"]["path"]` (added by the host).
- **Content presentation.** `_meta["openai/title"]` and `_meta["openai/description"]` on text, image and embedded resource blocks; serialized `structuredContent` text blocks should set `annotations.audience` to `["assistant"]`.

## Platform caveats to tell the user
File and deep link entrypoints, file resources, sandbox permissions, annotations and WebMCP are desktop only; mentions are desktop, web and (with limits) mobile; tab label and occluding rects are desktop and web; forms need MRTR and work on desktop and web only; check O6's table for the asterisks before promising a surface.

Sources: O2, O4, O6, M2, S26, S27, S29, S30, S31.
