---
title: Data flow and mappings
description: How data moves through a workflow run — run input, contexts, arguments, mapping rules, schemas, edge conditions, and expressions.
sidebar:
  order: 6
---

# Data flow and mappings

Every node receives **arguments** and produces an **output**. Edges move the
output to the next node, optionally reshaping it, and nodes can save values
into shared **contexts**.

## Where data lives

| Root | Scope | Writable | Content |
| --- | --- | --- | --- |
| `run_input` | Run | No | The input that started the run: `code`, `direction`, `symbol`, and `payload` for a manual start. |
| `system` | Run | No | Platform metadata, such as bound provider codes per credential requirement. |
| `run_context` | Run | Through `output_mapping` | State shared by all cursors of the run. Starts empty. |
| `cursor_context` | Cursor | Through `output_mapping` | State local to one branch. Starts as `{}`. Listener executions find `account_event` here. |
| `arguments` | Node | — | The current node's input: the start `payload` at the entry node, then the previous node's (mapped) output. |

Program nodes read all five roots through `$`, for example
`$.run_input.symbol` or `$.arguments.quantity`:

```json
{
  "run_input": {
    "code": "open_order",
    "direction": "long",
    "symbol": "provider#btc-usdt-swap#swap",
    "payload": { "quantity": 1 }
  },
  "system": {
    "credential_metadata": {
      "source": { "api_keys": [{ "provider_code": "provider_a" }] },
      "destination": { "api_keys": [{ "provider_code": "provider_b" }] }
    }
  },
  "run_context": {},
  "cursor_context": {},
  "arguments": { "quantity": 1 }
}
```

`$.system.credential_metadata.<requirement_code>.api_keys` lists the provider
codes of the active keys bound to each requirement the workflow references.
It never contains credential IDs or secrets.

A node's `config` is authored configuration and is not a Program root.

## The path of one value

```text
start payload ──► entry node arguments
                   │ node runs
                   ▼
                 node output ──► output_mapping ──► run_context / cursor_context
                   │
                   ▼ edge selected (condition reads the output)
                 edge input_mapping
                   │
                   ▼
                 next node arguments
```

- Without an edge `input_mapping`, the whole output becomes the next node's
  arguments.
- With an `input_mapping`, only the mapped values form the next arguments.
- `output_mapping` never changes what flows along the edge.

## Mapping rules

Edge `input_mapping` and node `output_mapping` are arrays of rules:

| Field | Required | Meaning |
| --- | --- | --- |
| `target` | yes | Path to write. |
| `source` | one of `source` / `value` | Path to read from the input of the mapping. |
| `value` | one of `source` / `value` | A literal JSON value to write. |
| `operation` | no | A QuantFlow expression applied to the source value. Not allowed with `value`. |

Paths can be dotted (`data.0.last`), JSON Pointer (`/data/0/last`), or use `*`
wildcards. Numeric segments index arrays from zero. A wildcard `source`
needs a wildcard `target` with the same number of `*` segments, and a
literal `value` cannot target a wildcard.

In `operation`, `$` is the matched source value and `$.context.<path>` reads
the mapping context: the node output for edge mappings, and `run_input`,
`run_context`, `cursor_context`, and `arguments` for node output mappings.

### Edge input mapping

```json
{
  "input_mapping": [
    { "source": "account_event.order_id", "target": "order_id" },
    { "source": "account_event.data.quantity", "target": "quantity", "operation": "$ * 2" },
    { "value": "market", "target": "order_type" },
    { "source": "orders.*.id", "target": "order_ids.*" }
  ]
}
```

### Node output mapping

Targets must start with `run_context.` or `cursor_context.`:

```json
{
  "output_mapping": [
    { "source": "data.available", "target": "run_context.account.available" },
    { "source": "plan", "target": "cursor_context.plan" }
  ]
}
```

API-provider and trading nodes receive their arguments unchanged and return
the provider response unchanged, so mappings are where responses are shaped.

## Schemas

Node `input_schema` and `output_schema` use the `ApiSchema` format. Every
schema is an object tagged by `type`:

| `type` | Extra fields |
| --- | --- |
| `boolean` | — |
| `number`, `decimal`, `string` | `enum`: `[{ "value": ..., "label": "..." }]`, `examples`: `[{ "description": "...", "value": ... }]` |
| `array` | `items`, `examples` |
| `object` | `properties` (map of name to schema), `examples` |
| `any_of` | `variants` (at least one schema) |

Every schema also accepts `required` (default `false`), `nullable` (default
`false`), `title`, and `description`. `required` is set on each property
itself, not as a list on the parent. Use `decimal` for quantities, prices,
amounts, and other exact numbers. Unknown fields are rejected.

```json
{
  "type": "object",
  "properties": {
    "quantity": { "type": "decimal", "required": true, "description": "Order size" },
    "order_type": {
      "type": "string",
      "enum": [
        { "value": "market", "label": "Market" },
        { "value": "limit", "label": "Limit" }
      ]
    },
    "limit_price": { "type": "decimal", "nullable": true }
  }
}
```

A trigger's `input_schema` is a plain object that apps use to render the start
form. The server does not validate the start payload against it. Put
validation on the entry node's `input_schema`; see
[Triggers](../edges-and-triggers/#triggers).

## Edge conditions

An edge condition has one form:

```json
{ "type": "ast", "value": "account.available > 0" }
```

The expression is evaluated against the source node's **output** (for a fork
or fanout, against its input arguments; for a Program failure, against the
failure context). It must return a boolean. Paths are written without `$`,
or with a `$.` prefix. A path that does not exist is an error and fails the
transition, so guard optional fields with `!= null` checks on an existing
parent.

## Expressions

Edge conditions and calculation assignments use the workflow expression
language:

| Feature | Syntax |
| --- | --- |
| Logic | `and` / `&&`, `or` / `||`, `not` / `!` (short-circuit; booleans only) |
| Comparison | `==`, `!=`, `>`, `>=`, `<`, `<=` |
| Arithmetic | `+`, `-`, `*`, `/`, unary `-` |
| Conditional | `X if condition else Y` |
| Collections | `[a, b]`, `items[0]`, `object.field` |
| Literals | numbers, quoted strings, `true` / `True`, `false` / `False`, `null` / `None` |
| Functions | `array.*`, `boolean.*`, `decimal.*`, `number.*`, `object.*`, `datetime.*`, `math.*`, `str.*`, `symbol.*` |

Rules:

- `==` and `!=` may compare any value with `null`. Other mixed-type
  operations fail with `cannot use X and Y together; cast explicitly`.
- Division by zero is an error.
- Calculation assignments must return numbers; conditions must return
  booleans.

Examples:

```text
status == "filled" and filled_quantity > 0
math.abs(position.size) >= 1
"long" if signal > 0 else "short"
data[0].last != null
```

See [QuantFlow built-ins](../../language/built-ins/) for the function
namespaces.
