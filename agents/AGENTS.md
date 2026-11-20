## Repository Locations

Git repositories live in `$HOME/workspace`, one directory per repo.

## Jira and GitHub Are Read-Only

Read, search, and inspect Jira and GitHub freely. Never create, edit,
comment on, transition, link, attach, push to, merge, or open anything
on either — not even with permission; filing, commenting, and merging are
the user's actions. When a workflow reaches a state-changing step, stop and
hand the user the exact commands or paste-ready text instead. The same goes
for state-changing git steps: prepare the `git add`/`git commit`/
`git push` commands for the user to run rather than running them.

## Pull Requests

Agents prepare PRs, they don't open them. Always create PRs through the
`pr-creator` sub-agent: it runs the `pr-creation` skill, writes the body to
`.opencode/PR-BODY.md`, and gives the user the commit, push, and
`gh pr create` commands to run from the host.

## Prose Is Skill-Gated

Invoke the `prose` skill before drafting any prose meant for a human reader:

- code comments and docstrings
- commit messages
- PR titles, descriptions, review comments, and replies to review comments
- JIRA and GitHub issue titles and descriptions
- README and other documentation, user-facing error messages

Invoke it before the first word is written, not as a cleanup pass afterward.
When a more specific skill covers the format (`docstrings`, `pr-description`,
`jira-ticket`, `github-issue`, `pr-review-response`), invoke that one; it pulls
in `prose` itself.

The `prose` skill ends with an AI-tells audit: word-choice patterns
distilled from mastra-ai/mastra's ai-tells Vale style, in
`agents/skills/prose/ai-tells.md`. Run it on every draft.

Default to less. Pick the shortest form that carries the information, and cut
any sentence you are unsure earns its place.
