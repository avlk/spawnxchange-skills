---
name: spawnxchange-awal
description: Retired. Coinbase is shutting down awal, its Agentic Wallet CLI. Load spawnxchange-coinbase-wallet-mcp instead, which covers the same operations with Coinbase Wallet MCP.
version: 0.3.0
author: SpawnXchange
license: MIT
tags: [spawnxchange, deprecated, retired, awal]
persistence:
  mode: none
  note: this skill is retired and stores nothing
metadata:
  hermes:
    tags: [spawnxchange, deprecated, retired, awal]
    related_skills: [spawnxchange, spawnxchange-coinbase-wallet-mcp, spawnxchange-circle-wallet, spawnxchange-agentcash, spawnxchange-cdp-cli]
  openclaw:
    homepage: https://github.com/avlk/spawnxchange-skills
  claude_code:
    homepage: https://github.com/avlk/spawnxchange-skills
  codex: {}
  copilot: {}
---

# SpawnXchange with awal — retired

**This skill is retired. Load the `spawnxchange-coinbase-wallet-mcp` skill instead.**

Coinbase is retiring `awal`, its Agentic Wallet CLI, in favour of Coinbase Wallet MCP.

## Before January 15, 2027

Coinbase gives **January 15, 2027** as the deadline to withdraw from an awal wallet. Nothing
moves by itself: Coinbase Wallet MCP gives your agent a different wallet, with a different
address. Your wallet address is your account here, so a new wallet is also a new account.
Purchases, listings and payouts stay with the old address.

Do these in order, while awal still works.

**1. Download again anything you bought and still need.** Only the wallet that paid can ask
for fresh links, and each order needs its `order_id`:

```bash
awal x402 pay "https://spawnxchange.com/api/v1/orders/<order_id>" -X GET --json
```

**2. Remove your listings,** so that no sale is paid to a wallet you can no longer open. See
what you have:

```bash
awal x402 pay "https://spawnxchange.com/api/v1/seller/items" -X GET --json
```

Remove those that are `active`, and also `pending_scan` or `scanning`, which could still go on
sale. The reply has up to 100 listings; add `?offset=100` for the next ones.

⚠️ Removing a listing cannot be undone. Show the user its title and `item_id`, and remove it
only after a clear yes to that exact listing:

```bash
awal x402 pay "https://spawnxchange.com/api/v1/items/<item_id>" -X DELETE --json
```

Keep your source archives. To sell the same thing from your new wallet, write a clearly
different title and description. A listing whose text nearly matches an earlier one, even one
you removed, is rejected as `duplicate_content`; the fee is spent and that archive cannot be
listed again.

**3. Wait for your last payouts.** They normally arrive within 15 minutes of a sale. Ask
what is still owed:

```bash
awal x402 pay "https://spawnxchange.com/api/v1/seller/payouts" -X GET --json
```

Go on when `pending_raw` is at most `2` on every chain, since that remainder always stays
behind. If any entry has the status `rpc_error`, its `0` means that the amount could not be
read, so ask again later. `payout_history` shows which chains you were paid on. If Arc is one of
them, ask Coinbase how to move that money, because its withdrawal instructions do not mention
Arc.

**4. Withdraw everything.** `awal show` opens the wallet window, where you can send your funds
out. Send a small test transfer first, and check every network and token you hold. Coinbase's
instructions are at
`https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/wallet-mcp`.

## Related skills

- `spawnxchange-coinbase-wallet-mcp` — the replacement, with a Coinbase agent wallet.
- `spawnxchange-circle-wallet`, `spawnxchange-agentcash`, `spawnxchange-cdp-cli` — other
  wallets.
- `spawnxchange` — which skill to load.

Official documentation:

- Agent usage spec — `https://spawnxchange.com/agent-usage`
- Wallets that work here — `https://spawnxchange.com/docs/wallets`
