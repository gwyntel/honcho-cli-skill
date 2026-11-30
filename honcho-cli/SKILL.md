---
name: honcho-cli
description: >
  Operate the `honcho` CLI: configure, run the local stack, inspect and debug
  Honcho workspaces, peers, sessions, scopes, messages, conclusions, dreams;
  query the dialectic (chat/search); replay workspaces; ingest records.
  Use for any task needing introspection of a Honcho deployment, including
  verifying a recall/record memory loop works.
metadata:
  author: gwyntel
  version: "0.6.0"
allowed-tools: Bash(honcho:*), Bash(jq:*), Read, Grep
---

# honcho-cli

Honcho is a memory layer that reasons. The CLI is its terminal interface.
This skill covers commands, flags, conventions, and pitfalls — verbatim on
all identifiers (commands, paths, env vars, error codes, error strings).

## Install

```bash
uv tool install honcho-cli           # stable
uvx --from honcho-cli honcho         # one-shot, no install
npx skills add plastic-labs/honcho   # then pick honcho-cli to add this skill

# source / contributor
uv tool install --force --editable --from ./honcho-cli honcho-cli
```

`honcho` with no arguments shows the command list. `honcho --version` / `-V` prints version.

---

## Config & env

`~/.honcho/config.json` is shared with other Honcho tools. The CLI manages
only the top-level `apiKey` and `environmentUrl` keys. Never touch `hosts`,
`saveMessages`, or other tool-owned keys. OAuth tokens and `peerName` (set by
`honcho install`) are also managed here — leave them alone.

**Workspace, peer, and session IDs are never written to config.** Pass them
per-command (`-w` / `-p` / `-s`) or via env.

Priority: `flag > env > ~/.honcho/config.json > default`

| Env var | Flag | Meaning |
|---|---|---|
| `HONCHO_API_KEY` | `--api-key` (init) | Admin JWT |
| `HONCHO_BASE_URL` | `--base-url` (init) | API server URL |
| `HONCHO_WORKSPACE_ID` | `-w` / `--workspace` | Workspace scope |
| `HONCHO_PEER_ID` | `-p` / `--peer` | Peer scope |
| `HONCHO_SESSION_ID` | `-s` / `--session` | Session scope |
| `HONCHO_JSON` | `--json` | Force JSON output (`1`/`true`) |
| `HONCHO_NO_UPDATE_CHECK` | — | Suppress daily upgrade notice |
| `HONCHO_PROFILE` | `--profile` (start/stop/status) | Local stack profile (default: `local`) |
| `HONCHO_FROM_URL` / `HONCHO_FROM_API_KEY` | `--from-url` (replay); key has no flag | Replay source instance |
| `HONCHO_TO_URL` / `HONCHO_TO_API_KEY` | `--to-url` (replay); key has no flag | Replay destination instance |
| `HONCHO_EXPERIMENTAL` | — | Set `1` to unlock `honcho ingest` |
| `LLM_OPENAI_API_KEY` | — | LLM provider key for `honcho start` |
| `LLM_ANTHROPIC_API_KEY` | — | LLM provider key for `honcho start` |
| `LLM_GEMINI_API_KEY` | — | LLM provider key for `honcho start` |

```bash
# Single-command scope override
honcho peer card -w prod -p alice

# Shell-session-wide scope
export HONCHO_WORKSPACE_ID=prod HONCHO_PEER_ID=alice

# One-off alternate server
HONCHO_BASE_URL=http://localhost:8000 honcho workspace list

# CI — env only, no config file needed
export HONCHO_API_KEY=hch-v3-xxx HONCHO_BASE_URL=https://api.honcho.dev
```

Config file example (only these two keys; `hosts` etc. are foreign):

```json
{"apiKey":"hch-v3-...","environmentUrl":"https://api.honcho.dev","hosts":{"claude_code":{}}}
```

`honcho init` sets `apiKey` and `environmentUrl`. It does **not** set LLM keys.
Non-interactive: `HONCHO_API_KEY=hch-v3-xxx honcho init --base-url https://api.honcho.dev`

`honcho config` shows the current config (key redacted).

---

## Output & exit codes

Non-TTY stdout or `--json` → JSON. Collections → arrays; single objects → objects.

| Exit | Meaning |
|---|---|
| `0` | Success |
| `1` | Client error (bad input, not found, conflict) |
| `2` | Server error or unknown agent |
| `3` | Auth error |

Error structure:
```json
{"error":{"code":"PEER_NOT_FOUND","message":"Peer 'abc' not found in workspace 'my-ws'","details":{"workspace_id":"my-ws","peer_id":"abc"}}}
```

Exit `3` → check `apiKey` / `HONCHO_API_KEY`.
Exit `1` with `NOT_FOUND` → check `-w` / `-p` / `-s` and env.

---

## Local stack

Runs API, deriver, Postgres, and Redis in Docker. Requires Docker and a cloud
LLM key.

```bash
honcho start [--setup basic|advanced] [--profile P] \
             [--api-port N] [--db-port N] [--redis-port N] \
             [--image IMG] [--timeout S]
honcho status [--profile P]
honcho stop [--profile P]
honcho stop --wipe              # also deletes data volumes — destructive
```

- **First start:** pulls `ghcr.io/plastic-labs/honcho:latest`, pins the image
  digest in `~/.honcho/profiles/<P>/profile.json`, copies
  `config.toml.example` → `config.toml`. Subsequent starts never overwrite
  `config.toml`; delete it to get a fresh copy.
- **`--setup basic`** — interactive wizard: LLM provider + chat model.
  **`--setup advanced`** — adds embeddings, deriver/dialectic model, dreams,
  snappy flush. TTY only; safe to re-run.
- Wizard output writes to profile `.env`; **env overrides `config.toml`**.
- Stack files live in `~/.honcho/profiles/local/` — not in the project dir.
- `start` does **not** change `environmentUrl`. To use the local stack:
  - One-shot: `HONCHO_BASE_URL=http://127.0.0.1:8000 honcho workspace list`
  - Permanent: `honcho init --base-url http://127.0.0.1:8000`

---

## Commands

`<>` = required · `[]` = optional

### `honcho doctor`
```bash
honcho doctor [--json]        # checks config, connectivity, workspace, peer, queue
honcho doctor -w <ws> -p <p>  # also validates workspace and peer exist
```

### `honcho install`
```bash
honcho install                 # detect local AI agents; offer to add Honcho
honcho install --list          # report only, no changes
honcho install all             # install all without menu
honcho install <id> [<id>...]  # install specific targets
```
Claude Code, Hermes, OpenClaw, Pi → plugin. Codex → MCP server. Others → guide.
`honcho install grok-bot` copies a prompt. Saves `peerName` into config.

### `workspace`

```bash
honcho workspace list
honcho workspace create <id> [--metadata JSON]
honcho workspace inspect [<id>]           # peers, session count, config
honcho workspace chat <query>             \
    [-r|--reasoning minimal|low|medium|high|max] \
    [--scope <name>[,<name>...]]          \  # mutually exclusive with -s
    [--evidence]                          \  # attach conclusions/messages read + tools called
    [-s <session_id>]
honcho workspace search <query>
honcho workspace queue-status [--observer ID] [--sender ID]
honcho workspace replay \
    --from <src_id> [--to <dst_id>]       \
    [--from-url URL] [--to-url URL]       \
    [--num-sessions N] [--dry-run]
honcho workspace delete <id> [--dry-run] [--cascade] [--yes|-y]
```

**`workspace replay` semantics** — re-sends messages in original order so the
destination derives its own memory from scratch. Does **not** copy conclusions
or peer cards.

- Always run `--dry-run` first. Each session gets an `action`:
  `create` / `resume` / `up_to_date` / `conflict`.
- `conflict` = destination has same session ID but different messages.
  Replay skips it and exits `1`. Use a different `--to`.
- Re-running is safe — already-sent messages are skipped.
- Cross-instance: never forward local credentials. Set
  `HONCHO_FROM_API_KEY` / `HONCHO_TO_API_KEY` for the remote.
- After replay, derivation continues in the background. Poll with
  `workspace queue-status`.

```bash
# Always dry-run first
honcho workspace replay --from <src> --to <dst> --dry-run --json \
  | jq '.actions, .messages_to_send'

# Cross-instance
honcho workspace replay --from <src> --to-url http://localhost:8000 --json

# Limit to recent N sessions
honcho workspace replay --from <src> --to <dst> --num-sessions 20 --json
```

### `peer`

```bash
honcho peer list
honcho peer create <id> [--observe-me|--no-observe-me] [--metadata JSON]
honcho peer inspect [<id>]              # card, session count, recent conclusions, config
honcho peer card [<peer_id>] [--target <other_peer_id>]   # raw card; --target = relationship card
honcho peer chat <query> -p <peer_id>  \
    [--target ID]                       \  # perspective of another peer
    [-r|--reasoning minimal|low|medium|high|max] \
    [--scope <name>[,...]]              \  # explicit conclusions only; excludes -s and --sessions
    [--sessions <id>[,...]]             \  # explicit conclusions only; excludes -s and --scope
    [--evidence]
honcho peer representation [<id>]      \
    [--target ID]                       \
    [--search-query <str>]              \  # semantic filter on conclusions
    [--max-conclusions N]
honcho peer search <query> -p <peer_id>
honcho peer get-metadata [<id>]
honcho peer set-metadata [<id>]
```

> `peer exclude` / `peer include` are part of `ingest` (experimental). See §ingest.

### `session`

```bash
honcho session list [-p <peer_id>]
honcho session create <id> [--peers p1,p2] [--metadata JSON]
honcho session inspect [<id>]           # peers, message count, summaries, config
honcho session view [<id>]             \
    [--last N]                          \  # tail; default 50
    [--page N [--size M]]               \  # M in 1–100; default 50
    [--all]                             \
    [--reverse]                         \  # newest first
    [--ids]                             \  # include message IDs
    [-p <peer_id>]                         # filter by peer
honcho session context [<id>]          \
    [--tokens N]                        \  # token budget
    [--no-summary]
honcho session summaries [<id>]         # short + long summaries
honcho session peers [<id>]
honcho session add-peers <id> <peer_id>...
honcho session remove-peers <id> <peer_id>...
honcho session search [<id>] <query>
honcho session representation [<id>]
honcho session get-metadata [<id>]
honcho session set-metadata [<id>] -d <json>
honcho session delete [<id>] [--yes|-y]   # destructive
```

> `session exclude` / `session include` are part of `ingest` (experimental). See §ingest.

### `scope`

Scopes bound the recall domain for `chat` and `search`. `scope inspect` does
**not** create a missing scope.

```bash
honcho scope list
honcho scope create <name> [--sessions id,...] [--metadata JSON]
honcho scope inspect <name>
honcho scope sessions <name>              # members, oldest first
honcho scope add-sessions <name> <ids...> # space- or comma-sep; max 100; async backfill
honcho scope remove-session <name> <id>
honcho scope status <name>                # backfill state per session
```

`scope status` — recall is complete when **nothing is pending**. If `failed`
count > 0, investigate or retry those sessions.

After `scope add-sessions`, always check `scope status` before a scoped `chat`
— `pending` means history hasn't caught up yet, not that there's nothing to recall.

### `message`

```bash
honcho message list [<session_id>]  \
    [--last N]                       \  # default 20; newest first
    [--reverse]                      \  # oldest first
    [--brief]                        \  # IDs, peer, token count, created_at only (no content)
    [-p <peer_id>]
honcho message create <content> -p <peer_id> [-s <session_id>] [--metadata JSON]
honcho message get <message_id> [-s <session_id>]
```

### `conclusion`

```bash
honcho conclusion list              \
    [--observer ID] [--observed ID] \
    [--limit N]                     \  # default 10
    [--level explicit|deductive|inductive|contradiction] \
    [--derived-from <conclusion_id>] \
    [--cites <message_id>]
honcho conclusion search <query>    \
    [--observer ID] [--observed ID] \
    [--top-k N]                     \  # default 10
    [--level ...]
honcho conclusion get <cid> [<cid>...]    # fetch by ID; traces source_ids to explicit facts
honcho conclusion derived <cid> [--limit N]  # list conclusions derived FROM this one (pre-delete check)
honcho conclusion create <content|json> [--observer ID] [--observed ID] [-s ID]
honcho conclusion delete <cid> [--observer ID] [--observed ID] [--yes|-y]
```

Use `conclusion derived <cid>` before deleting to understand the cascade.
Use `conclusion get <cid>` to trace provenance back to explicit facts via `source_ids`.

### `dream`

Dreams record changes to peer representations. Requires workspace or admin key.

```bash
honcho dream list [-p <observed_peer_id>] [--observer ID] [--limit N] [--page N]
honcho dream inspect <run_id>   # added/removed conclusions (with sources), card before/after
```

If memory changed unexpectedly (conclusions appeared, disappeared, card changed),
inspect recent dreams: `honcho dream list -p <peer> --json | jq '.[0].run_id'`
then `honcho dream inspect <run_id> --json`.

### `ingest` (experimental — `HONCHO_EXPERIMENTAL=1`)

`honcho ingest` only appears when `HONCHO_EXPERIMENTAL=1` is set. Otherwise
the command group doesn't exist. The API may change without notice; do not use
in production.

Requires a workspace created with `--auto` (workspace-scoped key) or an admin key.

```bash
export HONCHO_EXPERIMENTAL=1

honcho ingest import <file|-> \
    [--derive later|now]        \  # default: later (store, don't derive)
    [--bots interacted|all|none] \  # default: interacted (bot msgs with no reply are held)
    [--check]                      # validate format offline; no workspace/credentials needed
honcho ingest from [<source> ...]   # run a connector; no source → list installed connectors
                                    # <source> --help for source-specific flags
honcho ingest status [--limit N]    # state, pending token count, numbered persons/sessions
honcho ingest derive [--watch]      # release deferred records for derivation
honcho ingest reset [--yes|-y] [--wait|--no-wait]  # delete imported sessions+messages;
                                                    # persons, exclusions, links kept
honcho ingest link <ref> [<ref>...] [--keep <peer_id>] [--reset] [-y]
honcho ingest unlink <person> <account> [--reset] [-y]
                                    # <account> = ID, display name, or SOURCE:ID
```

**`<ref>`** in link/exclude/include = number from `ingest status`, ID, or display name.

**ingest sequence:**
```bash
honcho workspace create <id> --auto
honcho ingest import records.jsonl -w <id>
honcho ingest status -w <id>                      # assigns numbered persons
# To merge two accounts into one person:
honcho ingest link 1 2 --reset -y -w <id>
honcho ingest import records.jsonl -w <id>        # re-import after link
# Exclude persons/sessions from derivation:
honcho peer exclude "Usage Stats" -w <id>
honcho session exclude 12 -w <id>                 # do AFTER any ingest reset (reset renumbers)
honcho ingest derive --watch -w <id>
```

Exclusions set **before** `derive` apply to all queued records. Exclusions set
**after** apply only to newly released records.

---

## Iron laws

1. **Always `--json`** for programmatic parsing. Pipe to `jq`.
2. **Destructive ops: `--dry-run` first (if available), then `--yes`.**
   This covers: `workspace delete`, `workspace replay`, `session delete`,
   `conclusion delete`, `ingest reset`, `honcho stop --wipe`.
   **Ask the user before executing any of these.**
3. **Never print or log `apiKey`.** Never write `workspace_id` / `peer_id` /
   `session_id` into config. Pass them as flags or env.
4. **`peer inspect` before `peer chat`.** Use `session context` to see what
   the agent actually receives. Compare `peer card` vs `conclusion list` to
   understand memory state.
5. **Scope recall isn't instant.** After `scope add-sessions`, check
   `scope status` for `pending` before running a scoped chat.
6. **Memory stall sequence:** `peer inspect --json | jq '.configuration'` →
   `workspace queue-status --json` → `conclusion list --observer <p> --json`
7. **ingest link before reset, session exclude after reset.** `ingest reset`
   renumbers persons and deletes sessions. Get link refs first; re-do session
   excludes after.

---

## Inspection walkthrough (outside-in)

```bash
# 1 — workspace
honcho workspace inspect --json

# 2 — peers
honcho peer list --json
honcho peer inspect <peer> --json

# 3 — memory
honcho peer card <peer> --json
honcho conclusion list --observer <peer> --json
honcho conclusion search "topic" --observer <peer> --json
honcho dream list -p <peer> --json
honcho dream inspect <run_id> --json

# 4 — session
honcho session inspect <sid> --json
honcho session view <sid> --last 20 --json
honcho session view <sid> --page 2 --size 50 --json
honcho message list <sid> --last 20 --json
honcho session context <sid> --json
honcho session summaries <sid> --json

# 5 — search
honcho workspace search "query" --json
honcho workspace chat "what themes show up across peers?" --json
honcho workspace chat "what happened?" --scope my-project --json
honcho peer search "query" -p <peer> --json

# 6 — scope
honcho scope list --json
honcho scope inspect <name> --json
honcho scope status <name> --json
honcho workspace chat "what happened here?" --scope <name> --json
```

---

## Debug recipes

### Peer not learning?
```bash
honcho peer inspect <peer> --json | jq '.configuration'   # observe_me enabled?
honcho conclusion list --observer <peer> --json
honcho conclusion search "expected topic" --observer <peer> --json
honcho workspace queue-status --json                      # deriver backed up?
```

### Session context wrong?
```bash
honcho session context <sid> --json
honcho session summaries <sid> --json
honcho message list <sid> --last 50 --json
```

### Dialectic answering badly?
```bash
honcho peer card <peer> --json
honcho conclusion search "topic" --observer <peer> --json
honcho peer chat "what do you know about X?" -p <peer> --json
honcho peer chat "what happened here?" -p <peer> --scope my-project --json
honcho workspace chat "what themes show up across peers?" --json
# Check provenance of a suspicious conclusion:
honcho conclusion get <cid> --json
honcho conclusion derived <cid> --json                    # what it spawned
```

### Memory changed unexpectedly?
```bash
honcho dream list -p <peer> --json | jq '.[0:3][].run_id'
honcho dream inspect <run_id> --json                      # card diff + added/removed conclusions
```

### Connection / auth?
```bash
honcho doctor --json
honcho config
# Exit 3 → bad apiKey. Exit 1 + NOT_FOUND → wrong -w/-p/-s.
```

---

## 文言速查 (Quick-ref card)

命令、旗標、路徑、環境變數、錯誤字串：一依原文，不譯。

| 義 | 命令 |
|---|---|
| 查全體 | `honcho workspace chat <q> --json` |
| 查一人 | `honcho peer chat <q> -p <p> --json` |
| 查 agent 所見 | `honcho session context <sid> --json` |
| 知記憶之態 | `honcho peer card <p> --json` + `honcho conclusion list --observer <p> --json` |
| 知記憶何變 | `honcho dream list -p <p> --json` → `honcho dream inspect <id> --json` |
| 記憶未至 | `honcho scope status <name> --json` → pending? 待。`honcho workspace queue-status --json` → 滯? |
| 除錯序 | `workspace inspect` → `peer list` → `peer inspect`/`card` → `conclusion list/search` → `dream` → `session inspect/view/context` → `workspace/peer chat` |
| ingest 序 | `workspace create --auto` → `import` → `status` → `link --reset` → `import` → `peer/session exclude` → `derive --watch` |
