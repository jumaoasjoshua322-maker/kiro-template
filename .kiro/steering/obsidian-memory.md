---
inclusion: always
---

# Knowledge Management (Obsidian = Long-Term Memory)

## Vault location
- macOS / Linux: `~/Notes/MyVault`
- Windows: `D:\Notes\MyVault`

## Vault structure
```
MyVault/
  00 - Inbox/        # capture now, sort later
  10 - Projects/     # one note per active project
  20 - Areas/        # ongoing responsibilities
  30 - Resources/    # reference material, guides
  40 - Archive/      # done / inactive
  50 - Zettelkasten/ # one idea per atomic note
  Daily/             # daily journal notes
```

## When to use the vault
- I ask a domain question or name a past project / client
- I ask about a decision we made before
- I say "save progress"
- Before any web search — check the vault first

## Rules
- Search `10 - Projects`, `20 - Areas`, `30 - Resources` BEFORE web search or generic answer
- Cite the exact note path when pulling an answer from the vault
- On "save progress": append a `YYYY-MM-DD` dated section to the active project note in `10 - Projects/`
- Update existing notes — never create a duplicate
- Never dump session logs or large code blocks into a single note
- One idea per Zettelkasten note — keep them atomic

## MCP connection (one-time setup)
```bash
claude mcp add obsidian \
  -e OBSIDIAN_API_KEY=YOUR_API_KEY_HERE \
  -e OBSIDIAN_BASE_URL=https://127.0.0.1:27124 \
  -e OBSIDIAN_VERIFY_SSL=false \
  -- npx -y obsidian-mcp-server
```
Plugin required: **Local REST API** (Community plugins → Browse → install → enable → copy API key, port 27124)
