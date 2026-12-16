# claude-ui — a phone/voice channel to a running Claude Code session

A small web page plus a relay that let you read and drive a `claude` CLI session from a phone:
messages you type (or dictate) are typed into the session's tmux pane; the session's replies are
mirrored from its transcript into a table the page polls; a working/waiting indicator, suggested
replies, read-aloud, and voice commands ("send", "clear", "scratch that", "read it back", "stop",
"stop listening") come along. Any worker on the host can also push a line into the session with
`bin/notify_claude.sh "…"`.

It is meant to be vendored into a host project (a git submodule) that already runs PostgreSQL +
PostgREST, a SvelteKit app and a tmux worker registry; the host mounts the page on a route of its own.

## Layout

```
web/ClaudePage.svelte      the page, as a Svelte component with a 3-prop host contract
web/ClaudeDock.svelte      optional: the same chat on every page (launcher -> popup -> pinned side panel)
relay/claude_voice_relay.py  the worker: transcript -> DB (OUT), DB -> tmux send-keys (IN), status
relay/db.py                the relay's own DB access (no host imports)
bin/notify_claude.sh       type "NOTIFY: <msg>" into the claude pane (deduped, fail-open)
tmux.sh                    worker registry (+ notify_claude) -- the host SOURCES it
pg_schema_dump.py          dumps claude-ui's own DB objects into sql/schema; --list names them
sql/schema/*.sql           tables, views, RPCs, grants  (order.txt = apply order)
sql/apply.sh               apply them to a database
```

## Separation of concerns: what the host does, and all it knows

The host never names a claude-ui worker or object. It delegates three verbs:

| verb          | host side                                                                                                                              | claude-ui side                                                                                          |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| start workers | `source claude-ui/tmux.sh` inside its own `tmux.sh`                                                                                    | registers `WORKERS[...]`/`WORKER_WINDOWS[...]`, defines `notify_claude`, lists itself via `cui_workers` |
| dump schema   | its `pg_schema_dump.py` calls `claude-ui/pg_schema_dump.py --list` to drop our files from its tree, then `claude-ui/pg_schema_dump.py` | writes `sql/schema` from the live DB, selecting objects it owns (all named `claude_*`)                  |
| apply schema  | its `sql/apply.sh` chains `claude-ui/sql/apply.sh` last                                                                                | applies `sql/schema` in `order.txt` order                                                               |
	
## Installing into a project (git submodule)

Assumes the shared stack: PostgREST serving an `api` schema with `web_anon` / `authenticated`
roles, a SvelteKit app under `web/` with `$lib/auth` (`getToken`, `isAdmin`) and `$lib/api`
(`PGRST`), workers under a `tmux.sh` registry (`DIR`, `PYBIN`, `WORKERS`, `WORKER_WINDOWS`), and a
`pg_schema_dump.py` that writes `sql/schema/`.

```
cd <project root>
git submodule add https://github.com/guyromm/claude-ui claude-ui
CLAUDE_UI_SCHEMA=<your data schema> claude-ui/install.sh
```

`install.sh` applies the schema (rendered for your schema, admin predicate and roles), writes the
`/admin/claude` route, and prints the four one-line edits to host-owned files (`svelte.config.js`,
`vite.config.js`, `tmux.sh`, `pg_schema_dump.py`, `sql/apply.sh`). Then `start voice-relay`.

**What is parameterised, and how** — the committed SQL is host-neutral; these render it:

| placeholder                                                                    | env                                           | default                                |
|--------------------------------------------------------------------------------|-----------------------------------------------|----------------------------------------|
| `@SCHEMA@` — data schema holding `claude_msg` / `claude_ctl` / `claude_status` | `CLAUDE_UI_SCHEMA`                            | `public`                               |
| `@ADMIN@` — boolean SQL expression gating every API object                     | `CLAUDE_UI_ADMIN_FN`                          | `<schema>.is_admin()`                  |
| `@ANON_ROLE@` / `@AUTH_ROLE@` — PostgREST roles in the grants                  | `CLAUDE_UI_ANON_ROLE` / `CLAUDE_UI_AUTH_ROLE` | `web_anon` / `authenticated`           |
| `api.` — the schema PostgREST exposes, holding the views and RPCs              | `CLAUDE_UI_API_SCHEMA`                        | `api`                                  |

The relay finds the session transcript under `~/.claude/projects/<host path with / as ->/` from
`CLAUDE_UI_HOST_DIR` (set by `tmux.sh`), and reads the tables through `search_path`, so nothing in
it names a schema.

**PostgREST that serves only `public`** (no `api` schema; e.g. classifier, yad2, sippur): set
`CLAUDE_UI_API_SCHEMA=public` and keep the tables out of it with a private data schema, e.g.
`CLAUDE_UI_SCHEMA=claudeui` (the tables and the views share names, so the two schemas must differ). Then the
views + RPCs land in `public`, the transcript tables in `claudeui`, which PostgREST doesn't expose, and PostgREST's
config is untouched. Run the relay with the same `CLAUDE_UI_SCHEMA`.

**The admin gate must check an identity, not just "has claims".** For an anonymous request PostgREST still sets
`request.jwt.claims` to `{"role":"web_anon"}` (non-empty), so a predicate like
`current_setting('request.jwt.claims', true) IS NOT NULL` lets everyone read the transcript. Use your host's admin
check, or an identity claim your login JWT carries, e.g.
`CLAUDE_UI_ADMIN_FN="(nullif(current_setting('request.jwt.claims', true), '')::json ->> 'sub') IS NOT NULL"`.
**Test it** from the external hostname, logged out, against a table that HAS rows (an empty table returns `[]`
whatever the gate says): `curl https://api.<host>/claude_msg?limit=1` must answer `[]`.

Updating a host later: `git submodule update --remote claude-ui && claude-ui/sql/apply.sh`, and only THEN
restart `voice-relay`: a newer relay may read columns the older schema lacks and crash-loop until applied.

## Host contract

**Web.** Mount the component from any SvelteKit route and hand it three things:

```svelte
<script>
  import ClaudePage from "$claude-ui/ClaudePage.svelte";   // kit.alias -> claude-ui/web
  import { isAdmin, getToken } from "$lib/auth";
  import { PGRST } from "$lib/api";
</script>
<ClaudePage pgrst={PGRST} {getToken} {isAdmin} loginUrl="/login?next=" />
```

- `pgrst` — PostgREST base URL serving the `api` schema.
- `getToken()` — returns the viewer's JWT (the page sends `Authorization: Bearer`).
- `isAdmin()` — client-side predicate only; the server-side gate is the `api.claude_*` objects, which
  evaluate the `@ADMIN@` expression you rendered (`CLAUDE_UI_ADMIN_FN`, default `<schema>.is_admin()`).
- `summaryUrl` (optional, also on ClaudeDock) — the agent's running summary of the conversation (decisions,
  what waits on the viewer, what is in progress), kept up to date by the agent itself, e.g. a board doc
  `https://board.example.com/docs/chat-summary-<handle>`. Set, the header shows a permanent "📋 summary" link
  (new tab), in the dock and on the full page alike.
- `loginUrl` (optional) — the host's sign-in page with the return parameter last, e.g. `"/login?next="`:
  the page's own path is appended URL-encoded. A signed-out viewer is redirected there; a signed-in
  non-admin gets "Admins only" with a sign-in link. Without it the page only says "Admins only".

**Optional: the chat on every page.** `ClaudeDock.svelte` takes the same three props and wraps
ClaudePage as a launcher button (bottom right) that opens a popup chat, which can be pinned as a
full-height, resizable side panel on wide screens (the page makes room: a margin on `<html>`). Put it
once in the root layout, so it stays mounted across navigation; state and width persist per browser.

```svelte
<ClaudeDock pgrst={PGRST} {getToken} {isAdmin}
            hidden={$page.url.pathname.startsWith("/admin/claude")} />
```

- `hidden` — hide it, e.g. on the route that already shows ClaudePage full page. Non-admins never see it
  (it re-checks `isAdmin()` every second, so sign-in/out applies without a prop change).
- `storageKey` — localStorage key for its state (default `claude_ui_dock`).
- `openState` — `"site"` (default): one open/closed state for the whole site; `"page"`: each page remembers
  its own (open on one page, closed on the others). The page is `pageKey` if given (e.g. SvelteKit's
  `page.url.pathname`, exact on client-side navigation), else `location.pathname`, checked every second.
  The side panel's width stays site-wide.
- `hotkey` — keyboard toggle, closed <-> the last open mode (popup or side), default `"Ctrl+Backquote"`
  (Ctrl+\`). Modifiers (`Ctrl`, `Alt`, `Shift`, `Meta`) plus a `KeyboardEvent.code`, so it is the
  physical key in any keyboard layout, e.g. `"Alt+Shift+KeyK"`; `false` turns it off. Pick one that
  doesn't collide with the host's own shortcuts; the default is free in browsers and types no character,
  so it also works while typing in a field (including the chat's own, to close it). The launcher and the
  close button show it in their tooltips.

**Optional: rendering plug-ins.** Both components take `renderers`, the host's own references turned into
links (or any element) in the rendered messages, both directions:

```js
renderers={[{ pattern: /#(\d+)\b/g, render: (m) => { const a = document.createElement("a");
  a.href = `/items/${m[1]}`; a.textContent = m[0]; return a; } }]}
```

Each `pattern` runs on the text of every message outside links and code; the earliest match wins (the first
renderer on a tie), and `render(match)` returns a Node, or `null` to leave the text alone. It must return at
once: fill slow parts (a tooltip's data) into the node later. The node is the host's DOM, so style it with
the host's global CSS. Example: board links `#119/3` to its task with a hover card of title, state and
"needs you" (board's `web/src/lib/claudeRenderers.ts`).

Scrolling: the log follows new messages, your own included, only while you are at the bottom. Reading
history, nothing moves; a counter shows what arrived below. A reload (F5, an HMR full reload) comes back to
the message you were reading (this tab's sessionStorage), or to the newest if you were at the bottom.

Opening the chat (dock or full page) puts the cursor in its input, except on touch screens (it would pop
the on-screen keyboard up over the conversation).

In `svelte.config.js`: `kit.alias = { '$claude-ui': '../claude-ui/web' }`, and in `vite.config.js`
add `../claude-ui` to `server.fs.allow` if `fs.strict` is on.

**Database.** `sql/apply.sh` creates, in your data schema (`@SCHEMA@`): `claude_msg` (the
conversation, both directions, keyed to transcript uuids for dedup), `claude_ctl` (interrupt commands),
`claude_status` (working/waiting), `claude_img` and `claude_file` (uploads); and in `api`: the `claude_msg` /
`claude_status` / `claude_img` / `claude_file` views and the `claude_send` / `claude_ctl` / `claude_upload` RPCs. A dedicated `claude_ui` schema served as its own PostgREST profile
would be the fully standalone shape.

**Relay.** Run under a re-exec loop (one pass per process, so edits are live on the next pass):

```
while true; do python3 claude-ui/relay/claude_voice_relay.py || notify "voice-relay FAILED"; sleep 10; done
```

Environment: `CLAUDE_VOICE_TRANSCRIPT` (the session's `.jsonl` transcript), `CLAUDE_VOICE_PANE`
(tmux target of the `claude` pane; auto-detected when unset), `CLAUDE_VOICE_POLL` (fallback poll, seconds, default
5), `CLAUDE_VOICE_TAIL` (transcript read interval, default 0.25 s), `CLAUDE_VOICE_REDETECT` (how often to re-resolve
which transcript to tail, default 3 s), `CLAUDE_UI_PG` / `DBURI` (DSN). The relay **exits non-zero on any infrastructure
error** — a dead DB connection must restart the process, not be retried in place.

**Latency.** A page message reaches the session within milliseconds: `claude_wake()` triggers on `claude_msg` (page
rows only) and `claude_ctl` send `NOTIFY claude_ui_wake`, and the relay `LISTEN`s instead of sleeping (the poll is only
a fallback). Replies are mirrored within ~0.25 s of Claude Code writing them to the transcript. The page polls
adaptively: 0.5 s for 30 s after you send and 15 s after any new message, 1 s while the session works, 2.5 s idle,
15 s in a hidden tab, and at once when the tab comes back. Apply the schema (`sql/apply.sh`) before restarting a newer
relay. Without the triggers it still works, at the fallback poll rate.

**Who is talking.** `api.claude_send` stores the sender in `claude_msg.author`. On a multi-admin host the relay
types each page message as `[from <author>] <text>` so the session knows which admin is talking; on a single-admin
host the prefix is noise and is left out. `CLAUDE_UI_AUTHOR_PREFIX`: `auto` (default: prefix once more than one
distinct author has sent messages), `always`, `never`.

## Attachments

The composer takes files: the 📎 button (several at once), pasting an image, or dropping files on the
page. On send, each file is uploaded in 1 MB chunks through `api.claude_upload` (the host's proxy
caps a request body; 50 MB per file) into `claude_file`, and the message carries `cui-file:<uuid>`
references. When the relay delivers the message it writes each file to
`~/.cache/claude-ui/uploads/<uuid>/<name>` (owner-only; `CLAUDE_UI_UPLOAD_DIR` overrides the folder) and
replaces the reference with that absolute path. Claude Code then reads it like any file it is
pointed at (images included). In the page, the attachment shows inline (images) or as a download chip.

## Conventions the page relies on

- URLs are autolinked anywhere in a line, and `[text](url)` markdown links work too.
- **Agents read through this page must link everything they mention: see [AGENTS.md](AGENTS.md).** Hosts put a pointer to it in their CLAUDE.md.
- A reply may end with `@@suggest: <text>`; the relay strips it and the page shows it as a one-tap
  suggested reply.
- Voice commands are whole-utterance only ("send" sends; "send the summary" is text), matched on the
  final speech result.
