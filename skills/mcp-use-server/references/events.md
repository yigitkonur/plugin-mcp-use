# MCP Events (experimental)

Released in mcp-use 2.13.0 (observed on 2.13.1, 2026-12-07, S29). Every symbol is `@experimental` in the types and the changelog says the API may change in a minor release: check the installed `dist/events/define.d.ts` before relying on a name, and tell the user it is experimental. Nothing here has been run against a real ChatGPT or Claude host; the protocol answers below come from a local `mcp-use start`.

An event lets a client subscribe to something that happens later and be told when it does, instead of polling a tool. `server.event()` declares it and returns a handle whose `emit()` delivers it. One declaration is served in two dialects, chosen per request: ChatGPT's webhook delivery and the official `io.modelcontextprotocol/events` extension (webhook or `events/poll`).

<!-- fixture: events-basic -->
```ts
import { MCPServer, EventsError } from "mcp-use";
import { z } from "zod";

const server = new MCPServer({ name: "chat", version: "1.0.0" });

export const noteCreated = server.event({
  name: "note.created",
  description: "A note was added to a folder you can read.",
  inputSchema: z.object({ folder: z.string().optional() }), // subscribe-time filters
  payloadSchema: z.object({ ownerId: z.string(), folder: z.string(), noteId: z.string() }),
  // Runs on every subscribe, webhook renewal and poll. Throw to refuse.
  onSubscribe: (ctx) => {
    if (ctx.principal === null) throw new EventsError("forbidden", "Sign in to follow notes.");
  },
  // Arguments are chosen by the client: check the subscriber when the data is one user's.
  match: (ctx, event) => event.data.ownerId === ctx.userId,
});

export const addNote = server.tool(
  {
    name: "add-note",
    description: "Add a note",
    inputSchema: z.object({ folder: z.string(), text: z.string() }),
    annotations: { readOnlyHint: false, destructiveHint: false, openWorldHint: false },
  },
  async ({ folder }) => {
    const noteId = crypto.randomUUID();
    // eventId must stay the same for the same change; clients drop duplicates by it.
    await noteCreated
      .emit({ ownerId: "user-1", folder, noteId }, { eventId: noteId }) // ownerId: your own user id
      .catch((err) => console.error(`note.created emit failed: ${err}`));
    return { content: [{ type: "text", text: `added ${noteId}` }] };
  },
);

export default server;
```

## What was observed (`ran`, 2.13.1, `mcp-use start`, anonymous client)
| Request | Answer |
|---|---|
| `initialize` | `capabilities.events: {}` and `capabilities.extensions["io.modelcontextprotocol/events"]: { listChanged: true }` appear once an event is registered |
| `events/list` | `{ events: [{ name, description, delivery: ["webhook"], inputSchema, payloadSchema }] }`; the schemas are JSON Schema from your zod objects |
| `events/poll { name }` | `{ events: [], cursor, truncated: false, hasMore: false, nextPollMs: 5000 }`; poll works without signing in |
| `emit()` with no webhook subscriber | `{ eventId, deliveries: 0 }`; the event is still in the poll log, and a second `events/poll` with the first cursor returned it with the `eventId` you passed |
| `events/poll { name: "nope" }` | JSON-RPC error `-32602` "Unknown event: nope" |
| `events/subscribe` with a malformed `delivery` | `-32602` "delivery must be { mode: \"webhook\", url, secret }" |

## Rules
- **`match` and `onSubscribe` are the access control.** Without `match`, a subscription gets an event when every subscription argument that is also a top-level field of `data` is equal, whoever subscribed. Arguments come from the client, so events carrying one user's data must check `ctx.userId` or `ctx.principal` in `match`, and refuse in `onSubscribe` (`EventsError("forbidden" | "invalidParams", message)`). `onSubscribe` also runs on every `events/poll` (poll keeps no subscription), so keep it cheap. [types: events/define.d.ts]
- **2.14.0 (S31):** `events/*` is served through an SDK server extension, so extension middleware can wrap these methods on `2026-07-28`; `legacy: "reject"` now rejects legacy Events requests too (changelog; not run). Observed: an `Mcp-Name` header that does not match the event `name` answers HTTP 400, `-32020`. The official SDK 2.6.0 has its own `ext/events`; mcp-use still bundles 2.5.0, so keep using `server.event()`.
- `match(ctx, event, args)` replaced the older `matches(args, data)` in 2.13.0. [docs: changelog 2.13.0]
- **Webhooks need an authenticated client.** An anonymous webhook subscription is refused with an explanation; poll is open. `allowInsecureCallbacks` (and `MCP_USE_EVENTS_INSECURE=1`, which `mcp-use dev` sets) allows `http:`, private callback addresses and anonymous webhooks: development only, never set it in production. [types: events/define.d.ts] [docs: changelog 2.13.0, 2.13.1]
- **Storage.** `events: { store }` in the server options. Default: Upstash Redis when `MCP_USE_PLATFORM_STORAGE_URL` and `_TOKEN` are set, a file under `.mcp-use/state/events/` in `mcp-use dev`, otherwise memory (`start` prints "Events store: in-memory (not shared across instances)", `ran`). Memory is wrong for more than one replica; use `upstashEventsStore` from `mcp-use/events` (`fileEventsStore` and `memoryEventsStore` are for development and tests). [types: events/store.d.ts]
- **Lifetime.** New and renewed webhook subscriptions always expire: `defaultTtlMs` 24 hours, clamped between 1 minute and 30 days (2.13.1; a `null` TTL used to mean never). `pollIntervalMs` (default 5000) is the `nextPollMs` answer. [types: events/define.d.ts]
- `emit()` validates against `payloadSchema`, rejects bodies over 256 KiB, resolves after the first delivery attempt and retries failures in the background. It throws when the store cannot be read or written: when the event follows a write that already succeeded, `.catch` it so the tool call still succeeds. [docs: server/events.md]
- Webhook delivery is signed (Standard Webhooks `v1`), HTTPS only, public addresses only, no redirects, 10 s timeout. [types: events/webhook.d.ts]
- Inspect: `mcp-use client <name> events list|poll <event>|subscribe <event> --url …|unsubscribe <event>` (in the CLI's code, not in its `--help` listing; needs `@mcp-use/client`) and, on Manufact Cloud, `mcp-use events subscriptions`. The client side is `@mcp-use/client/events` (`getEventsCatalog()`, poll/subscribe helpers, a webhook receiver) and the `useMcpEvent(mcp, name, { arguments })` React hook, which polls. [code: cli dist] [docs: changelog 2.13.0] [types: @mcp-use/client 2.5.0 events.d.ts, react/useMcpEvent.d.ts]

Sources: S29, S31, M2.
