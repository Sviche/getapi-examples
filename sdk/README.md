# Python & TypeScript SDK Examples

## Python (OpenAI SDK)
```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-your-getapi-key",
    base_url="https://api.getapi.trade/v1",
)
resp = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "Hello from GetAPI!"}],
)
print(resp.choices[0].message.content)
```

## TypeScript (Anthropic SDK)
```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  apiKey: process.env.GETAPI_API_KEY,
  baseURL: "https://api.getapi.trade",
});
const msg = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 512,
  messages: [{ role: "user", content: "Hello from GetAPI!" }],
});
console.log(msg.content);
```
