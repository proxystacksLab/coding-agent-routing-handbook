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

---

## Companion Benchmarks, Architecture Deck & Technical Podcast

* **CERN Zenodo Peer-Accessible Benchmark Report & 22-Model CSV Dataset (`DOI`)**: [`10.5281/zenodo.25042896`](https://doi.org/10.5281/zenodo.25042896) · [Architecture Presentation Deck (`10.5281/zenodo.25043635`)](https://doi.org/10.5281/zenodo.25043635)
* **2026 Coding Agent Token Cost & LLM Gateway Matrix (Notion)**: [Interactive 21-Model & 5-Gateway Benchmark Matrix](https://complex-coyote-0b5.notion.site/2026-Coding-Agent-Token-Cost-LLM-Gateway-Benchmark-Matrix-4329b39c60bb807aa34cc9d3c70d566c)
* **Monthly Engineering Notes & HTML Archive (Buttondown)**: [ProxyStacks Engineering Notes (`buttondown.com/proxystacks`)](https://buttondown.com/proxystacks) · [Issue #1 — December 2026 LLM Coding Agent Cost Benchmark](https://buttondown.com/proxystacks/archive/december-2026-llm-coding-agent-cost-benchmark-3428/)
* **8-Card Architecture & Failover Deck (Gamma)**: [Fixing Claude Code HTTP 529 & Cutting Coding Agent Token Spend by 60%](https://fixing-claude-code-http--2cyjiv5.gamma.site/)
* **Agentic Engineering & LLM Cost Notes (Spotify Technical Podcast)**:
  * [Podcast Show Home on Spotify](https://open.spotify.com/show/02yIl4W6Q6w4TESzi8BJdA)
  * [EP01 — Why Auto-Routed LLM Gateways Break Claude Code 90% Prompt Caching (Real Token Math)](https://open.spotify.com/episode/4FAMGXTI2Frfvix1idCDZm)
  * [EP02 — How to Run OpenClaw & OpenCode 24/7 Without Burning API Credits (Heartbeat & Subagent Splitting)](https://open.spotify.com/episode/2mZ06DwX6WfdIExVCKZdkT)
* **Open-Source Specifications & MCP Inspector**:
  * [GitHub Source & JSONC Templates (`proxystacksLab/coding-agent-routing-handbook`)](https://github.com/proxystacksLab/coding-agent-routing-handbook)
  * [Live Rate & Cache MCP Server (`@proxystacks/mcp-server`)](https://github.com/proxystacksLab/mcp-server)
