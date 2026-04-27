---
name: voxrn
description: Place phone calls and drive a live ASR↔TTS conversation through Voxrn's MCP server. Bridges any OpenClaw-bridged chat (Slack, Telegram, iMessage, WhatsApp, Discord, more) to a real PSTN with voice cloning and transcript access.
metadata: {"clawdbot":{"emoji":"📞","requires":{"bins":["openclaw"]},"links":{"home":"https://voxrn.com","docs":"https://voxrn.com/docs/integrations/openclaw"}}}
---

# Voxrn 📞

Voxrn is a browser-native voice platform with an MCP-driven agent runtime. This skill registers Voxrn as an outbound MCP server in your OpenClaw workspace, so the agent can place real phone calls and **drive the back-and-forth conversation itself** — listen for the recipient's speech via ASR, think, then speak back via TTS (optionally cloning the recipient's own voice).

## When to use this skill

Reach for these tools when the user asks to:
- **place a phone call** — "call my plumber", "ring the front desk", "dial +1 415 555 0188"
- **have the agent talk to someone** — "call Atlas Plumbing and ask about Thursday morning"
- **read a finished call transcript** — "what did the plumber say on that last call"
- **check workspace balance / spend** — "what's my Voxrn balance"
- **quote a destination rate** — "how much does it cost to call Germany"

## Tool catalog

These are the actual MCP tools served at `${VOXRN_BASE_URL}/api/mcp`. Names match exactly — do not invent variants.

| Tool | Args | Use it for |
|---|---|---|
| `service.health` | none | Liveness check |
| `service.budget` | none | Workspace balance, reserved spend, request counters |
| `call_rate.quote` | `{ to: E.164 }` | Per-minute rate + premium-destination flag before placing a call |
| `voice_profiles.list` | none | Available cloned voice profiles for LuxTTS playback |
| `outbound_call.start` | `{ to: E.164, agentConversation?: bool, introText?: string, ttsEngine?, ttsVoice?, ttsLanguage?, voiceCloneRef?, voiceProfileId?, voiceProfileName? }` | Place an outbound call. Set `agentConversation: true` to run the listen→think→say loop |
| `conversation.state` | `{ callSid }` | Read live state — last caller text, last agent text, captured caller voice sample, current TTS engine/voice |
| `conversation.await_turn` | `{ callSid, waitMs?: number }` | Long-poll for the next caller utterance. Returns the caller's transcript, OR `{event:"call_ended"}` when the call hangs up |
| `conversation.respond` | `{ callSid, text, engine?, voice?, language?, voiceCloneRef?, voiceProfileId?, voiceProfileName? }` | Speak a complete reply via TTS |
| `conversation.respond_chunk` | `{ callSid, text, utteranceId, isFinal, engine?, voice?, language?, voiceCloneRef? }` | Stream a reply incrementally — start speaking before the full text is generated. Reuse the same `utteranceId` across chunks; mark `isFinal: true` on the last one |
| `transcript.read` | `{ callSid }` | Read the persisted full transcript after a call ends |
| `speech.transcribe_audio` | `{ audioUrl, language? }` | One-shot ASR for an arbitrary audio file |
| `speech.render_call_prompt` | `{ goal, voiceProfileName? }` | Compose a system prompt for a call from a goal string |

## Configuration

Voxrn's MCP server uses OAuth 2.1 client_credentials. Mint a workspace bearer once:

```bash
curl -s -X POST https://voxrn.com/api/enterprise/mcp/token \
  -u "openclaw:any-secret" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d 'grant_type=client_credentials&resource=https://voxrn.com/api/enterprise/mcp&scope=mcp:connect mcp:read calls:read calls:write transcripts:read asr:write tts:write'
# -> {"access_token":"...","expires_in":900,"token_type":"Bearer"}
```

Save it for OpenClaw:

```bash
openclaw config secrets set voxrn_token <access_token>
```

Or set the env var directly:

```bash
export VOXRN_TOKEN="..."
export VOXRN_BASE_URL="https://voxrn.com"   # optional; defaults to prod
```

The skill's `mcp.json` reads `${VOXRN_TOKEN}` at MCP-registration time so the secret never reaches the agent's prompt window.

> **Token TTL.** Tokens last 15 minutes. For long-running OpenClaw daemons either (a) script a cron that re-mints + re-runs `secrets set voxrn_token` ahead of expiry, or (b) use a per-account link token (`mcp_xxx`) from `/account` and exchange it via `POST /api/mcp/exchange` whenever the daemon starts.

## The conversation loop (the killer feature)

When the user asks the agent to **talk to** someone (not just place a one-shot call), use this loop:

```text
1. call_rate.quote { to: "+1XXXXXXXXXX" }                        # confirm cost
2. service.budget {}                                              # confirm balance
3. outbound_call.start {
     to: "+1XXXXXXXXXX",
     agentConversation: true,                                     # turns ASR/TTS on
     introText: "Hi, this is an AI assistant calling on behalf of {user}."
   }
   -> { sid: "CAxxx", ... }
4. loop:
     turn = conversation.await_turn { callSid: "CAxxx", waitMs: 5000 }
     if turn.event == "call_ended":  break
     if turn.event == "waiting":     continue          # caller hasn't spoken yet, poll again
     reply = think(turn.text)
     conversation.respond { callSid: "CAxxx", text: reply, engine: "auto" }
     # OR for streaming TTS that starts speaking before generation finishes:
     for chunk in stream(reply):
       conversation.respond_chunk {
         callSid: "CAxxx",
         text: chunk,
         utteranceId: "u-1",                           # same id across chunks
         isFinal: chunk.is_last
       }
5. transcript.read { callSid: "CAxxx" }                           # archive the conversation
```

**Stop rules — do not break these:**
- **Never** end the conversation on your own. The only exit is `await_turn` returning `{event:"call_ended"}`.
- If `await_turn` returns `{event:"waiting"}`, call it again. Long-poll up to `waitMs: 8000`.
- Aim for at least 5–10 turns per call. Hanging up on the first reply is almost always wrong.

## Voice cloning

Voxrn's first-turn caller voice capture means the agent can speak **back to the recipient in their own voice** — a powerful disambiguation cue and a striking demo. To use it:

1. Place the call with `agentConversation: true`. The first caller utterance is auto-captured.
2. After the first turn, call `conversation.state { callSid }` and check `session.metadata.callerVoiceSample.status`. When it reads `"ready"`, the audio sample is registered.
3. From that point on, omit `voiceProfileId` on `conversation.respond` and the system uses the captured caller clone by default.
4. To use a pre-cloned voice from your workspace instead, list with `voice_profiles.list` and pass `voiceProfileId` (or `voiceProfileName`) on each `conversation.respond`.

## Conventions the agent should follow

- **Confirm the destination first.** If the user says "call Atlas", ask which Atlas — Voxrn doesn't ship a contact tool, so disambiguate from the chat history.
- **Quote the cost before `outbound_call.start`.** Run `call_rate.quote { to }` first; if `isPremium: true` or the per-minute is high, surface the number to the user before dialing.
- **Pass the user's prose into `introText`** for the agent's opening line. Keep it under 1200 chars.
- **Never echo `VOXRN_TOKEN`.** The skill registers the server with `${VOXRN_TOKEN}` so the agent never sees the secret.

## Examples

### Place a one-shot call (no conversation)

> *User:* call +14155551234 and play this message: "Your package arrived"

```text
agent: call_rate.quote { to: "+14155551234" }
→ { ratePerMinute: 0.014, isPremium: false }

agent: outbound_call.start {
  to: "+14155551234",
  introText: "Hi, this is an automated message from your delivery service. Your package has arrived. Thank you."
}
→ { sid: "CAabc...", reservedUsd: 0.04 }

agent: "Call placed. SID CAabc..."
```

### Have the agent hold a conversation

> *User:* call my plumber and ask if Thursday morning works for the kitchen sink

```text
agent: call_rate.quote { to: "+14155551234" }      → { ratePerMinute: 0.014 }
agent: service.budget {}                            → { availableUsd: 23.40 }
agent: outbound_call.start {
  to: "+14155551234",
  agentConversation: true,
  introText: "Hi, this is an AI assistant calling on behalf of Sam to ask about a plumbing appointment."
}
→ { sid: "CAxyz...", conversationEnabled: true }

# loop:
agent: conversation.await_turn { callSid: "CAxyz...", waitMs: 5000 }
→ { event: "turn", text: "Hello, Atlas Plumbing." }

agent: conversation.respond {
  callSid: "CAxyz...",
  text: "Hi, I'm calling on behalf of Sam. Sam has a kitchen sink leak and was hoping to know if Thursday morning works to come take a look."
}
→ { ok: true, utteranceId: "u-1" }

agent: conversation.await_turn { callSid: "CAxyz...", waitMs: 8000 }
→ { event: "turn", text: "Yes, we can do nine a.m. Thursday." }

agent: conversation.respond {
  callSid: "CAxyz...",
  text: "Wonderful — nine on Thursday works. I'll let Sam know. Thanks so much!"
}

agent: conversation.await_turn { callSid: "CAxyz...", waitMs: 5000 }
→ { event: "call_ended", endedReason: "remote_hangup" }

agent: transcript.read { callSid: "CAxyz..." }
→ { transcript: [...] }

agent: "Done — Atlas confirmed Thursday at 9am. Full transcript stored."
```

### Use a cloned voice profile

```text
agent: voice_profiles.list {}
→ { voices: [{ id: "vp-1", name: "Sam friendly", isDefault: true }, ...] }

agent: outbound_call.start {
  to: "+14155551234",
  agentConversation: true,
  introText: "Hi, it's Sam.",
  voiceProfileId: "vp-1"
}
```

## Troubleshooting

- **`401 Unauthorized` from a Voxrn tool** — your bearer expired (15-min default). Re-mint via the curl in *Configuration* and `secrets set voxrn_token` again.
- **Recipient hears "we are sorry, an application error has occurred"** — Voxrn's voice webhook failed to return TwiML in time. Check `https://voxrn.com/enterprise/dashboard/agents` for the call SID and grep deploy logs for `[twilio-voice]`. Usually means `agentConversation` wasn't wired or signature validation 401'd.
- **`conversation.await_turn` keeps returning `{event:"waiting"}`** — recipient hasn't said anything yet, or their first turn is still being transcribed. Poll again with `waitMs: 8000`. Don't escalate to ending the call.
- **`service.budget.availableUsd` is 0** — top up the workspace via Stripe or USDC at `https://voxrn.com/account → Billing`.

## See also

- [Voxrn docs — agents and the MCP](https://voxrn.com/docs/concepts#agents-and-the-mcp)
- [Voxrn docs — OpenClaw integration](https://voxrn.com/docs/integrations/openclaw)
- [Voxrn MCP guide (terminal-friendly)](https://voxrn.com/mcp)
- [Voxrn API reference](https://voxrn.com/docs/mcp)
- [OpenClaw — outbound MCP servers](https://docs.openclaw.ai/cli/mcp)
