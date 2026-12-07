# Tool and resource metadata for ChatGPT

Sources are OpenAI's reference (O5), plugin guidelines (O4), MCP extensions spec (O6) and the build guide (O1), re-read 2026-12-07 (S29), plus mcp-use 2.11.0 types and observed output (S11). "mcp-use:" lines say how to produce the field.

## Tool annotations (O4, O5)
`readOnlyHint`, `destructiveHint` and `openWorldHint` are **required explicit booleans on every tool**; `idempotentHint` is optional. The hints only change how ChatGPT frames the call to the user; the server must still enforce authorization.
- `readOnlyHint: true`: only retrieves or computes; creates, updates, deletes or sends nothing outside the conversation. `false` for anything that persists an artifact, starts or queues a job, or posts, emails or uploads.
- `destructiveHint: true`: may delete or overwrite user data, so the host asks for explicit approval first. Review counts cancellation, access revocation and irreversible sends or transactions as destructive, even in only some modes or through default parameters; being undoable does not by itself justify `false`.
- `openWorldHint: true`: reaches the public internet or open-ended external entities (even read-only, like web search) and also write tools that post publicly, message external recipients or submit forms. A bounded private account or workspace is not open-world just because it is hosted elsewhere.

**What the review reads (O4, O10, S29).** The portal's Scan Tools step imports the annotation values your server advertises (with schemas, `_meta`, UI resource CSP and the server `instructions`); a justification explains them but never overrides them. To change a value, change the server, redeploy and rescan. The plugin guidelines now say annotation justifications are no longer required, while OpenAI's submission-errors page still lists a required justification per annotation: provide one. Automated findings can be appealed in the portal (`submission.md`).

mcp-use: `annotations: { readOnlyHint, destructiveHint, openWorldHint }` on `server.tool({...})`. The official `mcp-server` template sets only two of the three.

<!-- fixture: chatgpt-tool-meta -->
```ts
import { MCPServer } from "mcp-use";
import { z } from "zod";

const server = new MCPServer({ name: "recipes", version: "1.0.0" });

export const searchRecipes = server.tool(
  {
    name: "search-recipes",
    title: "Search recipes",
    description: "Search the user's saved recipes by keyword. Read-only; does not change anything.",
    inputSchema: z.object({ query: z.string().describe("Keyword to search for") }),
    outputSchema: z.object({
      results: z.array(z.object({ id: z.string(), title: z.string() })),
    }),
    annotations: { readOnlyHint: true, destructiveHint: false, openWorldHint: false },
    _meta: {
      "openai/toolInvocation/invoking": "Searching recipes…", // <= 64 chars
      "openai/toolInvocation/invoked": "Recipes found", // <= 64 chars
    },
  },
  async ({ query }) => ({
    content: [{ type: "text", text: `Found 1 recipe for ${query}.` }],
    structuredContent: { results: [{ id: "r1", title: "Pancakes" }] },
  }),
);

export default server;
```

## Tool descriptor `_meta` (O5)
| Key | Meaning |
|---|---|
| `_meta.ui.resourceUri` | the UI template for this tool (standard). mcp-use writes it for `view: { name }`. |
| `_meta.ui.visibility` | `["model","app"]` default; `["app"]` hides a tool from the model. mcp-use: `visibility: "app"` (`${CLAUDE_PLUGIN_ROOT}/skills/mcp-use-server/references/tools-and-results.md`). |
| `_meta["openai/outputTemplate"]` | optional ChatGPT-only alias of `ui.resourceUri`. Not required: ChatGPT rendered a view that carried only `_meta.ui.resourceUri` (S7); mcp-use 2.11.0 does not emit it. It is a **URI in `_meta`**, not a format string in `annotations`. |
| `_meta["openai/toolInvocation/invoking"]`, `…/invoked` | short status text, each **≤ 64 characters** |
| `_meta["openai/fileParams"]` | top-level input fields that carry files. Each must resolve (also through `$ref` or an array's `items`) to an object that declares all four of `download_url`, `file_id`, `mime_type`, `file_name` and requires exactly `download_url` and `file_id`; Scan Tools and submission reject any other shape (O5, S29; probe CG-T12). At runtime ChatGPT sends snake_case values and may omit the last two. |
| `_meta["openai/profile"]` | optional; only `true` marks the authenticated, read-only tool that returns the current profile, which helps users tell several connected accounts apart (O5) |
| `_meta["securitySchemes"]` | array; back-compat mirror for clients that only read `_meta` (O5, S29) |
| `_meta["openai/widgetAccessible"]`, `["openai/visibility"]` | legacy; prefer `ui.visibility` |
Not in OpenAI's reference: `openai/toolInvocation/ephemeral` (an older note mentioned it); do not use it.

## Resource `_meta` (O5)
| Key | Meaning |
|---|---|
| `_meta.ui.prefersBorder` | bordered card hint. mcp-use: `view.prefersBorder`. |
| `_meta.ui.csp` | `connectDomains`, `resourceDomains`, `frameDomains` (see `csp-and-iframes.md`). mcp-use: `view.csp`, merged with env and server origin. |
| `_meta.ui.domain` | the app's own domain, as an origin (compat alias `_meta["openai/widgetDomain"]`): ChatGPT uses it for Open in app and link handling; **required to submit a plugin with UI**. OpenAI is moving to widget sandbox origins generated from the exact MCP server URL (announced deadline 15 December, year inferred 2026), after which this field **no longer selects the sandbox subdomain**: keep it set to your domain and never to the generated origin (`csp-and-iframes.md`). Earlier notes here ("unique per plugin", a default origin) are not in OpenAI's current pages. mcp-use: `view.domain` (2.12 normalizes it to the origin; observed on 2.12.2, S28). |
| `_meta["openai/ui"].availableDisplayModes` | `inline`, `fullscreen`, `pip` per O5; O6 says ChatGPT supports only `inline` and `fullscreen`. Declaring them lets ChatGPT open a fullscreen-only UI without an inline loading state. mcp-use emits `["inline","fullscreen"]` by default (observed, S18); with both declared ChatGPT defaults to fullscreen unless `preferredDisplayMode` is set (O6). If `availableDisplayModes` is omitted ChatGPT assumes every ChatGPT mode; if `_meta["openai/ui"]` is omitted entirely it keeps the legacy behavior and defaults to `inline`; entrypoints always open fullscreen (O6, re-read 2026-10-25, S27). |
| `_meta["openai/widgetDescription"]` | summary surfaced to the model when the UI loads. mcp-use ≥ 2.10.1 copies `view.description` here (observed). |
| `_meta["openai/widgetCSP"]` | legacy snake_case CSP; still needed for `redirect_domains` |

## The decoupled pattern (O1)
- Data tools return `structuredContent` and carry no template. A separate render tool owns `_meta.ui.resourceUri`: "Only the render tool should include `_meta.ui.resourceUri`." Interactions inside the UI call data tools directly so the component does not remount.
- Every tool must stay useful without the UI.
- The resource URI is a cache key: publish a new URI when the HTML, JS or CSS changes in a breaking way, and note that ChatGPT may serve cached contents of an unchanged published URI for up to an hour (O10). mcp-use's dev URI is derived from the view directory name and stays the same across builds (S11); from 2.13.1 `mcp-use start` appends `?v=<build id>`, which changes every build (S29). Whether ChatGPT treats a changed `?v=` as a new template was not tested, so for a breaking UI change still rename the directory (`product-card-v2`) or have users reconnect the connector.

## Tool results (O5)
`structuredContent` and `content` appear in the transcript and reach the model; `_meta` goes only to the component. The host adds `_meta["openai/widgetSessionId"]` to results: a stable id of the mounted widget instance, useful to correlate logs until the widget unmounts (S29). `structuredContent` must match `outputSchema`. Keep fields concise; the model reads them verbatim. Do not return session, trace or request IDs or timestamps unless needed (O4).

## Tool descriptions and inputs (O4)
Names unique, human-readable, verb-based. Descriptions accurate, non-empty, state side effects, and never steer the model toward or away from other plugins. Inputs minimal: no full conversation history, transcripts, prior-turn arrays or precise location; when location is needed use the coarse location the host shares (`_meta["openai/userLocation"]`) rather than city or coordinate input fields. The server must not pull or reconstruct the chat log; it works only on what the client or model sends (O11, S29).

## Client-sent `_meta` (O5)
`openai/locale`, `openai/userAgent`, `openai/userLocation`, and anonymized `openai/subject`, `openai/session`, `openai/organization` are hints, not identity. In mcp-use they surface through `ctx.client.user()`; never authorize with them.

Sources: O1, O4, O5, O6, O10, O11, M2, S11, S7, S16, S18, S27, S28, S29.
