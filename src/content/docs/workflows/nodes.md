---
title: Nodes
description: Node types, execution objects, and the runtime behavior of control, program, calculation, branching, credential, scheduler, and strategy nodes.
sidebar:
  order: 4
---

# Nodes

A node is one step of the workflow graph. Its `node_type` decides which
`execution` object it must carry. Integrations with providers, trading,
market data, account events, and bots are described in
[External operations](../external-operations/).

## Node types

| `node_type` | `execution` `type` | Purpose |
| --- | --- | --- |
| `operation` | `api_provider`, `trading`, `worker_bot`, `start_leg`, or `start_workflow` | Call a catalog operation, trade, manage worker bots, or start a strategy leg. |
| `market_data` | `market_data` | Query public screener or indicator data. |
| `trade_intent` | `trade_intent` | Record an order intent without calling the provider. |
| `calculation` | `calculation` | Evaluate numeric expressions. |
| `program` | `program` | Run a QuantFlow program. |
| `fork` | `for_each` | Create one branch per array item. |
| `credential_fanout` | `credential_fanout` | Create one branch per bound API key. |
| `set_credential` | `set_credential` | Pin the single bound API key to the cursor. |
| `join` | `join` | Wait for branches of a fork or fanout. |
| `listener` | `listener` | Wait for private account events. |
| `scheduler` | `scheduler` | Wait until a time or cron schedule. |
| `complete` | none (`null`) | End this cursor. |
| `stop` | none (`null`) | End the whole run. |
| `condition` | none (`null`) | Reserved; see the limitation below. |

A node with the wrong execution type is rejected with
`unsupported execution target on node <key>`. A node that needs an execution
and has none is rejected with `operation node <key> is missing execution`.
`complete`, `stop`, and `condition` nodes must not have an execution:
`control node <key> cannot execute an operation`.

:::caution[Current limitation: condition nodes]
`condition` nodes pass validation, but the runtime has no handler for them: a
cursor that reaches one fails with `uses unsupported execution type`. Branch
by putting conditions on the outgoing `success` edges of the previous node
instead; see [Edges](../edges-and-triggers/#edges).
:::

## Common node fields

Every node can declare:

- `input_schema`: checked against the cursor's `arguments` before the node
  runs. A mismatch fails the node. See [Schemas](../data-flow/#schemas).
- `output_schema`: checked against a Program node's returned value.
- `output_mapping`: rules that copy values from the node output into
  `run_context` or `cursor_context`. See
  [Output mappings](../data-flow/#node-output-mapping).
- `config`: authored configuration, stored as an object. It is not a Program
  root.
- `requires_confirmation`: stored and returned with the node.

:::note
`requires_confirmation` is not enforced by the runtime today: a node with
`true` runs without an approval step, and no approval tool or UI exists. Do
not rely on it to gate trades.
:::

## Control nodes

### `complete`

```json
{ "node_key": "done", "name": "Done", "node_type": "complete" }
```

Ends the cursor that reaches it. The run completes when no live cursors
remain. A node whose outcome matches no outgoing edge also ends its cursor
as completed, so a `complete` node mainly documents the intended end.

### `stop`

```json
{ "node_key": "stop_run", "name": "Stop run", "node_type": "stop" }
```

Ends the whole run: cancels every cursor, unsubscribes every listener, and
sets the run to `stopped`. Use it at the end of a
[stop handler](../edges-and-triggers/#stop-handlers).

## Program nodes

A Program node runs one QuantFlow program against its input. See
[Workflow Program nodes](../program-nodes/) for the program context and host
functions, and the [QuantFlow syntax](../../language/syntax/) and
[built-ins](../../language/built-ins/) references.

```json
{
  "node_key": "normalize_signal",
  "name": "Normalize signal",
  "node_type": "program",
  "input_schema": {
    "type": "object",
    "properties": {
      "force_challenge_limits": { "type": "number", "required": true }
    }
  },
  "output_schema": { "type": "number" },
  "execution": {
    "type": "program",
    "operation": {
      "source": "return 0 if $.arguments.force_challenge_limits == 0 else 1"
    }
  }
}
```

The program validates `arguments` against `input_schema`, runs once, and
validates the returned value against `output_schema`. The raw return value
becomes the next node's `arguments`. Program nodes are the only nodes that can
continue through a `failure` edge when they fail; see
[Failure edges](../edges-and-triggers/#failure-edges).

Workflows that need setup state should start with a Program node. The platform
does not insert hidden setup nodes or business defaults.

## Calculation nodes

```json
{
  "node_key": "size_order",
  "name": "Size order",
  "node_type": "calculation",
  "execution": {
    "type": "calculation",
    "operation": {
      "assignments": [
        { "target_path": "notional", "expression": "quantity * price" },
        { "target_path": "fee", "expression": "quantity * price * 0.0005" }
      ]
    }
  },
  "output_mapping": [
    { "source": "assignments.0.value", "target": "cursor_context.notional" }
  ]
}
```

- Every expression reads the node's input `arguments` and must return a
  number. All assignments use the same input; one assignment cannot read
  another's result.
- If any expression fails, the node fails and nothing is applied.
- The output is
  `{ "assignments": [{ "target_path": "notional", "value": 2500 }, ...] }`,
  in declaration order. `target_path` is a label: values are not written
  anywhere automatically. Use `output_mapping` or the next edge's
  `input_mapping` to store or pass them.

The [expression language](../data-flow/#expressions) is the same one used by
edge conditions.

## Branching: `fork`, `credential_fanout`, and `join`

### `fork` with `for_each`

```json
{
  "node_key": "for_each_order",
  "name": "For each order",
  "node_type": "fork",
  "execution": {
    "type": "for_each",
    "operation": { "source_path": "orders" }
  }
}
```

`source_path` must point to an array in the node's arguments (`$` means the
arguments themselves). The fork creates one durable cursor per item for every
matching outgoing `success` edge; each child receives its item as `arguments`
and inherits the parent's credential selection. One outgoing edge is enough
when the array supplies the parallelism. An empty array creates no branches,
and its join receives an empty result. A fork with no matching edge fails.

### `credential_fanout`

Creates one branch per API key bound to a requirement. Each branch stores its
credential ID on its own cursor; the ID is never placed in arguments or
context. Provider operations in the branch use that key.

```json
{
  "node_key": "each_account",
  "name": "Each account",
  "node_type": "credential_fanout",
  "execution": {
    "type": "credential_fanout",
    "requirement_code": "trading_account"
  }
}
```

### `join`

```json
{
  "node_key": "join_orders",
  "name": "Join orders",
  "node_type": "join",
  "execution": {
    "type": "join",
    "operation": { "fork_node_key": "for_each_order", "wait_for_all": true }
  }
}
```

- `fork_node_key` must name a `fork` or `credential_fanout` node.
- `wait_for_all` defaults to `true`: the join waits for every branch. With
  `false`, the first branch to arrive continues and the remaining siblings are
  cancelled.
- The join output is `{ "branch_results": { "<branch_name>": [ ... ] } }`.
- When a join exists, every edge leaving the fork must set a unique
  `branch_name` (at most 160 characters).
- Concurrent branch writes to `run_context` are applied under the run lock;
  the later write wins.

## Credential nodes

| Execution | Behavior |
| --- | --- |
| `{ "type": "set_credential", "requirement_code": "trading_account" }` | Requires exactly one bound key and pins it to the current cursor. Fails with `no API credential is bound...` or `...has multiple API credentials; use credential fanout`. |
| `{ "type": "credential_fanout", "requirement_code": "trading_account" }` | One branch per bound key, as above. |

A plain `for_each` never inspects items for credentials. Use the credential
nodes whenever later provider operations must use a specific key.

## Scheduler nodes

A scheduler node pauses its cursor until a time. The rule is part of the node;
the live cursor stores its next fire time, not the workflow context.

```json
{ "type": "scheduler", "schedule": { "type": "after", "seconds": 10 } }
```

```json
{ "type": "scheduler", "schedule": { "type": "at", "at": "2026-10-17T12:30:00Z" } }
```

```json
{
  "type": "scheduler",
  "schedule": {
    "type": "cron",
    "expression": "0/10 * * * * *",
    "timezone": "Asia/Bangkok"
  }
}
```

- While waiting, the run status is `waiting`.
- When the time arrives, a new execution cursor follows the success edge with
  `scheduled_at` and `fired_at` as RFC 3339 strings.
- `after` and `at` fire once. `cron` keeps waiting and schedules the next
  occurrence after each fire, so a cron scheduler runs until the run is
  stopped.
- Cron expressions include a seconds field (six fields).
  `timezone` must be an IANA name. Invalid values are rejected with
  `cron expression is invalid` or `timezone must be a valid IANA timezone`.
- After a worker restart, cron occurrences missed by more than one second are
  skipped.

## Strategy nodes

### `start_leg`

```json
{
  "type": "start_leg",
  "operation": {
    "signal_action_code": "token.entry",
    "input_mapping": []
  }
}
```

Runs the named signal action of the strategy version. Its signal fields come
from the node input after `input_mapping`; the action's `leg_keys` decide
which legs receive it. The output status is `queued` or `ignored`.

### `start_workflow`

```json
{
  "type": "start_workflow",
  "operation": {
    "workflow_id": "WORKFLOW_UUID",
    "credential_path": "resources.exchange",
    "input_mapping": [
      { "source_path": "signal.symbol", "target_path": "symbol" }
    ]
  }
}
```

:::caution[Reserved]
`start_workflow` passes validation but is not supported by the runtime yet.
A cursor that reaches it fails.
:::
