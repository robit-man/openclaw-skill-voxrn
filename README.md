# openclaw-skill-voxrn

OpenClaw skill that adds the [Voxrn](https://voxrn.com) telephony platform as a tool surface for any OpenClaw-bridged chat. Place phone calls, drive a live ASR↔TTS conversation, and read transcripts — all via the Voxrn MCP server.

## What you get

After installing this skill the agent has access to Voxrn's MCP tools:

| Tool | What it does |
|---|---|
| `service.health` | Liveness check |
| `service.budget` | Workspace balance, reserved spend, request counters |
| `call_rate.quote` | Per-minute rate + premium-destination flag for a number |
| `voice_profiles.list` | Available cloned voice profiles for LuxTTS playback |
| `outbound_call.start` | Place an outbound call (defaults to running the conversation loop) |
| `conversation.await_turn` | Long-poll for the recipient's next utterance |
| `conversation.respond` | Speak a complete reply via TTS |
| `conversation.respond_chunk` | Stream a reply incrementally for sub-second TTS latency |
| `conversation.state` | Read live state (last caller text, last agent text, voice clone status) |
| `transcript.read` | Read the persisted full transcript after a call ends |
| `speech.transcribe_audio` | One-shot ASR for an arbitrary audio file |
| `speech.render_call_prompt` | Compose a system prompt from a goal string |

> **The whole point of this skill** is the conversation loop. After `outbound_call.start`, the agent runs `await_turn → respond → await_turn → respond → …` until `await_turn` returns `{event:"call_ended"}`.

## Install from ClawHub

```bash
openclaw skills install voxrn
```

[ClawHub listing](https://clawhub.ai/skills/voxrn) · [GitHub source](https://github.com/robit-man/openclaw-skill-voxrn)

## Install from this repo (local / dev)

```bash
openclaw skills install file:./openclaw-skill-voxrn
```

This copies the skill into `~/.openclaw/workspace/skills/voxrn/` and registers `voxrn` as an outbound MCP server in your OpenClaw config.

## Configure

Voxrn's MCP server uses OAuth 2.1 client credentials. Mint a workspace bearer once:

```bash
curl -s -X POST https://voxrn.com/api/enterprise/mcp/token \
  -u "openclaw:any-secret" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d 'grant_type=client_credentials&resource=https://voxrn.com/api/enterprise/mcp&scope=mcp:connect mcp:read calls:read calls:write transcripts:read asr:write tts:write'
# -> {"access_token":"...","expires_in":900}
```

Save the token for OpenClaw:

```bash
openclaw config secrets set voxrn_token <access_token>
```

Or set the env var directly:

```bash
export VOXRN_TOKEN="..."
export VOXRN_BASE_URL="https://voxrn.com"   # optional; defaults to prod
```

> **Token TTL.** Bearer tokens last 15 minutes. For long-running OpenClaw daemons either (a) run a cron that re-mints + `secrets set voxrn_token` every 10 minutes, or (b) generate a per-account link token at https://voxrn.com/account and exchange it via `POST /api/mcp/exchange` whenever the daemon starts.

Restart the OpenClaw daemon so the new MCP server is picked up:

```bash
openclaw daemon restart
```

## Verify

```bash
openclaw mcp show voxrn
openclaw skills check
```

You should see `voxrn` in the registered MCP servers list and `voxrn` reported as `ok` by the skill checker. Sanity-check with a tool call:

```bash
openclaw mcp call voxrn service.health
openclaw mcp call voxrn service.budget
```

## Usage

From any bridged channel (Slack, Telegram, iMessage, Discord, etc.):

> call Atlas Plumbing at +1 415 555 1234 and ask if Thursday morning works for a kitchen sink leak

> call my friend at +1 503 470 9522 and just say hi to test this thing

> read me the transcript of the last call

The agent will quote the rate (`call_rate.quote`), confirm balance (`service.budget`), place the call (`outbound_call.start`), and then drive the conversation in a `await_turn → respond` loop until the recipient hangs up.

## License

MIT
