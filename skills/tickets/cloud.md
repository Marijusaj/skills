# /tickets: in a cloud thread

Read when `gh issue list` answers `403: GitHub GraphQL is not available`. The
routes, rules and labels stay the same. Two things change: the commands, and
who merges. The `gh` version rule does not apply here.

## The commands

Every `gh issue`, `gh repo view` and `gh label` call becomes `gh api`:

```bash
R=repos/<owner>/<repo>          # from: git remote get-url origin
id() { gh api "$R/issues/$1" --jq .id; }
```

**A link takes the issue's `id`, never its number.** The number in its place
fails, or links another issue. `id <number>` gives it.

```bash
# check the repo
gh api $R --jq '{full_name,private,has_issues}'
# list open tickets (then page=2, until one is empty)
gh api "$R/issues?state=open&per_page=100&page=1" --jq '.[] | select(.pull_request | not) | {number,title,labels:[.labels[].name]}'
# search before creating
gh api -X GET search/issues -f q='repo:<owner>/<repo> is:issue <words>'
# find an existing spec (search lags behind a create, this does not)
gh api "$R/issues?state=all&labels=spec&per_page=100"
# create (a spec adds: -f 'labels[]=spec')
gh api $R/issues -f title='<title>' -F body=@<file> --jq .number
# put a ticket under its spec
gh api $R/issues/<spec#>/sub_issues -F sub_issue_id=$(id <ticket#>)
# set blocked by
gh api $R/issues/<ticket#>/dependencies/blocked_by -F issue_id=$(id <blocker#>)
# read what blocks it
gh api $R/issues/<n>/dependencies/blocked_by --jq '.[] | {number,state}'
# read a spec's tickets
gh api "$R/issues/<spec#>/sub_issues?per_page=100" --jq '.[] | {number,title,state}'
# read a ticket's spec
gh api $R/issues/<n>/parent --jq .number
# read comments
gh api "$R/issues/<n>/comments?per_page=100" --jq '.[] | {created_at,body}'
# comment
gh api $R/issues/<n>/comments -f body='<text>'
# add a label
gh api $R/issues/<n>/labels -f 'labels[]=<label>'
# remove a label
gh api -X DELETE $R/issues/<n>/labels/<label>
# edit the body
gh api -X PATCH $R/issues/<n> -F body=@<file>
# close
gh api -X PATCH $R/issues/<n> -f state=closed
```

Creating and linking are separate calls, so a filing can stop between them.
On resume, compare each ticket's parent and blockers with the draft and add
what is missing.

## Who merges

`ship-merge` is not in the repo: it merges by itself, under a lock made for
the owner's machine. Here the pull request is the hand-over, and **the owner
merges it**.

| Route | Instead of ship-merge |
|---|---|
| `file.md` step 6 | Open a pull request with the decisions docs and give the owner the link. Add `ready-for-agent` only after it is merged: until then the next agent cannot read what the ticket points to. |
| `next.md` step 5 | Run the repo's gates, open the pull request with `Closes #<n>` in its body, and give the owner the link, the evidence per criterion, and any acceptance step this thread could not do. `in-progress` stays until the merge. After it: check the ticket closed, remove the label, say which tickets became ready. |

An open pull request on the ticket's branch is activity: the ticket is taken,
not abandoned, however long the owner takes to merge.

**Branch.** When the thread was given a branch name, use it in place of
`ticket-<n>-<slug>`, and name it in the `Claimed:` comment.
