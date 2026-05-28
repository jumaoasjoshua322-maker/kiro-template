---
inclusion: always
---

# Per-Project Memory (MEMORY.md)

## Purpose
Short-term, session-scoped memory for the current project.  
Long-term memory lives in Obsidian. This file is the working scratch-pad.

## Where it lives
Every project gets a `MEMORY.md` at its root:
```
your-project/
  MEMORY.md    ← short-term project context
  src/
  ...
```

## What goes in MEMORY.md
- Active decisions made this session (stack choices, schema changes, API contracts)
- Current task / sprint goal — one line
- Blockers and open questions
- Links to the relevant Obsidian note in `10 - Projects/`

## What does NOT go in MEMORY.md
- Session logs or chat history
- Large code blocks — link to the file instead
- Completed tasks — archive them to Obsidian, then delete from here

## Workflow
1. At the start of a session, read `MEMORY.md` first to restore context
2. During work, append decisions and blockers in real time
3. On "save progress":
   - Summarise the session into the Obsidian project note (`10 - Projects/<project>.md`) under a `YYYY-MM-DD` heading
   - Clear resolved items from `MEMORY.md`
4. Keep `MEMORY.md` under 30 lines — prune aggressively

## Template
```markdown
# <Project Name> — Working Memory

## Goal (this session)
<one line>

## Active decisions
- 

## Blockers / open questions
- 

## Obsidian note
~/Notes/MyVault/10 - Projects/<project>.md
```
