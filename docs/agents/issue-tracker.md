# Issue tracker: Linear

Issues for this repo are tracked in **Linear**, not GitHub Issues. Do not use
`gh issue create` / `gh issue list` for issue management.

- **Workspace**: `portfolio` — https://linear.app/portfolio-igorac
- **Team**: `Igor's Team` (team ID `f725cbb3-c98e-4730-9ee2-f3522254be32`)

## How to work with it

Use the Linear MCP tools (`linear_save_issue`, `linear_list_issues`,
`linear_get_issue`, `linear_save_comment`, ...) instead of the `gh` CLI:

- **Create issues** (`to-tickets`, `to-spec`, `wayfinder`): `linear_save_issue`
  with `team: "Igor's Team"`. Set title, description (markdown), priority, and
  labels as the skill prescribes. Use `parentId`, `blocks`, and `blockedBy` for
  hierarchies and dependency edges.
- **Find issues** (triage-style workflows, implementation planning):
  `linear_list_issues` filtered by `team: "Igor's Team"` plus status, label, or
  assignee as needed.
- **Update issues**: `linear_save_issue` with the issue ID or identifier
  (e.g. `ABC-123`).
- **Discuss**: `linear_save_comment` with `issueId`; `linear_list_comments` to
  read threads.

## Conventions

- Reference issues by their Linear identifier in commits and PR titles where
  practical.
- A GitHub PR may reference the Linear issue; the issue remains the source of
  truth for status.
