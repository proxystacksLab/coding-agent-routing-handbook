# 1. Prompt Cache Locality & Agent Token Math

> **Independent Engineering Handbook (December 2026)** for terminal and IDE coding agents (**Claude Code**, **OpenCode**, **OpenClaw**, **Codex CLI**, **Cursor**, and **Cline**).

Single-turn chatbot benchmarks compare LLM providers by **uncached input and output $/1M tokens**. Agentic coding sessions behave completely differently.

In a typical 30-turn repository refactor inside **Claude Code** or **OpenCode**, every turn transmits your static prefix (`CLAUDE.md` / `AGENTS.md`, system prompt, MCP tool JSON schemas, and recently read files) before appending new file diffs:

* **Static Cacheable Prefix**: `82% – 92%` of total input tokens (`25,000 – 65,000` tokens/turn)
* **Volatile Turn Delta**: `8% – 18%` of total input tokens

## Why Dynamic Multi-Provider Auto-Routing Breaks KV Caches

Prompt caches in Anthropic (`/anthropic/v1/messages`) and OpenAI-compatible (`/v1/chat/completions`) clusters reside in **deployment-local KV memory** keyed by upstream organization and prefix hash:

1. **Pinned / Fixed-Route Gateways & Direct Vendor APIs**: Turns `2..N` hit the exact same upstream cluster, paying **`90%` less** on cached input reads (`$0.05 – $0.20 / 1M` instead of `$1.00 – $2.00 / 1M`) and shaving `1.5 – 4.0 seconds` off Time-to-First-Token (TTFT).
2. **Dynamic Load-Balanced Aggregators**: Whenever a meta-router hops from Upstream Host A to Upstream Host B mid-session to chase spot latency or capacity, Host B has zero warm KV state. Your agent pays **100% uncached input (or a `1.25x` cache-write surcharge)** — inflating effective input spend by **`4x to 10x`**.

## Auditing Your Real Cache Hit Ratio

Across any OpenAI- or Anthropic-compatible endpoint, compute your real multi-turn cache ratio over 20+ consecutive coding turns:

```text
effective_cache_hit_ratio = cached_input_tokens / total_input_tokens
```

* On `/v1/chat/completions`, inspect `usage.prompt_tokens_details.cached_tokens`.
* On `/anthropic/v1/messages`, inspect `usage.cache_read_input_tokens`.

If `effective_cache_hit_ratio < 0.80` during single-repo coding, check two culprits:
1. **Volatile bytes at token index `0`** (such as injecting `new Date().toISOString()` at the top of `SOUL.md` or system prompts).
2. **Upstream load-balancer hopping** across unpinned aggregator backends.
