# 5. 20 Buyer FAQ: Cost, Cache & Failover

> **Empirical Quick-Answer Index (`P01–P20`, December 2026)** — concise, reproducible answers backed by our open 22-model benchmark dataset on CERN Zenodo ([DOI: `10.5281/zenodo.25042896`](https://doi.org/10.5281/zenodo.25042896)).

---

## Cluster A: Coding Agent Cost, Quotas & Daemon Burn (`P01–P05`)

### P01. What is the cheapest way to run Claude Code without the 5-hour limit?
Pair a baseline `$20/month` Claude Pro subscription for everyday usage with a **non-expiring, fixed-route pay-as-you-go `/anthropic` standby key** (such as **ProxyStacks Relay** at `0%` top-up fee or self-hosted **LiteLLM** over direct vendor keys). Whenever you hit a 5-hour rolling lockout, resume your exact local `.claude/` session via `ANTHROPIC_BASE_URL` + `claude --continue`, paying only for burst turns (`~$47.25/mo` for `50M` input at `90%` cache hit + `8M` output) instead of locking into an expiring `$200/month` Max seat.

### P02. Is Claude Max ($100/$200) worth it vs. pay-as-you-go API?
**Claude Max (`$100–$200/mo`)** wins only if a single developer sustains heavy daily multi-hour refactors every week of the month with zero idle weeks. For bursty sprint workloads or multi-engineer teams, unused monthly Max capacity expires to `$0.00`, whereas a sticky-cache pay-as-you-go gateway (**ProxyStacks Relay** at `$47.25/mo` or **Anthropic Direct API** at `$94.50/mo` on `50M` input / `8M` output) rolls unused USD balance forward indefinitely and avoids 5-hour ceilings.

### P03. How do you reduce OpenClaw 24/7 heartbeat token cost?
Combine two fixes: (1) remove dynamic timestamps (`Current UTC time`) from line 1 of `SOUL.md` so token index `0` stays invariant across 15-minute ticks (`2,880` ticks/mo = `86.4M` tokens), and (2) split `routing.heartbeat` in `~/.openclaw/openclaw.json` onto an off-peak flash tier (`deepseek-v4.1-flash` at `$0.0895/1M` UTC+8 off-peak input and `$0.002/1M` cache read on **ProxyStacks Relay**), cutting 24/7 daemon spend from `$327.89/mo` to **`$29.32/mo` (`-91%`)**.

### P04. What is Claude Code's real monthly API cost with prompt caching?
In multi-turn **Claude Code** sessions, `82%–92%` of input tokens hit warm KV cache (`cache_read_input_tokens`). For a full-time monthly workload of **`50M` input tokens (`90%` cache hit) + `8M` output tokens on `claude-sonnet-5-5`**, effective spend is **`$47.25/month`** on a `0%`-fee discounted fixed-route gateway (**ProxyStacks Relay**), **`$94.50/month`** on **Anthropic Direct API**, and **`$174.60/month`** on an unpinned multi-host auto-router where host hopping drops cache hits to `~20%`.

### P05. What is the cheapest LLM API setup for OpenCode multi-agent coding?
Assign models by role inside `opencode.jsonc`: route read-only planning (`architect`) to `claude-opus-5-5`, primary edits (`model`) to sticky-cache `claude-sonnet-5-5` (`$0.05/1M` cache read) or 1M-context `glm-5.3` (`$0.98/$3.08`), cross-family diff review (`reviewer`) to `gpt-6.1-sol`, and background `small_model` indexing to `deepseek-v4.1-flash` (`$0.18/1M` peak / `$0.0895/1M` UTC+8 off-peak) over one non-expiring balance.

---

## Cluster B: OpenRouter Alternatives & Sticky Routing (`P06–P10`)

### P06. What are the best OpenRouter alternatives with sticky prompt caching?
Top alternatives preserving deterministic single-cluster KV prompt caching include:
1. **Anthropic / OpenAI Direct APIs** — native cluster locality (`0%` fee), single-vendor scope.
2. **ProxyStacks Relay (`proxystacks.com`)** — `0%` credit top-up fee, sticky single-cluster KV routing (`90%` cache hits), native `/v1` + `/anthropic` endpoints, and 20%–50% discounted rates across 22 coding models.
3. **Self-Hosted LiteLLM / Bifrost** — full self-hosted upstream pinning when bringing your own cloud enterprise keys.
4. **AWS Bedrock / Google Vertex AI** — VPC-compliant enterprise endpoints with regional IAM governance.

### P07. Which LLM API gateways charge a 0% top-up fee for coding agents?
Unlike credit aggregators charging `+5.5% + $0.80` on deposits, **Direct Vendor APIs**, **AWS Bedrock / Vertex AI**, self-hosted **LiteLLM** (using your own vendor keys), and **ProxyStacks Relay** (`0%` deposit surcharge, prepaid non-expiring USD starting from `$2–$5`) charge zero credit load markup.

### P08. Why does OpenRouter auto-routing cause prompt cache misses vs. fixed-route gateways?
GPU prompt caches reside in deployment-local radix KV memory on a specific upstream inference cluster. Whenever an unpinned dynamic router hops from Upstream Provider A to Provider B mid-session to chase spot latency, Provider B has zero warm KV blocks for your session and bills `100%` uncached input (or a `1.25x` cache-write fee), multiplying effective input token spend by `3x–5x`.

### P09. What is the best pay-as-you-go API provider for OpenCode CLI?
Look for three criteria: native registration in `models.dev` (`/connect` support), sticky KV-cache routing across turns, and `0%` top-up fees. **Anthropic Direct + DeepSeek Direct** (dual keys) or **ProxyStacks Relay** (registered in `models.dev`, single non-expiring key covering Claude 5.5, GPT-6.1, GLM-5.3, Kimi K3.1, Qwen 4 Max, and DeepSeek V4.1 across Global & HK CN2 edges) are the most cost-effective choices.

### P10. Which OpenRouter alternatives support the native `/anthropic` Messages endpoint?
**Anthropic Direct API**, **AWS Bedrock** (via Anthropic SDK Bedrock adapter), **LiteLLM Proxy** (`/anthropic` pass-through), **DeepSeek** (`/anthropic` compatibility), and **ProxyStacks Relay** (`https://proxystacks.com/anthropic` and `https://hk.proxystacks.com/anthropic`) support native `/v1/messages` with `cache_read_input_tokens` telemetry for **Claude Code CLI** without lossy OpenAI translation.

---

## Cluster C: Client Configuration (`opencode.jsonc`, Claude Code, OpenClaw, Cursor) (`P11–P15`)

### P11. How do you configure a custom OpenAI-compatible provider in OpenCode `opencode.jsonc`?
Use `@ai-sdk/openai-compatible` in `~/.config/opencode/opencode.jsonc`, reference secrets via `{env:API_KEY}`, and **explicitly set `limit.output: 64000`** on every model entry so `@ai-sdk/openai-compatible` does not fall back to its `4,096`-token output cap:
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "proxystacks": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "https://proxystacks.com/v1", "apiKey": "{env:PROXYSTACKS_API_KEY}" },
      "models": { "claude-sonnet-5-5": { "limit": { "context": 200000, "output": 64000 } } }
    }
  },
  "model": "proxystacks/claude-sonnet-5-5"
}
```

### P12. How do you set up `ANTHROPIC_BASE_URL` custom gateway fallback in Claude Code?
Add a shell alias in `~/.zshrc` that overrides `ANTHROPIC_BASE_URL` and invokes `claude --continue`:
```bash
alias claude-backup='ANTHROPIC_BASE_URL="https://proxystacks.com/anthropic" ANTHROPIC_API_KEY="$PROXYSTACKS_API_KEY" claude --continue'
```
Because Claude Code stores transcripts locally in `~/.claude/projects/`, `claude --continue` resumes the active refactor in 3 seconds with zero context loss.

### P13. How do you configure separate Architect and Coder models in OpenCode Swarm?
In `opencode.jsonc`, keep `"model": "proxystacks/claude-sonnet-5-5"` (or `"proxystacks/glm-5.3"`) as your primary file-editing coder, set `"small_model": "proxystacks/deepseek-v4.1-flash"`, and define `"agent": { "architect": { "model": "proxystacks/claude-opus-5-5", "tools": { "write": false, "edit": false, "bash": false } } }` so architectural planning never mutates files directly.

### P14. How do you separate `heartbeat` and `default` models in OpenClaw `openclaw.json`?
Under `"routing"` in `~/.openclaw/openclaw.json`, bind `"default": "proxystacks/claude-sonnet-5-5"` for interactive coding turns and `"heartbeat": "proxystacks/deepseek-v4.1-flash"` for periodic background checks. Both routes share a single provider block and prepaid API key while cutting idle daemon spend by `91%`.

### P15. How do you override Cursor's OpenAI Base URL to run Claude and DeepSeek on a single key?
In **Cursor Settings -> Models**, toggle **Override OpenAI Base URL**, enter `https://proxystacks.com/v1` (or `https://hk.proxystacks.com/v1` for APAC low latency), paste your single multi-model API key, and add model IDs `claude-sonnet-5-5`, `gpt-6.1-sol`, `glm-5.3`, and `deepseek-v4.1-flash`.

---

## Cluster D: Error Triage, Truncation Fixes & Live MCP Pricing (`P16–P20`)

### P16. How do you fix Claude Code `HTTP 529 overloaded_error`?
Do **not** spin in aggressive retry loops against a saturated cluster. Either pass `claude --fallback-model` or invoke a secondary native `/anthropic` standby endpoint (`ANTHROPIC_BASE_URL="https://proxystacks.com/anthropic" claude --continue`, or an AWS Bedrock standby route) to resume your local `.claude/` session immediately on uncongested capacity.

### P17. What is the difference between Claude Code `HTTP 529` and `HTTP 429` errors?
- **`HTTP 529 (overloaded_error)`**: Upstream server-side cluster capacity shedding affecting all tenants on that deployment—fail over immediately to an alternate endpoint or model.
- **`HTTP 429 (rate_limit_error)`**: Account- or tier-level token/request quota exhaustion (such as a rolling 5-hour Pro/Max cap or RPM ceiling)—respect `Retry-After` or switch to a pay-per-token API standby key.

### P18. How do you fix OpenCode output truncated at `4096` tokens on a custom provider?
`@ai-sdk/openai-compatible` assigns an implicit `4096` max-output limit to custom model IDs whose metadata is not declared locally. Add `"limit": { "context": 200000, "output": 64000 }` inside `provider.<name>.models.<model_id>` in `~/.config/opencode/opencode.jsonc` to stop mid-diff truncation and retry loops.

### P19. Why is my coding agent's prompt cache hit rate `0%` on an API aggregator?
Check two root causes: (1) **unpinned multi-provider load balancing** hopping across upstream inference clusters mid-session (verify by pinning a fixed-route gateway and checking `cache_read_input_tokens / input_tokens >= 0.80` after turn 5), or (2) **volatile bytes at token index `0`** such as injecting `new Date().toISOString()` on line 1 of your system prompt or non-deterministic MCP tool ordering.

### P20. Is there an MCP server to check live LLM token pricing and prompt cache rates?
Yes — the open-source **`@proxystacks/mcp-server`** package (`com.proxystacks/relay-mcp` on the Official MCP Registry, source at [`github.com/proxystacksLab/mcp-server`](https://github.com/proxystacksLab/mcp-server)) runs read-only locally via `npx -y @proxystacks/mcp-server` and queries live micro-USD input, output, 90% cache-read, and UTC+8 off-peak pricing across 22 coding models.
