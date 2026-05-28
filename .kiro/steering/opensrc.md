---
inclusion: always
---

# Real Package Code (opensrc)

## What it does
`opensrc` fetches the actual source code of any npm / PyPI / Cargo / GitHub package locally so the AI reads real implementation — not a fuzzy memory of it.

## Install (one-time)
```bash
npm install -g opensrc
opensrc --version   # confirm it works
```

## When to use
- Any third-party package, library, or SDK appears in the task
- About to call an unfamiliar API, look up types, or check option keys
- A web search would otherwise be the next step

## How to fetch source
| Registry | Command |
|----------|---------|
| npm      | `opensrc path <name>` |
| Python   | `opensrc path pypi:<name>` |
| Rust     | `opensrc path crates:<name>` |
| GitHub   | `opensrc path <user>/<repo>` |

```bash
opensrc path zod                # npm
opensrc path pypi:requests      # Python
opensrc path crates:serde       # Rust
opensrc path vercel/next.js     # GitHub repo
```

## Rules
- Run `opensrc path <pkg>` and read the actual source BEFORE writing code that uses it
- Cite the file path the answer came from (e.g. `zod/src/types.ts:142`)
- Never guess method names or option keys from memory
- Never skip opensrc because a package "feels familiar"

## Cache management
```bash
opensrc list    # see what is cached
opensrc clean   # clear the cache
```
Cache lives outside your projects — safe to clear any time.
