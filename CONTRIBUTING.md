# Contributing to FUTMinna Campus Transit

Thank you for helping make campus transport easier. This guide explains how to contribute so that your work can be reviewed and merged quickly.

By participating you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## 1. Ways to contribute

- Report bugs using the **Bug report** issue form.
- Suggest improvements using the **Feature request** issue form.
- Improve documentation.
- Fix bugs or build features in the API or mobile client.

For anything larger than a small fix, **open an issue first** so maintainers can confirm the idea fits the project before you invest time.

## 2. Branch naming conventions

Never commit directly to `main`. Create a branch from the latest `main` using this pattern:

```text
<type>/<issue-number>-<short-kebab-description>
```

| Prefix | Use for | Example |
|---|---|---|
| `feature/` | New functionality | `feature/42-live-bus-eta` |
| `fix/` | Bug fixes | `fix/57-login-token-expiry` |
| `docs/` | Documentation only | `docs/63-update-setup-guide` |
| `refactor/` | Code changes with no behaviour change | `refactor/70-split-routes-module` |
| `test/` | Adding or fixing tests | `test/71-gps-ping-validation` |
| `chore/` | Tooling, dependencies, CI | `chore/75-bump-express` |

## 3. Commit messages (Conventional Commits)

Every commit message follows the [Conventional Commits](https://www.conventionalcommits.org/) format:

```text
<type>(optional scope): <short summary in the imperative mood>

[optional body explaining what and why]

[optional footer, e.g. Closes #42]
```

Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

Examples:

```text
feat(api): add endpoint for live shuttle location
fix(mobile): correct login error on expired session
docs: update project documentation
feat(api)!: rename /buses to /shuttles   <- "!" marks a breaking change
```

Rules: summary under 72 characters, no full stop at the end, one logical change per commit.

## 4. Developer Certificate of Origin (sign-off)

Every commit must carry a sign-off line showing you have the right to submit the code under the project license:

```bash
git commit -s -m "feat(api): add shuttle location endpoint"
```

This adds `Signed-off-by: Your Name <you@example.com>`, which certifies the [Developer Certificate of Origin](https://developercertificate.org/). Contributions without a sign-off cannot be merged.

## 5. Pull request criteria

Open your pull request against `main` and make sure it meets **all** of the following before requesting review:

- [ ] It links to an issue (`Closes #123`).
- [ ] The branch name and all commit messages follow the conventions above, and every commit is signed off.
- [ ] The PR does one thing and is small enough to review (aim for under 400 changed lines).
- [ ] New behaviour has tests, and all existing tests pass.
- [ ] Linting and formatting checks pass.
- [ ] Documentation and the changelog are updated when behaviour changes.
- [ ] No secrets, API keys, passwords or real student/driver personal data are included.
- [ ] Screenshots or screen recordings are attached for any mobile UI change.
- [ ] Any new dependency has a license compatible with AGPL-3.0, and the PR states what the dependency is and why it is needed.

Use a clear title in Conventional Commits style, for example `feat(api): add shuttle location endpoint`.

## 6. Requirements before a contribution is accepted

1. The contribution is your own work or properly attributed, and you have signed it off (section 4).
2. It is licensed under the project license, **AGPL-3.0-or-later**.
3. CI is green: build, tests and lint.
4. It receives the required approvals (section 7).
5. It respects user privacy: location data of riders and drivers must be handled as described in the project's data-protection notes, and the minimum data needed is collected.

## 7. Code review and approval process

1. **Triage:** a maintainer labels the PR and responds within **5 working days**.
2. **Review:** at least **one maintainer approval** is required. Changes to the public API, the database schema or authentication need **two approvals**.
3. **Feedback:** reviewers comment on the code, not the person. Authors respond to every comment by fixing the code or explaining why not.
4. **Re-review:** after changes are pushed, the author requests review again. Stale approvals are dismissed when new commits are pushed.
5. **Merge:** once approved and CI passes, a maintainer **squash-merges** the PR so `main` keeps a clean history. Authors do not merge their own PRs.
6. **Inactive PRs:** a PR with no activity for 30 days may be closed with a note. It can be reopened at any time.

## 8. Getting help

Ask questions in a GitHub Discussion or comment on the relevant issue. There are no silly questions.
