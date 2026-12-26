# Issue tracker: Local Markdown

Issues and specs for this repo live as markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The spec is `.scratch/<feature-slug>/spec.md`
- Implementation issues are one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`, never a single combined tickets file
- Triage state is recorded as a `Status:` line near the top of each issue file
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a skill says "publish to the issue tracker"

Create a new file under `.scratch/<feature-slug>/` (creating the directory if needed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The user will normally pass the path or the issue number directly.

## Agent harness operations

Used by `implement`, `verify`, `close` and `promote`.

- **Start**: on the main branch, set `Status: in-progress` and an `Assignee:` line with your name, then commit and push, so the team sees the claim before work begins. Then create the ticket's branch `<feature-slug>-<NN>`, which also names its folder `verify/<feature-slug>-<NN>/`.
- **Log entry**: append under `## Comments`, starting with its kind in bold: **Checks**, **Verify** or **Outcome**.
- **Tick a criterion**: change its `- [ ]` to `- [x]` with the link to its proof.
- **Close**: set `Status: done`.
- **Find closed tickets not yet promoted**: the files with `Status: done`.
- **Retire**: delete the file, and the feature folder once it is empty; Git keeps the record. A blocker whose file is gone counts as done.
- Commit and push each change to a ticket file with the step that makes it: on the ticket's branch while it is open, on the main branch otherwise.
