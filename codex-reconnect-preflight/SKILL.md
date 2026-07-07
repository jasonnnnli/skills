---
name: codex-reconnect-preflight
description: Use when starting any Codex turn for a user who requested reconnect checks, context preflight, or conversation title upkeep as a standing preflight, or when Codex Desktop shows reconnecting, delayed output, websocket failures, timeout, proxy, DNS, TLS, socket, stream instability, or the current thread needs a clearer name.
---

# Codex Reconnect Preflight

## Overview

Run a lightweight preflight at the start of a Codex turn. Re-establish the current ask from available context, separate UI/model latency from transport failure, and keep the thread title useful without exposing private details.

## Workflow

1. Read the current visible context first: latest user request, active developer/AGENTS instructions, working directory, relevant tool state, and any existing thread title if available.
2. State only material assumptions before acting. If there are no reconnect symptoms and the current title is already specific enough, keep this skill silent and continue normally.
3. If the thread title is missing, stale, or too generic, derive a concise title from the current goal:
   - Use 3 to 8 words.
   - Prefer an action plus object, for example `Update Reconnect Preflight Skill`.
   - Avoid secrets, token values, private IDs, transient timestamps, and vague labels like `Chat` or `Codex Help`.
   - If a thread-title tool is available, use it to rename the thread; otherwise report the suggested title once.
4. For reconnect symptoms, inspect evidence first. Prefer recent rows in `C:\Users\<user>\.codex\logs_2.sqlite`; look for `remote_control::websocket`, `failed to connect`, `reconnect_attempt`, `os error 10060`, `timeout`, `proxy`, `DNS`, `TLS`, `socket`, or `stream`.
5. If logs show `wss://chatgpt.com/backend-api/wham/remote/control/server` with `os error 10060`, treat root cause as the remote WebSocket path not answering in time. This usually points to network, proxy, VPN, firewall, DNS, or TLS inspection, not project code.
6. If logs show no transport errors but the model is slow, separate that from reconnects. High reasoning effort or a large model can delay visible output without breaking the connection.
7. Give fixes in this order:
   - Test Codex on a different stable network or disable/reconfigure VPN/proxy temporarily.
   - Allow WebSocket traffic to `chatgpt.com`, especially `/backend-api/wham/remote/control/server`.
   - Check corporate firewall, antivirus HTTPS inspection, and proxy authentication for WebSocket support.
   - Restart Codex Desktop after network changes; sign out/in only if auth-related errors appear.
   - If the issue is only slow thinking, suggest a smaller model or lower reasoning effort as a speed tradeoff.
8. Do not edit project code for this symptom unless evidence shows the user's code is the source.

## Reporting

Report only the relevant log evidence, the smallest next action, or the chosen/suggested title. Do not dump tokens, auth data, long logs, or unrelated conversation content.

## Common Mistakes

- Mistaking `thinking` for a bug when no reconnect or transport error exists.
- Renaming every turn when the current title is already accurate.
- Creating titles from implementation details instead of the user's current goal.
- Treating `os error 10060` as a Codex config problem before checking network path and WebSocket handling.
- Changing model settings to fix a real WebSocket timeout; that can reduce waiting but does not repair the network path.