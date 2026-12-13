# /tickets: file a spec and its tickets

Read when a finished plan is to become issues. The input is a decisions file
(`docs/decisions/...`) whose questions are all answered; without one, tell the
owner to run interrogate first. Nothing is built in this route.

```
decisions file ─▶ draft spec + tickets ─▶ owner's go ─▶ create (no ready label)
      ─▶ numbers written back ─▶ docs merged to default branch ─▶ label ready
```

## 1. Check where you are filing

`gh repo view --json nameWithOwner,visibility` must name the repo of this
checkout's `origin`. A mismatch stops the route: a plan filed to the wrong
repo cannot be fully taken back. On a public repo, keep client names, money
and private data out of every body, and link the decisions file for them.

Search before you draft: `gh issue list --state open --search "<the slice's
key words>"`. An open issue that already covers part of the plan becomes a
ticket by reference (its number), never a second issue.

## 2. Draft the spec

Short. The decisions file is the record; the spec is the door to it.

```md
## Problem
<what is wrong today, from the user's side>

## Solution
<what will be true when every ticket is closed, from the user's side>

## Out of scope
<what the rounds decided against, one line each>

## Decisions
<path to the decisions file> (plus the ADRs and glossary terms it added)
```

## 3. Cut the tickets

Each ticket is one **slice**: a thin path through every layer it needs, that
someone can see working when it is closed.

| Test | Fails means |
|---|---|
| Can it be shown working with nothing else from this plan merged after it? | merge it into the ticket it depends on |
| Can a fresh agent finish it in one session from the issue and the decisions file? | split it along the user's steps, never by layer |
| Is every acceptance criterion false on today's code? | rewrite the criterion: one that already passes proves nothing |
| Does *blocked by* name only tickets that truly gate it? | drop the edge: a false blocker keeps a ready ticket waiting |
| Do two tickets with no edge between them change the same module? | add an edge, so two agents never edit it at once |

A plan that needs more than about seven tickets is two specs: say so and ask
the owner where to cut. A change one agent finishes in one session is **one**
ticket under the spec.

```md
## What to build
<the behaviour this ticket makes work, end to end, from the user's side>

## Acceptance criteria
- [ ] <a check someone can run, and that fails today>

## Read first
<decisions file path> · Round <n>, and the ADR or glossary terms that apply

## Touches
<the modules this changes, by name>
```

Leave out file paths and code: they go stale before the ticket is picked up.
A ticket with a question only the owner can answer is filed with **no label**
and opens with that question.

## 4. Show the owner, wait for the go

One numbered list: the spec title, then each ticket's title, what it
delivers, and what blocks it. Say the repo, whether it is public, and that
the go also covers merging the decisions docs. Rework until the owner
approves the cut.

## 5. Create, blockers first

```bash
gh issue create --title "<spec>" --label spec --body-file <file>
gh issue create --title "<ticket>" --parent <spec#> --blocked-by <#,#> --body-file <file>
```

**Before the first create, ask GitHub what already exists**: `gh issue list
--state all --label spec --search "<spec title>"`, then `gh issue view
<spec#> --json subIssues`. A title already there is never created again: a
filing that stopped halfway resumes from what GitHub holds, not from a file.

After each create, write its number into the decisions file under a
`## Tickets` heading (`#11 · <title>`). Create every ticket **without**
`ready-for-agent`.

Mark each decision block `ticket → #N`; a block no ticket builds (out of
scope, rejected) reads `spec → #N`.

## 6. Land the docs, then open the gate

The next agent starts from the default branch, so the decisions file, the
glossary and the ADRs must be there first. Commit them on a branch
(`spec-<spec#>-docs`) and call the Skill tool with "ship-merge" (the owner's go in step 4 covers this docs-only
merge). Then add `ready-for-agent` to every ticket that has no open question.

**Done when** `gh issue view <spec#> --json subIssues` lists every ticket,
the decisions file on the default branch carries every number, and you have
told the owner: the spec link, which tickets are ready now, which wait on
which, and that "next ticket" in a new session starts the first one.
