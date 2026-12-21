# Trial: Factlite as an agent's project store (2026-12-21)

Can an agent use Factlite as-is, through `factlite-mcp` and a small skill
packaged as a Claude Code plugin, to record and recall project knowledge?
No library or server code changed for this trial.

## Setup

- **Plugin:** [`plugin/`](../../plugin/README.md): `.mcp.json` that starts
  `factlite-mcp` with one writable store, `project`, at
  `.factlite/project.sqlite`, and one skill,
  [`skills/factlite/SKILL.md`](../../plugin/skills/factlite/SKILL.md),
  with a starter schema, permanence rules and query recipes.
  `claude plugin validate plugin` passes, warning only that there is no icon.
- **Server:** `cargo install --locked --path crates/factlite-rpc`, at `672833d`.
- **Agent:** a fresh Claude subagent, allowed to read only the skill and the
  host's view of the server (instructions plus `tools/list`), and the
  project docs as subject matter. It was not allowed to read the source, the
  MCP/RPC/CLI guides or the tests. It called the tools through a small stdio
  MCP client that ran the plugin's launcher script.
- **Limitation:** Claude Code could not sign in inside the trial container,
  so the plugin was never loaded by a live Claude Code session. The server,
  launcher, skill and tool surface were the real ones; only the host was
  replaced by a shim. A live check is the first follow-up below.

## Results

| Phase | Calls | First-try success | Errors |
|---|---|---|---|
| Record (from `decisions.md`, `roadmap.md`, `status.md`) | 11 `transact` | 10 of 11 | 1: a lookup ref in `expect` |
| Answer 11 questions | 24 reads | 11 of 11 | 1 deliberate probe (`"at":"8"`) |

- 43 entities: 7 topics, 27 decisions (3 superseded, 1 accepted later), 4
  notes, 5 questions (1 answered by a link to a decision).
- 35 tool calls in total, about 78 KB of output read, plus about 30 KB of
  skill and tool schema up front.
- Answers were spot-checked by re-running queries 2, 3, 4 and 6.

An earlier probe without the skill, reading only the tool schemas, got 4 of 6
calls right first time. Both misses (lookup needs a `unique_one` attribute;
`not` with a new variable needs `join`) are what the skill now covers.

### Tools the agent chose

| # | Question | Tool | Tries |
|---|---|---|---|
| 1 | Accepted decisions by topic | `query` (4-way join) | 1 |
| 2 | Decisions not superseded | `query` + `not`/`join` | 1 |
| 3 | Count by status | `query` + `count` | 1 |
| 4 | Topics with more than 2 decisions | `query` + `count` + `having` | 1 |
| 5 | Open questions with topic | `query` | 1 |
| 6 | Topics with no accepted decision | `query` + `not`/`join` (empty, also checked at revision 3) | 1 |
| 7 | Status before a later change | `pull` at an old basis, `history` | 1 |
| 8 | What the latest transaction changed | `head`, `transactions` | 1 |
| 9 | Decisions citing a PR | `facts` on `decision/source`, scanned by the agent | 1 |
| 10 | Most recent decision | `query` with `order` desc and `limit` 1 | 1 |
| 11 | Question 1 at an earlier snapshot | `query` with `at` | 1 |

The agent used `query` for every question that joined attributes, and the
direct tools for single-entity, history and transaction questions. That is
the split the skill's table suggests.

## JSON vs Datalog

Minified JSON from the trial against the Clojure Datalog equivalent:

| # | JSON chars | Datalog chars | Ratio |
|---|---|---|---|
| 1 | 381 | 141 | 2.7× |
| 2 | 260 | 74 | 3.5× |
| 3 | 210 | 63 | 3.3× |
| 4 | 338 | 78 | 4.3× (Datalog has no HAVING) |
| 5 | 365 | 128 | 2.9× |
| 6 | 323 | 122 | 2.6× |
| 10 | 236 | 45 | 5.2× (Datalog needs a second step) |

Part of the JSON is the explicit total `order` that the agent added for stable
paging. Datalog has no equivalent. Question 2 side by side:

```clojure
[:find ?id
 :where [?d :decision/id ?id]
        (not [_ :decision/supersedes ?d])]
```

```json
{"query":{"version":1,"query":{
 "match":[[{"var":"d"},"decision/id",{"var":"id"}]],
 "not":[{"match":[[{"var":"o"},"decision/supersedes",{"var":"d"}]],"join":["d"]}],
 "select":["id","d"],
 "order":[{"field":"id","direction":"asc"},{"field":"d","direction":"asc"}]}}}
```

**Verdict:** the queries are about 3× longer, but the agent wrote every one
correctly on the first try. Verbosity costs tokens, not correctness. The
bigger token cost is in the *results* and the tool schema, not the queries.

## Friction, ranked

| # | Finding | Where to fix |
|---|---|---|
| 1 | **Verbose output.** Every read repeats the full basis. Refs are 50-character ids. Each `transact` report echoes the whole delta (2 to 4 KB). Question 1 returned 4.5 KB for 24 rows. The agent truncated reports and so missed `tempids`, which cost 3 extra lookups. | Server: a compact report and result mode |
| 2 | **Tool schema is about 25 KB.** The tagged-value schema is repeated dozens of times. | Server: share the definition via `$defs`, or shorten descriptions |
| 3 | **`expect` takes only `{"id":…}`**, not a lookup ref, and the error ("expected an existing entity") doesn't say so. Every guarded change costs an extra `lookup`. Already planned as request version 2. | Error message now; lookup support later |
| 4 | **A string `at` is undocumented.** A bare revision fails. Only the compact snapshot token works. | Tool description, or accept a revision |
| 5 | **No text search.** Question 9 meant pulling and scanning all source facts. Fine at 37 facts, not at thousands. | Roadmap: FTS5, or a `contains` predicate |
| 6 | **Two calls for common reads.** `pull` takes no lookup ref. `transactions` has no "latest N". | Server: small additions |
| 7 | **Skill gaps:** `*/at` should mean decided-at or recorded-at; no superseding example; nothing on ordering by an aggregate or where `limit` goes; no report shape. | Skill (fixed in this branch) |

## Recommendation

1. **Run it live.** Load the plugin in a real Claude Code session
   (`claude --plugin-dir plugin`) and use it for a week of normal work on this
   repo. That is the only way to learn whether an agent reaches for the store
   unprompted.
2. **Slim the MCP surface** (findings 1, 2, 4 and 6). These are adapter-only
   changes, with no storage or semantics changes. A compact transact report and
   a `$defs` schema would likely halve the tokens per session.
3. **Then decide on text search** (finding 5). The trial makes recall the
   clear gap, but the store was too small to feel it.
