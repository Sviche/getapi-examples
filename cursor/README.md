# Cursor IDE + GetAPI Setup

Connect **Cursor** to **[GetAPI](https://getapi.trade)** via the OpenAI-compatible API endpoint using a single prepaid balance.

## Configuration Steps

1. Open **Cursor Settings** (`Ctrl/Cmd + Shift + J`) → **Models**.
2. Toggle **Override OpenAI Base URL** and set:
   - Global: `https://api.getapi.trade/v1`
   - Direct (low-latency / RU without VPN): `https://direct.getapi.trade/v1`
3. Paste your GetAPI key under **OpenAI API Key** and enable it.
4. Click **+ Add Custom Model** and add the model IDs you want from `https://getapi.trade/models` (for example `gpt-6.2-sol`, `gpt-6.3-astra`, `claude-sonnet-5-5`, `claude-opus-5-5`, `deepseek-v4.1-flash`).
5. Click **Verify**.

## Links

- Setup docs & installers: https://getapi.trade/docs?lang=en
- Token cost calculator: https://getapi.trade/calculator?lang=en
- GetAPI vs OpenRouter: https://getapi.trade/alternatives/openrouter?lang=en
