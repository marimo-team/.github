# Agent review

A maintainer adds the `agent-review` label to a PR, and
[claude-code-action](https://github.com/anthropics/claude-code-action) reviews it: findings go on
the diff as inline comments, and a summary goes in a PR comment. Both are posted with the job's
`GITHUB_TOKEN`, so they come from `github-actions[bot]`. Repositories call the reusable workflow in
[`.github/workflows/agent-review.yml`](../.github/workflows/agent-review.yml).

## Trust boundaries

- Claude Code gets only `Read`, `Grep`, `Glob`, and the action's inline comment tool. Reads are
  confined to the workspace and denied `.git`, where the action writes the job's token. It has no
  shell, and the action removes the OIDC request token from its environment.
- The workspace root is the base branch. The PR head is checked out under `pr-head/` as files to
  read; no step executes it.
- Instructions come from the workflow's prompt and the base branch's `REVIEW.md`, `AGENTS.md`, and
  `CLAUDE.md`, so the PR can't change them.
- The action runs only if the person who added the label has write access.
- The job's token can write to the repository's PRs. Only the action's comment tool holds it, so a
  prompt injection in the PR could make the review post misleading comments, but it can't push,
  approve, or read the model key. Where "Allow GitHub Actions to create and approve pull requests"
  is on, as in marimo, the token itself could approve, so don't give the agent a shell or `gh`.
- The job runs in the `agent` environment, the only one whose OIDC subject Doppler trusts for the
  model key.

## Observability

When the `ci_agent` Doppler config has `OTLP_ENDPOINT`, Claude Code exports its conversation over
OTLP/HTTP: prompts, responses, tool calls, and file contents it read, plus token and cost metrics.
The job log stays free of it, because logs are public. `OTLP_HEADERS` holds the backend's auth as
comma-separated `key=value` pairs. Claude Code sends values as written, so use a literal space, not
`%20`. Any backend that accepts OTLP logs works; for Grafana Cloud:

```
OTLP_ENDPOINT=https://otlp-gateway-prod-<region>.grafana.net/otlp
OTLP_HEADERS=Authorization=Basic <base64 of instance-id:token>
```

Give the token only write scopes. Find a review by `github.repository`, `github.pr`, or
`github.run_id`. The conversation text is in log events, not spans, and Claude's spans aren't nested
under one trace, so read a review through its log events, ordered by `event.sequence`.

## Doppler identity

The model key is in the `ci_agent` config of the `marimo-oss-bot` Doppler project. The agent
identity trusts GitHub OIDC tokens that carry these claims:

- `repository_owner`: `marimo-team`
- `ref`: `refs/heads/<default branch>`
- `job_workflow_ref`: `marimo-team/.github/.github/workflows/agent-*.yml@*`

> TODO, when the identity is created: Doppler doesn't document wildcard matching, so check that a
> review fetches its keys with this `job_workflow_ref` and fails with `…/workflows/other-*.yml@*`.
> If the wildcard doesn't match, drop the claim: the value ends in the caller's pinned SHA, so an
> exact value breaks on every bump. Also check whether these claims apply to the whole identity or
> to each subject; if per subject, move them into step 3 below. Then replace this note.

## Adding a repository

1. Create the `agent-review` label.
2. Create the `agent` environment and restrict it to the default branch, before Doppler trusts it.
   Otherwise a workflow on another branch could use it and fetch the model key.
3. In Doppler, add `repo:marimo-team/<repository>:environment:agent` to the agent identity's
   subjects. Repositories created, renamed, or transferred after July 15, 2026 have IDs in the
   subject (`repo:marimo-team@<id>/<repository>@<id>:…`), so copy it from the repository's OIDC
   settings preview.
4. Add a caller workflow:

   ```yaml
   name: Agent Review
   on:
     pull_request_target:
       types: [labeled]

   permissions: {}

   jobs:
     agent-review:
       if: github.event.label.name == 'agent-review'
       concurrency:
         group: agent-review-${{ github.event.pull_request.number }}
       permissions:
         contents: read
         pull-requests: write
         id-token: write
       uses: marimo-team/.github/.github/workflows/agent-review.yml@<sha>
       # with:
       #   model: claude-opus-5-5 # the default
   ```

5. Optionally, add `REVIEW.md` at the repository root with review instructions.
