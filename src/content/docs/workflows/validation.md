---
title: Validation and errors
description: What strategy.workflow.patch and strategy.workflow.validate check, every validation message, what is not checked, and how to fix common errors.
sidebar:
  order: 9
---

# Validation and errors

## When validation runs

| Call | Checks |
| --- | --- |
| `strategy.workflow.create_draft` | No graph validation. |
| `strategy.workflow.patch` | References after every change; node rules for nodes created or updated in the request; graph, edge, and trigger rules for the whole result. |
| `strategy.workflow.validate` | Node rules for every node, plus all graph, edge, and trigger rules. |

Both return the workflow on success. On failure they return JSON-RPC error
`-32602` with `Invalid input: ` followed by every message joined with `; `.
A rejected patch saves nothing.

`validate` checks the definition only. It does not check that a catalog
surface is active, that a credential requirement exists on the strategy
version, or that API keys are bound; those are checked when the workflow
runs.

## Patch reference errors

| Message | Fix |
| --- | --- |
| `node <key> already exists` | Use a new `node_key` or update the existing node. |
| `edge source node <key> does not exist; create the node before attaching the edge` | Move the node create earlier in `changes`. |
| `edge target node <key> does not exist; ...` | Same. |
| `trigger entry node <key> does not exist; ...` | Same. |
| `only draft or active workflows can be patched` | Archived workflows cannot be edited; copy them with `create_draft`. |
| `released strategy versions are immutable` | Edit a workflow of an unreleased pre-release version. |

## Graph rules

| Message | Rule |
| --- | --- |
| `workflow has no nodes` | A workflow needs at least one node. |
| `duplicate node key: <key>` | Node keys are unique. |
| `invalid workflow path: <key>` | Node keys and paths are dot-separated `[A-Za-z0-9_-]` segments. |
| `edge references an unknown node: <key>` | Edges must connect existing nodes. |
| `workflow contains a cycle` | The graph must be acyclic. Use a cron scheduler or a new run to repeat work. |
| `invalid condition on edge from node <key>: ...` | Edge conditions must parse. |
| `invalid mapping on node <key>: ...` | Mappings must compile; output mapping targets start with `run_context.` or `cursor_context.`. |

## Node rules

| Message | Rule |
| --- | --- |
| `operation node <key> is missing execution` | The node type needs an execution object. |
| `unsupported execution target on node <key>` | The execution type does not match the node type, or a required field such as a trading `requirement_code` is empty. See [Node types](../nodes/#node-types). |
| `control node <key> cannot execute an operation` | `complete`, `stop`, and `condition` nodes have no execution. |
| `API-key resolution node <key> has an empty requirement code` | API-provider, listener, and `set_credential` requirements need a code. |
| `operation node <key> is missing a catalog selection` | API-provider nodes pin `catalog.surface_id` and `catalog.catalog_version`. |
| Invalid catalog selection | `surface_id` must not be the nil UUID and `catalog_version` must be positive. |
| API-provider binding | Needs `provider_code`, plus `operation_code` or `capability_code` with `capability_version` > 0. |
| `program source cannot be empty` / QuantFlow compile error | Program and listener program sources must compile. |
| Calculation errors | At least one assignment; non-empty expressions and valid target paths; expressions must parse. |
| Listener event | `event_code` is `order.updated` or `position.updated`. |
| `cron expression is invalid` / `timezone must be a valid IANA timezone` | Cron schedules need six fields and an IANA timezone. |
| `worker_bot` operation | `operation_code` is `list_bots` or `stop_bot`. |
| `start_leg` | `signal_action_code` must not be empty. |
| `start_workflow` | `workflow_id` must not be nil; mapping paths must be valid. |

## Branch rules

| Message | Rule |
| --- | --- |
| `fork node <key> must have at least one outgoing transition` | Forks and fanouts need an outgoing edge. |
| `join node <key> must have at least one incoming transition` | Joins need an incoming edge. |
| `workflow branch configuration is invalid on node <key>` | The join's `fork_node_key` must name a fork or fanout; `for_each.source_path` must be `$` or a valid path; fanout needs a requirement code. |
| `... has a branch feeding a join without a branch name (edge to <key>)` | When a join exists, fork edges need `branch_name`. |
| Duplicate or too-long branch name | Branch names are unique per fork and at most 160 characters. |

## Trigger rules

| Message | Rule |
| --- | --- |
| `trigger entry node does not exist` | `entry_node_key` must name a node. |
| `... not supported for signal entry` | `system` triggers cannot be used. |
| `signal workflow trigger must declare an action code` | Enabled `manual_signal`, `manual_signal_running`, `signal_worker`, and `worker_bot_event` triggers need `action_code`. |
| `workflow may have at most one enabled stop trigger` | One stop handler per workflow. |
| `stop trigger must not declare an action code` | Leave `action_code` unset on stop triggers. |
| `workflow must contain at least one enabled signal trigger` | Keep at least one enabled non-stop trigger. |

## Not checked by validation

These mistakes pass validation, so check them yourself:

- Nodes that no trigger can reach.
- Edges leaving `complete` or `stop` nodes.
- `condition` edges, which are [never followed](../edges-and-triggers/#how-the-next-edge-is-chosen),
  and `condition` nodes, which [fail at runtime](../nodes/#node-types).
- Equal priorities on edges that can both match; they fail at runtime as
  ambiguous.
- Credential requirements that are missing from the strategy version.
- `start_workflow` nodes, which fail at runtime.

## Runtime errors

| Error | Meaning |
| --- | --- |
| `workflow transition is ambiguous from node <key> for priority <p>` | Two edges with the same priority matched. Give them distinct priorities. |
| `context path is missing...` | A condition, mapping, or expression read a path that does not exist. |
| `cannot use X and Y together; cast explicitly` | Mixed types in an expression. |
| `uses unsupported execution type` | The cursor reached a `condition` or `start_workflow` node. |
| `no enabled workflow trigger matched the input` | A signal or start matched no enabled trigger in the run's revision. |
| `multiple workflow triggers matched the input` | Two active workflows of the version route the same input. |
| `workflow trigger is waiting for the running workflow to reach a safe revision boundary` | The run has not moved to the revision that contains the trigger yet. |
| `no API credential is bound...` / `...has multiple API credentials; use credential fanout` | Fix the strategy worker's API-key bindings or use `credential_fanout`. |

## Troubleshooting checklist

1. Read the workflow with `strategy.workflow.get` and keep its edge and
   trigger IDs.
2. Run `strategy.workflow.validate` and fix every message.
3. Check that each trigger's `action_code` equals a `signal_settings[].code`
   where signal dispatch is used.
4. Check that the workflow is `active` and the strategy worker is running.
5. For a failed run, read `strategy.lead.workflow_runs.get`, then the failing
   node with `strategy.lead.workflow_runs.node.get`.
6. After fixing the cause, retry the failed cursor or event, or dismiss it.
