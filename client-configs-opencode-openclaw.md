# 3. Claude Code, OpenCode & OpenClaw Configs

## 3.1 OpenCode (`opencode.jsonc`) — Fixing `4096` Output Truncation & `small_model` Burn

When connecting **OpenCode** (`opencode` CLI) to any `@ai-sdk/openai-compatible` endpoint, leaving `limit.output` unspecified causes the client to fall back to a conservative `4096` token cap — cutting large multi-file patches mid-diff.

In addition, omitting `small_model` routes background session-title generation and file-watcher summaries through your primary flagship model.

Place the following `./opencode.jsonc` in your project root (or `~/.config/opencode/opencode.jsonc` on macOS/Linux, `%USERPROFILE%\.config\opencode\opencode.jsonc` on Windows):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "relay": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Sticky Cache Gateway (ProxyStacks Relay)",
      "options": {
        "baseURL": "https://proxystacks.com/v1",
        "apiKey": "{env:RELAY_API_KEY}"
      },
      "models": {
        "claude-sonnet-5-5": {
          "name": "Claude Sonnet 5.5",
          "limit": { "context": 1000000, "output": 64000 }
        },
        "claude-opus-5-5": {
          "name": "Claude Opus 5.5",
          "limit": { "context": 1000000, "output": 64000 }
        },
        "glm-5.3": {
          "name": "GLM-5.3",
          "limit": { "context": 1000000, "output": 64000 }
        },
        "deepseek-v4.1-flash": {
          "name": "DeepSeek V4.1 Flash",
          "limit": { "context": 1000000, "output": 64000 }
        }
      }
    }
  },
  "model": "relay/claude-sonnet-5-5",
  "small_model": "relay/deepseek-v4.1-flash"
}
```

## 3.2 OpenClaw (`~/.openclaw/openclaw.json`) — Cutting 24/7 Heartbeat Token Spend by 90%

An **OpenClaw** daemon waking every 15 minutes (`2,880` ticks/month) with a `30,000`-token workspace + `SOUL.md` + `MEMORY.md` prefix processes **`86.4M` background input tokens/month** before you type a single interactive prompt.

Separate `default` (interactive sticky-cache Sonnet) from `heartbeat` (sub-`$0.18/1M` flash model, `$0.0895/1M` during UTC+8 off-peak) and `subagent`:

```jsonc
{
  "models": {
    "providers": {
      "proxystacks": {
        "baseUrl": "https://proxystacks.com/v1",
        "apiKey": "${RELAY_API_KEY}",
        "api": "openai-completions",
        "models": [
          { "id": "claude-sonnet-5-5", "name": "Claude Sonnet 5.5", "contextWindow": 1000000, "maxTokens": 64000 },
          { "id": "glm-5.3", "name": "GLM-5.3", "contextWindow": 1000000, "maxTokens": 64000 },
          { "id": "deepseek-v4.1-flash", "name": "DeepSeek V4.1 Flash", "contextWindow": 1000000, "maxTokens": 64000 }
        ]
      }
    },
    "default": "proxystacks/claude-sonnet-5-5",
    "heartbeat": "proxystacks/deepseek-v4.1-flash",
    "subagent": "proxystacks/glm-5.3"
  }
}
```

## 3.3 Querying Live Per-1M Rates & Cache Multipliers via MCP

For teams using MCP-compatible clients (Claude Code, Cursor, Cline, OpenCode), the open-source [`@proxystacks/mcp-server`](https://github.com/proxystacksLab/mcp-server) (`com.proxystacks/relay-mcp`) exposes live model rate cards, off-peak schedules, and workspace balance checks over `stdio`.
