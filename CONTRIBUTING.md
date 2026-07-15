# Contributing to TriFetch

Thank you for contributing to a TriFetch repository. These defaults apply when a repository does not provide more specific contribution instructions.

## Before starting

- TriFetch team members must begin with a sufficiently specified Linear issue.
- External contributors should open or reference a GitHub issue before starting a substantial change.
- Read the repository README, `AGENTS.md`, `REVIEW.md`, and any directory-specific instructions.
- Keep every change focused on one problem or outcome.

## Branches and work items

TriFetch team branches must identify the author, change type, Linear issue, and purpose:

```text
<github-username>/<type>/pr-123-short-description
```

Use one of these change types: `feature`, `fix`, `hotfix`, `chore`, `docs`, `refactor`, `test`, or `ci`.

Examples:

```text
tanzil7890/feature/pr-123-add-authentication
tanzil7890/fix/pr-124-handle-empty-response
codex/refactor/pr-125-simplify-token-refresh
devin/ci/pr-126-add-integration-tests
```

Use the lowercase Linear identifier in the branch name. Linear can automatically link the branch and resulting pull request because the identifier is present.

Internal pull requests should include a closing Linear reference:

```text
Fixes PR-123
```

Use `Part of PR-123` when an intermediate pull request contributes to an issue but must not complete it. Once the GitHub integration and team automations are enabled, Linear automatically moves a correctly linked issue through development, review, merge readiness, and completion. Do not rely on manual status changes during the normal pull-request workflow.

External pull requests should reference the related public GitHub issue. A maintainer will create or link the internal Linear issue when necessary.

Never push directly to a protected default branch.

## Development expectations

- Follow the repository's existing style and architecture.
- Add or update tests for behavior changes.
- Run the documented build, test, lint, and type-check commands that apply to the change.
- Do not claim a check passed unless you ran it and observed a successful result.
- Update documentation when behavior, configuration, deployment, or public APIs change.
- Avoid unrelated refactoring in the same pull request.

## Security, privacy, and clinical data

Never commit or post:

- API keys, access tokens, credentials, or `.env` files
- protected health information (PHI) or real patient data
- private customer information
- production database contents
- sensitive logs, screenshots, prompts, or test fixtures

Use synthetic and clearly de-identified examples. Follow `SECURITY.md` for vulnerability reporting; never disclose a vulnerability in a public issue.

## Pull requests

- Complete the pull request template.
- Explain the user or operational problem and the chosen approach.
- State the risk and provide verification evidence.
- Describe rollout and rollback when the change affects production behavior.
- Keep agent-created pull requests in draft until relevant checks pass.
- Identify authorship as Human, Codex, Devin, or Mixed.
- Obtain the required human and CODEOWNER approvals before merge.

Submitting a contribution does not guarantee acceptance. Maintainers may request changes or decline work that is unsafe, out of scope, insufficiently tested, or inconsistent with the repository's goals.
