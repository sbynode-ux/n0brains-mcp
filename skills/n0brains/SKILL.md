---
name: n0brains
title: n0brains market data
description: Check a planned crypto trade and read market conditions with a public record. Use when the user asks whether to take a trade, what the market regime is, who is long or short, where support, resistance or liquidation levels are, or which crypto signals have a public record. Places no orders.
metadata:
  version: 1.3.0
  author: sbynode-ux
license: MIT
---

# n0brains market data

Connect the MCP server `https://api.n0brains.com/mcp/` (sign in when asked, or send a key in the `X-API-Key` header). A free key covers 21 of 53 tools: https://n0brains.com/signup/. No key is needed to read the tool list.

## Which tool for which question

| The user asks | Call |
|---|---|
| Should I take this trade? | `check_trade` with asset, side, and entry, stop, target, leverage when given; `market` spot or futures (ask when you do not know) |
| What is going on in the market? | `get_market_regime`, then `get_macro` and `get_economic_calendar` |
| Who is long, who is short? | `get_long_short` |
| Where are support and resistance? | `get_levels` |
| Which signals have a record? | `list_signals`, then `get_proof` for the record, failures included |
| Anything else | `get_playbook` tells you which tool answers which question |

Without MCP, these need no key: `GET https://api.n0brains.com/price/BTC`, `GET https://api.n0brains.com/proof`, `GET https://api.n0brains.com/charts/market-state/BTC`.

## How to report it

- Say when the data was read and what was missing.
- For a trade check, lead with the risks, what supports the idea and what would change the picture. Leave out the `grade` and `score` fields: they do not measure how good a trade is.
- A signal type that passes describes the last 30 days. It is not a promise.
- Never place, size or recommend an order from this data. The decision stays with the user.
- Analytical content, not financial advice.
