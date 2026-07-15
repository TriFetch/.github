# Contributing to TriFetch

Thank you for contributing to a TriFetch repository. These defaults apply when a repository does not provide more specific contribution instructions.

## Before starting

- TriFetch team members must begin with a sufficiently specified Linear issue.
- External contributors should open or reference a GitHub issue before starting a substantial change.
- Read the repository README, `AGENTS.md`, `REVIEW.md`, and any directory-specific instructions.
- Keep every change focused on one problem or outcome.

## Branches and work items

TriFetch team branches should include the Linear issue identifier:

```text
eng-123-short-description
```

Internal pull requests should include a closing Linear reference:

```text
Fixes ENG-123
```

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
