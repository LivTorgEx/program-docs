---
title: External operations
description: API-provider, trading, market-data, listener, and bot-report integrations in strategy workflows.
sidebar:
  order: 5
---

# External operations

These nodes connect a workflow to the outside world: catalog API operations,
trading consumers, public market data, private account events, and reports
from bots that the workflow started.

Provider behavior is defined by API catalog data. Workflow definitions refer
to catalog operations, consumer features, and credential requirements by code;
they never contain request formats, credential UUIDs, or secrets.

## Credentials

Every credential reference has the same shape:

```json
{
  "type": "api_key_requirement",
  "requirement_code": "trading_account"
}
```

`requirement_code` names an API-key requirement of the strategy version. It is
resolved at runtime against the API keys bound to the strategy worker. Use
[`set_credential` and `credential_fanout`](../nodes/#credential-nodes) to pin a
specific bound key to a cursor.

## API-provider operation

An `operation` node with an `api_provider` execution calls a catalog
operation:

```json
{
  "type": "api_provider",
  "operation": {
    "provider_code": "provider",
    "capability_code": "account.balance",
    "capability_version": 1,
    "credential": {
      "type": "api_key_requirement",
      "requirement_code": "trading_account"
    },
    "catalog": {
      "surface_id": "SURFACE_UUID",
      "catalog_version": 3,
      "allow_draft": false
    }
  }
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `provider_code` | yes | Catalog provider code. |
| `capability_code` + `capability_version` | one of the two bindings | Capability binding; the version must be greater than 0. |
| `operation_code` | one of the two bindings | A specific catalog operation, used instead of a capability binding. |
| `credential` | for private operations | Omit it for public operations such as market lookups. |
| `catalog.surface_id` | yes | UUID of the provider surface. |
| `catalog.catalog_version` | yes | Positive catalog version to pin. |
| `catalog.allow_draft` | no | Defaults to `false`. Set `true` only when the deployment policy allows a draft catalog revision. |

For a read-only lookup of a specific catalog operation, supply
`operation_code` instead of the capability binding. The catalog selection is
still required and is validated against the provider surface:

```json
{
  "type": "api_provider",
  "operation": {
    "provider_code": "provider",
    "operation_code": "getTicker",
    "catalog": {
      "surface_id": "SURFACE_UUID",
      "catalog_version": 1,
      "allow_draft": true
    }
  }
}
```

Use this for provider metadata and market-data lookups. Keep formulas such as
USD-to-contract sizing in a separate `calculation` node so they remain
editable workflow data.

API-provider nodes receive their arguments unchanged and return the provider
response unchanged as their output. Shape the arguments with the incoming
edge's `input_mapping`, and store selected response values with the node's
`output_mapping`. See [Data flow and mappings](../data-flow/).

## Trading operation

Use a `trading` execution on an `operation` node when the workflow places,
cancels, or closes a trade. Its consumer is fixed to the trading namespace, so
`consumer_code` is omitted:

```json
{
  "type": "trading",
  "consumer": {
    "inst_type": "swap",
    "account_scope": "trading",
    "feature_code": "trading.order_place.v1",
    "feature_version": 1,
    "credential": {
      "type": "api_key_requirement",
      "requirement_code": "trading_account"
    }
  },
  "create_position": true
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `consumer.feature_code` | yes | Registered trading feature, for example `trading.order_place.v1`. |
| `consumer.credential` | yes | API-key requirement to trade with. |
| `consumer.feature_version` | no | Feature version. |
| `consumer.inst_type`, `consumer.account_scope` | no | Explicit instrument type and account scope. Never infer them from `symbol_key`. |
| `consumer.provider_code` | no | When omitted, the provider of the bound credential is used. Set it only to enforce one provider's consumer mapping. |
| `create_position` | no | Defaults to `false`. Set it when the order should create and track a planned position. |

The node's arguments are the consumer input as-is; use the incoming edge's
`input_mapping` to build them. `resource://strategy-trading-consumers` lists
the registered features (order place, trigger orders, OCO, cancel, amend,
position close, balances, open orders and positions, histories, and update
streams) with their inputs and outputs.

A `trade_intent` node is the typed alternative for a trade intent:

```json
{
  "type": "trade_intent",
  "provider_code": "provider",
  "credential": {
    "type": "api_key_requirement",
    "requirement_code": "trading_account"
  },
  "create_position": false
}
```

## Public market data

`market_data` nodes query the public market-data API. They need no provider
credentials. The node input is the request object for the selected operation,
and the response becomes the node output:

```json
{ "type": "market_data", "operation": "screener_query" }
```

### `screener_query`

Accepts an optional `expression`, indicator columns, sort, and
`page`/`page_size`. Omitting the expression, or setting it to `null`, matches
all eligible symbols. It returns one page of current matches with `page`,
`page_size`, `total_matches`, and `matches`. Request another page in a later
node run to paginate.

Each match contains `symbol_key`, an `indicators` array, and `ntp_5s`, which
is `null` when unavailable. Requested indicator columns have `name`,
`parameters`, `output`, `timeframe` in seconds, and `value`; `value` may be
`null`.

Request RSI values and keep rows where RSI is above 50:

```json
{
  "expression": {
    "type": "Operation",
    "operation": ">",
    "left": {
      "type": "Indicator",
      "name": "rsi",
      "parameters": [{ "type": "Number", "value": 14 }],
      "output": "value",
      "timeframe": 60
    },
    "right": { "type": "Number", "value": 50 }
  },
  "indicators": [
    { "name": "rsi", "parameters": [14], "output": "value", "timeframe": 60 }
  ],
  "page": 1,
  "page_size": 10
}
```

With no edge mapping, a following Program node reads the rows at
`$.arguments.matches`. To pass only the matches, map them on the edge:

```json
{
  "input_mapping": [
    { "source": "matches", "target": "matches" }
  ]
}
```

The screener UI's expression editor serializes to this typed request.
Indicator references use `ta.<indicator>(...).<output>`, market-decision
fields use `md.<field>`, and math uses the supported `math.*` functions. For
example, `ta.rsi(200).value @ 5m > 50` selects the RSI output at 300 seconds,
and `md.ntp5s > 50` serializes as a `MarketDecision` expression on `ntp_5s`.
See the [built-in TA indicator reference](../../indicators/built-in-indicators/)
for names and outputs. Workflow Programs do not receive the bot runtime's `ta`
context; the market-data node evaluates the expression.

### `indicators_query`

Returns one symbol's candle history, newest first, with the requested
indicators calculated on every candle by the same calculator as the screener
UI. It does not read or write stored indicator snapshots.

| Field | Meaning |
| --- | --- |
| `symbol_key` | Required. One exact, lowercase symbol key. |
| `timeframe` | Candle size in seconds: `60`, `300`, `900`, `1800`, `3600`, or `14400` (1m to 4h). Defaults to `60`. Every indicator uses this timeframe. |
| `indicators` | Required, at least one: `{ name, parameters?, output? }`. `output` defaults to `value`. |
| `page`, `page_size` | One-based page (default 1) and size 1–100 (default 10), covering up to 5,000 candles. |
| `as_of` | Candle time in milliseconds, aligned to the timeframe. Page 1 returns it; pass it unchanged on later pages (required when `page` > 1) so all pages use the same snapshot. |

The response contains `symbol_key`, `timeframe`, `as_of`, `page`,
`page_size`, `total`, and `data`. Each record in `data` has the candle `time`
in milliseconds and an `indicators` array of `{ name, parameters, values }`;
`values` maps each requested output to a number, or `null` while an indicator
has too little history. Without `as_of`, the newest record can be the candle
that is still open.

#### Candle values

The parameterless `candle` indicator returns the raw candle:

| Output | Value |
| --- | --- |
| `open`, `high`, `low`, `close` | Candle prices. `value` is an alias for `close`. |
| `volume` | Base volume, `qty_buy + qty_sell`. |
| `qty_buy`, `qty_sell` | Base volume bought and sold by takers. |
| `quote_volume` | Quote volume, `asset_buy + asset_sell`. |
| `asset_buy`, `asset_sell` | Quote volume bought and sold by takers. |

Request one selection per output. Candle values and other indicators share
each record, so prices and indicator levels line up by candle. This request
returns the last hour of 5m candles with the MRC lower band:

```json
{
  "symbol_key": "provider#btc-usdt-swap#swap",
  "timeframe": 300,
  "indicators": [
    { "name": "candle", "output": "open" },
    { "name": "candle", "output": "high" },
    { "name": "candle", "output": "low" },
    { "name": "candle", "output": "close" },
    { "name": "candle", "output": "volume" },
    { "name": "mrc", "parameters": [200], "output": "downsmall" }
  ],
  "page_size": 12
}
```

One record of the response:

```json
{
  "time": 1764900000000,
  "indicators": [
    {
      "name": "candle",
      "parameters": [],
      "values": { "open": 100.1, "high": 104.0, "low": 96.2, "close": 103.6, "volume": 1520.4 }
    },
    {
      "name": "mrc",
      "parameters": [200],
      "values": { "downsmall": 97.5 }
    }
  ]
}
```

A Program node after the market-data node can then flag a 5m move over 3% and
tell a wick through the MRC band from a close below it:

```quantflow
latest = $.arguments.data.0
candle = None
mrc = None
for group in latest.indicators:
    if group.name == "candle":
        candle = group.values
    if group.name == "mrc":
        mrc = group.values
if candle == None || mrc == None || mrc.downsmall == None:
    return Err("candle and MRC values are required")
result = object.create()
result.time = latest.time
result.move_pct = (candle.close - candle.open) / candle.open * 100
result.big_move = math.abs(result.move_pct) > 3
result.wick_below_band = candle.low < mrc.downsmall && candle.close >= mrc.downsmall
result.closed_below_band = candle.close < mrc.downsmall
return result
```

Use `$.arguments.data.1` instead of `.0` to evaluate the last closed candle
when the newest one may still be open. For 1h or 4h context, add another
market-data node with `timeframe` `3600` or `14400`.

## Private account listeners

A `listener` node makes the workflow wait for an order or position event on a
user's API key. It does not call the exchange: the bot worker that owns the
API-key connection receives the provider event, filters it, and forwards only
matching events to the strategy worker.

```json
{
  "type": "listener",
  "operation": {
    "credential": {
      "type": "api_key_requirement",
      "requirement_code": "trading_account"
    },
    "event_code": "order.updated",
    "symbol_key": "provider#btc-usdt-swap#swap"
  }
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `credential` | yes | API-key requirement to listen on. |
| `event_code` | yes | `order.updated` or `position.updated`. |
| `symbol_key` | no | Only events for this symbol. |
| `provider_code` | no | When omitted, the provider of the bound credential is used. Set it only to require one provider. |

Listener nodes are run-scoped. Reaching the node puts the cursor in the
listening state; that cursor is the durable subscription. Several listening
cursors express several subscriptions.

Each accepted event is delivered to that exact listener cursor, not through a
trigger, so the workflow still needs a trigger to start (for example a
`manual_signal` trigger before the listener). The listener keeps waiting after
delivery, and each event starts a new execution cursor in the same run, so
several events can run concurrently.

Each event execution receives the event under `account_event` in its cursor
context. The stable fields, defined by
`resource://strategy-account-event-context`, are:

```text
account_event.event_id
account_event.event_code
account_event.api_provider_credential_id
account_event.symbol_key
account_event.order_id
account_event.client_order_id
account_event.occurred_at_ms
account_event.data
```

`data` holds normalized order data for `order.updated` and normalized
position data for `position.updated`. Map what the next node needs on the
listener's outgoing edge:

```json
{
  "input_mapping": [
    { "source": "account_event.order_id", "target": "order_id" },
    { "source": "account_event.data.quantity", "target": "quantity" }
  ]
}
```

## Reports from workflow-started bots

A bot started by a workflow can report back to that run. The report does not
start a new run; it enters through a report trigger and starts an execution at
that trigger's entry node. Delivery requires the bot to have been started by
the workflow, the run to be `running` or `waiting`, and exactly one enabled
matching trigger:

```json
{
  "model": "trigger",
  "change": {
    "op": "create",
    "trigger": {
      "input_kind": "worker_bot_event",
      "action_code": "bot.runtime.report",
      "entry_node_key": "handle_bot_report",
      "enabled": true
    }
  }
}
```

At the entry Program node, `$.arguments` is the complete report: bot and
strategy identity, symbol, status, required equity, current positions, and a
`metrics` object.

| Path | Value |
| --- | --- |
| `$.arguments` | The full report. |
| `$.arguments.program_report` | The value sent by `bot.report(payload)`, when the bot program sends one. |
| `$.arguments.metrics.<module_alias>` | A module's report value. |
| `$.arguments.status`, `$.arguments.required_equity`, `$.arguments.positions` | Built-in fields. |

Do not read the report from `$.run_input.payload`: `run_input` stays the
input that started the run. Later nodes receive the previous node's output as
`$.arguments`, so store report fields in context or pass them explicitly.
`resource://strategy-bot-program-reports` explains how a bot program sends a
report.

## Worker bots

A `worker_bot` execution on an `operation` node manages bots owned by the
current strategy worker:

```json
{
  "type": "worker_bot",
  "operation": { "operation_code": "stop_bot" }
}
```

| `operation_code` | Behavior |
| --- | --- |
| `list_bots` | Returns this worker's bots, their saved workflow reports, and their planning or open position sizes. |
| `stop_bot` | Pass `bot_id` in the node input. Sends the bot a disable command and waits until it is inactive with no planning or open positions. |
