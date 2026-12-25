---
name: tickets
description: Plan work as GitHub issues that agents deliver one at a time. Use when the owner says "next ticket", "deliver the next ticket" or "what is ready"; when the owner says "use issues in this repo" or "set up tickets"; and when interrogate reaches its filing step in a repo whose CLAUDE.md names GitHub Issues as the backlog.
---

# Tickets

A plan too big for one session is cut into **tickets**: slices one agent can
deliver alone. The tickets live in GitHub Issues and nowhere else, so the next
agent, starting cold, can see what is done, what is taken and what it may
start.

```
spec #10              label: spec          the why, links the decisions file
  ├─ #11 ticket       ready-for-agent
  ├─ #12 ticket       ready-for-agent      blocked by #11
  └─ #13 ticket       (no label)           an open question for the owner

#11:  ready ─▶ claimed (in-progress) ─▶ PR "Closes #11" merged ─▶ closed
                                                 └─▶ #12 becomes ready
```

## The rules every route shares

- **One store.** Ticket text, state and order live on the issue. Never keep a
  second copy in a file: write the issue number where a file needs to point.
- **Ready** means all four: open, labelled `ready-for-agent`, every *blocked
  by* issue closed, not labelled `in-progress`.
- **A spec is never ready.** It carries `spec` and no other label, so an agent
  looking for work cannot pick up the whole plan.
- **Order is a native link**, set with `--blocked-by`, never a sentence in the
  body: GitHub reads the link, and nothing reads the sentence.
- Under the plugin, a skill a route calls carries the prefix (`mj:ship-merge`).
- Needs `gh` 2.94 or later (`--parent`, `--blocked-by`). Older: stop and tell
  the owner to upgrade it.
- **In a cloud thread** `gh issue` is refused (`403: GitHub GraphQL is not
  available`) and `ship-merge` is absent. Read `cloud.md` before the route: it
  replaces those commands, the version rule above, and who merges.

## Pick the route

| What started you | Read, then follow |
|---|---|
| "use issues in this repo", "set up tickets", or another route found the repo not set up | `setup.md` |
| interrogate's filing step, or the owner asks to turn a plan into tickets | `file.md` |
| "next ticket", "deliver the next ticket", "deliver #N", "what is ready" | `next.md` |

A repo is **set up** when its `CLAUDE.md` has a *Backlog* section naming
GitHub Issues. Not set up: say so and run `setup.md` first.

**Done when** the route's own *Done when* holds.
