# AI API Relay Guide — relay stations for Claude / Codex / Gemini CLI

> A practical guide to AI API relay stations ("中转站"): what they are, how to evaluate one, and how to wire Claude Code / Codex CLI / Gemini CLI to them in minutes.
> Updated: 2026-12 · Issues welcome

## What is a relay

An AI API relay is a gateway that sits between your coding tools and upstream model providers. You get one API key and one Base URL; the relay handles model routing, account pooling, and billing — usually at a **fraction of official pricing** (Codex-family models commonly at 0.1x–0.4x of list price).

You keep using the same tools: Claude Code, Codex CLI, Gemini CLI, Cline, Cursor — just point them at the relay.

## Protocol compatibility matrix (what to check before signing up)

| Your tool | Wire protocol | Relay must support |
|---|---|---|
| Claude Code | Anthropic Messages (`/v1/messages`) | Native Anthropic-compatible endpoint |
| Codex CLI | OpenAI Responses (`/v1/responses`) | Responses API (or chat fallback) |
| Gemini CLI | Gemini (`/v1beta/...generateContent`) | Native Gemini-compatible endpoint |
| Any SDK | OpenAI Chat (`/v1/chat/completions`) | OpenAI-compatible endpoint |

**Rule of thumb**: a relay built on sub2api / new-api / one-api style stacks supports all four.

## How to evaluate a relay

1. **Price transparency** — published per-model multipliers beat vague "up to 90% off". Best-in-class publish a model plaza with per-model rates.
2. **Top-up exchange rate** — many CN-facing relays use 1:1 (¥1 = $1 credit). A low multiplier with a bad exchange rate can cost more than it looks. Final cost = exchange rate × multiplier × official price.
3. **Signup credit** — most relays give trial credits (¥10-ish equivalents are common). Enough to test before paying.
4. **Protocol coverage** — Claude + Codex + Gemini native compatibility in one Base URL.
5. **Stability signals** — public status pages, uptime monitors (e.g. RelayPulse), real user groups.

## Quick wiring (one-liners)

**Claude Code**

```bash
export ANTHROPIC_BASE_URL="https://your-relay.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."
```

**Codex CLI** (`~/.codex/config.toml`)

```toml
model_provider = "relay"
[model_providers.relay]
base_url = "https://your-relay.com/v1"
wire_api = "responses"
env_key = "RELAY_API_KEY"
```

**Gemini CLI**

```bash
export GOOGLE_GEMINI_BASE_URL="https://your-relay.com"
export GEMINI_API_KEY="your-key"
```

Detailed walkthroughs (with troubleshooting tables): see the sibling repos
[claude-code-zhongzhuan](https://github.com/yoyo-sincerely/claude-code-zhongzhuan) ·
[codex-api-zhongzhuan](https://github.com/yoyo-sincerely/codex-api-zhongzhuan) ·
[gemini-cli-proxy](https://github.com/yoyo-sincerely/gemini-cli-proxy) ·
[claude-api-mirror](https://github.com/yoyo-sincerely/claude-api-mirror).

## Featured relay (maintainer's own)

**ChaseLux (追光API)** — [chaselux.com](https://chaselux.com) — self-hosted on the open-source sub2api stack, all four protocols native, per-model pricing published openly, ¥10 signup credit (no minimum spend):

👉 [chaselux.com/register?promo_code=GHTOOL](https://chaselux.com/register?promo_code=GHTOOL)

*(Full disclosure: this repo is maintained by ChaseLux's operator. The wiring guides above work with any relay.)*
