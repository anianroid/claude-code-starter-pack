# Context Hygiene Cheat Sheet

Quick reference for keeping Claude Code sharp across sessions.

## Daily Habits

| When | Do this |
| --- | --- |
| Starting a new task | `/clear` first |
| Continuing the same task | `/compact` with notes on what to keep |
| Claude gives off-base responses | Context is stale — `/clear` and restart |
| Starting a new project | New session entirely |
| End of day | Don't leave sessions open overnight |

## /clear vs /compact

**`/clear`** — Full reset. Wipes conversation history. CLAUDE.md and skills reload fresh. Use between unrelated tasks. This is your default.

**`/compact`** — Compresses the current conversation. Keeps working but lossy — you can't fully control what stays. Use when you're mid-task and need more room.

**Rule of thumb:** When in doubt, `/clear`. The cost of re-establishing context is lower than the cost of stale information.

## Signs Your Context Is Stale

- Claude references something from earlier that's no longer true
- Outputs start drifting from your brand voice
- Claude confidently answers questions it should ask about
- Responses get longer and less focused
- Claude "forgets" instructions you gave earlier in the session

## Keeping CLAUDE.md Lean

- Aim for under 15KB
- It loads into every conversation — bloat costs you space before you start
- Move detailed reference material into `.claude/rules/` (loads only when relevant)
- Review monthly: remove anything outdated

## The Loop

1. **Explore** — Point Claude to relevant files and context before it generates anything
2. **Plan** — Ask Claude to outline its approach before executing
3. **Execute** — One task at a time, review as you go
4. **Verify** — Check output against your Definition of Done in CLAUDE.md