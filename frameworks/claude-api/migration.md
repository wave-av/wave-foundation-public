# Claude API Migration Standard

> How every WAVE spoke targets the **current** Claude model generation and survives the breaking
> changes that landed with **Opus 4.8 / 4.7**. This is the *direct-API request-surface* standard —
> the model name and tier come from [`../model-routing`](../model-routing/README.md), not from code.
> For Claude **Code** / MCP-secrets wiring see the sibling [`../claude-config`](../claude-config/) (do
> not duplicate it here).

## Principles

1. **Never hardcode a model string in code.** It comes from routing config
   ([`../model-routing/champions.json`](../model-routing/champions.json)). This doc is the migration
   table that keeps that config — and any harvested call site — pointed at live models.
2. **Route through the gateway first.** Direct Anthropic is **tier 4**. Calling it without going
   through AI Gateway → OpenRouter loses observability + billing aggregation.
3. **Never append a date suffix to an alias.** `claude-opus-5-6` is the canonical string. A
   date-suffixed alias (`claude-opus-4-6-20260205`) is an anti-pattern — it pins a snapshot and rots.
4. **The frozen harvest is frozen.** Anything under `staging/_external/` is a verbatim third-party
   harvest — **do NOT migrate it.** Migrating it destroys the provenance fidelity it exists to record.

## Stale-ID → current model

Use these exact strings. Never add a date suffix to an alias.

| If code/config says… | Migrate to | Tier role |
|----------------------|-----------|-----------|
| `claude-opus-5-5` and older | **`claude-opus-5-6`** | WAVE frontier/reasoning target (most capable is `claude-fable-5-2`). 1M ctx, 128K out. Needs 30-day data retention; keep 5.5 under zero data retention |
| `claude-sonnet-5-5` and older | **`claude-sonnet-5-6`** | balanced. 1M ctx, 128K out. Sonnet 4.5 is retired |
| `claude-haiku-4-5` and older | **`claude-haiku-5-5`** | fast/cheap. 1M ctx, 128K out |
| any date-suffixed alias | strip suffix → the row above | date-suffixed aliases are an anti-pattern |

Change the request before the model string. On a route that bills by a price table, add the new model's
price row first: a model with no row can be billed at $0.

## Breaking changes when targeting Opus 5.6, Sonnet 5.6 or Haiku 5.5

These come on top of the 4.8 / 4.7 changes below (from Anthropic's migration guide, read 2026-12-24).

| Request | Opus 5.6 / Sonnet 5.6 | Haiku 5.5 |
|---------|-----------------------|-----------|
| `thinking={type:"disabled"}` | **400** | accepted at effort `high` or below |
| `thinking={type:"between_tools"}` | **400** (Sonnet 5.5 only) | **400** |
| forced `tool_choice` (`any` / `tool`) | **400**: use `auto` and say in the prompt when to call the tool | accepted, and skips thinking |
| non-default `temperature` / `top_p` / `top_k`, `budget_tokens`, prefill | **400** | **400** |
| `computer_20251124` / `computer_20250124` | **400**: use `computer_toolset_20260801` | **400** (Amazon Bedrock still accepts `computer_20251124`) |
| `effort` left out | runs at `medium` | runs at `medium` |

- Thinking counts toward `max_tokens`. Raise any cap sized for a short answer, or it can end before any text.
- Read content by block `type`, and send `thinking` blocks back unchanged.
- Handle `stop_reason` `refusal`, and on the 5.6 models `schema_enforcement_failed` (discard the reply and
  run none of its tool calls).
- Moving from Haiku 4.5, the same text counts as about 30% more tokens.

## Breaking changes when targeting Opus 4.8 (and 4.7)

Opus 4.8/4.7 removed several request-surface params. Sending a removed param returns **HTTP 400** —
this is a hard break, not a deprecation warning. Migrate before flipping the model string.

| Old (4.6 and earlier) | New on Opus 4.8/4.7 | Failure if not migrated |
|-----------------------|---------------------|-------------------------|
| `temperature` / `top_p` / `top_k` | **removed** — steer via prompt + `effort` instead | **400** on ANY of them |
| `thinking={type:"enabled", budget_tokens:N}` | `thinking={type:"adaptive"}` | **400** — `budget_tokens` fully removed |
| (implicit verbosity) | `output_config.effort` = `low\|medium\|high\|max` (+ `xhigh`) | n/a (default `high`) |
| last-assistant-turn **prefill** | `output_config.format` (structured outputs) or a system instruction | **400** on Opus 4.8/4.7/4.6 + Sonnet 4.6 |
| top-level `output_format` | `output_config.format` | deprecated (still parsed; migrate) |
| non-streaming large response | **stream** when `max_tokens` > ~16000 | SDK HTTP timeout risk |

### Thinking & effort detail

- **Adaptive only on Opus 4.8/4.7.** `thinking={type:"adaptive"}`. The `enabled`+`budget_tokens` form
  is gone (400). `budget_tokens` does not map to anything — drop it, don't translate it.
- **`output_config.effort`** = `low|medium|high|max` (default `high`; `medium` on Opus 5.5 / 5.6, Sonnet 5.6 and Haiku
  5.5). `xhigh` exists on Opus 4.7+,
  Sonnet 5+, Haiku 5.5 and Fable (not Opus/Sonnet 4.6); `max` exists on Opus/Sonnet 4.6 and later.
  Use `effort` where you used to use `budget_tokens` to dial reasoning depth.
- **Reasoning text is hidden by default.** `thinking.display` defaults to `"omitted"` (reasoning text
  empty). Set `thinking.display:"summarized"` to surface progress in UI.
- **Sonnet 4.6** still accepts `temperature` on `anthropic-version: 2023-06-01` with thinking off (Opus
  4.8/4.7 do not;
  on `2026-10-21` every model returns a 400); supports adaptive thinking + `effort` (default `high`);
  `budget_tokens` deprecated there too.
- **Sonnet 5.5** (still served, one version behind) does **not**: a non-default `temperature` /
  `top_p` / `top_k` returns **400**, and so do `budget_tokens` and `thinking={type:"disabled"}`. To
  turn thinking down, try adaptive thinking at `effort:"low"` first; if a route must stay
  thinking-off, send `thinking={type:"between_tools"}`. That value is Sonnet 5.5 only: effort
  `xhigh`/`max`, any other field inside `thinking`, changing effort per message, or sending it to
  any other model returns a 400. Thinking runs adaptive by default, so read the first `text` block
  of `content`, not `content[0]`. `effort` defaults to `high`.

### Stop-reason handling (all tiers)

Branch on `stop_reason` — do not assume `end_turn`:

| `stop_reason` | Action |
|---------------|--------|
| `refusal` | read `stop_details.category`; surface/route, don't retry blindly |
| `model_context_window_exceeded` | trim context / summarize, retry |
| `pause_turn` | server-tool pause — resume the turn |
| `max_tokens` | response truncated — raise cap or stream + continue |

### Streaming large outputs

When `max_tokens` > ~16000, **stream** (non-streaming risks SDK HTTP timeout). Collect with
`.get_final_message()` (Python) / `.finalMessage()` (TS).

## Prompt caching (REQUIRED for any repeated-prefix workload)

Per the live Anthropic prompt-caching doc:

- **Prefix match, byte-exact.** Any byte change *anywhere* in the prefix invalidates everything after
  it. Render order is **tools → system → messages**. Keep stable content first; put volatile content
  (timestamps, uuids, per-request data) **after the last breakpoint**.
- **Breakpoints:** `cache_control:{type:"ephemeral"}` (5m default) or `{type:"ephemeral",ttl:"1h"}`.
  A top-level `cache_control` on the request auto-caches the **last cacheable block**. Max **4**
  breakpoints.
- **Minimum cacheable prefix** (below it: silent no-cache, `cache_creation_input_tokens=0`):

  | Model | Min prefix tokens |
  |-------|-------------------|
  | `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-haiku-5-5` | **512** |
  | `claude-opus-4-8` | **1,024** |
  | `claude-sonnet-4-6` | 1,024 |
  | `claude-haiku-4-5` | 4,096 |

  > ⚠️ **Nuance:** an older cached skill table listed **4,096** for Opus 4.8. The **1,024** value is
  > from the live caching doc and is authoritative — use 1,024 for 4.8.

- **Pricing (`claude-opus-4-8`):** $5 / $25 per MTok (input / output). 5m cache **write** = 1.25× base
  input; 1h write = 2× base input; cache **read** = 0.1× base input.
- **Verify hits:** check `usage.cache_read_input_tokens`. If it's `0` across identical-prefix
  requests, a silent invalidator is at work — `datetime.now()` in the system prompt, unsorted JSON, or
  a varying tool set ahead of the breakpoint.
- **Pre-warm:** a `max_tokens:0` request writes the cache and returns `content:[]`. Put the
  `cache_control` on the last **shared** block (system / tools), **not** on a placeholder user msg.
- **Mid-conversation operator instructions:** append `{role:"system", ...}` to `messages[]` (no beta
  header; Opus 4.8+, Sonnet 5.5+, Haiku 5.5, Fable — not Sonnet 5, which returns a 400) instead of
  editing the top-level `system` — editing top-level `system` busts the entire cached prefix.

## Migration checklist: [BLOCKS] vs [TUNE]

`[BLOCKS]` = will return HTTP 400 / break at runtime when you point at Opus 4.8 — fix before merge.
`[TUNE]` = works, but leaves quality / cost / hit-rate on the table — fix opportunistically.

- [BLOCKS] Any `temperature` / `top_p` / `top_k` on an Opus-4.8/4.7 call → remove; steer via prompt + `effort`.
- [BLOCKS] `thinking={type:"enabled", budget_tokens:N}` on Opus 4.8/4.7 → `thinking={type:"adaptive"}`.
- [BLOCKS] Last-assistant-turn **prefill** on Opus 4.8/4.7/4.6 or Sonnet 4.6 → `output_config.format` or system instruction.
- [BLOCKS] Stale model string (any row in the migration table) → current alias, no date suffix.
- [BLOCKS] `max_tokens` > ~16000 without streaming → stream + `.get_final_message()`/`.finalMessage()`.
- [TUNE] Top-level `output_format` → `output_config.format` (canonical).
- [TUNE] No `stop_reason` branch for `refusal` / `model_context_window_exceeded` / `pause_turn`.
- [TUNE] No prompt caching on a repeated-prefix workload, or `cache_read_input_tokens==0` (silent invalidator).
- [TUNE] Prefix below the model minimum (512 for Opus 5.6, Sonnet 5.6 and Haiku 5.5; 1,024 for Opus 4.8 / Sonnet 4.6; 4,096 for Haiku 4.5 and Opus 4.6) → won't cache.
- [TUNE] Volatile content (timestamps/uuids) ahead of the last breakpoint → move it after.
- [TUNE] `thinking.display` left `"omitted"` where a UI should show progress → `"summarized"`.
- [TUNE] Editing top-level `system` mid-conversation → append `{role:"system"}` to `messages[]` instead (no beta header; Opus 4.8+, Sonnet 5.5+, Haiku 5.5, Fable — not Sonnet 5, which returns a 400).

## Anti-patterns

- ❌ Calling direct Anthropic without going through the gateway first (loses observability + billing).
- ❌ Hardcoding a model name in code instead of reading it from routing config.
- ❌ Appending a date suffix to an alias (`claude-opus-4-8-20260530`).
- ❌ Translating `budget_tokens` into a number on `adaptive` — it has no equivalent; drop it, use `effort`.
- ❌ Keeping `temperature` "just in case" on an Opus 4.8 call — it's a guaranteed 400.
- ❌ Putting `datetime.now()` / unsorted JSON / a varying tool set ahead of a cache breakpoint.
- ❌ **Migrating `staging/_external/`** — the harvest is frozen; rewriting model IDs there destroys fidelity.

## Env vars

| Var | Purpose |
|-----|---------|
| `ANTHROPIC_API_KEY` | tier-4 direct fallback only (gateway is the default path) |
| `VERCEL_AI_GATEWAY_API_KEY` | tier-2 default path for Claude traffic (see `../model-routing`) |

> Model name is **not** an env var — it's resolved by routing config. Caching params, `effort`, and
> `thinking` live in the call config, not the environment.

## Related

- [`../model-routing/README.md`](../model-routing/README.md) — the multi-tier Token Leveragizer; **resolves which model + which tier**. This doc only covers the request surface once a Claude model is chosen.
- [`../model-routing/local_offload/`](../model-routing/local_offload/) — runnable chassis; its Anthropic shim on `:8088` targets the hosted Anthropic API as its frontier endpoint.
- [`../claude-config/`](../claude-config/) — Claude **Code** / MCP-secrets wiring via Doppler (different facet; may land separately).
- [`../observability/README.md`](../observability/README.md) — never forward an API key into Sentry/Linear `extra`.
