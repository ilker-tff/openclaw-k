# openclaw-k (fork)

Fork of [steliosot/openclaw-k](https://github.com/steliosot/openclaw-k). See upstream README for full documentation.

## Changes in this fork

**Auto-enable HTTP chat completions endpoint** — each new container gets `gateway.http.endpoints.chatCompletions.enabled = true` set during bootstrap. This exposes `POST /v1/chat/completions` on the container's gateway, allowing external services to send chat messages via HTTP without needing WebSocket device auth.

Controlled by environment variable:

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENCLAW_ENABLE_CHAT_COMPLETIONS` | `1` (on) | Enable `/v1/chat/completions` HTTP endpoint on new containers |

Set to `0` to disable.
