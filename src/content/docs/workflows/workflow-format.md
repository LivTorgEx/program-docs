---
title: Workflow format overview
description: Concepts, lifecycle, conventions, and a map of the strategy workflow documentation for users and MCP agents.
sidebar:
  order: 1
---

# Workflow format overview

A **strategy workflow** is a typed graph that a strategy worker executes: it
fetches data, runs QuantFlow programs, places trades, waits for account events,
and reacts to user actions. Workflows belong to a strategy version and are
edited through MCP tools with structured JSON patches.

These pages are the public documentation of the workflow contract. They
expand the MCP resource `resource://strategy-workflow-format`, which connected
MCP clients read with `resources/read`, with more detail, runtime behavior,
and examples. Reading these pages needs no MCP connection or repository
access.

## Who these pages are for

- **Users** who start, monitor, stop, and retry workflows from the trading
  apps. Start with [Running workflows](../running-workflows/) and
  [Edges and triggers](../edges-and-triggers/), which explain the start
  buttons and run actions.
- **Agents and authors** who build or edit workflows through MCP. Follow
  [Authoring with MCP](../authoring/), then use
  [Patch format](../patch-format/), [Nodes](../nodes/),
  [External operations](../external-operations/), and
  [Data flow and mappings](../data-flow/) as the reference.
  [Validation and errors](../validation/) explains rejected patches, and
  [Examples](../examples/) contains complete patches to adapt.

## Core concepts

| Concept | Meaning |
| --- | --- |
| Workflow | A named graph (`workflow_key`, `name`) inside one strategy version. Its `status` is `draft`, `active`, or `archived`. |
| Node | One step of the graph, addressed by a stable `node_key`. Its `node_type` decides which `execution` object it carries. |
| Edge | A transition between two nodes, taken on `success`, `failure`, or a `condition`. Edges can reshape data with `input_mapping`. |
| Trigger | An entry point. It maps an input (a user start, a signal, a running-run action, a bot report, a stop command) to an entry node. |
| Run | One execution of a workflow on one strategy worker. It records the strategy content revision it executes. |
| Cursor | A position inside a run. Branching nodes create several cursors; listener and scheduler nodes keep a cursor waiting. |
| Step | One attempt to execute a node for a cursor, with its input, output, and error. |
| Event | An input delivered to a run (start, trigger, account event, bot report, stop). Failed events can be retried or dismissed. |
| Revision | Every successful patch saves a new content revision of the strategy version. Runs keep the revision they execute until it is safe to move. |

## Lifecycle at a glance

1. Create a draft with `strategy.workflow.create_draft` on an unreleased
   pre-release strategy version.
2. Add nodes, edges, and triggers with `strategy.workflow.patch`.
3. Check the whole graph with `strategy.workflow.validate`.
4. Set the workflow `status` to `active` with a metadata patch. Only active
   workflows show start buttons and accept starts.
5. Start runs from the apps or the scoped `strategy.lead.workflows.start` and
   `strategy.follow.workflows.start` tools, or through signals.
6. Monitor, trigger, stop, retry, or dismiss errors on runs.
7. Archive the workflow when it is no longer used. Draft or archived workflows
   without runs can be deleted.

Released strategy versions are immutable: create and edit workflows only on an
unreleased pre-release version.

## Conventions

- All enum values are lowercase `snake_case`, except `side` in a start-leg
  operation (`BUY` or `SELL`).
- UUID fields are JSON strings.
- Provider codes are lowercase, for example `provider`. Symbol keys are
  lowercase and have the form `<provider>#<symbol>#<inst_type>`, for example
  `provider#btc-usdt-swap#swap`. Treat symbol keys as opaque: copy them exactly
  from the platform (market picker, symbol search, account events) and never
  build or re-case them yourself.
- Send only documented fields. Patch envelopes, update objects, and most
  tool requests reject unknown fields.
- Node keys are dot-separated segments of letters, digits, `_`, and `-`, for
  example `entry.validate_order`. Keep them stable: edges, triggers, run
  history, and future revisions use them as the semantic identity.
- `workflow_key`, `node_key`, `action_code`, and `branch_name` are limited to
  160 characters; workflow and node names to 200 characters.
- Never put API credential UUIDs or secrets in a workflow. Credentials are
  always referenced by an API-key requirement code and resolved from the
  strategy worker's bindings.

## Related MCP resources

| Resource | Content |
| --- | --- |
| `resource://strategy-workflow-format` | This contract. |
| `resource://strategy-account-event-context` | JSON Schema of the `account_event` context read by listener paths. See [External operations](../external-operations/#private-account-listeners). |
| `resource://strategy-trading-consumers` | Registered trading feature contracts used by `trading` nodes. |
| `resource://strategy-bot-program-reports` | How a bot program sends a report back to its workflow run. |
| `resource://quantflow-syntax` | The complete QuantFlow documentation, including these pages. |
