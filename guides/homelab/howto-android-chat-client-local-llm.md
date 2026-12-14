# How to Build a Tiny Android Chat Client for Your Local LLM 📱🏠

> **Author:** Cyclones92
> **Category:** homelab
> **Last updated:** 2026-12-13
> **Works with:** Any local model server with an OpenAI-compatible HTTP chat API (example: `http://192.0.2.10:8080/v1`), Android phone on the same LAN or VPN

## What this does

A local model you can only reach from a desktop terminal is a demo, not a tool. This guide builds the smallest useful phone client: one chat screen that streams answers from your own model server, so the model in your house is as reachable as any cloud chatbot — with no account, no ads, and no data leaving your network.

Three design decisions make or break it:

1. **Streaming with a calm thinking indicator** — reasoning models emit a long stream of "thinking" tokens before the answer. Flooding the bubble with them makes the UI jitter and the answer unreadable. Show a quiet `Thinking…` label with an elapsed-seconds counter instead, then render the answer as it arrives, throttled.
2. **Full-width answer bubbles** — code and lists need the width; chat-style narrow bubbles waste half the screen.
3. **One-tap model loading** — a launcher on the PC (a desktop shortcut/script) that starts the model server, so loading a model is one tap, not a terminal session. Only one server script runs at a time — they share a port.

## Prerequisites

- A PC on your network running a local model server with a chat completions endpoint
- The phone able to reach that PC (same LAN, or a mesh VPN while away)
- An Android build toolchain, or an AI assistant that can write and build the app for you — the app is small enough to be a single-project build

## Steps

### 1. Confirm the server contract

From the phone's network, the one call that matters:

```bash
curl http://192.0.2.10:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"default","messages":[{"role":"user","content":"Reply with the word ready."}],"stream":true}'
```

You should get a stream of `data:` lines ending in `data: [DONE]`. If that works, the app is just plumbing.

### 2. Build the app around three pieces

- **Settings:** server base URL + model name, stored on the phone. Default the model to whatever the server reports as loaded (query `/v1/models`) rather than hard-coding one — servers and models change.
- **Chat screen:** a message list, one input box, a send button. Send appends the conversation history to each request (these APIs are stateless — the client carries the context).
- **Stream parser:** read the response line by line, append `delta.content` to the current bubble. Reasoning content (a separate `reasoning_content` delta on many servers) goes to the thinking indicator, never the bubble.

### 3. Tame the rendering

- Update the answer bubble on a throttle (for example every ~100 ms), not per token — per-token redraws are the jitter.
- While reasoning tokens arrive, show `Thinking… (12s)` and count up.
- When the answer starts, swap the indicator for the streaming answer.

### 4. Add the one-tap loader on the PC

A desktop launcher that starts the model server with your chosen model and settings, with errors kept on screen if it fails (a window that flashes open and closes teaches you nothing). If your OS has a script-execution policy, scope any bypass to that launcher window only — don't loosen it system-wide.

## Verify it worked

1. Kill the server, tap the launcher, confirm the port answers
2. Ask the model a question with a long reasoning chain — the thinking counter runs calmly, no token flood, no jitter
3. Ask a follow-up that depends on the first answer — context carried correctly
4. Leave the LAN (or switch to your VPN) and confirm it still connects, if that's a goal

## Troubleshooting

| Problem | Fix |
|---------|-----|
| App connects on Wi-Fi but not away | The server is bound to localhost or the LAN only — bind to the VPN interface and use the VPN address |
| Answer bubble flickers/jitters | You're redrawing per token — throttle updates and keep reasoning out of the bubble |
| Wrong model answers | The client hard-coded a model name — default to the server's loaded model from `/v1/models` |
| Launcher window flashes and closes | The start script errored instantly — keep the window open on error so you can read it |

## Notes

- Keep the client dumb on purpose: history, streaming, settings. Everything smart lives in the model.
- All IPs, domains, and usernames in this guide are examples: `example.com`, `192.0.2.10`, `Cyclones92`.
