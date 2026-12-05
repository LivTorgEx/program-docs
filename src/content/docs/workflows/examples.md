---
title: Examples
description: Complete strategy.workflow.patch requests for common workflows — manual orders, balance branching, account listeners, per-account fan-out, schedules, and stop handlers.
sidebar:
  order: 10
---

# Examples

Each example is a complete `strategy.workflow.patch` request for an empty
draft. Before using one:

- Replace `WORKFLOW_UUID`, `SURFACE_UUID`, and catalog versions with values
  from your workflow and the catalog.
- Replace `provider` with the real lowercase provider code, and use symbol keys
  exactly as the platform returns them, for example
  `provider#btc-usdt-swap#swap`.
- Replace `trading_account` with an API-key requirement of your strategy
  version, and every `action_code` with a `signal_settings[].code` where
  signal dispatch is used.
- Run `strategy.workflow.validate`, then activate the workflow with a metadata
  patch.

## 1. Manual market order

A start button that places one market order for the chosen market and
direction. The Program rejects `both`, builds the order input, and the order
ID is saved in the run context.

```quantflow
if $.run_input.direction == "both":
    return Err("choose long or short")
order = object.create()
order.symbol_key = $.run_input.symbol
order.side = "buy" if $.run_input.direction == "long" else "sell"
order.order_type = "market"
order.order_by = "quantity"
order.quantity = $.arguments.quantity
order.position_side = "both"
return order
```

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "prepare_order",
          "name": "Prepare order",
          "node_type": "program",
          "input_schema": {
            "type": "object",
            "properties": {
              "quantity": { "type": "decimal", "required": true, "description": "Order size in base units" }
            }
          },
          "execution": {
            "type": "program",
            "operation": {
              "source": "if $.run_input.direction == \"both\":\n    return Err(\"choose long or short\")\norder = object.create()\norder.symbol_key = $.run_input.symbol\norder.side = \"buy\" if $.run_input.direction == \"long\" else \"sell\"\norder.order_type = \"market\"\norder.order_by = \"quantity\"\norder.quantity = $.arguments.quantity\norder.position_side = \"both\"\nreturn order"
            }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "place_order",
          "name": "Place order",
          "node_type": "operation",
          "execution": {
            "type": "trading",
            "consumer": {
              "inst_type": "swap",
              "account_scope": "trading",
              "feature_code": "trading.order_place.v1",
              "feature_version": 1,
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" }
            },
            "create_position": true
          },
          "output_mapping": [
            { "source": "order_id", "target": "run_context.order_id" }
          ]
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "done", "name": "Done", "node_type": "complete" }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "rejected", "name": "Rejected", "node_type": "complete" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "prepare_order", "to_node_key": "place_order", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "prepare_order", "to_node_key": "rejected", "trigger_type": "failure" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "place_order", "to_node_key": "done", "trigger_type": "success" }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "manual_signal",
          "action_code": "open_order",
          "entry_node_key": "prepare_order",
          "input_schema": {
            "type": "object",
            "properties": {
              "quantity": { "type": "decimal", "required": true, "description": "Order size in base units" }
            }
          },
          "enabled": true
        }
      }
    }
  ]
}
```

Start it:

```json
{
  "strategy_leader_id": 7,
  "workflow_id": "WORKFLOW_UUID",
  "action_code": "open_order",
  "direction": "long",
  "symbol": "provider#btc-usdt-swap#swap",
  "payload": { "quantity": "0.01" }
}
```

A `both` start fails in `prepare_order`; the failure edge ends the run
through `rejected`, and the step error keeps the message. If the order call
fails, the cursor fails and the run waits for a retry or dismissal.

## 2. Branch on the account balance

Reads the balance, sums it in a Program, and branches with conditional
success edges. The entry Program sends the balance feature an empty request,
so the start payload (`min_equity`) is not passed to the provider; the summary
Program reads it from `$.run_input.payload`. The edge with priority 0 is tried first; the unconditional
edge with priority 10 is the fallback.

```quantflow
summary = object.create()
summary.equity = 0
for item in $.arguments:
    summary.equity = summary.equity + item.equity
summary.enough = summary.equity >= $.run_input.payload.min_equity
return summary
```

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "balance_request",
          "name": "Balance request",
          "node_type": "program",
          "execution": {
            "type": "program",
            "operation": { "source": "return object.create()" }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "read_balance",
          "name": "Read balance",
          "node_type": "operation",
          "execution": {
            "type": "trading",
            "consumer": {
              "account_scope": "trading",
              "feature_code": "trading.account_balance.v1",
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" }
            }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "summarize",
          "name": "Summarize balance",
          "node_type": "program",
          "execution": {
            "type": "program",
            "operation": {
              "source": "summary = object.create()\nsummary.equity = 0\nfor item in $.arguments:\n    summary.equity = summary.equity + item.equity\nsummary.enough = summary.equity >= $.run_input.payload.min_equity\nreturn summary"
            }
          },
          "output_mapping": [
            { "source": "equity", "target": "run_context.equity" }
          ]
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "ready", "name": "Ready to trade", "node_type": "complete" }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "low_balance", "name": "Balance too low", "node_type": "complete" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "balance_request", "to_node_key": "read_balance", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "read_balance", "to_node_key": "summarize", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": {
          "from_node_key": "summarize",
          "to_node_key": "ready",
          "trigger_type": "success",
          "condition": { "type": "ast", "value": "enough == true" },
          "priority": 0
        }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": {
          "from_node_key": "summarize",
          "to_node_key": "low_balance",
          "trigger_type": "success",
          "priority": 10
        }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "manual_signal",
          "action_code": "check_balance",
          "entry_node_key": "balance_request",
          "input_schema": {
            "type": "object",
            "properties": { "min_equity": { "type": "number", "required": true } }
          }
        }
      }
    }
  ]
}
```

In a real workflow, replace the two `complete` nodes with the trading path and
a notification path.

## 3. Watch order updates

A start button subscribes the run to order updates on the trading account.
Each event starts a new cursor that runs `handle_order_event` with the mapped
fields, while the listener keeps listening until the run is stopped.

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "watch_orders",
          "name": "Watch orders",
          "node_type": "listener",
          "execution": {
            "type": "listener",
            "operation": {
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" },
              "event_code": "order.updated"
            }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "handle_order_event",
          "name": "Handle order event",
          "node_type": "program",
          "execution": {
            "type": "program",
            "operation": { "source": "return $.arguments" }
          },
          "output_mapping": [
            { "source": "order_id", "target": "run_context.last_order_id" }
          ]
        }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": {
          "from_node_key": "watch_orders",
          "to_node_key": "handle_order_event",
          "trigger_type": "success",
          "input_mapping": [
            { "source": "account_event.order_id", "target": "order_id" },
            { "source": "account_event.symbol_key", "target": "symbol_key" },
            { "source": "account_event.data", "target": "order" }
          ]
        }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "manual_signal",
          "action_code": "watch_orders",
          "entry_node_key": "watch_orders"
        }
      }
    }
  ]
}
```

Add `"symbol_key"` to the listener operation to receive events for one
market only.

## 4. Place an order on every bound account

`credential_fanout` creates one branch per API key bound to the requirement.
Each branch places the order with its own key, and the join waits for all of
them. The edge leaving the fanout needs a `branch_name` because a join exists.

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "each_account",
          "name": "Each account",
          "node_type": "credential_fanout",
          "execution": { "type": "credential_fanout", "requirement_code": "trading_account" }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "place_order",
          "name": "Place order",
          "node_type": "operation",
          "execution": {
            "type": "trading",
            "consumer": {
              "inst_type": "swap",
              "account_scope": "trading",
              "feature_code": "trading.order_place.v1",
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" }
            }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "all_placed",
          "name": "All placed",
          "node_type": "join",
          "execution": {
            "type": "join",
            "operation": { "fork_node_key": "each_account", "wait_for_all": true }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "done", "name": "Done", "node_type": "complete" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": {
          "from_node_key": "each_account",
          "to_node_key": "place_order",
          "trigger_type": "success",
          "branch_name": "orders"
        }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "place_order", "to_node_key": "all_placed", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "all_placed", "to_node_key": "done", "trigger_type": "success" }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "signal_worker",
          "action_code": "open_all_accounts",
          "entry_node_key": "each_account"
        }
      }
    }
  ]
}
```

Each branch receives the fanout's arguments, so the signal payload must
already be a complete `trading.order_place.v1` input (or add a Program node
before `place_order` that builds it, as in example 1). The join output is
`{ "branch_results": { "orders": [ ... ] } }`.

## 5. Check the balance every minute

A cron scheduler fires every minute at second 0. Each fire starts a new
cursor that reads the balance (the `balance_request` Program replaces the
scheduler's `scheduled_at`/`fired_at` output with an empty request); the scheduler keeps waiting until the run is
stopped.

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "balance_request",
          "name": "Balance request",
          "node_type": "program",
          "execution": {
            "type": "program",
            "operation": { "source": "return object.create()" }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "every_minute",
          "name": "Every minute",
          "node_type": "scheduler",
          "execution": {
            "type": "scheduler",
            "schedule": { "type": "cron", "expression": "0 * * * * *", "timezone": "UTC" }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "read_balance",
          "name": "Read balance",
          "node_type": "operation",
          "execution": {
            "type": "trading",
            "consumer": {
              "account_scope": "trading",
              "feature_code": "trading.account_balance.v1",
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" }
            }
          },
          "output_mapping": [
            { "source": "0.equity", "target": "run_context.last_equity" }
          ]
        }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "every_minute", "to_node_key": "balance_request", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "balance_request", "to_node_key": "read_balance", "trigger_type": "success" }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "manual_signal",
          "action_code": "monitor_balance",
          "entry_node_key": "every_minute"
        }
      }
    }
  ]
}
```

For a one-time delay use `{ "type": "after", "seconds": 30 }`, and for a fixed
time use `{ "type": "at", "at": "2026-12-31T23:59:00Z" }`.

## 6. Run buttons and a graceful stop

Add to an existing long-running workflow (for example example 3 or 5):

- a **Close position** run button that closes a position while the run keeps
  going;
- a stop handler that closes the position before the run ends.

```json
{
  "workflow_id": "WORKFLOW_UUID",
  "changes": [
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "close_position",
          "name": "Close position",
          "node_type": "operation",
          "input_schema": {
            "type": "object",
            "properties": {
              "position_id": { "type": "string", "required": true },
              "symbol_key": { "type": "string", "required": true },
              "side": { "type": "string", "required": true },
              "quantity": { "type": "decimal", "required": true }
            }
          },
          "execution": {
            "type": "trading",
            "consumer": {
              "inst_type": "swap",
              "account_scope": "trading",
              "feature_code": "trading.position_close.v1",
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" }
            }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "closed", "name": "Closed", "node_type": "complete" }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "load_position_on_stop",
          "name": "Load position on stop",
          "node_type": "program",
          "execution": {
            "type": "program",
            "operation": { "source": "return $.run_context.position" }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": {
          "node_key": "close_on_stop",
          "name": "Close on stop",
          "node_type": "operation",
          "execution": {
            "type": "trading",
            "consumer": {
              "inst_type": "swap",
              "account_scope": "trading",
              "feature_code": "trading.position_close.v1",
              "credential": { "type": "api_key_requirement", "requirement_code": "trading_account" }
            }
          }
        }
      }
    },
    {
      "model": "node",
      "change": {
        "op": "create",
        "node": { "node_key": "end_run", "name": "End run", "node_type": "stop" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "close_position", "to_node_key": "closed", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "load_position_on_stop", "to_node_key": "close_on_stop", "trigger_type": "success" }
      }
    },
    {
      "model": "edge",
      "change": {
        "op": "create",
        "edge": { "from_node_key": "close_on_stop", "to_node_key": "end_run", "trigger_type": "success" }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "manual_signal_running",
          "action_code": "close_position",
          "entry_node_key": "close_position",
          "input_schema": {
            "type": "object",
            "properties": {
              "position_id": { "type": "string", "required": true },
              "symbol_key": { "type": "string", "required": true },
              "side": { "type": "string", "required": true },
              "quantity": { "type": "decimal", "required": true }
            }
          }
        }
      }
    },
    {
      "model": "trigger",
      "change": {
        "op": "create",
        "trigger": {
          "input_kind": "stop_trigger",
          "entry_node_key": "load_position_on_stop"
        }
      }
    }
  ]
}
```

The stop handler expects an earlier node to have saved the open position
under `run_context.position` with an `output_mapping`. When a user presses
**Stop**, the run enters `stopping`, closes the position, and the `stop` node
ends the run. Pressing **Stop now** cancels everything immediately instead.

Enter the run button with `strategy.lead.workflow_runs.trigger`:

```json
{
  "strategy_leader_id": 7,
  "workflow_run_id": "RUN_UUID",
  "trigger_id": "CLOSE_POSITION_TRIGGER_UUID",
  "payload": {
    "position_id": "POSITION_ID",
    "symbol_key": "provider#btc-usdt-swap#swap",
    "side": "sell",
    "quantity": "0.01"
  }
}
```

If the run started before this patch, the button works only after the run
reaches a safe revision boundary; see
[Running and waiting runs](../edges-and-triggers/#running-and-waiting-runs).
