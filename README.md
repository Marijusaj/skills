# Skills

Agent skills I use every day with Claude Code, written for parallel agents
landing on one default branch. Each one is the route; the reasoning sits in a
`reference.md` beside it, read only when something bites.

| Skill | Invoked by | What it does |
|---|---|---|
| [interrogate](skills/interrogate/SKILL.md) | the model | Interrogates the owner in rounds of questions that each carry a recommended answer, keeps `docs/decisions/`, the glossary and ADRs current as answers land, runs design-check on the result, then has a fresh agent read the design cold before planning. Plans that are not code run in a no-repo mode: no files, no build, a decided list and next actions. In a repo that keeps its backlog in GitHub Issues it builds nothing: the plan ends as a spec and tickets, filed through `tickets`. |
| [interrogate-list](skills/interrogate-list/SKILL.md) | you, `/interrogate-list` | The same, each round asked as one numbered list of about ten questions, the next layer included, that you answer in a line (`1 yes, 2 no: ...`). |
| [interrogate-cards](skills/interrogate-cards/SKILL.md) | you, `/interrogate-cards` | The same, each round asked as up to four clickable question cards. |
| [design-check](skills/design-check/SKILL.md) | the model | Checks a design before code is written: deep vs shallow modules, the red flags, facts vs stored conclusions, and a four-line output block the owner reads instead of the code. |
| [risk-review](skills/risk-review/SKILL.md) | the model, and `/ship-merge` | Scores a branch 0-10 with a script (size, risky paths, your `riskPaths`) and the agent's own `Risk: N/10`, then runs the built-in `/code-review` at low, medium or high effort for 1 to 3 rounds, plus `/security-review` when security paths are touched. Fixes what blocks; asks you once only for a high-risk merge. |
| [tickets](skills/tickets/SKILL.md) | the model | Plans work as GitHub issues that agents deliver one at a time. Three routes: set a repo up (labels and an opt-in line in its `CLAUDE.md`), file a spec with tickets under it (thin slices, native *blocked by* links, shown to you before anything is created), and deliver the next ready ticket (claim it, build it, merge it with `Closes #N`, say what it unblocked). |
| [ship-merge](skills/ship-merge/SKILL.md) | you: `/ship-merge`, or saying "merge" | Takes the current branch all the way out: commit, squash, rebase, gates, a review sized by risk, walk the UI if it changed, then push and merge under a remote lock so two agents cannot land unverified trees. |
| [clean](skills/clean/SKILL.md) | you, `/clean` | Retires what this session and its child sessions left behind: dev servers, browsers, merged worktrees and branches. Never touches other sessions. |
| [clean-all](skills/clean-all/SKILL.md) | you, `/clean-all` | The same sweep across the whole machine and every repo under `$CLEAN_REPOS` (default `~/Code`). |

## Install

One command, any agent (Claude Code, Codex, Cursor, OpenCode and others):

```bash
npx skills@latest add Marijusaj/skills
```

Or symlink the skills into Claude Code's skill directory. A `git pull` then
keeps them current.

```bash
git clone https://github.com/Marijusaj/skills ~/Code/skills
for s in ~/Code/skills/skills/*/; do ln -sfn "$s" ~/.claude/skills/$(basename "$s"); done
```

Or install as a plugin, which namespaces the skills (`/mj:ship-merge`,
`/mj:clean`) so they cannot clash with a skill of the same name you already
have. `ship-merge` was called `ship` until 2026-11-26; it was renamed so it no
longer shares a name with Claude Code's built-in `/ship`, which opens a pull
request and never merges.

```bash
claude plugin marketplace add Marijusaj/skills
claude plugin install mj@mj
```

## Per-repo configuration

`ship-merge` reads `.claude/ship.json` in the repo when present (the file
keeps its name); every key is optional and detected otherwise. See the top of
[ship-merge/SKILL.md](skills/ship-merge/SKILL.md).

`clean` and `clean-all` run `clean.sh`, a bash 3.2 script for macOS that
surveys sessions, servers, browsers, worktrees and branches and prints an
ACT / ASK / KEEP table. Run it without `--apply` to look first. "Merged" is
asked of GitHub through `gh`, never `git branch --merged`, because a squash
merge makes every merged branch look unmerged to git.

## Writing style

Skills state the trap, the rule and the check. No war stories, no dates, no
repo names: a reader in another codebase should recognise every line. SKILL.md
is the route and stays short; the why lives in `reference.md`.

## Licence

MIT.
