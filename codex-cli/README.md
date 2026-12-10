# Codex CLI + GetAPI

Add to `~/.codex/config.toml`:

```toml
model_provider = "getapi"
model = "gpt-6.2-sol"

[model_providers.getapi]
name = "GetAPI"
base_url = "https://api.getapi.trade/v1" # or https://direct.getapi.trade/v1
env_key = "GETAPI_API_KEY"
wire_api = "responses"
```

Full guide: https://getapi.trade/docs/codex-cli
