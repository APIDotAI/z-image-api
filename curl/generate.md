# Z-Image cURL Quickstart

## What this example shows

This example shows how to call Z-Image through APIDot with a server-side API key.

## Requirements

- An APIDot account.
- An APIDot API key stored server-side.
- `curl` installed locally.
- A backend or terminal environment that does not expose API keys to browser code.

## Environment variables

Use placeholders only. Do not commit real credentials.

```env
APIDOT_API_KEY=YOUR_API_KEY_HERE
```

## How to run

Add `callback_url` only when you have a real webhook receiver.

```bash
export APIDOT_API_KEY="YOUR_API_KEY_HERE"

curl --fail-with-body --request POST \
  --url https://api.apidot.ai/api/generate/submit \
  --header "Authorization: Bearer $APIDOT_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "z-image",
  "input": {
    "prompt": "A cinematic product photo of a compact translucent orange wireless speaker on a brushed steel table, crisp readable label text saying Z-Image, soft studio key light, realistic reflections, premium commercial photography.",
    "size": "1:1",
    "enable_safety_checker": true
  }
}'
```

Store the returned `data.task_id`, then poll status:

```bash
curl --fail-with-body --request GET \
  --url https://api.apidot.ai/api/generate/status/task-unified-example \
  --header "Authorization: Bearer $APIDOT_API_KEY"
```

## Request variants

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

## Expected response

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

- Keep APIDot API keys on the server side only.
- Store selected model, request payload, user ID, and response metadata together for support and retries.
- Store `data.task_id` before polling or waiting for a webhook.
- Poll at a moderate interval and avoid hot loops.
- Treat `finished` and `failed` as terminal states.

## Common mistakes

- Committing a real API key or `.env` file.
- Calling APIDot directly from browser code.
- Reusing request fields from a different model without checking this model's docs.

## Related links

- Website: https://apidot.ai
- Docs: https://apidot.ai/docs
- Z-Image docs: https://apidot.ai/docs/z-image
- Z-Image model page: https://apidot.ai/models/z-image
- GitHub: https://github.com/APIDotAI
- Examples: https://github.com/APIDotAI/apidot-examples
