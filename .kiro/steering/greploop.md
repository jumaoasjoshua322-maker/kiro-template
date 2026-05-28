---
inclusion: always
---

# Inspection Loop (greploop skill)

## What it does
Self-hosted AI code reviewer. Scores your diff out of 5, flags blockers and majors, and loops until the code hits 5/5 — hands-off.

## Install the skill (one-time)
```bash
# macOS / Linux
mkdir -p ~/.claude/skills/greploop && \
  curl -fsSL https://brewedops.cloud/framework/skills/greploop-SKILL.md \
       -o ~/.claude/skills/greploop/SKILL.md

# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.claude\skills\greploop" | Out-Null
Invoke-WebRequest `
  -Uri "https://brewedops.cloud/framework/skills/greploop-SKILL.md" `
  -OutFile "$HOME\.claude\skills\greploop\SKILL.md"

# verify
ls ~/.claude/skills/greploop
```

## When to trigger
- After finishing any small feature, bugfix, or refactor
- Before calling something "done" or opening a PR
- Automatically after each `/greploop` invocation until 5/5

## How to run
```
/greploop          # review current uncommitted changes
/greploop 80       # review pull request #80
```

## The loop
1. Run `/greploop` on the current diff
2. Reviewer scores the diff out of 5
3. Apply every **blocking** and **major** finding
4. Re-run from a clean context — up to 5 iterations
5. Stop only when score is **5/5 with zero blockers**

## Rules
- Keep diffs SMALL — greploop only converges on chunks that fit one clean review window
- Never run greploop on a 1000-line change and expect 5/5 — split the work first
- Never skip the loop "because it looked clean" — let it score
- No PR without a passing greploop run
