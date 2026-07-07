---
name: context-title-preflight
description: Use when starting a Codex turn that needs current-context review, conversation naming, thread title cleanup, title suggestion, or renaming a chat from a vague, stale, missing, or misleading title.
---

# Context Title Preflight

## Overview

Use the current visible context to keep the conversation title accurate, concise, and safe to show in a thread list.

## Workflow

1. Read the latest user request, active project or workspace context, visible constraints, and any current thread title if available.
2. Decide whether the current title is missing, stale, vague, misleading, or too implementation-heavy.
3. If the title is already specific and current, keep this skill silent and continue normally.
4. If a better title is needed, derive one from the user's current goal:
   - Use 3 to 8 words.
   - Prefer an action plus object, for example `Publish Context Title Skill`.
   - Keep the title stable enough to make sense later.
   - Avoid secrets, credentials, token values, private IDs, transient timestamps, and overly broad labels like `Chat` or `Help`.
5. If a thread-title tool is available, use it to rename the current thread. If not, report the suggested title once.

## Reporting

Report only the chosen or suggested title when that helps the user. Do not summarize unrelated context or expose private details.

## Common Mistakes

- Renaming every turn when the current title is already good.
- Choosing a title from tool mechanics instead of the user's goal.
- Including sensitive identifiers or temporary debugging details.
- Making titles too long to scan in the thread list.
