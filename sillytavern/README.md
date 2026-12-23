# SillyTavern + GetAPI Setup

Use **[GetAPI](https://getapi.trade)** as an OpenAI-compatible Chat Completion source in **SillyTavern** to access **Claude Opus / Sonnet**, **DeepSeek V4.1 Flash (standard, uncensored & abliterated)**, **GLM-5.3 Abliterated**, **Grok**, and **GPT** from one prepaid balance — with **zero prompt content logging** and **no KYC**.

## Configuration Steps

1. Open **SillyTavern** → **API Connections** (plug icon).
2. Set **API** to `Chat Completion`.
3. Set **Chat Completion Source** to `Custom (OpenAI-compatible)`.
4. Fill in the connection fields:
   - **Custom Endpoint (Base URL):** `https://api.getapi.trade/v1` (or `https://direct.getapi.trade/v1` for direct non-Cloudflare routing)
   - **Custom API Key:** `sk-...` (create a dedicated key with a per-key USD spend cap at `https://getapi.trade/account`)
   - **Enter a Model ID** (or fetch from `/v1/models`):
     - Roleplay / creative writing (uncensored / abliterated):
       - `deepseek-v4.1-flash-uncensored`
       - `deepseek-v4.1-flash-abliterated`
       - `glm-5.3-abliterated`
     - Frontier prose & long-context memory:
       - `claude-opus-5-5` / `claude-opus-5-6`
       - `claude-sonnet-5-5`
       - `grok-4.7`
5. Click **Connect** and run **Test Message**.

## Tips for Long Roleplay Sessions

- **Prompt Caching:** Keep your system prompt, character card, and Lorebook prefix stable at the top of the prompt — cached input reads are discounted automatically on supported Claude & GPT models.
- **Zero Prompt Storage:** GetAPI does not store request prompts, character cards, or model outputs in its database.
- **Budget Control:** Set a hard USD spend cap per API key in the dashboard so long context windows never cause surprise bills.

## Links

- Models & live token pricing: https://getapi.trade/pricing?lang=en
- Token & caching cost calculator: https://getapi.trade/calculator?lang=en
- Live endpoint status: https://getapi.trade/service-status
