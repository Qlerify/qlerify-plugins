---
name: connector-building
description: >-
  Build, test, fix and schedule the connectors that fill a Qlerify Live workflow's tables, for one table or the
  whole workflow in one go, through the Qlerify Live MCP server (tools such as list_workflows, create_connector,
  test_connector_code and ingest_connector). Use it whenever the user wants data in Qlerify Live: "build the
  connectors", "fill the tables", "connect Live to HubSpot / Postgres / this API", "ingest", "simulate demo data",
  "populate the workflow", "keep it in sync", "fix this connector", "why are the cases wrong", "load this model into
  Live", or when ingested data shows the model needs a change. Use it even when the user only names a table or a
  source system, as long as the Qlerify Live MCP tools are available.
allowed-tools: Read, WebFetch, WebSearch, mcp__qlerify-live__*, mcp__qlerify__*
---

# Building Qlerify Live connectors

Qlerify Live runs a Qlerify workflow model as a live app. Each entity in the model becomes a table. A connector is a
small JavaScript module that fills one table from a source. After every ingest the platform works out which domain
events the landed rows imply and groups them into cases, one case per end-to-end run of the workflow. So a connector
is only right when its rows produce the right cases and events, not merely when rows land.

You work through the Qlerify Live MCP server. Every tool except `list_workflows`, `create_workflow`,
`get_portfolio`, `find_across_workflows`, `find_definition` and `ask` needs a `workflowId`. When the user wants a
whole live view, from modeling to a figure and a link, the `live-view` skill runs the full path and uses this one
for the connectors.

## If the tools are missing

If no `qlerify-live` tools are available, the MCP server is not connected. Tell the user: in Qlerify Live, open
Organization admin, then the MCP tab, create a key with the access level Build, and run the command it shows.
Building connectors needs organization admin rights, so a refusal that names a permission means the key's owner
lacks them. When the tools are there but `create_connector` is not among them, the connection only reads: the
user connects again, or makes a new key, with the access level Build.

## The whole workflow, start to finish

1. **Read the workflow.** `list_workflows`, then `get_workflow_definition` for the one the user means. It lists every
   event in order with its acceptance criteria (Given/When/Then) and every entity with its fields and allowed values.
   Those acceptance criteria are the spec your connectors must satisfy. Then `list_model_kinds` shows the tables per
   system and the connectors already on them, and `list_table_rows` shows what a table already holds. If the model is
   in the modeler but not yet in Live, load it first with `create_workflow`: once with `dryRun: true`, which reports
   problems without creating anything, then without.
2. **Plan the order.** A child row joins its parent's case only through a field holding the parent row's exact id
   (`orderId` holding an `Order.id`). So fill parents before children: the root table first, then the tables that
   point at it, and so on down. A table no event is rooted on is reference data; fill it before any connector that
   reads it. A table its read models describe gets one connector per read model, and a table no read model
   describes one for the whole table (connector-rules section 13). Repair an existing one instead of creating a
   second.
3. **Ask once, for everything.** Settle what you cannot work out yourself for all tables at once, grouped by source
   system, instead of one table at a time: where the data lives and how to reach it, how often it should refresh,
   whether any connector writes to another system, and for each child table which source field carries the parent's
   id. Skip anything the workflow definition or the user already answered. See "When to ask".
4. **Build each table** in the planned order: `create_connector`, credentials if the source needs them,
   `get_connector_brief`, a read model's filters (connector-rules section 13), write the code, `test_connector_code`
   until it is right, `save_connector_code`, `set_connector_date_roles`, `build_trigger_rules` for every step in the
   connector's `eventsNeedingRules` (connector-rules section 7), `adapter_dry_run`, then `ingest_connector` with a
   small first batch. Check it, then
   ingest the rest without a `limit`: a connector that copies a source loads all of it in the background, and
   `get_connector_load` follows it. Pass any other connector a `limit` above the table's size, since without
   one it lands 25 rows. Check the table, or build the tables that link to it, once `get_adapter_config` shows
   `completeAt` (connector-rules section 12). That first batch lands for real: if checking it makes you change the
   row ids or the linking, empty the table with `clear_table` before ingesting again, since an ingest never removes
   rows. Details in "Writing a connector".
5. **Check the result** after each table, not only at the end. See "Checking the result".
6. **Fix the model** when the data proves it wrong. See "When the model is wrong".
7. **Keep it running** once everything checks out: schedules, wake-ups and notifications. See
   `references/connector-rules.md`, "Keeping connectors running".

Tell the user briefly which table you are on and what you found. Do not stop to ask permission for steps the user
already asked for; "When to ask" lists the exceptions.

## Writing a connector

Write the code yourself. `get_connector_brief` returns exactly what the platform's own code writer is told: the
target fields with their descriptions and allowed values, the read models the workflow reads from this table, the
events this table drives with their acceptance criteria, real ids from parent tables, fields already seen at the
source, and the code contract (`fetchRows(ctx)`, what `ctx` offers, the re-run rules). Follow it: it is the contract
the platform runs your code against.

- `test_connector_code` runs the code you pass, unsaved, in the platform's sandbox, against the live source and real
  snapshots of the workflow's tables, and saves nothing. Iterate with it. Read `missingRequired`,
  `missingReadModelFields` (fields a read model lists that no returned row carries), the error and the trace;
  `extraFields` are source fields the model does not declare, which are kept, not an error. A test is a full
  pull from the first row: to try the next batch of a connector that returns `more: true`, pass the `cursor` the
  test returned. For a read model it also reports `readModelProblems`, and takes `given` for the filters given each
  time and `lookup` to run `lookupRows` for some ids.
- `save_connector_code` stores the code. Pass `instructions`: a plain description of the source and of what the code
  does, including filters and re-run behaviour. It replaces the stored description, so send the whole of it every
  time. A later rebuild works from it.
- `set_connector_date_roles` next: which fields hold the source's creation date and last-change date, and in
  `events`, each step whose own date the source records mapped to that field (`{"Order Shipped": "shippedAt"}`).
  Saving code does not work these out. Without them event dates fall back to a guess, and a step that is not mapped
  shares its row's last-change date, which makes lead times near zero. Events already in the log keep their dates
  until `rebuild_events`.
- `adapter_dry_run` runs the saved connector the way an ingest will, still landing nothing: the last check before
  `ingest_connector`. Use `test_connector_code` while you are still changing the code.
- `build_connector` makes the platform's AI write the code from `instructions` instead. Use it only when you cannot
  write and test code yourself: it is slower and it bills the organisation.

The rules that matter most in the code: authenticate only from `ctx.credentials`, and keep secrets out of the code,
log lines and returned rows (a stored credential value in a tool result shows as `[credential <field> hidden]`);
pass a token the code gets while running (a sign-in, OAuth or installation token) through `ctx.hide`, in a
connector or a listener: `const token = ctx.hide(await signIn())`; return every field the source has, not just the
model's; give each row a stable `id` taken from the source's natural key; return at most `ctx.limit` rows, which is
always a number. The brief has the rest.

## When to ask

Keep going without asking for anything the user asked you to do. Stop and ask first when:

- **a connector would write to another system** (create records, send messages). That makes it an `actuator`: say
  so, name the system, and get a yes before `create_connector`. Running it performs those actions for real, whether
  through `ingest_connector` or a test with `confirmActions`, so say what the first run will do and get a yes first.
- **scheduling or waking an actuator**, since its actions then happen with nobody watching.
- **deleting or rebuilding**: `remove_connector`; `clear_table` on a table holding data you did not load yourself, or
  on an actuator's table, whose rows are the record of the actions it took, so its next run may take them again (the
  tool refuses that without `confirmActions`); `reimport_connector`, which empties a table already in use;
  `reload_model` with `rebuild: "full"`; or `reload_model` answering `needsConfirmation` because stored values would
  be lost.
- **credentials are needed.** Never invent them. Work out exactly which fields the source needs and ask for them with
  `request_connector_credentials`: one field per value, a label in plain words, a hint on where to find it, and
  `optional: true` for a value the connector code works without. Give the user the `formUrl` it returns: they enter
  the values in Live's form, so the values never pass through this conversation. Once they say they have saved,
  check that `list_connector_credentials` shows no `missingFields`. Only if the user prefers to paste values here,
  store them with `set_connector_credentials`, which replaces everything stored before, and tell them first that
  pasted values pass through the AI. When another connector already holds them, `list_connector_credentials` and
  `copy_connector_credentials` reuse them without anyone typing them again.
- **how a child row links to its parent is unclear.** "Match them up roughly" is not an answer: a reference that does
  not equal a parent id exactly keeps the row out of its parent's case, and nothing reports it.

## Checking the result

A connector is done when the cases are right.

- `list_table_rows`: the rows are there, the fields are filled, the values look like the source.
- `list_cases`: one case per row of the workflow's root table, with how far each has come. `count` is the total, and
  the list comes in pages; `nextOffset` fetches the next one. Pass `summary: true` to get only each case's id and
  progress; `get_case_details` takes it too and leaves out source records and event payloads.
- `find_case` also matches rows of other tables and returns the case they belong to, naming the row in `matchedVia`.
- Child rows should sit inside their parent's case: open a few cases with `get_case_details` and check that the child
  events are there and belong to that parent. A child whose linking field does not match a parent id exactly joins
  no parent's case, and nothing reports it.
- `get_case_details` on a few cases: the events that fired should match each row's state. An order that is only
  placed must not have a "shipped" event.
- When rows land but no events come (the ingest reply says so, or `rebuild_events` emits none for the table), check
  the model before anything else. A step without a command is never worked out from data, and trigger rules are
  refused for it: `reload_model` and `rebuild_events` name such steps in `eventsWithoutCommand`. Every step fires
  only from its trigger rule, so a step listed in `eventsNeedingRules` stays empty until one is built. Then check
  each rule against its step's acceptance criteria and, for a dated step, its date role. Fix the model ("When the
  model is wrong").
- When events fire that a row's state does not justify, or two sibling events need telling apart, rebuild each
  rule with `build_trigger_rules`, passing what was wrong as `errorReport`, check each with `preview_trigger_rule`
  and read its code with `view_trigger_rules`, then run `rebuild_events`. Ingesting again only adds events; it never
  removes wrong ones.
- When rows landed wrong (wrong ids, a child linked to the wrong parent) or a step kept a wrong date after the code
  was corrected, fix the code and fetch the table again from scratch, since ingesting again alone leaves the wrong
  rows and the old dates in place. While you are still building, `clear_table` and an ingest do it. On a table
  already in use, run `reimport_connector`: it empties that one table, fetches every connector that fills it again,
  looks up the records that are in none of its lists any more, and works its steps out again as history, so no
  listener acts on them. It answers first with what it will empty: tell the user that and wait for their yes before
  calling again with `confirm: true`, then report `gone`, `more` and `failures` from its answer.
- When an ingest reports rows as updated on every run although nothing changed at the source, the stored value
  differs from what the code returns (rounding, formatting, types). Compare a row from `list_table_rows` with your
  test output and tell the user if the platform changed the value.
- `get_lead_time` gives the median and P85 lead time over the cases, with how many it measured and left out, and
  `reportsUrl`, the Reports page with the same window; `groupBy` splits it by a field of the case's record. Use it
  for any figure over many cases rather than adding up events case by case. `export_case_timeline` returns each
  case's steps with their dates, a page at a time, for a figure it does not give.
- The case tools (`list_cases`, `find_case`, `get_case_details`, `get_event_log`) group events by the workflow's own
  case unless you pass `caseType`, and that default view is the one to check connectors in. Another entity as
  `caseType` regroups the same events around that object, one case per order for instance: an event can then sit in
  several cases, and events no case of that type holds are left out. Use the same `caseType` in every call of one
  check, or the answers will not line up.

## When the model is wrong

Data sometimes shows the model is missing something: a field the source has and the events need, a status value the
model does not allow, an event that never fires because nothing in the rows can show it. Do not bend a connector to
hide that. Tell the user what you found, and once they agree:

1. Change the model in the Qlerify modeler through the Qlerify MCP tools (the `qlerify` server, with the
   `workflow-creation` skill). `list_workflows` in Live gives each workflow's `modelLink`, and
   `https://app.qlerify.com/workflow/<projectId>/<workflowId>` names the modeler workflow to edit.
2. `reload_model` in Live. It reconciles tables in place. If it answers `needsConfirmation`, tell the user which
   stored values would be lost before calling it again with `confirm: true`.
3. Update the connectors the change touches and ingest again. `reload_model` already works the events out again when
   the change affects them. If acceptance criteria behind trigger rules changed, compile those rules again with
   `build_trigger_rules`, then run `rebuild_events`. A connector whose table was renamed or removed moves to the new
   table with `repoint_connector`; check its code against that table before the next ingest. If its polling stopped
   because the old table was gone (`get_adapter_config` shows the reason in its `schedule`), turn it back on with
   `set_connector_schedule`.

## Tool errors

- "did not finish within 240s and may still complete": the tool call stopped waiting, but the work may still be
  running. Check `get_connector_history` or `list_table_rows` before running it again, or it may happen twice. A
  connector's own run is killed at 180 seconds (connector-rules section 12).
- `[credential <field> hidden]` in a result: a stored credential's value was there. Never write the placeholder into
  code: read the value from `ctx.credentials.<field>`, and stop logging or returning it.
- `[hidden value]` in a result: a value the code passed to `ctx.hide` was there. Stop logging or returning it: a run
  whose rows or cursor hold it fails, and `ctx.ai` refuses a prompt that holds it.
- "no connector": use the `adapterId` that `create_connector` returned. The optional `id` you pass it is only a short
  name.

## The detailed rules

Read `references/connector-rules.md` before the first connector of a session. It covers in depth the connector types,
the questions to settle before building, linking rows into cases, re-run behaviour, demo data, value objects, trigger
rules, reading other tables and the event log, AI inside a connector, keeping connectors running, read-model
connectors and listeners.
