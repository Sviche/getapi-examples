# GetAPI Examples & Client Configs

Ready-to-use configurations and starter snippets for **[GetAPI](https://getapi.trade)** — a unified, pay-as-you-go LLM API gateway supporting both **OpenAI-compatible** (`/v1`) and **Anthropic-compatible** (`/v1/messages`) endpoints with zero prompt content logging and no KYC.

## Endpoints

| Use case | OpenAI-compatible Base URL | Anthropic-compatible Base URL |
|---|---|---|
| Global (Cloudflare) | `https://api.getapi.trade/v1` | `https://api.getapi.trade` |
| Direct (low-latency / no-CF / RU without VPN) | `https://direct.getapi.trade/v1` | `https://direct.getapi.trade` |

## Included Configurations

- [Claude Code](./claude-code/README.md) — Anthropic `/v1/messages` setup
- [Codex CLI](./codex-cli/README.md) — OpenAI Responses API setup
- [Cursor IDE](./cursor/README.md) — Custom OpenAI Base URL & model setup
- [Cline](./cline/README.md) — VS Code extension (Anthropic & OpenAI-compatible)
- [Roo Code](./roo-code/README.md) — VS Code extension
- [OpenCode](./opencode/opencode.json) — Terminal coding agent
- [Continue.dev](./continue/config.yaml) — IDE autocomplete & chat
- [SillyTavern](./sillytavern/README.md) — Roleplay & long-context setup (Claude, DeepSeek Uncensored/Abliterated, GLM Abliterated, Grok)
- [n8n](./n8n/README.md) — AI Agent & OpenAI Chat Model workflow nodes
- [LiteLLM Proxy](./litellm/config.yaml) — Self-hosted proxy config
- [Python & TypeScript SDKs](./sdk/README.md) — Official OpenAI & Anthropic SDK examples

## Documentation, Calculator & Pricing

- Live pricing & models: https://getapi.trade/pricing?lang=en
- Interactive LLM & prompt-caching cost calculator: https://getapi.trade/calculator?lang=en
- GetAPI vs OpenRouter comparison: https://getapi.trade/alternatives/openrouter?lang=en
- Setup guides: https://getapi.trade/docs?lang=en
- Live status: https://getapi.trade/service-status
