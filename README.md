# Z-Image API with APIDot

Build with the Z-Image API using APIDot: cURL, Node.js, request variants, pricing, and production notes in one GitHub repo.

[Try on APIDot](https://apidot.ai/models/z-image) | [Get API Key](https://apidot.ai/dashboard/api-key) | [API Docs](https://apidot.ai/docs/z-image) | [Pricing](https://apidot.ai/pricing) | [Main Examples](https://github.com/APIDotAI/apidot-examples)

## Why this repo exists

Alibaba's efficient Z-Image model for fast photorealistic text-to-image generation, strong prompt adherence, and Chinese-English text rendering across common aspect ratios.

This repository turns that APIDot workflow into runnable server-side examples: a verified cURL request, a native Node.js example, request variants, pricing context, and production integration guardrails.

## Overview

Z-Image is available on APIDot as `z-image` for prompt-only text-to-image generation. Every request requires `input.prompt` and `input.size`. Optional controls are `callback_url` for webhook delivery and `input.enable_safety_checker` for explicit upstream safety-checker behavior.

## Capabilities

- Use `z-image` for text-to-image requests and do not include reference-image fields.
- Keep `input.prompt` specific about subject, style, composition, lighting, and any text that should appear in the image.
- Choose `input.size` based on final placement: `1:1` for square assets, `16:9` for banners, and `9:16` for vertical placements.
- Keep `input.enable_safety_checker` explicit when your production workflow requires auditable request settings.
- Store the returned `task_id` immediately so status polling, retries, and callbacks stay idempotent.

## Common use cases

- Product and marketing asset generation
- Backend media workflow prototypes
- Creative testing and prompt iteration
- Production integrations that need stable API examples

## Pricing on APIDot

Catalog price: Starting at 2 credits per generation | text-to-image: 2 credits ($0.010).

| Tier | Model | Resolution | Credits | APIDot listed price | fal.ai listed price |
| --- | --- | --- | ---: | ---: | ---: |
| text-to-image | z-image | - | 2 | $0.01 | $0.005 |

This README uses pricing data currently published in the APIDot model catalog. Check the APIDot model page before high-volume production runs.

## Quick start

    cp .env.example .env
    # Edit .env and set APIDOT_API_KEY
    cd node
    npm start

The same request shape is available as a copy-paste cURL example in curl/generate.md.

## API workflow

```mermaid
flowchart LR
    A[Submit generation request] --> B[Receive data.task_id]
    B --> C{Delivery mode}
    C -->|Polling| D[Check task status]
    C -->|Webhook| E[Receive callback_url event]
    D --> F[Read result URL from finished task]
    E --> F
```

Use polling for local tests and webhook delivery for production queues. Store `data.task_id` before the first status check so retries, callbacks, and result URLs can be reconciled safely.

## Minimal API request

Submit to APIDot:

    POST https://api.apidot.ai/api/generate/submit
    Authorization: Bearer <APIDOT_API_KEY>
    Content-Type: application/json

Primary payload:

```json
{
  "model": "z-image",
  "input": {
    "prompt": "A cinematic product photo of a compact translucent orange wireless speaker on a brushed steel table, crisp readable label text saying Z-Image, soft studio key light, realistic reflections, premium commercial photography.",
    "size": "1:1",
    "enable_safety_checker": true
  }
}
```

Generate images with Z-Image through APIDot's unified async submit endpoint.

## Model IDs and request variants

### z-image

```json
{
  "model": "z-image",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "A cinematic product photo of a compact translucent orange wireless speaker on a brushed steel table, crisp readable label text saying Z-Image, soft studio key light, realistic reflections, premium commercial photography.",
    "size": "1:1",
    "enable_safety_checker": true
  }
}
```

## Request parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | Target model id. Use `z-image`. |
| callback_url | string | no | Optional webhook URL for terminal task updates. |
| input | object | yes | Container for Z-Image parameters. |
| input.prompt | string | yes | Text prompt for the target image. The backend requires 3 to 1000 characters. |
| input.size | string | yes | Aspect ratio. Supported values: `1:1`, `4:3`, `3:4`, `16:9`, `9:16`. |
| input.enable_safety_checker | boolean | no | Optional upstream safety-checker control. Must be a boolean when provided. |

## Practical integration notes

- Keep APIDot API keys in server-side environment variables.
- Persist selected model, request payload, user ID, and response metadata together.
- Validate source media URLs before submitting requests that depend on source files.
- Avoid logging API keys, private prompts, private media URLs, or callback URLs.
- Store task_id immediately and use polling or callback_url for durable async delivery.

## Response and errors

- `code`: HTTP-style status code. Successful calls return `200`.
- `data.task_id`: Async task identifier returned immediately after submission.
- `data.status`: Initial task status, typically `not_started`.

Common error classes:

- `400 invalid_request`: Missing fields or unsupported parameter combinations.
- `401 authentication_error`: Missing, expired, or invalid Bearer API key.
- `402 insufficient_credits`: The current prepaid balance cannot cover the job.
- `429 rate_limited`: Request rate is temporarily above the current allowed limit.

## Example response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "output": {
      "files": [
        {
          "file_url": "https://example.com/generated-image.png",
          "file_type": "image"
        }
      ]
    },
    "error_message": null
  }
}
```

## Production notes

- Keep APIDot API keys in server-side environment variables.
- Persist selected model, request payload, user ID, and response metadata together.
- Validate source media URLs before submitting requests that depend on source files.
- Avoid logging API keys, private prompts, private media URLs, or callback URLs.
- Retry transient network failures with backoff, but do not retry unchanged invalid payloads.

## FAQ

### Which model id should I send?

Use `z-image`.

### Is `input.size` required?

Yes. Send one of `1:1`, `4:3`, `3:4`, `16:9`, or `9:16`.

### Can I send `enable_safety_checker`?

Yes. Send `input.enable_safety_checker` as a boolean value.

## Related links

- Website: https://apidot.ai
- Docs: https://apidot.ai/docs
- Z-Image docs: https://apidot.ai/docs/z-image
- Z-Image model page: https://apidot.ai/models/z-image
- GitHub repo: https://github.com/APIDotAI/z-image-api
- Main examples: https://github.com/APIDotAI/apidot-examples
