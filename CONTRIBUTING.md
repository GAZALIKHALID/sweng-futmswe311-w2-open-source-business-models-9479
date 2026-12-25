# Contributing to FUTMINNA Campus Transit

Thank you for helping improve the campus shuttle tracking platform. This guide explains how to propose changes so they can be reviewed and merged smoothly.

## Branch Naming

Create a branch for every change. Use lowercase letters, numbers, and hyphens only, and start the name with one of these prefixes:

- `feature/` for new features, e.g. `feature/student-bus-tracking`
- `fix/` for bug fixes, e.g. `fix/login-error`
- `docs/` for documentation changes, e.g. `docs/update-readme`

Branch from `main`.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org). Each message has a type, a colon, and a short summary in the present tense:

```text
<type>: <short summary>
```

Common types:

- `feat:` a new feature, e.g. `feat: add student bus tracking`
- `fix:` a bug fix, e.g. `fix: correct login error`
- `docs:` documentation only, e.g. `docs: update project documentation`
- `test:` adding or updating tests
- `chore:` maintenance such as tooling or templates

Keep each commit focused on one change.

## Pull Request Guidelines

1. Push your branch and open a pull request against `main`.
2. Give the PR a clear title that follows the commit message format.
3. In the description, explain what changed, why it changed, and how you tested it.
4. Link the related issue if one exists, e.g. `Closes #12`.

## Requirements Before Merging

A contribution is accepted only when it:

- Has a clear description and links to a related issue where one exists.
- Passes the automated build check.
- Follows the branch naming and commit message rules above.
- Contains no passwords, API keys, or private information.
- Has been approved by at least one maintainer.

## Code Review and Approval

1. A maintainer reviews the PR and may request changes.
2. The contributor responds to feedback and pushes updates to the same branch.
3. Once the build passes and a maintainer approves, the maintainer merges the PR into `main`.
4. Reviews focus on correctness, clarity, and fit with the project's goals. Reviewers should respond respectfully and within a reasonable time.

## Code of Conduct

All contributors are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).