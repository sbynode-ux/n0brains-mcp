# n0brains MCP Server

**Ask n0brains first.** Crypto market intelligence with a public record for AI agents — served
as a hosted [Model Context Protocol](https://modelcontextprotocol.io) server.

- **Endpoint:** `https://api.n0brains.com/mcp/` (Streamable HTTP)
- **Auth:** OAuth sign-in, or a key in `X-API-Key` or `Authorization: Bearer` ([free key](https://n0brains.com/signup/))
- **Registry:** [`com.n0brains/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=n0brains) (official MCP Registry)
- **Receipts:** every verdict this server hands out is logged and publicly scored at [n0brains.com/proof](https://n0brains.com/proof)

> This repo is the connection guide and a plugin that only holds the address. The server itself is hosted:
> nothing runs on your machine.

## What your agent gets

### `check_trade` — the flagship
Submit a trade idea (asset, side, and optionally entry / stop / target /
leverage / horizon, and `market`: spot or futures). Get back what speaks for it, what speaks against it and
what could not be checked, built from data a chart can't show:

- **Positioning crowding** — funding z-score: are you joining the crowded side?
- **Scheduled event risk** — high-impact macro events inside your horizon vs your stop distance
- **Liquidation math** — is your liquidation price within one ordinary day's volatility?
- **Costs of that market** — fees, slippage and, on futures, funding over your horizon; spot has no liquidation and no funding
- **Stop sanity** — wrong-side stops, stops inside the noise band
- **Conflicts with the record** — signal types that pass our 30-day test and point the other way
- **Falsifiers** — what would change the picture, so your agent can monitor

Every check is logged and compared with real prices at its horizon. The `grade`
and `score` fields remain for older clients; they do not measure how good a
trade is, so do not act on them or show them.

### `log_trade` / `close_trade` / `get_journal` — the trade journal (Pro)
Your agent says "in at 64,635" and the journal does the rest. `log_trade`
snapshots full entry conditions automatically (flags and regime, the same
read as `check_trade`), and `close_trade` resolves the outcome from real
candles: return %, R multiple vs your initial stop, MAE/MFE (worst drawdown /
best unrealized gain while open), and whether your stop or target level
actually traded — wick-accurate. `get_journal` returns open positions with
live unrealized PnL, closed history, and your own statistics. They are also
split by the older entry `grade`; that is a record of your trades, not a sign
of which entries are good.

Historical backfill: pass `opened_at` / `closed_at` (epoch seconds) to import
past trades. Backfilled entries carry the read of **your own `check_trade`
nearest the fill**, the one you actually got at the time, never redone on
today's tape; with no matched check that field stays empty. A 5-minute watchdog flags open trades whose
stop or target level trades. The journal is private to your account.

`amend_trade` edits an open trade — trail your stop, adjust the target, fix
size or thesis. Moving a stop changes only what the watchdog monitors:
realized **R is always measured against your initial stop**, so trailing to
breakeven can never inflate it. `void_trade` soft-deletes a mis-logged entry
(wrong asset, duplicate) — removed from your stats, retained and recoverable,
never silently gone.

### `get_price` / `get_prices` — canonical price (free)
THE live exchange mid every other tool's spot should agree with. If any
payload's embedded price disagrees materially with `get_price`, that payload
is stale — discount it. Built so your agent never has to trust a stale anchor.

### Everything else (53 tools total)
Typed signals with per-type win rates (failures included), own DEX liquidation
maps, support/resistance levels, market regime, macro bias, economic calendar,
options analytics with positioning coverage grades, cross-asset flows, market
analogs, mindshare, trade plans, and more —
[full docs](https://n0brains.com/docs).

## Tiers

| | Free (any key) | Pro ($39.99/mo) |
|---|---|---|
| Tools | 21 (incl. `check_trade`) | all 53 |
| `check_trade` | 3/day | unlimited |
| Signals | 15-min delayed | real-time |
| Trade journal | — | included |
| Rate limit | 60/min | 600/min |

Free tools: `check_trade`, `get_long_short`, `get_levels`, `get_price`,
`get_prices`, `get_market_opens`, `get_market_regime`, `get_trend_reading`,
`get_macro`, `get_economic_calendar`, `list_signals`, `get_signal`,
`get_signals_since`, `get_proof`, `get_performance`, `get_asset_class_proof`,
`get_check_history`, `get_playbook`, `get_checkable_assets`, `get_usage`,
`health`.

## Connect

Two ways in: **sign in** (your app opens our page and you approve it) or **a key** in the `X-API-Key` header
([free key](https://n0brains.com/signup/)). `initialize` and `tools/list` need neither.

### Apps with a connector page
Add a custom MCP connector with this address and sign in when it asks:
```
https://api.n0brains.com/mcp/
```
Where the button is in ChatGPT, Claude, Gemini, Grok, Perplexity, Mistral, Copilot Studio, n8n, Zapier and others:
[n0brains.com/agents](https://n0brains.com/agents/).

### Config file
```json
{
  "mcpServers": {
    "n0brains": {
      "type": "http",
      "url": "https://api.n0brains.com/mcp/",
      "headers": { "X-API-Key": "intel_sk_YOUR_KEY" }
    }
  }
}
```
Works in Claude Code, Cursor, Kiro, Junie, Continue, Goose and most others. These write it differently:

| Client | Difference |
|---|---|
| Google Antigravity | `~/.gemini/config/mcp_config.json`, `serverUrl` in place of `url` |
| Gemini CLI | `httpUrl` in place of `url` |
| GitHub Copilot in VS Code | `servers` in place of `mcpServers` |
| Cline | `"type": "streamableHttp"` |
| Zed | `context_servers` in place of `mcpServers` |
| OpenAI Codex | `config.toml`: `[mcp_servers.n0brains]` with `url = "https://api.n0brains.com/mcp/"`, then `codex mcp login n0brains` |
| Grok Build | `grok mcp add --transport http n0brains https://api.n0brains.com/mcp/` |

### Install this repository as a plugin
It holds the address, a short skill that tells your agent which tool answers which question, and no code.

| Client | Command |
|---|---|
| Claude Code | `/plugin marketplace add sbynode-ux/n0brains-mcp`, then `/plugin install n0brains@n0brains` |
| Gemini CLI | `gemini extensions install https://github.com/sbynode-ux/n0brains-mcp` |

Manifests for Antigravity, Kiro and other Agent Plugins readers (`plugin.json`) and for Cursor (`.cursor-plugin/`) are in the
repository too.

### Older clients
Clients without Streamable HTTP can bridge via [`mcp-remote`](https://github.com/geelen/mcp-remote):
`npx mcp-remote https://api.n0brains.com/mcp/ --header "X-API-Key: intel_sk_YOUR_KEY"`

### Quick smoke test
```bash
curl -s -X POST https://api.n0brains.com/mcp/ \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "X-API-Key: intel_sk_YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"check_trade",
                 "arguments":{"asset":"BTC","side":"long","leverage":10}}}'
```

## Honesty notes

Conditions assessments are analytical, not financial advice. We publish our
full track record — wins, losses, and demoted signal types — at
[n0brains.com/proof](https://n0brains.com/proof). The trade check's letter and
score have not passed our own test, so we do not present them as quality. Past performance does not guarantee
future results.

## Privacy and support

- **Privacy Policy:** [n0brains.com/privacy](https://n0brains.com/privacy/)
- **Support:** [info@n0brains.com](mailto:info@n0brains.com)

---
**Links:** [Website](https://n0brains.com) · [Docs](https://n0brains.com/docs) ·
[Proof](https://n0brains.com/proof) · [Pricing](https://n0brains.com/pricing) ·
[X](https://x.com/n0brainsai) · [Telegram](https://t.me/n0brainssignals)
