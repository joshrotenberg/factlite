---
name: factlite
description: Record and recall durable project knowledge (decisions, notes, facts, open questions) in the project's Factlite store through the factlite MCP tools. Use when asked to remember, record, log or look up a decision or fact, or to ask what was decided, when, and what changed.
---

# Factlite project store

The `factlite` MCP server exposes one writable store, `project`. It keeps
typed facts `(entity, attribute, value)` with full history. Nothing is ever
deleted: retracting or replacing a value leaves the old one in history.

## Before anything: permanence

Never write secrets, credentials, raw tool or file output, conversation text,
or personal data. Write a short summary you are willing to keep forever and a
pointer (file path, URL, commit, PR number) to the material.

## Start of every session

1. Call `schema`. If the attributes below are missing, define the ones you
   need in one `transact` with `idempotency_key` `"schema/<area>/v1"`.
2. Attributes can be added any time but never changed or removed. Pick the
   type and cardinality carefully. Prefer adding a new attribute over
   overloading an old one.

## Starter schema

Every kind of entity gets a `<kind>/id` string attribute, `unique_one`. It is
the only way to find that entity again by name (`lookup` and
`{"lookup":{...}}` refs work only on `unique_one` attributes). Use short
slugs: `"wal-full-sync"`, not titles.

| Attribute | Type | Card. | Unique | Use |
|---|---|---|---|---|
| `topic/id` | string | one | unique_one | area slug, e.g. `"storage"` |
| `topic/summary` | string | one | none | one line |
| `decision/id` | string | one | unique_one | slug |
| `decision/title` | string | one | none | one line |
| `decision/topic` | ref | one | none | → topic |
| `decision/status` | keyword | one | none | `status/proposed`, `status/accepted`, `status/rejected`, `status/superseded` |
| `decision/reason` | string | one | none | one or two sentences |
| `decision/supersedes` | ref | many | none | → older decision |
| `decision/source` | string | many | none | path, URL, PR |
| `decision/at` | inst | one | none | when it was decided (the source's date if known, else `head.now`) |
| `note/id` | string | one | unique_one | slug |
| `note/text` | string | one | none | short summary |
| `note/topic` | ref | one | none | → topic |
| `note/tags` | keyword | many | none | e.g. `tag/perf` |
| `note/source` | string | many | none | pointer |
| `question/id` | string | one | unique_one | slug |
| `question/text` | string | one | none | |
| `question/topic` | ref | one | none | |
| `question/status` | keyword | one | none | `status/open`, `status/answered` |
| `question/answer` | ref | one | none | → decision or note |

Extend it freely with the same pattern (`<kind>/id` first).

## Values

Every value is tagged: `{"string":"x"}`, `{"keyword":"status/accepted"}`,
`{"i64":"3"}` (integers are strings), `{"bool":true}`,
`{"inst":"1766275200000"}` (ms since epoch, as a string),
`{"ref":{"id":"e1..."}}` or, inside `transact`, `{"ref":{"temp":"t"}}` /
`{"ref":{"lookup":{"attr":"topic/id","value":{"string":"storage"}}}}`.

## Writing

- `idempotency_key` names the intent, e.g. `"decision/wal-full-sync/create"`.
  Resend the exact same request to retry. Never reuse a key for a different
  change.
- New entities: list labels in `new_entities`, refer to them as
  `{"temp":"label"}`.
- Existing entities: refer by lookup ref on their `<kind>/id`.
- Check-then-create: `lookup` the id first; on `UniqueViolation`, look it up
  again instead of retrying blindly.
- Changing a status others might change: add
  `"expect":[{"entity":{"id":"e1..."},"attr":"decision/status","values":[old value]}]`.
  `expect` takes only `{"id":…}`, not a lookup ref: `lookup` the id first.
  The refusal for a lookup ref reads "expected an existing entity".
- The report's `tempids` maps your labels to new ids. Keep it, so you
  don't need `lookup` calls later. The rest of the report echoes every change,
  so skim it rather than reading it all.
- Take `now` from `head` once per step for `*/at` values.

Create a decision:

```json
{"tx":{"version":1,"idempotency_key":"decision/stdio-only/create",
 "new_entities":["d"],
 "changes":[
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/id","value":{"string":"stdio-only"}},
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/title","value":{"string":"MCP server is stdio only"}},
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/topic","value":{"ref":{"lookup":{"attr":"topic/id","value":{"string":"mcp"}}}}},
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/status","value":{"keyword":"status/accepted"}}]}}
```

Supersede a decision (after `lookup` of the old one gives `e1...old`):

```json
{"tx":{"version":1,"idempotency_key":"decision/stdio-v2/supersede",
 "new_entities":["d"],
 "expect":[{"entity":{"id":"e1...old"},"attr":"decision/status","values":[{"keyword":"status/accepted"}]}],
 "changes":[
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/id","value":{"string":"stdio-v2"}},
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/title","value":{"string":"…"}},
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/status","value":{"keyword":"status/accepted"}},
  {"op":"assert","entity":{"temp":"d"},"attr":"decision/supersedes","value":{"ref":{"id":"e1...old"}}},
  {"op":"assert","entity":{"id":"e1...old"},"attr":"decision/status","value":{"keyword":"status/superseded"}}]}}
```

## Reading: pick the cheapest tool

| Question | Tool |
|---|---|
| One thing by id | `lookup` then `pull` with the attrs you need |
| All values of one attribute | `facts` with `filter:{"attr":…}` |
| What changed, and when | `history` (filter by entity or attr), `transactions` |
| Anything joining two or more attributes | `query` |
| State as it was earlier | any read with `at` = a `basis` object or a report's `before`/`after` object (a bare revision like `"8"` is refused) |
| Latest transactions | `head`, then `transactions` with `after` = revision minus N |

There is no text search. To find something by words, read `facts` for the
title/text attribute and scan, or query with an exact value.

## Query shape

```json
{"query":{"version":1,"query":{
  "inputs":{"topic":"string"},
  "match":[[{"var":"t"},"topic/id",{"param":"topic"}],
           [{"var":"d"},"decision/topic",{"var":"t"}],
           [{"var":"d"},"decision/title",{"var":"title"}]],
  "where":[],
  "select":["title"],
  "order":[{"field":"title","direction":"asc"}]},
 "params":{"topic":{"string":"mcp"}}}}
```

- `match` patterns are `[entity, "attr", value]`; terms are `{"var":"x"}`,
  `{"param":"p"}` or a tagged value.
- `where`: `{"left":term,"op":"eq|ne|lt|le|gt|ge","right":term}`.
- `not`: `[{"match":[…]}]`. If the group uses a variable not bound outside it,
  add `"join":[vars it shares with the outer query]`.
- Aggregates: `"aggregates":[{"fn":"count","var":"d","name":"n"}]` with
  `select` as the group keys. `"having"` filters groups in the where-shape:
  `{"left":{"var":"n"},"op":"gt","right":{"i64":"2"}}`. `order` may name an
  aggregate column.
- `"limit":N` goes inside the inner `query` object, next to `order`.
- Results carry entity ids, not names. Join the `*/id` slug into `select`
  to get readable rows.
- `order` must be total (end with an entity var) for stable paging.
- Results page; follow `page.next` with `at` = the first `basis`.
