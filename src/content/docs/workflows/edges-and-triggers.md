---
title: Edges and triggers
description: How edges are selected, how failure edges work, every trigger input kind, stop handlers, and how trigger changes affect start buttons and runs.
sidebar:
  order: 7
---

# Edges and triggers

Edges connect nodes; triggers decide how inputs enter the graph.

## Edges

```json
{
  "model": "edge",
  "change": {
    "op": "create",
    "edge": {
      "from_node_key": "fetch_balance",
      "to_node_key": "place_order",
      "trigger_type": "success",
      "condition": { "type": "ast", "value": "data.available > 0" },
      "input_mapping": [],
      "priority": 0
    }
  }
}
```

### How the next edge is chosen

After a node finishes, the runtime:

1. Takes the outgoing edges whose `trigger_type` matches the outcome:
   `success` after a successful node, `failure` after a failed Program node.
2. Sorts them by `priority`, **lowest number first**; ties are ordered by
   `to_node_key`.
3. Picks the first edge whose `condition` is true. An edge without a
   condition always matches.
4. If another edge with the **same** priority also matches, the cursor fails
   with `workflow transition is ambiguous from node <key> for priority <p>`.
   Matching edges with a later priority are ignored.
5. If no edge matches, the cursor completes without error.

A normal node follows exactly one edge. Only `fork` and `credential_fanout`
nodes follow **every** matching success edge and create parallel cursors.

Use this to branch: give each outgoing `success` edge a condition and a
distinct priority, and add a final unconditional edge with the highest
priority number as the fallback:

```json
[
  {
    "from_node_key": "check_balance",
    "to_node_key": "place_order",
    "trigger_type": "success",
    "condition": { "type": "ast", "value": "available >= required" },
    "priority": 0
  },
  {
    "from_node_key": "check_balance",
    "to_node_key": "notify_low_balance",
    "trigger_type": "success",
    "priority": 10
  }
]
```

:::caution[Current limitation: `condition` trigger type]
`trigger_type: "condition"` is accepted, but the runtime only selects
`success` and `failure` edges, so a `condition` edge is never followed. Put
the condition on a `success` edge as shown above.
:::

### Failure edges

When a Program node's QuantFlow execution fails, the worker looks for a
`failure` edge with this context:

```json
{
  "kind": "program_failure",
  "message": "quantity must be positive",
  "node_key": "validate_order"
}
```

Failure-edge conditions and input mappings can read `kind`, `message`, and
`node_key`. The step stays recorded as failed with its message, while the
workflow continues through the selected edge. If no failure edge matches, the
cursor fails as usual. Other node types do not use failure edges: their
errors fail the cursor, which can then be retried; see
[Running workflows](../running-workflows/#retry-and-dismiss).

```json
{
  "from_node_key": "validate_order",
  "to_node_key": "report_invalid_order",
  "trigger_type": "failure",
  "condition": { "type": "ast", "value": "kind == \"program_failure\"" },
  "input_mapping": [
    { "source": "message", "target": "reason" }
  ]
}
```

## Triggers

A trigger maps an input to an entry node:

```json
{
  "model": "trigger",
  "change": {
    "op": "create",
    "trigger": {
      "input_kind": "manual_signal",
      "action_code": "open_order",
      "entry_node_key": "open_order",
      "input_schema": {},
      "enabled": true
    }
  }
}
```

### Input kinds

| `input_kind` | Started by | `action_code` | Creates a run? |
| --- | --- | --- | --- |
| `manual_signal` | Start buttons in the apps and the `strategy.lead.workflows.start` / `strategy.follow.workflows.start` tools. | Required; the start request must match it exactly. | Yes |
| `manual_signal_running` | Run buttons in the apps and the `strategy.lead.workflow_runs.trigger` / `strategy.follow.workflows.trigger` tools. | Required. | No; enters an existing `running` or `waiting` run. |
| `signal_worker` | Strategy signal dispatch. | Required; the exact `signal_settings[].code` of the version. | Yes |
| `worker_bot_event` | Reports from bots the run started. Use `bot.runtime.report`. | Required. | No; enters the run that started the bot. |
| `stop_trigger` | A graceful stop command. | Must be empty. | No; handles the stop of the run. |
| `system` | Reserved. | — | Rejected for signal entry. |

### Rules

- Every enabled `manual_signal`, `manual_signal_running`, `signal_worker`, or
  `worker_bot_event` trigger needs a non-empty `action_code`. Otherwise the
  whole patch is rejected with
  `signal workflow trigger must declare an action code`.
- A workflow needs at least one enabled trigger that is not a stop trigger:
  `workflow must contain at least one enabled signal trigger`.
- `(workflow_id, input_kind, action_code)` is unique.
- `action_code` is a routing key. It is not inferred from the node key or
  display text: `open_order` as a node key is valid as an action code only if
  the action definition also has `"code": "open_order"`. See
  [Action codes](../authoring/#action-codes).
- Trigger `input_schema` is descriptive: apps render the start form from it,
  but the server does not validate the payload against it. Validate on the
  entry node's `input_schema`.

### Manual starts

A start request supplies `direction` and `symbol` as run-level selections and
`payload` as the workflow-specific input:

```json
{
  "strategy_leader_id": 7,
  "workflow_id": "WORKFLOW_UUID",
  "action_code": "open_order",
  "direction": "long",
  "symbol": "provider#btc-usdt-swap#swap",
  "payload": { "quantity": 1 }
}
```

- Programs read the selections as `$.run_input.direction` and
  `$.run_input.symbol`.
- `payload` becomes the entry node's `arguments`. Do not copy `symbol` into
  the payload as `symbol_key`, or `direction` as `side`.
- `direction` is `long`, `short`, or `both`. A trading operation accepts one
  order side, so either reject `both` or build explicit long and short
  branches. Never map an unhandled direction to `sell`.

### Stop handlers

A `stop_trigger` handles a graceful stop. A workflow may have at most one
enabled stop trigger, and it must not declare an `action_code`:

```json
{
  "input_kind": "stop_trigger",
  "entry_node_key": "close_positions",
  "enabled": true
}
```

When a stop command arrives:

- **No enabled stop trigger:** the run stops immediately.
- **With a stop trigger:** the run enters `stopping`, and the handler starts
  a new cursor on the same run with an empty-object payload. Existing cursors
  continue; new ordinary triggers are rejected. The handler path should end
  at a [`stop` node](../nodes/#stop), which ends the run and cancels the
  remaining cursors and listeners.
- **Stop while already `stopping`:** every active cursor and listener is
  cancelled immediately.

## How trigger changes affect buttons and runs

Triggers can be patched only on `draft` or `active` workflows of an
unreleased pre-release version. Every successful patch saves a new content
revision, and each run records the revision it executes.

### Start buttons

Apps build start buttons from the triggers of an `active` workflow in the
strategy worker's version. A trigger appears as a start button only when:

- `input_kind` is `manual_signal`;
- `enabled` is `true`;
- `action_code` is non-empty.

Apps label the button with the `action_code`, or with the `name` of the
matching `signal_settings[]` entry when the version defines one, so keep the
codes identical. The trigger's `input_schema` drives the start form. A
`draft` or `archived` workflow shows no buttons.

| Change | Effect |
| --- | --- |
| Create an enabled `manual_signal` trigger | A new start button appears on the next refresh. |
| Set `enabled: false` | The button disappears. Start requests for that `action_code` return not found. |
| Change `action_code` | The button sends the new code. Start requests, `signal_settings[].code`, and `signal_worker` signals must use it. Signals with the old code stop matching. |
| Change `entry_node_key` | Later starts enter at the new node. Started runs are unaffected. |
| Change `input_kind` away from `manual_signal` | The button disappears. A `manual_signal_running` trigger becomes a run button instead. |
| Delete the trigger | The button disappears. Past runs and events keep their history. |

Start requests that match more than one enabled `manual_signal` trigger are
rejected.

### New runs

The API checks a start against the current workflow: it must be `active` and
have exactly one enabled `manual_signal` trigger with that `action_code`.
After a patch, every running strategy worker on the version loads the new
revision without a restart; a stopped worker loads it when it starts. A
mismatch found by the worker, such as a `signal_worker` signal that matches
no enabled trigger, fails asynchronously with
`no enabled workflow trigger matched the input`. Check it with the run tools.

### Running and waiting runs

An enabled `manual_signal_running` trigger with an `action_code` appears as a
button on each `running` or `waiting` run of an `active` workflow. The API
checks `trigger_id` against the current workflow; the worker resolves it in
the revision the run executes:

- A run moves to a new revision only at a safe boundary, when none of its
  cursors is active or failed. Until then, entering a trigger added or
  changed after the run started fails with
  `workflow trigger is waiting for the running workflow to reach a safe revision boundary`.
  Retry later.
- If a patch deletes or changes a node that holds a live (active, waiting,
  listening, or failed) cursor of the run, the run records a revision
  conflict and stays on its old revision. A change means a different type,
  execution, schemas, output mapping, config, or confirmation flag. The same
  happens when the workflow is no longer `active`. New or changed triggers
  are then unavailable to that run; stop it and start a new run.
- Patches never change a step that is already executing. Triggers that are
  unchanged in the run's revision keep working.
- Disabling or deleting a `manual_signal_running` trigger removes its button
  immediately, and entering it returns not found.
