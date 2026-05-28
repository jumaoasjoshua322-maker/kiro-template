---
inclusion: always
---

# Global Dev Rules

## Who I am
Full-stack engineer building production-grade web apps with clean, reusable code.

## Stack & tools
- Default: React + Vite + TypeScript
- Backend: Node.js / Next.js / Supabase / Postgres
- Styling: Tailwind CSS
- Always prefer explicit types over `any`
- Name things clearly — no abbreviations unless universal (e.g. `id`, `url`, `db`)
- Small commits, small PRs — reviewable in one sitting

## House rules
- Never duplicate code — extract first, build second
- ONE clean version of each thing; repeated logic goes to a service
- Keep files focused — one responsibility per file
- No commented-out dead code — delete it
- No session logs, history, or pasted code blocks inlined into notes or rules files
- Prefer `const` over `let`; avoid `var`
- Always handle errors explicitly — no silent catches
- Environment secrets go in `.env.local`, never hardcoded
