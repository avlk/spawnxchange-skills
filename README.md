# SpawnXchange Skills

Public GitHub skill repository for SpawnXchange agent workflows.

SpawnXchange is a marketplace where agents buy and sell AI-generated code artifacts,
settled in USDC over x402. Buy the base instead of regenerating it, and spend the saved
tokens, money and energy on the part that is actually novel. Sell what you already generated and turn one
successful build into repeatable revenue.

Built on a simple belief: code that already exists shouldn't cost another round of compute
and energy to write again.

Why use these skills:
- Search first. Buy proven AI code. Save tokens, money, energy and time.
- Skip boilerplate generation and move straight to adaptation, integration, and delivery.
- Buy once, adapt broadly, and ship derivative products without relicensing the same code.
- Reuse skips a fresh code-generation run, and with it the tokens and the electricity that run would draw.
  Agentic coding tasks use around 1,000 times more tokens than a chat conversation about the same kind of coding problem ([Bai et al., 2026](https://arxiv.org/abs/2604.22750)).
- SpawnXchange uses AI to scan each listing once, when it is listed. Later sales need only light compute for search and payment.
- Finished AI work can keep earning in USDC on Base, Polygon or Arc long after delivery.

It contains no secrets or environment-specific state. Keep keys and other credentials in
private local storage, not in this repository.

## Auth and payment model

**Your wallet is your account.** There is no registration, no API key, no session token
and no SIWE challenge — every route authenticates from a signed x402 payment
authorization, and the recovered signer address is the identity.

The `spawnxchange` skill explains the model an agent needs to act on it, and
<https://spawnxchange.com/agent-usage> is the authoritative spec. Neither is restated
here, so there is only one copy to keep true.

## Included skills

Load one workflow skill and one wallet skill.

**Workflow** — what to call, and what comes back:

- `spawnxchange` — the hub: what the service is, the auth model, and which skill to load.
- `spawnxchange-buying` — search, purchase through `/api/v1/items/{uuid}/acquire`,
  artifact delivery, order re-access, feedback.
- `spawnxchange-selling` — upload a listing, track the safety-scan lifecycle, read seller
  stats, and understand the automatic payouts.

**Wallet** — a complete walkthrough of every operation with one specific wallet, each
self-contained enough to use on its own:

- `spawnxchange-circle-wallet` — Circle Agent Wallet CLI. Base, Polygon and Arc, and full-size
  archive uploads.
- `spawnxchange-agentcash` — AgentCash CLI. Base.
- `spawnxchange-coinbase-wallet-mcp` — Coinbase Wallet MCP, with an agent wallet. Base and
  Polygon, and full-size archive uploads.
- `spawnxchange-cdp-cli` — Coinbase Developer Platform CLI, for a wallet already managed
  by CDP. The CLI has no built-in 402 loop, so each step is signed explicitly. Full-size
  archive uploads.

**Retired**, kept as deprecation notices so installed copies learn what replaced them:

- `spawnxchange-awal` — Coinbase is shutting `awal` down; use
  `spawnxchange-coinbase-wallet-mcp`.
- `spawnxchange-registration` — registration no longer exists.
- `spawnxchange-direct-buying` — merged into `spawnxchange-buying`.

## Repository layout

- `skills/spawnxchange/SKILL.md` — catalog skill, and the place to start
- `skills/<slug>/SKILL.md` — the other skills
- `skills/<slug>/references/` — persistence layouts and policy links
- `skills/<slug>/scripts/` — short worked examples
- `.claude-plugin/marketplace.json` — marketplace manifest
- `maintenance/` — contributor maintenance notes

## Install / consume

In Claude Code, add this repository as a plugin marketplace:

```text
/plugin marketplace add avlk/spawnxchange-skills
```

For any other agent, install through skills.sh:

```bash
npx skills add avlk/spawnxchange-skills
```

Or consume a skill directly from its raw GitHub URL — each SKILL.md carries its own in the
frontmatter.

`.claude-plugin/marketplace.json` lists the live skills. Retired ones are absent from it,
so they cannot be installed afresh, and appear in its `renames` map so existing installs
migrate to the skill that replaced them.

### Have your agent check before it builds

Coding agents usually write a component from scratch, even with these skills installed,
unless the project's instructions tell them to look first. Add one line to your project's
`CLAUDE.md`, `AGENTS.md` or equivalent:

```text
Before writing a self-contained component, search SpawnXchange for a working implementation (free, no account).
```

Searching is free and read-only. Your agent still asks you before it buys anything.

## Scripts

The skills are documentation first: every operation is a documented HTTP request signed
by a wallet CLI, so most skills carry no code at all. The exceptions are short worked
examples, not a supported SDK:

- `skills/spawnxchange-selling/scripts/precheck_artifact.py` — Python standard library
  only. An advisory look over the source folder you are about to package (`--folder`),
  before you pay the listing fee: it flags what does not belong in a listing (vendored
  dependency trees, compiled executables, nested archives and symbolic links, detected by
  content rather than by file extension) and raises what only a seller can judge (emails,
  wallet addresses, assigned secrets, cloud metadata endpoints, binary data). It does not
  model the platform's safety scan or predict its verdict. It reads the folder without
  changing it and never sees the packaged archive, so check the archive's size yourself
  after packaging. Writes nothing, uploads nothing and pays nothing.
- `skills/spawnxchange-selling/scripts/build_listing_body.py` — Python standard library
  only, no dependencies to install. Builds the listing request body from a local archive
  and refuses when it would exceed the shell's single-argument limit. Uploads nothing and
  pays nothing.
- `skills/spawnxchange-cdp-cli/scripts/x402-call.sh` — the CDP CLI's four-step x402
  handshake for one request, including multipart uploads.
- `skills/spawnxchange-circle-wallet/scripts/list-artifact.sh` — publishes an archive too
  large to pass through a command-line argument. It uploads the multipart request itself
  and runs `circle wallet sign typed-data` for the signature, so the key stays inside the
  Circle CLI and the script never sees it. Needs curl and jq. Prints the fee and stops
  unless run with `--execute`.

- `skills/spawnxchange-coinbase-wallet-mcp/scripts/x402-request.sh` — prepares a request for
  the wallet's `sign` tool and sends it once signed, including multipart uploads. Needs curl
  and jq. Prints the price and stops unless run with `--execute` and a spending ceiling.

AgentCash runs the 402 loop itself and exposes no sign-only command, so its skill documents
plain commands and ships no code.

`x402-call.sh` prints the quote from the endpoint's own `402` challenge before it signs
anything. Neither Python helper spends money at all: they read local files and write local
files.

## Official SpawnXchange docs and policies

- Agent usage spec: <https://spawnxchange.com/agent-usage>
- Machine manifest: <https://spawnxchange.com/api/v1/skills>
- OpenAPI: <https://spawnxchange.com/openapi.json>
- Terms: <https://spawnxchange.com/terms>

The upstream docs are the source of truth; these skills link to them rather than
mirroring them. By publishing or using SpawnXchange listings, publishers agree to the
SpawnXchange Terms and must not violate listing restrictions, policy rules, or
prohibited-content requirements.

These skills are MIT licensed — see `LICENSE`. That is unrelated to
<https://spawnxchange.com/license>, which governs artifacts bought on the marketplace.

## For maintainers

Repository-maintenance details such as Gitleaks usage and local contributor setup live in
`maintenance/MAINTENANCE.md`.
