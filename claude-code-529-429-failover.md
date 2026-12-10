# 4. HTTP 529 Overloaded vs 429 Failover Playbook

Terminal coding sessions frequently stall during US/EU peak hours with retry loops that blur two distinct upstream HTTP failures: **`HTTP 529`** and **`HTTP 429`**.

## Quick Diagnostic Table

| HTTP Status & CLI Symptom | Underlying Cause | Effective Fix |
| :--- | :--- | :--- |
| **`HTTP 529` (`overloaded_error`)** | Upstream Anthropic inference cluster is out of global compute capacity for that model tier. Your account quota is fine, so aggressive local retries only worsen backoff delays. | Pass `--fallback-model` or fail over `ANTHROPIC_BASE_URL` to a standby `/anthropic`-compatible fixed-route gateway. |
| **`HTTP 429` (`rate_limit_error`)** | Your account/tier hit a rolling **5-hour consumer session cap** (Pro/Max) or per-minute **ITPM / OTPM / RPM** ceiling (API Tier 1–2). | Reduce parallel subagent fan-out, verify `cache_read_input_tokens > 0`, or switch to a non-expiring pay-per-token standby key during sprint deadlines. |

## Zero-Downtime Shell Alias (`claude-backup`)

Instead of paying `$200/month` year-round for a consumer Max tier just to survive 5 heavy refactor days per month, many senior engineers keep `$20` Pro as their daily driver and define a 2-line standby shell alias in `~/.zshrc` / `~/.bashrc` pointing to a native `/anthropic` endpoint:

```bash
# Daily driver: standard `claude` (uses your Pro subscription)
# Burst / 529 failover alias: preserves full local Claude Code session history!
alias claude-backup='ANTHROPIC_BASE_URL="https://proxystacks.com/anthropic" ANTHROPIC_AUTH_TOKEN="$RELAY_API_KEY" claude --continue'
```

Because **Claude Code** stores conversation state locally on disk (`~/.claude/`), running `claude-backup` immediately resumes your exact in-progress refactor over the `/anthropic` wire protocol with native `cache_control` blocks intact.
