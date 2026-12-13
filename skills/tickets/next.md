# /tickets: deliver the next ticket

Read when the owner asks for the next ticket, a named ticket, or what is
ready. One session delivers one ticket.

## 1. Find what is ready

```bash
gh issue list --state open -L 200 \
  --json number,title,labels,blockedBy,parent,comments
```

**First, reopen the gate for answered questions.** An open ticket with no
`ready-for-agent` label is waiting on the owner. If a comment after its
question (or after its last `Released:` comment) answers it: fold the answer
into the body, add `ready-for-agent`, and say you did.

Then sort every open ticket into one pile:

| Pile | Test |
|---|---|
| ready | `ready-for-agent`, no `in-progress`, every `blockedBy` entry `CLOSED` |
| blocked | a `blockedBy` entry is still `OPEN` |
| taken | `in-progress`, with a live claim (step 2) |
| abandoned | `in-progress`, and either no `Claimed:` comment after the last `Released:`, or no comment, commit or pull request activity on its branch for a day |
| waiting on the owner | no `ready-for-agent`, question unanswered |

| Then | Do |
|---|---|
| the owner named a ready ticket | take it |
| the owner named one that is not ready | say which pile it is in and why, and stop |
| one or more ready | take the lowest number, and say which |
| none ready | report every pile, then stop |
| any abandoned | tell the owner which and since when; take one only on their yes, by first commenting `Released: abandoned, branch <its branch>` |

"What is ready" ends here, with the piles.

## 2. Claim it

Every session on this machine is the same GitHub user, so an assignee cannot
tell two agents apart. The claim is a label plus a comment naming your branch.

```bash
gh issue edit <n> --add-label in-progress --add-assignee @me
gh issue comment <n> --body "Claimed: branch ticket-<n>-<slug>"
gh issue view <n> --json comments
```

Read the comments back. **The earliest `Claimed:` comment after the last
`Released:` comment holds the ticket.** It names another branch: leave your
comment where it is (it is later, so it holds nothing), and go back to step 1.

A `Released:` comment that names a branch with sound work on it: continue on
that branch, under the same name.

## 3. Read before you build

The ticket, its parent spec, and everything under *Read first*. Then run each
acceptance criterion against today's code.

| You find | Do |
|---|---|
| every criterion already passes | comment the evidence, close the ticket, remove `in-progress`, tell the owner |
| the ticket contradicts the decisions file or the code | release as *needs the owner* (step 6), stop |
| it is buildable | build it on branch `ticket-<n>-<slug>`, in a worktree |

## 4. Build only the ticket

Work the criteria. Something you discover that the ticket does not cover is a
**new issue**, filed under the same spec with no label and one line on what
you saw: `gh issue create --parent <spec#> ...`. It never grows this ticket.

**Done when** each acceptance criterion has evidence you produced in this
session: the command and its output, or the screenshot.

## 5. Ship it

Asking for a ticket to be delivered is asking for it merged. Call the Skill
tool with "ship-merge", with `Closes #<n>` as the first line of the pull
request body. Then:

```bash
gh issue view <n> --json state,closedByPullRequestsReferences
gh issue edit <n> --remove-label in-progress
```

Still open after the merge: close it with a comment linking the pull request.
Every sibling under the spec closed: close the spec with one line saying so.

**Done when** the ticket is closed and carries no `in-progress`, and you have
told the owner what shipped, the evidence per criterion, and **which tickets
this made ready**.

## 6. Release on every exit that is not a merge

A ticket left `in-progress` by a session that stopped is taken by nobody and
blocks everything behind it.

| You stop because | Leave the ticket |
|---|---|
| you ran out of road, the work is sound so far | comment `Released:` with what is done, what is left and the branch; remove `in-progress` |
| it needs the owner | comment `Released:` with the question; remove `in-progress` **and** `ready-for-agent` |
