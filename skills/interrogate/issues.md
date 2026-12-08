# /interrogate: issues mode

Read in issues mode, when the first unbuilt item is about to leave the
session (step 5). In this mode the repo's backlog is GitHub Issues: an
unbuilt item becomes an issue **in place of** a line in the surface doc's
*Next* list. One home per item.

The slice you are building now gets no issue. It is done within the session.

## The steps

1. **Collect** every captured answer that the slice does not build, and every
   block marked deferred.
2. **Draft one issue per item**, sized so a fresh agent can build it in one
   session from the issue and the decisions file alone. Template below.
3. **Check who can read it**: `gh repo view --json visibility`. On a public
   repo the issue text is public: describe the behaviour, link the decisions
   file, and keep client names, money and private data out of the body.
4. **Show the owner the drafts** as one numbered list (title, label, blocked
   by), say whether the repo is public, and wait for the go. Filing notifies
   watchers and cannot be fully taken back.
5. **File** with `gh issue create`, blockers first, so a later issue cites the
   real number of the one that blocks it.
6. **Write the number back**: each block's Status in the decisions file
   becomes `deferred → #N`.

**Done when** every unbuilt item carries an issue number in the decisions
file, or the owner dropped it by name.

## The label

| The item | Label | Body opens with |
|---|---|---|
| acceptance criteria written without guessing | `ready-for-agent` | *What to build* |
| a question is still open | none | the open question, then what is known |

Create the label once when `gh label list` does not show it.

## The template

```md
## What to build
<the behaviour this makes work, end to end, from the user's side>

## Acceptance criteria
- [ ] <a check someone can run and fail>

## Decisions
<path to the decisions file> · Round <n>

## Blocked by
#<N>, or "nothing"
```

Leave out file paths and code: they go stale before the issue is picked up.

## At ship time

A slice that builds an issue says `Closes #N` in its pull request body, so the
merge closes it. Mark the decisions block `built`.
