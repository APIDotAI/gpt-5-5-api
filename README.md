# GPT 5.5 API with APIDot

GPT 5.5 API examples with APIDot: cURL, Node.js, request fields, responses, and production notes.

[Try on APIDot](https://apidot.ai/models/gpt-5-5) | [Get API Key](https://apidot.ai/dashboard/api-key) | [API Docs](https://apidot.ai/docs/gpt-5-5) | [Pricing](https://apidot.ai/pricing) | [Main Examples](https://github.com/APIDotAI/apidot-examples)

## Why this repo exists

OpenAI GPT 5.5 API for long-horizon agentic work, complex coding, research synthesis, tool-oriented planning, streaming, and OpenAI-compatible chat completions.

This repository turns that APIDot workflow into runnable server-side examples: a cURL request, a native Node.js example, request fields, response handling notes, and production integration guardrails.

## Overview

GPT 5.5 is OpenAI's frontier model for execution-heavy professional work. It is built for long-horizon agents, complex coding, research synthesis, data analysis, document workflows, and tool-oriented reasoning where the model must plan, recover from errors, and keep constraints aligned over time.

Use GPT 5.5 when one stronger answer is worth the higher cost: multi-file debugging, migration planning, deep research, spreadsheet or document analysis, and tool-heavy workflows with ambiguous intermediate steps. GPT 5.4 remains a more economical professional-work choice for many shorter tasks, while lighter models are better for bulk chat.

On APIDot, use model ID `gpt-5.5` with OpenAI-compatible text chat. The primary playground path is `POST /v1/chat/completions`, the configured `/v1/responses` path is available for clients already organized around Responses-style workflows, and usage is billed separately for input and output tokens.

## Endpoint

`POST /v1/chat/completions`

Send OpenAI-compatible chat completions requests to GPT 5.5 for execution-heavy coding, research, and agent workflows.

## Best practices

- Use `gpt-5.5` for execution-heavy work: multi-step coding, failed-release triage, research pipelines, document analysis, and agent handoffs that need sustained verification.
- Give the model the objective, constraints, available evidence, expected tests or checks, and the stopping criteria; GPT 5.5 performs best when the full execution loop is explicit.
- Use `/v1/chat/completions` for OpenAI-compatible chat clients and playground parity; use `/v1/responses` only when your client already models work as Responses-style execution.
- Read assistant text from `choices[0].message.content`, or from `data.choices[0].message.content` if your gateway wraps responses.
- Use `usage.prompt_tokens` and `usage.completion_tokens` to route GPT 5.5 as a premium escalation model instead of sending every routine chat request to it.
- Set `stream: true` only when your client is prepared to consume streaming chat completion events.

## Quick start

```bash
cp .env.example .env
# Edit .env and set APIDOT_API_KEY
cd node
npm start
```

Use [curl/generate.md](curl/generate.md) when you want a copy-paste cURL request instead of Node.js.

## Minimal API request

Submit to APIDot:

```bash
curl --fail-with-body --request POST \
  --url https://api.apidot.ai/v1/chat/completions \
  --header "Authorization: Bearer $APIDOT_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "gpt-5.5",
  "messages": [
    {
      "role": "system",
      "content": "You are a careful execution assistant."
    },
    {
      "role": "user",
      "content": "A release failed after a database migration. Build a debugging plan with logs to inspect, tests to rerun, rollback checkpoints, and likely regression areas."
    }
  ],
  "max_tokens": 1024
}'
```

Primary payload:

```json
{
  "model": "gpt-5.5",
  "messages": [
    {
      "role": "system",
      "content": "You are a careful execution assistant."
    },
    {
      "role": "user",
      "content": "A release failed after a database migration. Build a debugging plan with logs to inspect, tests to rerun, rollback checkpoints, and likely regression areas."
    }
  ],
  "max_tokens": 1024
}
```

## Request variants

### gpt-5.5

```json
{
  "model": "gpt-5.5",
  "messages": [
    {
      "role": "system",
      "content": "You are a careful execution assistant."
    },
    {
      "role": "user",
      "content": "A release failed after a database migration. Build a debugging plan with logs to inspect, tests to rerun, rollback checkpoints, and likely regression areas."
    }
  ],
  "max_tokens": 1024
}
```

## Request parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | Target model ID. Use `gpt-5.5`. |
| messages | object[] | yes | Conversation array in OpenAI-compatible chat format. Include enough context for the full execution loop, not only the immediate question. |
| messages[].role | string | yes | Message role. Use `system`, `user`, or `assistant`. |
| messages[].content | string | yes | Text content for the message. |
| temperature | number | no | Sampling temperature, usually between 0 and 2. |
| top_p | number | no | Nucleus sampling value, usually between 0 and 1. |
| max_tokens | integer | no | Maximum output tokens to return. Increase it for execution plans, code-review findings, or long decision memos. |
| stream | boolean | no | Set `true` to receive streaming chat completion events. |

## Response fields

| Field | Type | Description |
| --- | --- | --- |
| id | string | Chat completion response ID. |
| choices[].message.content | string | Generated assistant text. |
| choices[].finish_reason | string | Reason generation stopped. |
| usage.prompt_tokens | integer | Input token count billed at the GPT 5.5 input rate. |
| usage.completion_tokens | integer | Output token count billed at the GPT 5.5 output rate. |
| usage.total_tokens | integer | Total token count across input and output. |

## Example response

```json
{
  "id": "chatcmpl_1234567890",
  "object": "chat.completion",
  "model": "gpt-5.5",
  "choices": [{"index": 0, "message": {"role": "assistant", "content": "Start by confirming migration state, then inspect application errors..."}, "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 118, "completion_tokens": 240, "total_tokens": 358}
}
```

## Error classes

| Code | Name | Description |
| --- | --- | --- |
| 401 | Unauthorized | Missing, invalid, or disabled APIDot API key. |
| 400 | Invalid request | The request body is missing required fields, or the requested path is not supported by the model configuration. |
| 402 | Insufficient credits | The account does not have enough credits for the requested token usage. |
| 500 | Upstream error | The GPT 5.5 model service returned an error or timed out. |

## Production notes

- Keep APIDot API keys in server-side environment variables.
- Persist selected model, request payload, user ID, and response metadata together for support and cost review.
- Avoid logging API keys, private prompts, customer data, private media URLs, or internal callback URLs.
- Validate request fields before sending traffic to APIDot.
- Retry transient network failures with backoff, but do not retry unchanged invalid payloads.

## Common mistakes

- Committing a real API key or `.env` file.
- Calling APIDot directly from browser code instead of a server-side environment.
- Logging private prompts, customer data, API keys, or internal callback URLs.
- Reusing request fields from another model without checking this model's docs.

## FAQ

### Which GPT 5.5 model ID can I send?

Send `gpt-5.5` in the `model` field.

### What authentication header should I use?

Use `Authorization: Bearer $APIDOT_API_KEY` when calling `/v1/chat/completions`.

### When should I use `/v1/chat/completions` instead of `/v1/responses`?

Use `/v1/chat/completions` for OpenAI-compatible chat clients and APIDot playground parity. Use `/v1/responses` when your integration already depends on Responses-style execution state.

### Is GPT 5.5 the right choice for ordinary high-volume chat?

Usually no. GPT 5.5 is a premium escalation model for hard coding, research, document, and agent tasks. Routine chat, rewriting, routing, or classification should normally use a lighter model.

### Does this docs page expose Computer Use, web search, or file upload UI?

No. This APIDot docs page documents text chat completions and the configured Responses path. It does not expose hosted Computer Use, web search, file upload UI, or a platform-level agent environment.

### Can I stream responses?

Yes. Set `stream: true` to receive streaming chat completion events.

## Related links

- Website: https://apidot.ai
- Docs: https://apidot.ai/docs
- GPT 5.5 docs: https://apidot.ai/docs/gpt-5-5
- GPT 5.5 model page: https://apidot.ai/models/gpt-5-5
- GitHub organization: https://github.com/APIDotAI
- Main examples: https://github.com/APIDotAI/apidot-examples
