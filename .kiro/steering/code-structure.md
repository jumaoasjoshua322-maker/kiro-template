---
inclusion: always
---

# Tidy Structure (code-structure skill)

## What it does
Enforces one clean, reusable version of every operational chunk. No duplication, no spaghetti — extract first, build second.

## Install the skill (one-time)
```bash
# macOS / Linux
git clone https://github.com/michaelshimeles/skills /tmp/ms \
  && cp -r /tmp/ms/code-structure ~/.claude/skills/

# Windows (PowerShell)
git clone https://github.com/michaelshimeles/skills $env:TEMP\ms
Copy-Item "$env:TEMP\ms\code-structure" "$HOME\.claude\skills\" -Recurse
```

## When to trigger
- Adding a feature, refactoring, or wiring something that already exists elsewhere
- About to copy logic from one file to another
- The same operational step (HTTP call, auth check, send-email, DB query) appears in 2+ places

## Architecture pattern
```
actions/     ← domain rules: auth, policy, WHEN something happens
services/    ← mechanics: HOW the operation runs (HTTP, DB, email)
```

| Layer    | Owns                                      | Never does                          |
|----------|-------------------------------------------|-------------------------------------|
| Action   | Business rules, auth checks, orchestration | Raw HTTP calls, direct DB queries   |
| Service  | One operation, explicit inputs & outputs  | Domain state mutation, policy logic |

## Rules
- ONE clean version of each operational chunk — period
- Extract repeated logic into a named service function before building on it
- Service functions: explicit typed inputs → structured typed return
- Actions call services; services never call actions
- Never duplicate logic "just for this one spot"
- Never let a service hit the database directly if an action owns that domain

## Trigger manually
```
Use code-structure: find duplicated logic in this project and merge it into a service layer.
```
