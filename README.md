# claude-dev-agents

A team of 20 Claude Code agents for full-stack development. Drop them into `~/.claude/agents/` and they work across every project you open — no configuration, no dependencies, no infrastructure.

Covers **Next.js · React · NestJS · Vue · Nuxt · Express · WordPress · Supabase**.

---

## The problem with one-shot AI assistance

Ask an AI to "review my code" and it gives you a wall of text. It doesn't know if it's looking at a Next.js App Router project or a WordPress theme. It doesn't remember what it found last week. If it gets stuck halfway through, it starts over. If it writes bad code across 8 files, there's no clean way back.

These agents solve that:

- **Stack detection first** — every agent detects what actually exists before doing anything
- **Checkpointing** — interrupted runs resume from where they stopped, not from zero
- **Stuck detection** — same command twice with same output → stops and reports, never loops silently
- **Three outcomes** — `DONE`, `PARTIAL`, or `BLOCKED` — not just succeed or crash
- **Project memory** — `PROJECT_NOTES.md` persists stack info between sessions so agents don't re-scan everything every time
- **Structured handoff** — every agent ends with an `## AGENT REPORT` block; the moderator reads that, not prose
- **Rollback warning** — checks `git status` before any change-making run; warns if you have uncommitted work
- **Run history** — `.agent-runs.md` logs every job so `/status` can show you what happened

---

## Requirements

- [Claude Code](https://claude.ai/code) (Claude Max subscription or API key)
- That's it

---

## Install

```bash
git clone https://github.com/RakanDouli/claude-dev-agents.git
cp claude-dev-agents/agents/* ~/.claude/agents/
```

Done. Open any project and start with `/moderator`.

---

## How to use

Talk to `/moderator` in plain language. You never need to pick an agent yourself.

```
"review my code"
"my tests are failing"
"build a new settings form"
"check for security issues"
"something's broken on mobile"
"I'm planning a new project, what stack should I use?"
```

The moderator detects your stack, picks the right specialists, chains them in the right order, and gives you one combined result.

---

## Agents

```
/moderator      ← START HERE — orchestrates everything
/status         ← see what's running now + last run history (read-only)
/project        ← full stack detection + new project planning
/verify         ← runs tsc + tests + lint after any change; routes failures

Frontend
  /fe-review      full FE audit — FSD layers, DRY, theme, RSC, responsive
  /fe-structure   FSD layer enforcement, cross-slice isolation, entity separation
  /fe-dry         find near-duplicate components, merge them with variant props
  /fe-theme       CSS token enforcement, dark/light mode, no hardcoded colors
  /fe-responsive  mobile/tablet/desktop, spacing system, touch targets ≥44px
  /fe-perf        bundle size, lazy loading, next/image, Core Web Vitals
  /fe-a11y        ARIA, keyboard nav, WCAG 2.1 AA contrast, focus management

Backend
  /be-review      full BE audit — NestJS, Next.js+Supabase, Express, Nuxt
  /be-structure   structure for NestJS, Next.js Route Handlers, Supabase BaaS
  /be-db          Supabase (RLS, JSONB, N+1, select columns), TypeORM, Prisma

Cross-cutting
  /test           Generate / Review / Heal — Vitest, Jest, Playwright, PHPUnit
  /typescript     eliminate any, tighten generics, strict mode, annotate vs infer
  /security       XSS, CSRF, auth, secrets exposure, SQL injection — all stacks
  /ui-ux          BUILD new components with all states · AUDIT existing UX gaps

WordPress
  /wp-review      child/classic/block theme, PHP security, ACF, WooCommerce
  /wp-plugin      plugin structure, hooks API, $wpdb, settings API, activation
```

---

## What the moderator does

```
You:         "my tests are failing"
Moderator:   detects stack (Next.js + Vitest)
             checks git status — warns if uncommitted changes exist
             spawns /test in Heal mode with the failing output
             spawns /verify after to confirm they pass
             reports: what failed, what was fixed, what needs your decision
```

```
You:         "review everything"
Moderator:   announces cost (3-agent run)
             spawns /project → stack detection
             spawns /fe-review + /be-review in parallel
             spawns /verify
             synthesizes one combined report
```

---

## Stack detection order

Every agent detects the stack before running anything:

```
1. WordPress?   →  functions.php + style.css with Theme Name:
2. NestJS?      →  @nestjs/core in package.json
3. Next.js?     →  next + app/ directory
4. Nuxt?        →  nuxt or @nuxtjs/supabase
5. React+Vite?  →  react + vite (no next)
6. Express?     →  express or fastify
```

Running `/fe-review` on a WordPress project routes to `/wp-review` automatically.

---

## Agent Protocol

Every agent follows the same protocol:

```
On start:    read checkpoint file (resume interrupted run if exists)
             read PROJECT_NOTES.md (use cached stack info, skip re-detection)

During:      announce [STEP N/M — description]
             write checkpoint after each step
             same bash command twice, same output → stop, report BLOCKED

On finish:   write ## AGENT REPORT (structured — moderator reads this)
             update PROJECT_NOTES.md
             delete checkpoint on clean finish
```

The `## AGENT REPORT` block every agent writes:

```
## AGENT REPORT
Result:          DONE | PARTIAL | BLOCKED
Stack:           [detected]
Steps completed: [list]
Steps skipped:   [list — reason]
Files changed:   [list]
Issues found:    [summary]
Issues fixed:    [summary]
Needs decision:  [things requiring human judgment]
Blocked by:      [reason if BLOCKED]
```

---

## Add to your project's .gitignore

Agents write these to your project root:

```
.agent-checkpoints/
.agent-runs.md
PROJECT_NOTES.md
```

`.agent-checkpoints/` — in-progress state for resuming interrupted runs  
`.agent-runs.md` — run history log (what `/status` reads)  
`PROJECT_NOTES.md` — living project memory across sessions

---

## Scope limits

No agent will auto-modify:

- `.env` files or credentials
- Auth configuration or session logic
- Production database queries or migrations on live data
- `wp-config.php`
- CI/CD configuration

These are flagged and surfaced to you — never auto-changed.

---

## Why not LangGraph / CrewAI / AutoGen?

Those frameworks are powerful but require Python, infrastructure, deployment, and ongoing maintenance. These agents are markdown files. They work wherever Claude Code works — no servers, no databases, no setup cost.

The tradeoff: no visual execution graph, no DB-backed state, no token cost dashboard. For a solo developer or small team, that's a fair trade.

---

## License

MIT
