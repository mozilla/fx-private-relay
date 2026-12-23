# Apply and Undo

Read this before any write. Each instruction below exists because the
obvious approach failed or lost data in testing.

## Tools

- **Runlayer only.** Use Runlayer's Atlassian and GitHub tools for every read
  and write. Do not use other connectors or the `gh` CLI. Tool names have a
  Runlayer prefix and suffix; the names here refer to the operation.
- **GitHub writes act as the user.** Closing or reopening an issue needs the
  Triage role on the repo.
- **403 "Resource not accessible by integration"** means Runlayer's GitHub
  App is not allowed to write to that repo, whatever the user's role. It
  happened on `mozilla/fx-private-relay-add-on` for a user with Triage. Do
  not retry another way. Treat it as a failed GitHub close (below) and tell
  the user that a Runlayer or `mozilla` GitHub org admin must allow the app
  to write there.

## Apply

Use one run label for every ticket touched: `ai-triaged-YYYY-MM-DD` (today).

There is no bulk update. Make one set of calls per ticket, in this order.

### Each close

1. Note the current status, priority, and labels.
2. **If GitHub-synced, close the GitHub issue first**, before any Jira write.
   Without a way to check write access ahead of time, this is the check. If
   it fails, the ticket is untouched: make no Jira changes for it, list it as
   `review` with the note "GitHub close failed: <error>", and go on to the
   next ticket.

   ```
   issue_write(method: "update", owner: "mozilla", repo: "<repo>",
     issue_number: <number>, state: "closed", state_reason: "not_planned")
   ```

   Reason: `completed` for Fixed or Done; `not_planned` for Won't Do,
   Inactive, or Cannot Reproduce. For Duplicate, use `duplicate` with
   `duplicate_of` only if the other ticket is synced with an issue in the
   same repo; otherwise `not_planned`.

   The sync may change the Jira ticket after this. Continue anyway; step 5
   sets the final status.

3. Add the close comment (template below) with `addOrEditJiraIssueComment`.
   This is the undo record.
4. Add the labels `ai-triaged-archive` and the run label (see "Labels").
5. Transition to **Cancelled** (`transitionJiraIssue`) with the resolution
   from the outcome table. Find the transition with
   `listJiraIssueTransitions`; it was id `61` when this was written. The
   Cancelled screen requires a comment, in Atlassian Document Format (plain
   text is rejected):

   ```
   transitionJiraIssue(
     issueIdOrKey: "MPP-1234",
     transition: {"id": "61"},
     fields: [{"name": "Resolution", "value": {"name": "Won't Do"}}],
     update: {"comment": [{"add": {"body": {"type": "doc", "version": 1,
       "content": [{"type": "paragraph", "content": [{"type": "text",
       "text": "[ai-triaged] Cancelled by backlog cleanup, run YYYY-MM-DD. See the previous comment for details."}]}]}}}]}
   )
   ```

   For duplicates, also add the "duplicates" link (`createJiraIssueLink`).

6. **If GitHub-synced**, add the GitHub comment (template below) with
   `add_issue_comment`. Comment only after the close succeeded, so a failed
   close never leaves "Closed" on an open public issue.

If a Jira step fails after the GitHub issue was closed, stop and report a
partial close. Do not reopen the GitHub issue on your own.

### Each review or keep

- `review`: add `ai-triaged-review` and the run label, plus a short comment
  with the note from the report.
- `keep`: add `ai-triaged-keep` and the run label. No comment.

### Labels

`editJiraIssue` replaces the whole label list. Read the current labels and
send them back with the new ones. Sending only the new labels deletes the
existing ones.

```
current labels: ["relay-fundamentals", "Integration"]

editJiraIssue(
  issueIdOrKey: "MPP-1234",
  fields: [{"name": "labels", "value":
    ["relay-fundamentals", "Integration", "ai-triaged-archive", "ai-triaged-2026-12-21"]}]
)
```

Removing labels works the same way: send the current list minus the ones to
remove.

### Finishing

A failed GitHub close only skips that ticket (step 2). Any other failed
write: stop, report which tickets changed, and wait for the user.

The first time a run closes a GitHub issue, re-read that Jira ticket
afterward. It is not yet known whether the sync changes the Jira status or
resolution when the GitHub issue closes. Tell the user if it is no longer
Cancelled with the intended resolution.

When done, report how many tickets were closed and labeled and how many
GitHub issues were closed, then:

```
To undo this run:  /clean-up-backlog undo YYYY-MM-DD
To find these:     project = MPP AND labels = ai-triaged-YYYY-MM-DD
```

### Templates

Jira close comment:

```
[ai-triaged] Closed by backlog cleanup, run YYYY-MM-DD.

Reason: <outcome in plain words>
Evidence: <links / SHAs / ticket keys>
<One or two sentences of reasoning.>

Previous status: <status>. Previous priority: <priority>.
GitHub issue: <link, or "none">.
To undo: move it back to the previous status and remove the
ai-triaged-archive label (and reopen the GitHub issue, if any), or ask
Claude to run /clean-up-backlog undo MPP-XXXX.
```

For `reclose`, say who closed it and when, e.g. "Reason: closed as Cannot
Reproduce by QA on 2024-02-13, then reopened by the GitHub sync bot."

GitHub comment (public, so link only the Jira ticket):

```
[ai-triaged] Closed by Relay backlog cleanup, run YYYY-MM-DD.

Reason: <outcome in plain words>. Closed in Jira as <resolution>: <Jira link>.

If this is still a problem, reopen this issue and comment.
```

## Undo

Undo runs only when the user asks: a whole run (`undo 2026-12-21`) or
specific tickets (`undo MPP-1234 MPP-5678`).

1. Find the tickets: `project = MPP AND labels = ai-triaged-YYYY-MM-DD` for a
   run, or `labels = ai-triaged-archive` for all AI closes.
2. Read the previous status and GitHub issue from each `[ai-triaged]`
   comment. Show the user the tickets, the status each goes back to, and
   which GitHub issues will be reopened. Wait for approval.
3. If there is a GitHub issue, reopen it first (`issue_write` with
   `state: "open"`), then comment `[ai-triaged] Close undone.` with
   `add_issue_comment`. If the reopen fails, stop before any Jira change for
   that ticket. The issue has to be
   reopened, or the sync may close the Jira ticket again. Reopening may make
   the sync move the Jira ticket to Backlog; the next step fixes that.
4. Transition the Jira ticket back to its previous status. The transition
   may require a comment, as Cancelled does. If the resolution is still set
   afterward, clear it. Check this on the first ticket you undo.
5. Remove `ai-triaged-archive` and the run label. Add `ai-triaged-undone` so
   later runs do not close it again.
6. Comment `[ai-triaged] Close undone, restored to <status>.` Do not delete
   the original comment.

For `review` and `keep` tickets, undo means removing their labels only.
