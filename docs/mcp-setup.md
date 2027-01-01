# MCP setup — chat with your Wildnis from Claude Desktop / Cursor

`wild` ships an [MCP](https://modelcontextprotocol.io/) server that
bridges any MCP-speaking client (Claude Desktop, Cursor, the
`claude` CLI, …) to one running Wildnis. Once configured, you can
ask the chat assistant questions ("frag den Chat-Assistenten, was die wildnis macht"),
inspect tribes, hand them tasks, and read documents — all from
your existing chat client without juggling terminals.

## Prerequisites

1. A running daemon **for the profile this setup pins**:
   `wild --profile <profile> up --offline` in another terminal — the
   same profile `wild config mcp setup` names in its snippet (without
   `--profile` on the setup command, that is the active profile, which
   `wild up` starts by itself). The MCP subprocess connects to that
   profile's daemon; a client pinned to another profile reaches no
   daemon, and every MCP call bails with a "no daemon" diagnostic
   instead of timing out.
2. An LLM adapter wired to the Elder (root tribe). Check with
   `wild config llm list` — at least one entry must be present and
   reachable. The default ships with `kind: anthropic-cli` (talks
   to a locally-installed `claude` binary via OAuth) — no API key
   env var needed.
3. The MCP-speaking client of your choice (this guide uses Claude
   Desktop; Cursor and the `claude` CLI follow the same JSON
   shape).

## Quick start (3 commands)

```sh
# 1. Generate a copy-paste-ready snippet for your install:
wild config mcp setup

# 2. Open Claude Desktop's config (paths below per OS):
#    Paste the inner `wild-<profile>` entry into the existing
#    `mcpServers` map, or use the whole snippet as the file's
#    content if it doesn't exist yet.

# 3. Quit + re-open Claude Desktop. The `wild-<profile>` server
#    appears in the tools menu (the connector / hammer icon).
```

The `setup` command auto-detects:

- The profile the command runs under — `--profile <name>` before the
  verb, else the active one (`wild-<profile>` becomes the server
  name, so multiple parallel installs land under distinct names).
- The NATS URL from `<wild_root>/cli.toml`.
- The absolute path of the running `wild` binary (so a future
  `~/.cargo/bin` move doesn't silently break the config).
- `WILD_HOME` (so `wild mcp` finds the same profile data the
  daemon's using).

## Claude Desktop config paths

| OS | Path |
|---|---|
| **macOS** | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| **Linux** | `~/.config/Claude/claude_desktop_config.json` |
| **Windows** | `%APPDATA%\Claude\claude_desktop_config.json` |

If the file doesn't exist, create it with the `wild config mcp
setup` snippet as the entire content. If it does, merge the inner
`wild-<profile>` entry into the existing `mcpServers` object —
Claude Desktop happily runs many MCP servers in parallel.

## Cursor + Claude Code

Both speak the same MCP protocol and take the same entry. Cursor's
config lives at `~/.cursor/mcp.json` — paste the same snippet. Claude
Code keeps its own list: hand it the inner `wild-<profile>` entry with
`claude mcp add-json wild-<profile> '<the entry>'`.

By default a client is shown the core tools — about two dozen — and finds
the rest with `elder_tool_search`, whose hits come grouped by family. A found
tool that is not in the client's list yet cannot be called by a client that
calls only what its list names; the answer says which of its hits those are and
the family to open for each (`open_first`). When it
opens a tool family with `elder_family_open` (`flow`, `intake`, `ddd`, …),
every tool of that family joins the list for the rest of the connection;
families it opens add up. The list is grouped by family, then by name. A client that loads tools on demand by itself,
like Claude Code, does better with the whole list: make the snippet with
`wild config mcp setup --full-catalog`. The entry then starts
`wild mcp --full-catalog`, and only that connection is shown every tool;
every other client keeps the short list.

### A live inbox in an idle Claude Code

When a new card lands in the inbox while Claude Code sits idle, the daemon
can tell it with one sentence ("Something new is waiting in acme's inbox.
Look with decision_inbox."). The sentence names no card and asks for no
answer; the client looks with `decision_inbox` and you decide there.

Start Claude Code with the development-channel flag, naming the entry you
added above:

```
claude --dangerously-load-development-channels server:wild-<profile>
```

This is a Claude Code research preview: Claude Code asks you to confirm
the channel at every launch. Two writes within two seconds give one
sentence, and a session scoped to one tribe hears only that tribe.

Without the flag nothing is lost: every tool answer carries a closing line
("N new cards in the inbox since you last looked — decision_inbox") once
cards have arrived since the person last called `decision_inbox`. The last
look is the person's, not the session's: a new session — a new HTTP
session per turn, a restarted stdio client, another client of the same
person — counts from it too, and a person who never looks keeps seeing the
line. That line is the path every client gets. An answer that is a JSON object also carries
the same line in its `structuredContent` under `inbox_new_cards`, because a
client that shows the model the structured content never reads the text.

### A tribe's own view

The view above is the root: it founds and looks after tribes, but it does
not list a tribe's own records tools — its declared commands (such as
"create customer") and the `<type>_create` / `<type>_update` tools. Those
are in the tribe's view, at the same address with
`/mcp?mode=tribe&tribe=<tribe id>` after it, with the same key. Add it as a
second MCP server in your client; a model connected there is
told what that view serves (`initialize` carries its own instructions).
The answer that starts a tribe names that address in its field
`tribe_view`.

The tribe's view also serves every tool of the root view, aimed at that
tribe, so it alone is enough to manage one tribe from your own Claude: its
model (`ddd`), its flows, its connectors, accepting a staged change, and the
connector switch only the operator reaches there (`plugin_switch`). The
model connected there opens those families with `elder_family_open`. The
dashboard shows the address under the tribe's settings, tab **Access**
(„Zugänge"), as "MCP — manage this tribe from your own Claude", with a copy
button. It is the HTTP door, so the client signs in with the operator key.
The button **Copy for Claude Code** („Für Claude Code kopieren") below the
address puts the whole command on the clipboard, key included, without ever
showing the key: paste it into Terminal, then restart Claude Code.

```sh
claude mcp add --scope user --transport http wild-<tribe id> '<the address>' --header 'Authorization: Bearer <the operator key>'
```

`--scope user` registers the tribe for every folder you start Claude Code
in, not only the one the Terminal happens to stand in.

The command comes from `GET /api/v1/tribes/{tribe}/claude-code-commands`
(operator only, `Cache-Control: no-store`). The desktop dashboard writes it
to the clipboard from Rust, straight to the operating system: the key never
enters the window's page or a script running there. The key in it is the one the
dashboard itself signs in with — the named operator's own key once one is
adopted (`system/dashboard-token`), else the installation key
(`system/token`); the MCP door accepts both, because it resolves the same
installation key and the same `system/tokens.toml` as the REST door. After
the key is renewed (`wild config token rotate`, or `wild user rotate <id>`
for a named operator), copy the command again.

An AI agent that builds a connector gets a key of its own instead —
`wild config mcp setup --agent` writes it into the agent's connection,
never on screen, and the agent's client starts `wild-kit mcp <name>`
([`wild-kit.md`](wild-kit.md#connect-the-agent-to-wild--optional-and-worth-it) § Connect the agent to Wild).

## Verification

After restarting your client, ask:

> *"frag den Chat-Assistenten, was die wildnis macht"*  
> *"ask the chat assistant to summarize the active tribes"*

The client reads the kinds of work in the view's instructions; for
your question it calls `elder_manual_read` to read that kind's
manual. For a chat it opens the `elder` family with `elder_family_open`
— the family the instructions name — and `elder_converse`, the
conversation tool that publishes on `wild.root.user.cli.message` and
waits for the Elder's response on `wild.root.user.cli.response`, joins
the list for the rest of the connection. The reply text then comes back
inline.

You can also verify the wiring without a chat client:

```sh
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | \
  wild --profile <profile> mcp
```

Should print a single JSON-RPC response listing the core MCP tools
this server exposes (`wild mcp --full-catalog` lists every one) (`tribe_list`, `elder_manual_read`, `decision_history`, …).

## Available tools

The full list lives in `crates/runtime/mcp-tools/src/protocol/tool_catalog.rs` — every tool is described in
LLM-friendly prose so the model knows when to pick it.
Highlights:

- **`elder_converse`** — synchronous Q&A with Elder (default) or any tribe's
  chief. The dominant entry point.
- **`tribe_give_task`** — instruction + optional file attachment
  (PDF, image, audio); the tribe processes it on its next cycle.
- **`tribe_list` / `tribe_status`** — discovery / state. `tribe_status`
  reads the tribe's own record and answers at once, even when the tribe is
  stopped or its chief is busy: whether it runs and why not, whether it is
  at a limit right now, and that only that tribe is affected. While its
  data is being recalculated it says so in `recalculations`, and says so
  too when that could not be read. It is the same text as the resource
  `tribe://<id>`.
- **`wild://isolation`** (resource) — what is per tribe and what the whole
  daemon shares, with the live limits. It names no tribe; read a tribe's
  own state through `tribe://<id>`.
- **`decision_inbox`** — the one "what is waiting for me?" view:
  every open `to: operator` item (audit findings, chief escalations,
  forge grants, open `chief_ask_user` questions, and any other open
  decision) aggregated into a single list, each row naming where it is
  answered. A model is never the one to resolve a row: `decision_resolve` and
  `decision_inbox_resolve` on a finding are refused to it, and the person
  answers in the dashboard or in `wild watch` (a question is answered through
  `elder_converse`). Read-only; `decision_inbox_status` / `decision_inbox_list` /
  `decision_inbox_resolve` remain the per-source surfaces (the resolve one is the person's, not a model's).
- **`decision_resolve`** — the operator's resolve path (a model is refused it) for a GENERIC
  decision on the decisions trail (`goal.requirements.ratify`, an
  autonomy-confirm, an `evolve.*` proposal) — i.e. anything that is not a
  finding/escalation/forge-grant (those go through
  `decision_inbox_resolve`) and
  not a `chief_ask_user` question (answer those with `elder_converse`). Args: `id`
  (the decision UUID from `decision_inbox`), `outcome`
  (`confirmed` | `rejected`), optional `edited_blob` (a JSON edit of the
  proposal — e.g. an adjusted ratify bar — that lands as the outcome),
  optional `note`. Routes through the hook-carrying decisions-resolve
  seam, so a confirmed ratify persists the (edited) goal-requirements bar
  FS-canonical under `system/goal-requirements/<tribe>.yaml` and fires the
  capability-fit genesis. Operator-only; idempotent on an already-resolved
  decision. **Not on the MCP door:** no chat model resolves a decision
  (ADR-0418 D4), so an MCP client's `tools/list` does not offer
  `decision_resolve`, `change_acknowledge` or `setting_change`, and a call
  to one is refused with "`<tool>` is not a model's to call: the operator
  does this in Wild themselves, in the dashboard or in `wild watch`." A
  program on its own key reaches them on REST (`/api/v1/tools/…`).
- **`decision_put_before_person`** — the model's way to have a card
  answered without answering it: it shows ONE open inbox card (`decision_id`
  from `decision_inbox`) to the person as Wild's yes/no form in their client.
  Their tick releases the card as their own press, and their decline is
  recorded as theirs. The tool takes no outcome. If the client cannot show a
  form, or the card waits for its press in Wild, the result says so and the
  card keeps waiting in the dashboard, `wild watch` or `wild inbox`. MCP only: REST has no
  client to show a form in.
- **`tribe_create`** — synthesize a minimal tribe from a name +
  persona description (one-shot zero-to-running).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `elder_converse` always times out | no daemon under the pinned profile | `wild --profile <profile> up --offline` |
| `elder_converse` reaches a tribe but no reply | LLM adapter missing / unauthorized | `wild config llm list`; rotate creds; `claude /login` |
| Server doesn't appear in Claude Desktop | JSON syntax error in config | Validate with `jq . < claude_desktop_config.json` |
| Server appears but tools fail | Stale `WILD_HOME` from a removed profile | Re-run `wild config mcp setup` and re-paste |

## HTTP transport (remote clients)

For Claude.ai web or any MCP client that doesn't spawn a stdio
subprocess, run the MCP HTTP listener:

```sh
wild mcp --transport http --bind 127.0.0.1:8080
```

The bearer token lives at `<profile>/system/token` (auto-generated on
first run, mode 0600) and is shared with the REST transport. Rotate via
`wild config token rotate`.

### Ports — managed in `profile.yaml`

Each profile pins its own HTTP ports in
`<profile_root>/profile.yaml`, so several installs can run side
by side without colliding. Two planes, both speaking to the **same**
authenticated tool surface:

```yaml
mcp_port: 7531     # MCP-over-HTTP — always on (the port only picks where)
rest_port: null    # REST control/query plane — off; enter a port to enable
```

- **MCP** is on by default — `wild up` brings up the listener on
  `mcp_port` (override per-launch with `--mcp-http <addr>` — `host:port`, or the URL `http://host:port/mcp` — or
  `WILD_MCP_BIND`). An **explicitly requested** listener (flag or env)
  is required: if the bind fails — typically because another daemon
  already holds the port — boot aborts with a non-zero exit instead of
  silently reporting healthy while your MCP calls land on the foreign
  daemon (issue #3196). A failed bind on the plain `mcp_port` fallback
  only logs a WARN and the session continues socket-only.
- **REST** (a plain HTTP/JSON plane for UIs and scripts — `GET /healthz`,
  `GET /api/v1/openapi.json`, `POST /api/v1/tools/{name}`, …) always serves
  over the **Unix socket** at `<profile>/system/api.sock` (mode `0600`,
  owner-only) — that is the operator plane's default door and what the native
  desktop app dials, so no open TCP port is needed. The **TCP** door is
  **opt-in** (P3c): a fresh profile shows `rest_port: null` (no network listener).
  **Enter a port to turn TCP on** — set `rest_port: 7532`, restart the daemon,
  and REST comes up on `127.0.0.1:7532`. You need this for the **browser**
  dashboard (a browser can't dial a Unix socket). It is loopback-only for now.
  The bind also honours `--rest-http <addr>` / `WILD_REST_BIND` (these win over
  the profile).

Every plane — the socket, an opted-in HTTP door, MCP — uses the same bearer
token and the same authorization gate; there is no second, unlocked door.

### Founding a tribe over REST

The founding calls (`ddd_declare_aggregate` and its siblings, `tribe_order_declare`)
collect the new tribe's model in a draft. An MCP session or an Elder chat
brings its own draft; a REST script opens one first:

```sh
curl -X POST -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:7532/api/v1/founding-drafts
# → 201 {"founding_draft": "founding-draft-…"}
```

Send that key back on every founding call in the `wild-founding-draft`
header. The draft belongs to the token that opened it: the same key sent
with any other token is refused (403), and `?cycle=` is not read on the
REST tool door, so no caller can write into another caller's draft. A
rotated token opens a fresh draft.
