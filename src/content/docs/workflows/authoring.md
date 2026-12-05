---
title: Authoring with MCP
description: Step-by-step workflow authoring with the strategy.workflow MCP tools, including requests, responses, and action-code discovery.
sidebar:
  order: 2
---

# Authoring with MCP

Workflow definitions are structured JSON graphs. Do not send a rendered
diagram, YAML, a JSON string, or database row updates. No direct database
access is needed: every read and change goes through the tools below.

## Tools

| Tool | Scope | Purpose |
| --- | --- | --- |
| `strategy.workflow.list` | read | List owned workflows, optionally filtered by `strategy_version_id` and `status`. |
| `strategy.workflow.get` | read | Read one owned workflow with its nodes, edges, and triggers. |
| `strategy.workflow.triggers` | read | Read the triggers of an accessible workflow. |
| `strategy.workflow.create_draft` | write | Create an empty draft or copy an existing workflow into a new draft. |
| `strategy.workflow.patch` | write | Apply an ordered list of typed changes atomically. |
| `strategy.workflow.validate` | write | Validate every node and the complete graph. |
| `strategy.workflow.delete` | write | Permanently delete a draft or archived workflow that has no runs. |
| `strategy.workflow.status` | read | Inspect one owned workflow run and its active nodes. |

Use workflow names or keys when presenting results to a user; keep UUIDs for
tool calls.

## Recommended sequence

1. Discover workflows with `strategy.workflow.list`, or read a known one with
   `strategy.workflow.get`.
2. Create a draft with `strategy.workflow.create_draft`.
3. Resolve the action codes your triggers need (see
   [Action codes](#action-codes)).
4. Call `strategy.workflow.patch` with an ordered `changes` array. Create nodes
   before the edges and triggers that reference them.
5. Call `strategy.workflow.validate` after authoring or editing.
6. Activate the workflow with a metadata patch that sets `"status": "active"`.
7. Use the `id` values returned for edges and triggers when updating or
   deleting them. Nodes are addressed by their `node_key`.

`strategy.workflow.patch` validates node-local schemas and execution
configuration only for nodes created or updated by that patch. It always
validates the resulting graph and its edge and trigger contracts. Call
`strategy.workflow.validate` to check every node before running the workflow.

## Create a draft

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `strategy_version_id` | integer | yes | Must be an unreleased pre-release version. |
| `source_workflow_id` | UUID | no | Copy this workflow's nodes, edges, and triggers. |
| `workflow_key` | string | when not copying | Unique within the strategy version. |
| `name` | string | when not copying | Overrides the copied name. |
| `description` | string or `null` | no | Overrides the copied description. |
| `status` | `draft`, `active`, `archived` | no | Defaults to `draft`. |

An empty skeleton:

```json
{
  "strategy_version_id": 42,
  "workflow_key": "manual_market_order",
  "name": "Manual market order",
  "description": "Opens one market order from a start button"
}
```

A copy of an existing workflow:

```json
{
  "strategy_version_id": 42,
  "source_workflow_id": "SOURCE_WORKFLOW_UUID",
  "workflow_key": "manual_market_order_v2",
  "name": "Manual market order v2"
}
```

Creating a draft does not validate a graph. If neither the request nor the
source workflow supplies a key or name, the call fails with
`workflow_key is required` or `name is required`.

## Read a workflow

`get`, `create_draft`, `patch`, and `validate` return the same workflow
object:

| Field | Content |
| --- | --- |
| `id`, `strategy_version_id`, `workflow_key`, `name`, `description`, `status` | Workflow metadata. |
| `nodes[]` | `node_key`, `name`, `node_type`, `execution`, `input_schema`, `output_schema`, `output_mapping`, `config`, `requires_confirmation`. |
| `edges[]` | `id`, `from_node_key`, `to_node_key`, `trigger_type`, `branch_name`, `condition`, `input_mapping`, `priority`. |
| `triggers[]` | `id`, `input_kind`, `action_code`, `entry_node_key`, `input_schema`, `enabled`. |
| `valid`, `validation_errors` | A quick structural check of the stored graph. Use `validate` for the full check. |
| `created_at`, `updated_at` | Timestamps. |

`strategy.workflow.list` returns summaries with `node_count`, `edge_count`,
`trigger_count`, and `has_runs`. `has_runs` tells you whether the workflow can
still be deleted.

`strategy.workflow.triggers` returns `workflow_id`, `workflow_key`,
`workflow_name`, and `triggers`. Owners of the strategy receive the full
trigger objects. Follows receive only `id`, `input_kind`, `action_code`, and
`enabled`.

## Which workflows can be edited

- `strategy.workflow.patch` accepts only `draft` and `active` workflows and
  otherwise returns `only draft or active workflows can be patched`. An
  archived workflow cannot be patched, not even its status. To reuse it,
  copy it into a new draft with `create_draft` and `source_workflow_id`.
- The strategy version must be an unreleased pre-release. Released versions
  are immutable and return `released strategy versions are immutable`.
- Patching an `active` workflow takes effect for running strategy workers
  without a restart. See
  [How trigger changes affect buttons and runs](../edges-and-triggers/#how-trigger-changes-affect-buttons-and-runs).

## Action codes

Triggers of kind `manual_signal`, `manual_signal_running`, and `signal_worker`
need an `action_code`. It is the exact routing code of the incoming signal or
start request. It is **not** inferred from the `node_key`, the workflow name,
a provider feature code, or the button text.

- For an owned strategy, `get_strategy` returns the version's
  `signal_settings`. For a follow, `get_follow_action_schema` returns the
  actions available to its selected version. Copy the exact `code`.
- An empty `signal_settings` array means the version has no signal actions.
  Add the definition to an unreleased version with `update_strategy_version`
  before using `signal_worker` dispatch. That tool replaces `signal_settings`
  as a whole, so send every existing action together with the new one.

A signal action definition:

```json
{
  "code": "open_order",
  "name": "Open order",
  "description": "Start the market-order workflow",
  "leg_keys": ["main_leg"],
  "params": [
    {
      "code": "quantity",
      "name": "Quantity",
      "variant": "Number",
      "default": 1
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `code` | yes | Stable routing code; copy it into trigger `action_code`. |
| `name` | yes | Display name. Some apps label start buttons with it. |
| `description` | no | Help text. |
| `leg_keys` | no | Strategy-version legs that may execute this action. An empty list disables it for signal-action dispatch. |
| `params` | no | Parameters with `code`, `name`, `variant`, optional `description`, `default`, and `options`. |

Parameter variants are `Number`, `Direction`, `OrderType`, `PriceRange`, and
`Select`. A parameter without a `default` is required. `PriceRange` takes the
inputs `<code>_lower` and `<code>_upper` and its default is
`{ "lower": ..., "upper": ... }`. `Select` values are numbers, and
`options` maps each value to a label: `[{ "label": "Fast", "value": 1 }]`.

## Delete a workflow

`strategy.workflow.delete` permanently removes an owned workflow. It is
allowed only when the workflow is `draft` or `archived` and has no runs. It
cannot be undone. The response contains `workflow_key`, `workflow_name`, and
`deleted`; use the name in the confirmation to the user.

## Errors

| Error | Meaning |
| --- | --- |
| JSON-RPC `-32602` with `Invalid input: ...` | Validation failed. Messages are joined with `; `. See [Validation and errors](../validation/). |
| `workflow input is invalid: ...` | The request does not match the tool's typed input (unknown field, wrong type, bad enum value). |
| `-32004 Not found` | The workflow, run, or trigger does not exist or is not owned by you. |
| `-32003 Forbidden` | The token lacks the required scope or ownership. |
