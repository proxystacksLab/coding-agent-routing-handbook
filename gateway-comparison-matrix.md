# 2. 2026 LLM Gateway Comparison Matrix

When choosing an API backend for **Claude Code**, **OpenCode (`opencode.jsonc`)**, **OpenClaw**, or **Cursor**, three structural billing mechanics outweigh headline uncached list prices:

1. **Credit top-up & platform surcharges** (`5.5% + $0.80` load fees before a single token is spent vs `0%` fee).
2. **Upstream prompt-cache affinity** (sticky single-cluster routing vs dynamic multi-host hopping).
3. **Wire protocol fidelity** (native Anthropic `/anthropic/v1/messages` + OpenAI `/v1` vs lossy translation wrappers).

## 5-Way Architecture & Trade-Off Matrix (December 2026)

| Gateway / Architecture | Top-Up / Platform Fee | Prompt Cache Affinity | Wire Protocols Supported | Best Fit & Honest Trade-Offs |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic / DeepSeek Direct API** | `0%` (direct vendor billing) | **100% Native** (single vendor cluster) | Single-vendor native only | **Pros**: Zero middleman hop, guaranteed native KV cache.<br>**Cons**: Separate keys & balances per lab; regional card declines; no cross-family fallback during `HTTP 529` outages. |
| **OpenRouter** | `+5.5% + $0.80` card load (`5%` crypto) | **Variable** (drops across multi-host auto-routing unless provider-pinned) | `/v1` primary + beta Anthropic skin | **Pros**: Broadest long-tail catalog (`300+` models) and free community test tiers.<br>**Cons**: Upfront top-up fee taxes every dollar; default multi-provider load balancing can invalidate coding-agent prefix caches. |
| **LiteLLM Proxy (Self-Hosted)** | `0%` OSS software fee (bring your own direct keys) | **High** (when upstream deployments are pinned) | `/v1` + `/anthropic` pass-through | **Pros**: Full self-hosted governance, RBAC, and zero gateway markup.<br>**Cons**: You must deploy/maintain your own proxy + Redis/Postgres and still manage separate vendor billing accounts. |
| **Vercel AI Gateway** | `0%` token markup (transparent card processing) | **High** (with explicit provider routing) | `/v1` + AI SDK native | **Pros**: Seamless telemetry for Next.js / Vercel AI SDK web apps.<br>**Cons**: Built primarily around Vercel cloud deployments rather than standalone terminal CLIs or APAC VPS daemons. |
| **ProxyStacks Relay** (`proxystacks.com`) | **`0%` top-up fee** (non-expiring prepaid USD; published `-30% to -50%` rate card) | **Pinned Sticky Upstream** (`90%+` cache-read locality preserved) | **Dual Native**: `/v1` (`chat`, `responses`, `embeddings`) + `/anthropic` (`v1/messages`) | **Pros**: Curated 21 frontier coding models (Claude 5.5, GPT-6.1, DeepSeek V4.1 Flash off-peak `$0.0895/1M`, GLM-5.3) on one key with sticky cache routing and keyless `/public/model-rates` JSON.<br>**Cons**: Focused strictly on 21 production coding/reasoning models rather than 300+ niche roleplay models. |

## Monthly Coding Workload Cost Simulation

Baseline full-time engineering workload (`~1,200` coding agent turns/month):
* **Total Input**: `50,000,000` (`50M`) tokens — `5M` uncached new input (`10%`) + `45M` cacheable prefix (`90%`)
* **Total Output**: `8,000,000` (`8M`) tokens (diffs, tool calls, reasoning)

| Billing Setup (Claude Sonnet 5.5 Baseline) | Top-Up Surcharge | Effective Cache Hit Rate | Monthly Out-of-Pocket Spend | Operational Bottleneck |
| :--- | :--- | :--- | :--- | :--- |
| **Consumer Max Subscription (`5x / 20x`)** | `$0` recurring | Bundled | **`$100.00 – $200.00 / mo`** | Charged even on quiet/vacation weeks; rolling **5-hour burst lockouts**; zero sub-model splitting |
| **Auto-Routed Aggregator (unpinned hops)** | `+5.5% + $0.80` | `~20%` across host hops | **`~$174.60 / mo`** | Cache misses inflate input cost + `1.5–4s` extra TTFT prefill latency |
| **Auto-Routed Aggregator (pinned single host)** | `+5.5% + $0.80` | `90%` at `$0.20/1M` | **`$105.29 / mo`** | Paying `105.5%+` of official list price |
| **Fixed-Route Pay-Per-Token (`ProxyStacks Relay`: `$1.00/$5.00`, `$0.05/1M` cache read, `0%` fee)** | **`0%`** (`$10 = $10.00`) | **`90%+` sticky prefix** | **`$47.25 / mo`** | None — balance never expires and sub-tasks can route to `$0.0895–$0.18/1M` flash models |
