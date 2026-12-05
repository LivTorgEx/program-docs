---
title: Patch format
description: The strategy.workflow.patch envelope and every metadata, node, edge, and trigger change, with field tables and update semantics.
sidebar:
  order: 3
---

# Patch format

`strategy.workflow.patch` takes a workflow UUID and an ordered `changes`
array:

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    { "model": "node", "change": { "op": "create", "node": {} } }
  ]
}
```

Changes are applied in order. References between nodes, edges, and triggers
are checked after every change, so create nodes before the edges and triggers
that reference them, and remove references before deleting a node. The whole
request is saved atomically, and only if the final graph validates. A
rejected request saves none of its changes.

## Envelope

Every change uses this envelope:

```json
{
  "model": "node",
  "change": {
    "op": "create",
    "node": {}
  }
}
```

| `model` | `change` |
| --- | --- |
| `metadata` | The metadata fields to change. There is no `op`. |
| `node` | `op` is `create`, `update`, or `delete`. Nodes are addressed by `node_key`. |
| `edge` | `op` is `create`, `update`, or `delete`. Edges are addressed by `edge_id`. |
| `trigger` | `op` is `create`, `update`, or `delete`. Triggers are addressed by `trigger_id`. |

Edge and trigger IDs are the database `id` values returned by
`strategy.workflow.get` or by the previous patch response.

## Omitted fields, `null`, and values

Create requests contain the complete object; omitted optional fields take the
defaults listed below. Update requests contain a `patch` object:

- A **replace-only** field changes when present and stays unchanged when
  omitted. It cannot be cleared.
- A **clearable** field is cleared when set to `null`.

:::caution[Always send clearable fields you want to keep]
For the clearable fields marked **send current value** in the tables below,
the server currently treats an omitted field the same as `null` and clears it.
When you update other fields of the same object, include those fields with
their current values from `strategy.workflow.get`. Only node `input_schema`,
`output_schema`, and `output_mapping` stay unchanged when omitted.
:::

## Metadata

```json
{
  "model": "metadata",
  "change": {
    "name": "Balance workflow",
    "description": "Reads the trading account balance",
    "status": "active"
  }
}
```

| Field | Type | Update behavior |
| --- | --- | --- |
| `name` | string | Replace-only. |
| `description` | string or `null` | Clearable. **Send current value.** |
| `status` | `draft`, `active`, `archived` | Replace-only. Setting `archived` ends editing; see [Authoring](../authoring/#which-workflows-can-be-edited). |

## Nodes

### Create

```json
{
  "model": "node",
  "change": {
    "op": "create",
    "node": {
      "node_key": "fetch_balance",
      "name": "Fetch balance",
      "node_type": "operation",
      "execution": null,
      "input_schema": null,
      "output_schema": null,
      "output_mapping": [],
      "config": {},
      "requires_confirmation": false
    }
  }
}
```

| Field | Type | Required | Default |
| --- | --- | --- | --- |
| `node_key` | string | yes | — |
| `name` | string | yes | — |
| `node_type` | node type | yes | — |
| `execution` | execution object or `null` | depends on `node_type` | `null` |
| `input_schema` | [ApiSchema](../data-flow/#schemas) or `null` | no | `null` |
| `output_schema` | ApiSchema or `null` | no | `null` |
| `output_mapping` | mapping rules | no | `[]` |
| `config` | object | no | `{}` |
| `requires_confirmation` | boolean | no | `false` |

See [Nodes](../nodes/) for node types and their execution objects.

### Update

```json
{
  "model": "node",
  "change": {
    "op": "update",
    "node_key": "fetch_balance",
    "patch": {
      "name": "Fetch balance (updated)",
      "execution": {
        "type": "api_provider",
        "operation": {
          "provider_code": "provider",
          "capability_code": "account.balance",
          "capability_version": 1,
          "catalog": {
            "surface_id": "SURFACE_UUID",
            "catalog_version": 3,
            "allow_draft": false
          }
        }
      }
    }
  }
}
```

| Field | Update behavior |
| --- | --- |
| `name`, `node_type`, `config`, `requires_confirmation` | Replace-only. |
| `execution` | Clearable. **Send current value.** |
| `input_schema`, `output_schema`, `output_mapping` | Clearable; unchanged when omitted. |

A node cannot be renamed: `node_key` identifies it. To change a key, create a
new node, move every edge and trigger to it, and delete the old node.

### Delete

```json
{
  "model": "node",
  "change": { "op": "delete", "node_key": "fetch_balance" }
}
```

Delete or move every edge and trigger that references the node first, or in
earlier changes of the same request. The patch is rejected while references
are dangling.

## Edges

### Create

```json
{
  "model": "edge",
  "change": {
    "op": "create",
    "edge": {
      "from_node_key": "fetch_balance",
      "to_node_key": "complete",
      "trigger_type": "success",
      "condition": null,
      "input_mapping": [],
      "priority": 0
    }
  }
}
```

| Field | Type | Required | Default |
| --- | --- | --- | --- |
| `from_node_key` | node key | yes | — |
| `to_node_key` | node key | yes | — |
| `trigger_type` | `success`, `failure`, `condition` | yes | — |
| `branch_name` | string | no | `null` |
| `condition` | [condition](../data-flow/#edge-conditions) or `null` | for `condition` edges | `null` |
| `input_mapping` | mapping rules | no | `[]` |
| `priority` | integer | no | `0` |

### Update

```json
{
  "model": "edge",
  "change": {
    "op": "update",
    "edge_id": "EDGE_UUID_FROM_WORKFLOW_RESPONSE",
    "patch": {
      "priority": 10,
      "condition": { "type": "ast", "value": "account.available > 0" },
      "input_mapping": []
    }
  }
}
```

| Field | Update behavior |
| --- | --- |
| `from_node_key`, `to_node_key`, `trigger_type`, `priority` | Replace-only. |
| `condition`, `input_mapping` | Clearable. **Send current value.** |
| `branch_name` | Cannot be updated. Delete and recreate the edge. |

### Delete

```json
{
  "model": "edge",
  "change": { "op": "delete", "edge_id": "EDGE_UUID_FROM_WORKFLOW_RESPONSE" }
}
```

## Triggers

### Create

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

| Field | Type | Required | Default |
| --- | --- | --- | --- |
| `input_kind` | input kind | yes | — |
| `entry_node_key` | node key | yes | — |
| `action_code` | string or `null` | for enabled signal kinds | `null` |
| `input_schema` | object | no | `{}` |
| `enabled` | boolean | no | `true` |

See [Edges and triggers](../edges-and-triggers/#triggers) for input kinds and
their rules.

### Update

```json
{
  "model": "trigger",
  "change": {
    "op": "update",
    "trigger_id": "TRIGGER_UUID_FROM_WORKFLOW_RESPONSE",
    "patch": {
      "action_code": "open_order",
      "enabled": false
    }
  }
}
```

| Field | Update behavior |
| --- | --- |
| `input_kind`, `entry_node_key`, `input_schema`, `enabled` | Replace-only. |
| `action_code` | Clearable. **Send current value.** |

### Delete

```json
{
  "model": "trigger",
  "change": { "op": "delete", "trigger_id": "TRIGGER_UUID_FROM_WORKFLOW_RESPONSE" }
}
```

Deleting a trigger never affects past runs; see
[How trigger changes affect buttons and runs](../edges-and-triggers/#how-trigger-changes-affect-buttons-and-runs).

## Combining changes

One request can mix models. This request inserts a validation node between an
existing trigger entry and its first node:

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "validate_input",
          "name": "Validate input",
          "node_type": "program",
          "input_schema": {
            "type": "object",
            "properties": {
              "quantity": { "type": "number", "required": true }
            }
          },
          "execution": {
            "type": "program",
            "operation": { "source": "return $.arguments" }
          }
        }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": {
          "from_node_key": "validate_input",
          "to_node_key": "open_order",
          "trigger_type": "success"
        }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "update",
        "trigger_id": "TRIGGER_UUID_FROM_WORKFLOW_RESPONSE",
        "patch": {
          "entry_node_key": "validate_input",
          "action_code": "open_order"
        }
      }
    }
  ]
}
```

The trigger update repeats `action_code` so that it is not cleared.
