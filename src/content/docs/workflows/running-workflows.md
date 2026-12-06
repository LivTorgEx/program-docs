---
title: Running workflows
description: Start, monitor, trigger, stop, retry, and dismiss workflow runs from the apps or the scoped lead and follow MCP tools; run, cursor, step, and event statuses.
sidebar:
  order: 8
---

# Running workflows

A workflow runs on a strategy worker. Leads operate their own workers; a
follow operates the worker of that follow. Only `active` workflows can be
started.

## In the apps

### Starting a workflow

1. Choose the market (symbol) above the chart.
2. Choose the workflow. Only active workflows are listed.
3. If the workflow has several start actions, choose one. Actions are the
   enabled `manual_signal` triggers.
4. Choose the direction: long, short, or both.
5. Fill in the form generated from the trigger's `input_schema` and press
   **Start**.

The lead app can send the start to several followers' workers at once and
reports how many were sent and how many failed. Its form also shows the
strategy action's parameters.

The form supports object schemas with `properties`, per-field or list
`required`, `default` and `const` values, nullable types, number and integer
validation, and JSON input for nested objects and arrays. When a schema uses
`oneOf`/`anyOf`, the first object variant is used.

### Following a run

The run list can be filtered to **Working**, **Errors**, and **History**
runs. Each run shows its worker, workflow, status, market and direction, the
start input, the current nodes, and an error badge when something failed.

- **Run buttons**: one per enabled `manual_signal_running` trigger, labeled
  from its `action_code`. They are enabled while the run is running or
  waiting and open a form from the trigger's `input_schema`.
- **Retry**: retries a failed run.
- **Stop**: requests a graceful stop. When the run is already stopping, the
  button becomes **Stop now** and cancels the remaining cursors and listeners
  immediately.
- **Open**: shows the run details. Its workflow errors panel can
  **Acknowledge** (dismiss) errors or **Retry all failed events**.

## With MCP tools

### Lead tools

You must own the strategy leader. `strategy_leader_id` is required by every
tool except the run detail reads.

| Tool | Inputs | Result |
| --- | --- | --- |
| `strategy.lead.workflows.list` | `strategy_version_id` | Workflow summaries with counts and `has_runs`. |
| `strategy.lead.workflows.get` | `workflow_id` | The workflow and its full triggers. |
| `strategy.lead.workflows.start` | `workflow_id`, `action_code`, `direction`, `symbol`, `payload` | One command per running worker of yours on that version: `command_id`, `correlation_id`, worker, workflow. |
| `strategy.lead.workflows.stop` | `workflow_run_id` | The queued stop `command_id`. Confirm with `strategy.workflow.status`. |
| `strategy.lead.workflows.retry` | exactly one of `workflow_event_id`, `workflow_cursor_id`, `workflow_run_id` | The retry commands. |
| `strategy.lead.workflows.discard` | exactly one of `workflow_event_id`, `workflow_cursor_id`, `workflow_run_id` | Counts of dismissed events and cursors. |
| `strategy.lead.workflow_runs.list` | optional `search`, `workflow_id`, `worker_ids`, `user_ids`, `statuses`, `page`, `page_size` | A page of runs with status, active nodes, and the latest step. |
| `strategy.lead.workflow_runs.get` | `workflow_run_id` | Run overview: active node keys, latest step, and cursor, step, and event counts. |
| `strategy.lead.workflow_runs.cursors.list` | `workflow_run_id`, optional `statuses`, `page`, `page_size` | A page of cursors without contexts. |
| `strategy.lead.workflow_runs.node.get` | `workflow_run_id`, `node_key`, optional `page`, `page_size` | A page of attempts of one node, newest first, with input, result, and error. |
| `strategy.lead.workflow_runs.event.get` | `workflow_event_id` | One event and its payload. |
| `strategy.lead.workflow_runs.cursor.get` | `workflow_cursor_id` | One cursor and its contexts. |
| `strategy.lead.workflow_runs.context.get` | `workflow_run_id` | The run input and runtime context. |
| `strategy.lead.workflow_runs.trigger` | `workflow_run_id`, `trigger_id`, optional `payload` | Enters a `manual_signal_running` trigger on the run. |

Use the overview first, page through cursors when you need them, and read
node, event, cursor, or context details only when you need the payloads.

### Follow tools

You must own the follow; every tool takes `follow_id`.

| Tool | Inputs | Result |
| --- | --- | --- |
| `strategy.follow.workflows.list` | — | Workflows of the follow's selected version. |
| `strategy.follow.workflows.get` | `workflow_id` | Workflow summary and triggers (`id`, `input_kind`, `action_code`, `enabled`). |
| `strategy.follow.workflows.start` | `workflow_id`, `action_code`, `direction`, `symbol`, `payload` | One start command on the follow's worker. |
| `strategy.follow.workflows.trigger` | `workflow_run_id`, `trigger_id`, optional `payload` | Enters a run trigger. |
| `strategy.follow.workflows.stop` | `workflow_run_id` | Queued stop. |
| `strategy.follow.workflows.retry` / `.discard` | same as the lead tools | Retry or dismiss errors. |
| `strategy.follow.workflow_runs.list` | optional `workflow_id`, `page`, `page_size` | A page of runs with `has_errors`. |
| `strategy.follow.workflow_runs.get` | `workflow_run_id` | Run status, `has_errors`, and a summary when a failed run recorded no details. |
| `strategy.follow.workflow_runs.cursors.list` | `workflow_run_id`, optional `statuses`, `page`, `page_size` | A page of cursor IDs, names, and statuses. |
| `strategy.follow.workflow_runs.steps.list` | `workflow_run_id`, optional `statuses`, `page`, `page_size` | A page of step attempts with node names, statuses, and generic error summaries. |
| `strategy.follow.workflow_runs.events.list` | `workflow_run_id`, optional `statuses`, `has_error`, `page`, `page_size` | A page of events with error codes and generic summaries. Event IDs work with `retry` and `discard`. |

Follows do not see trigger schemas, execution definitions, conditions,
program source, mappings, cursor contexts, step payloads, or raw error text.
Error details are replaced by generic summaries such as
`Workflow step failed during execution.`

### Paged lists

Every workflow run list uses one page format, in the apps' API and in the MCP
tools:

- Request `page` (zero-based, default `0`) and `page_size` (1–100, default
  `50`).
- The response is `{ "page", "page_size", "num_items", "data" }`, newest
  first. `num_items` is the total across all pages.
- Run details never embed cursor, step, or event lists. Read them through the
  paged list tools; filter with `statuses` (and `has_error` for events) to
  find failures without reading the whole history.

```json
{
  "page": 0,
  "page_size": 50,
  "num_items": 1284,
  "data": [
    { "cursor_id": "CURSOR_UUID", "name": "Check balance", "status": "failed" }
  ]
}
```

A run that repeats a node, for example on a scheduler, can record thousands
of steps and events, so request only the page you need.

### Common start and trigger errors

| Error | Cause |
| --- | --- |
| `workflow is not active` | Activate the workflow first. |
| Not found on start | No enabled `manual_signal` trigger has this exact `action_code`. |
| `workflow has multiple matching manual triggers` | Two enabled start triggers share the code. |
| `no running worker for the lead's own user...` / `follow's strategy worker is not running` | Start the strategy worker first. |
| `manual triggers can only target running or waiting workflow runs` | The run already ended or is stopping. |
| Not found on run trigger | The trigger is disabled, deleted, or not `manual_signal_running`. |

Starts, triggers, and stops are queued commands. Errors found later by the
worker are recorded on the run; check them with the run tools.

## Statuses

### Runs

| Status | Meaning |
| --- | --- |
| `running` | At least one cursor is active. |
| `waiting` | Cursors are waiting (scheduler), listening (listener), or failed and awaiting retry or dismissal. |
| `stopping` | A stop handler is running. |
| `completed` | No live cursors remain. |
| `stopped` | Ended by a stop command or a `stop` node. |
| `cancelled` | Dismissing errors left nothing live. |

`created`, `failed`, and `blocked` exist in the schema. A failed cursor does
not fail the run: the run waits so you can retry or dismiss the error.

### Cursors, steps, and events

| Object | Statuses |
| --- | --- |
| Cursor | `active`, `waiting`, `listening`, `completed`, `failed`, `cancelled` |
| Step | `created`, `running`, `completed`, `failed`, `waiting`, `reconciliation_required` |
| Event | `received`, `processing`, `processed`, `rejected`, `retryable`, `dismissed` |

`reconciliation_required` means a provider call may or may not have taken
effect (for example, a timeout after an order was sent). Check the account
before retrying.

## Retry and dismiss

- **Retry an event**: allowed for `rejected` or `retryable` events. If the
  event left a failed cursor, retry that cursor instead.
- **Retry a cursor**: the cursor becomes active again and resumes at its
  node. The run returns to `running` and the attempt count increases.
  A retried provider operation reuses its idempotency key, so the provider
  can detect duplicates.
- **Retry a run**: retries every rejected or retryable event of the run.
- **Dismiss**: failed cursors become `cancelled` and the event `dismissed`;
  the run status is recomputed. If nothing remains live, the run ends as
  `cancelled`.

Finished runs cannot be retried. There are no automatic retries.

## Concurrency and limits

- Every start creates a new run; several runs of one workflow can be active
  at the same time.
- Each run is processed under its own lock.
- Events are idempotent per strategy worker and idempotency key.
- Provider calls time out after 30 seconds; market-data calls after 120
  seconds. `stop_bot` waits up to 60 seconds for the bot to be flat.
- A strategy worker processes up to 16 events and 8 provider operations
  concurrently and holds up to 1,000 resident runs and 20,000 cursors.
