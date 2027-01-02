# Grok 5 Beta

SpaceX's frontier model for coding, agentic tasks, and knowledge work.

API access is limited to selected enterprise teams during the beta. Teams without access won't see the model.

See the [Grok 5 guide](/developers/grok-5-beta) for API examples and usage details.

## At a glance

- **Modalities:** text, image → text
- **Context window:** 576,000 tokens, covering input and output
- **Model name:** `grok-5-beta`

## Capabilities

- **Function calling:** Yes
- **Structured outputs:** Yes
- **Reasoning:** Yes
- **Reasoning efforts (supported):** `low`, `medium`, `high`, `max`
- **Reasoning efforts (default):** `medium`

## Pricing

Promotional pricing: 50% off list price during the beta; discounted rates shown.

| Prompt tokens | Input | Cached input | Output |
| --- | --- | --- | --- |
| < 256k | $1.00 (list price $2.00) / 1M | $0.10 (list price $0.20) / 1M | $3.00 (list price $6.00) / 1M |
| ≥ 256k | $2.00 (list price $4.00) / 1M | $0.20 (list price $0.40) / 1M | $6.00 (list price $12.00) / 1M |

Long-context rates apply to all tokens in a request once its prompt reaches 256k tokens. See [Pricing](/developers/pricing) for all models.
