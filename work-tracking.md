# Work tracking

How work is requested, tracked and shipped. Applies to every Edgepiece repo.

## Principles
- Every change starts from an issue.
- Work that surfaces mid-task becomes a new issue. It does not grow the current PR.
- One issue, one branch, one PR. A PR is one atomic change that is safe to release on its own.
- Small and frequent. Target review turnaround is 1 to 2 days. A larger change is split into sub-issues.

## Where things live
- Issues live in the repo that owns the work.
- One org-level GitHub Project, "Edgepiece", shows issues from all repos.
- Issues reach the Project in one of two ways. GitHub's free plan allows one auto-add workflow per project, and it covers `edgepiece-storefront`. In every other repo the issue is added when it is filed: `gh issue create --project Edgepiece` (or the Projects field in the web form).
- Requests between teams (for example, to Platform) are issues in the owning team's repo.
- Product slices (see [business.md](business.md)) are parent issues. Their pieces are sub-issues.

## Issues
- Type: Bug, Feature or Task (GitHub issue types).
- Title states the outcome in plain language.
- Body gives the context and the acceptance criteria: how we know it is done.
- An unrelated problem found during other work gets its own issue, linked to the current one. It is not fixed in place.

## Project statuses
| Status | Meaning |
|---|---|
| Todo | Captured. Not started. |
| In Progress | A branch or an open PR exists. |
| Done | Merged and the issue is closed. |

## Branches and pull requests
- Branch from `main`: `<type>/<issue-number>-short-description`, where `<type>` is a conventional commit type (`feat`, `fix`, `docs`, `ci`, `chore`, and so on). Example: `feat/12-add-dependabot`. Short-lived.
- PR title is a conventional commit (`type(scope): description`). It becomes the squash commit message, and release automation reads it. The `pr-title / check` check enforces the format.
- PR body links the issue with `Closes #<number>`.
- Required checks must pass before merge. Direct pushes to `main` are blocked where branch protection is enabled.

## Done
Merged, checks green, issue closed, and released if the change affects a released artifact.

## Releases
Merging to `main` releases automatically (semantic-release). Release notes are generated from commit titles.
