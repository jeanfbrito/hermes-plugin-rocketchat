# Rocket.Chat gateway for Hermes Agent

The official Rocket.Chat messaging gateway for [Hermes Agent](https://github.com/NousResearch/hermes-agent). Chat with your agent from channels, private groups, and direct messages.

The gateway is a long-lived process that:

1. Receives messages in real time over Rocket.Chat’s DDP WebSocket (`/websocket`, `stream-room-messages` / `__my_messages__`)
2. Routes each turn into the same Hermes session
3. Sends replies, typing, and media back through the REST API v1 (`chat.postMessage`, `rooms.media`)

It ships as a standalone Hermes plugin. No changes to Hermes core. No extra Python packages (`aiohttp` already ships with Hermes).

---

## Install

Requires a working Hermes Agent install (`hermes` on your `PATH`).

```bash
hermes plugins install jeanfbrito/hermes-plugin-rocketchat --enable
hermes gateway restart
```

From a local checkout instead:

```bash
hermes plugins install /path/to/hermes-plugin-rocketchat --enable
hermes gateway restart
```

Confirm with `hermes plugins list` — `rocketchat-platform` should be **enabled**.

---

## Quick start

### 1. Create a bot user

In Rocket.Chat, as an administrator:

1. **Administration → Users → New**
2. Username, for example `hermes-bot` (this is the name people will @mention)
3. Role: `bot`
4. Uncheck **Require password change** and skip the welcome email
5. Save

### 2. Create a Personal Access Token

Log in **as the bot user** (not as admin):

1. **My Account → Personal Access Tokens**
2. Name it, for example `hermes-gateway`
3. Check **Ignore Two Factor Authentication** — required, or REST calls fail with `totp-required`
4. Copy the **token** and **user ID** immediately; they are shown only once

If Personal Access Tokens are missing, enable them under **Administration → Settings → Accounts → Allow Personal Access Tokens**. The bot role also needs the `create-personal-access-tokens` permission.

### 3. Invite the bot to rooms

The bot only sees rooms it belongs to. Direct messages work immediately. For channels and private groups:

```
/invite @hermes-bot
```

### 4. Configure Hermes

Interactive:

```bash
hermes gateway setup
```

Select Rocket.Chat and enter the server URL, token, and user ID.

Or write `~/.hermes/.env`:

```bash
ROCKETCHAT_URL=https://chat.example.com
ROCKETCHAT_TOKEN=your_pat_token
ROCKETCHAT_USER_ID=your_bot_user_id
ROCKETCHAT_ALLOWED_USERS=your_user_id
```

`ROCKETCHAT_ALLOWED_USERS` is the Rocket.Chat user `_id` of people who may talk to the bot. Leave `ROCKETCHAT_ALLOW_ALL_USERS` unset except on a disposable test workspace.

### 5. Restart and test

```bash
hermes gateway restart
```

Send a direct message to the bot, or `@hermes-bot hello` in a channel it has joined.

---

## Rocket.Chat server settings

| Setting | Where | Why |
|---------|-------|-----|
| Allow Personal Access Tokens | Administration → Settings → Accounts | Required to create the bot PAT |
| `Message_AllowUnrecognizedSlashCommand` **on** | Administration → Settings → Message | Desktop and browser clients otherwise swallow Hermes commands such as `/new` and `/status` before they reach the server. Mobile is unaffected. Server env equivalent: `OVERWRITE_SETTING_Message_AllowUnrecognizedSlashCommand=true` |
| Rate limiter | Administration → Settings → Rate Limiter | A busy bot can hit `429` on REST. Raise limits or exempt the bot IP |
| `Message_MaxAllowedSize` | Administration → Settings → Message | The adapter chunks replies at 5000 characters (Rocket.Chat’s default) |
| File Upload | Administration → Settings → File Upload | Media follows workspace MIME, size, and DM-upload settings |

### Reverse proxy

Inbound traffic is a long-lived WebSocket at `/websocket`. Nginx’s default 60s read timeout will drop it. Example:

```nginx
location /websocket {
    proxy_pass http://rocketchat;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 600s;
}
```

The adapter reconnects with exponential backoff (2–60s). A short proxy timeout only causes extra reconnect churn.

---

## How it behaves

- **Direct messages** — always handled (after the allowlist). Replies stay flat; they are never threaded.
- **Channels and private groups** — the bot replies only when @mentioned, unless the room is in `ROCKETCHAT_FREE_RESPONSE_CHANNELS` or `ROCKETCHAT_REQUIRE_MENTION=false`.
- **Threads** — with `ROCKETCHAT_REPLY_MODE=thread`, the first mention becomes the conversation root (`tmid`). Follow-ups in that Hermes thread do not need another mention. Unrelated threads still do.
- **Slash commands** — Hermes commands are recognized only at the start of the message. Mid-sentence `/status` is ordinary text.
- **Attachments** — a file-only upload is held briefly and merged with the next text message from the same room.
- **Voice** — WebM/OGG voice notes are converted to MP3 with `ffmpeg` for transcription. If `ffmpeg` is missing, the conversion is skipped and a warning is logged.
- **Cron / notifications** — set `ROCKETCHAT_HOME_CHANNEL` to a room ID so scheduled jobs can post without a live WebSocket.

---

## Environment variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `ROCKETCHAT_URL` | yes | — | Server URL (`https://chat.example.com`). HTTPS is required unless `ROCKETCHAT_ALLOW_INSECURE_HTTP=true` |
| `ROCKETCHAT_TOKEN` | yes | — | Bot Personal Access Token |
| `ROCKETCHAT_USER_ID` | yes | — | Bot user `_id` from PAT creation |
| `ROCKETCHAT_ALLOWED_USERS` | — | empty | Comma-separated Rocket.Chat user IDs allowed to talk to the bot |
| `ROCKETCHAT_ALLOW_ALL_USERS` | — | `false` | Allow every user (development only) |
| `ROCKETCHAT_HOME_CHANNEL` | — | — | Room ID for cron and notification delivery |
| `ROCKETCHAT_SUPPRESS_HOME_CHANNEL_NOTICE` | — | `false` | Hide the one-time “set a home channel” notice |
| `ROCKETCHAT_REQUIRE_MENTION` | — | `true` | Require @mention in channels and groups |
| `ROCKETCHAT_FREE_RESPONSE_CHANNELS` | — | — | Rooms that skip the mention requirement. Accepts room IDs, names, or `#names` |
| `ROCKETCHAT_REPLY_MODE` | — | `off` | `thread` or `off`. DMs always stay flat |
| `ROCKETCHAT_REACTIONS` | — | `true` | 👀 / ✅ / ❌ on channel messages (not DMs) |
| `ROCKETCHAT_ALLOW_INSECURE_HTTP` | — | `false` | Allow `http://` (trusted local network only) |
| `ROCKETCHAT_MEDIA_DOWNLOAD_MAX_BYTES` | — | `104857600` | Inbound attachment budget per event (100 MiB) |
| `ROCKETCHAT_THREAD_CONTEXT_MAX_CHARS` | — | `20000` | Prior thread messages injected on the first mention in a thread |
| `ROCKETCHAT_TOPIC_SYNC` | — | `false` | Mirror Hermes session titles to room topics (`dm.setTopic` / `channels.setTopic` / `groups.setTopic`). Needs room-edit rights on the bot |

YAML equivalent under `rocketchat:` in `~/.hermes/config.yaml` (environment variables win):

```yaml
rocketchat:
  require_mention: true
  reply_mode: thread
  free_response_channels:
    - "#bots"
    - GENERAL
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `totp-required` | Recreate the PAT with **Ignore Two Factor Authentication** checked |
| Failed to authenticate | `curl -H "X-Auth-Token: TOKEN" -H "X-User-Id: ID" https://chat.example.com/api/v1/me` |
| Bot does not reply | Invite it to the room; check `ROCKETCHAT_ALLOWED_USERS` |
| WebSocket keeps dropping | `proxy_read_timeout 600s` on `/websocket`; check Mongo replica set health |
| `429 Too Many Requests` | Raise REST rate limits or exempt the bot IP |
| `/new` or `/status` fails on desktop | Set `Message_AllowUnrecognizedSlashCommand=true` |

---

## Architecture

```
User  ↔  Rocket.Chat
              │
              ├─ inbound   DDP WebSocket   /websocket
              └─ outbound  REST API v1     /api/v1/chat.postMessage
                         ↕
              rocketchat-platform plugin
                         ↕
              Hermes gateway  →  agent
```

One Personal Access Token authenticates both surfaces. Generate it with **Ignore Two Factor** checked.

This plugin is a **gateway** (users talk to the agent inside Rocket.Chat). It is not an MCP tool server. Rocket.Chat’s native `POST /api/v1/mcp` endpoint is a separate, request/response API and cannot deliver live room messages.

---

## Development

```bash
git clone https://github.com/jeanfbrito/hermes-plugin-rocketchat
cd hermes-plugin-rocketchat

git clone https://github.com/NousResearch/hermes-agent
python -m pip install -e ./hermes-agent pytest pytest-asyncio aiohttp

HERMES_AGENT_PATH=./hermes-agent python -m pytest tests/ -v
```

`HERMES_AGENT_PATH` defaults to `~/.hermes/hermes-agent` when unset. Installing the Hermes checkout is required because the adapter imports `gateway.*` at runtime.

---

## Credits

Gateway implementation based on community Rocket.Chat adapters for Hermes Agent:

- [hermes-agent#14869](https://github.com/NousResearch/hermes-agent/pull/14869) — @cyb0rgk1tty
- [hermes-agent#4637](https://github.com/NousResearch/hermes-agent/pull/4637) — @meron1122
- [hermes-agent#30463](https://github.com/NousResearch/hermes-agent/pull/30463) — @HearthCore
- [HalfbitStudio/hermes-plugin-rocketchat](https://github.com/HalfbitStudio/hermes-plugin-rocketchat)

Standalone plugin, per Hermes policy that third-party product integrations ship outside the Hermes core tree.

MIT licensed.
