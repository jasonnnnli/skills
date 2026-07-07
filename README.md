# Codex Skills

Personal Codex skills for lightweight preflight checks in Codex Desktop.

## Included Skills

### codex-reconnect-preflight

Use this at the start of a Codex turn when reconnect checks, context preflight, or thread title upkeep should happen before normal work.

It helps Codex:

- Re-establish the current user request and visible constraints.
- Separate slow model thinking from real reconnect or transport failures.
- Inspect relevant reconnect evidence when symptoms mention WebSocket, timeout, proxy, DNS, TLS, socket, stream, or `os error 10060`.
- Keep the thread title useful when the title is missing, stale, or too generic.

### context-title-preflight

Use this when a conversation needs a clearer current title.

It helps Codex:

- Read the latest visible context before naming the chat.
- Decide whether the current title is already good enough.
- Suggest or apply a short, safe, goal-oriented title.
- Avoid secrets, credentials, private IDs, timestamps, and noisy implementation details in thread titles.

## Install

Clone this repository, then copy the skill folders into your Codex skills directory.

```powershell
git clone https://github.com/jasonnnnli/skills.git
Copy-Item -Recurse -Force .\skills\codex-reconnect-preflight "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -Force .\skills\context-title-preflight "$env:USERPROFILE\.codex\skills\"
```

If your Codex setup also reads `.agents\skills`, copy them there too:

```powershell
Copy-Item -Recurse -Force .\skills\codex-reconnect-preflight "$env:USERPROFILE\.agents\skills\"
Copy-Item -Recurse -Force .\skills\context-title-preflight "$env:USERPROFILE\.agents\skills\"
```

Restart Codex Desktop after copying skills so the skill list is refreshed.

## Usage

Invoke the skills by name when needed:

```text
Use $codex-reconnect-preflight before answering.
Use $context-title-preflight to rename this chat from the current context.
```

The skills are also configured for implicit invocation through `agents/openai.yaml`.

## Repository Layout

```text
codex-reconnect-preflight/
  SKILL.md
  agents/openai.yaml
context-title-preflight/
  SKILL.md
  agents/openai.yaml
```

## Notes

- Keep each skill self-contained.
- Do not include logs, credentials, tokens, or private thread details in skill files.
- Prefer small, direct updates over broad rewrites.
