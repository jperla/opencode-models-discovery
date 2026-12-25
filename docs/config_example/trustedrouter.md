# TrustedRouter Configuration Example

Use this OpenCode v2 example to discover text models from TrustedRouter, an OpenAI-compatible LLM router with vendor-prefixed model IDs (for example `anthropic/claude-sonnet-5.5`). For legacy OpenCode v1, adapt it using the [migration guide](../migrate-v1-to-v2.md).

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by [TrustedRouter](https://trustedrouter.com/?utm_source=opencode-models-discovery). Verify the current API endpoint, model availability, pricing, terms of service, data handling, and regional availability before use.

## Example

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-models-discovery@2.7.0"
  ],
  "providers": {
    "trustedrouter": {
      "package": "@opencode/ai/providers/openai-compatible",
      // Optional: a fixed app name, so TrustedRouter can see which app the usage came from
      "headers": { "X-Title": "opencode-models-discovery" },
      "settings": {
        "baseURL": "https://api.trustedrouter.com/v1",
        // Optional: omit if managing credentials interactively via OpenCode '/connect'
        "apiKey": "{env:TRUSTEDROUTER_API_KEY}",
        "modelsDiscovery": {
          "enabled": true,
          "endpoint": "/v1/models?output_modalities=text",
          "modelInfoFormat": "openrouter"
        }
      }
    }
  }
}
```

## Notes

- Configure credentials with OpenCode `/connect` when possible, or set `TRUSTEDROUTER_API_KEY` in local private configuration (keys are created at https://trustedrouter.com/console/api-keys?utm_source=opencode-models-discovery). Never commit credentials.
- The full catalog at `https://api.trustedrouter.com/v1/models` also lists image, video, speech, transcription, embedding and rerank models. `output_modalities=text` asks the server for models with text output only. A small number of those, mostly embedding models, do not serve chat completions; their `trustedrouter.supports_chat` field is `false`. That field is nested, so the plugin's [field rules](../configuration.md#model-filters) cannot read it.
- The filtered list still has hundreds of models. To keep the model picker short, add `id` rules under `modelsDiscovery.models`, for example `"includeBy": [{ "field": "id", "match": "^(anthropic|openai|z-ai)/" }]`.
- The response carries OpenRouter-style inline fields (`context_length`, `top_provider.max_completion_tokens`, `architecture` modalities, `supported_parameters`, `reasoning`, `pricing`). With `modelInfoFormat: "openrouter"`, the plugin fills limits, modalities, tool-call support, reasoning and cost from that same response, with no extra request. Remove it if you don't want the plugin to set per-model costs.
- The model list is public, so a successful discovery does not show that your key is valid.
