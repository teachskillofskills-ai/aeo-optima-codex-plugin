# AEO Optima — Codex Plugin

Track and grow your brand's visibility in AI answers (ChatGPT, Claude, Gemini,
Perplexity, DeepSeek, Google AI Overview) directly from OpenAI Codex — the CLI,
the IDE extension, and ChatGPT desktop.

This plugin packages:
- the **AEO Optima MCP server** connection (`https://aeo-optima-mcp.onrender.com/mcp`,
  OAuth 2.1 — Codex opens your browser for the AEO Optima consent screen; no
  token to paste), and
- an **`aeo-optima` skill** that teaches Codex the platform's common workflows
  (visibility checks, snapshot capture, criteria maps, citation gaps, reports,
  full conversational onboarding).

You need an AEO Optima account: https://aeo.techshu.ai

## Install

### From the marketplace (recommended)

```bash
codex plugin marketplace add teachskillofskills-ai/aeo-optima-codex-plugin
codex plugin install aeo-optima
```

(or use `/plugins` inside Codex)

### Manual MCP connection (no plugin)

```toml
# ~/.codex/config.toml
[mcp_servers.aeo-optima]
url = "https://aeo-optima-mcp.onrender.com/mcp"
auth = "oauth"
```

Then: `codex mcp login aeo-optima`

Headless / CI fallback (static token minted at Settings → MCP & API in AEO Optima):

```toml
[mcp_servers.aeo-optima]
url = "https://aeo-optima-mcp.onrender.com/mcp"
bearer_token_env_var = "AEO_OPTIMA_TOKEN"
```

## Try it

- "How visible is my brand in AI answers?"
- "What criteria do AI engines use to pick the best in my category?"
- "Which sources cite my competitors but not me?"
- "Set up AEO tracking for acme.com"

## Permissions & cost honesty

Every tool call runs under your AEO Optima account's plan, role, and project
permissions. Read tools are free to call; capture/analysis/report tools consume
your plan's quotas (and LLM budget) exactly as the web app does — the skill
instructs Codex to confirm before spending.

## Support

- Docs: https://aeo.techshu.ai/docs
- MCP reference: https://aeo.techshu.ai/docs/reference/mcp-api
