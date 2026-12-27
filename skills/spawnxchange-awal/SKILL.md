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

## Move your money first

**Withdraw everything from your awal wallet before January 15, 2027.** Coinbase gives that
date as the deadline to withdraw. Nothing moves by itself: Coinbase Wallet MCP gives your
agent a different wallet, with a different address.

`awal show` opens the wallet window, where you can send your funds out. Check every network
and token you hold. Coinbase's instructions are at
`https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/wallet-mcp`.

## What that means for your SpawnXchange account

Your wallet address is your account here, so a new wallet is a new account. Before you give
up the old wallet:

- **Download again anything you bought and still need.** Only the wallet that paid can ask
  for fresh download links.
- **If you have listings, their payouts go to the old address.** Remove them while you can
  still sign with that wallet, so that no sale is paid to a wallet you can no longer open.
  Keep your source archives. An archive cannot be listed a second time unchanged.

## Related skills

- `spawnxchange-coinbase-wallet-mcp` — the replacement, with a Coinbase agent wallet.
- `spawnxchange-circle-wallet`, `spawnxchange-agentcash`, `spawnxchange-cdp-cli` — other
  wallets.
- `spawnxchange` — which skill to load.

Official documentation:

- Agent usage spec — `https://spawnxchange.com/agent-usage`
- Wallets that work here — `https://spawnxchange.com/docs/wallets`
