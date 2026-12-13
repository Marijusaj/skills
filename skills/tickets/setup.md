# /tickets: set up a repo

Read when the owner opts a repo in, or another route found it not set up.
Run once per repo.

1. **Check the tool.** `gh --version` shows 2.94 or later. Older: stop and
   tell the owner to upgrade it.
2. **Name the repo out loud.** `gh repo view --json nameWithOwner,visibility,hasIssuesEnabled`.
   Tell the owner the repo and whether it is public or private. On a public
   repo every spec and ticket is readable by anyone: say so and wait for a
   yes. Issues disabled: stop and say so.
3. **Create the labels** the repo lacks (`gh label list` first):

   | Label | Means |
   |---|---|
   | `spec` | the parent issue of a plan; never picked up |
   | `ready-for-agent` | an agent can deliver this from the issue alone |
   | `in-progress` | an agent has claimed it |

4. **Write the opt-in** into the repo's `CLAUDE.md`:

   ```md
   ## Backlog

   GitHub Issues. Plans are filed as a spec with tickets under it, and
   delivered one ticket at a time: call the Skill tool with "tickets".
   ```

5. **Move the old backlog.** If a surface doc keeps a *Next* or *TODO* list,
   show the owner its items and ask which to keep. Search first (`gh issue
   list --state all --search "<item>"`) and file each kept item that has no
   issue yet, with no label (an idea, not yet ready). Then delete the list.
   One backlog per repo.
6. **Land it.** Tell the owner that a yes here merges the opt-in. Commit the
   `CLAUDE.md` and doc changes on a branch (`tickets-setup`) and call the
   Skill tool with "ship-merge". Until it is on the default branch, the next
   session does not see the opt-in and would run this again.

**Done when** `gh label list` shows the three labels, and the default branch
has the *Backlog* section in `CLAUDE.md` and no *Next* list in the docs.
