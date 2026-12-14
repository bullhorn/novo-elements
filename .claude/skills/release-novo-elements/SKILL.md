---
name: release-novo-elements
description: Promote novo-elements `next` to `master` and verify the automatic release. Use when someone says "release novo-elements", "promote next to master", "cut a novo-elements release", or "ship next". Opens or updates the next -> master PR with the correct title; never merges it.
---

# Release novo-elements

Promotes `next` to `master` through a PR, then verifies the release that runs automatically after the merge.

`RELEASE_PROCESS.md`, `release.config.js`, `.github/workflows/release.yml`, and `.github/workflows/pr.yaml` are the source of truth. Read them at the start. If this skill disagrees with them, they win.

**Never merge the PR.** The user merges it. Never run `gh pr merge` or call the REST merge endpoint, and never run `git push`.

## gh scope gotcha

The user's `gh` token usually has only `public_repo` scope, so `gh pr create` and `gh pr edit` fail with GraphQL `read:org` errors. Use REST through `gh api` to create and update the PR. Read-only commands (`gh api` GETs, `gh run`, `gh release view`) work normally.

## 1. Preflight

```bash
git fetch origin
git log --format='%h %s' origin/master..origin/next
git log --format='%h%n%B%n----' origin/master..origin/next   # scan bodies for BREAKING CHANGE
git merge-base --is-ancestor origin/master origin/next && echo ok || echo DIVERGED
```

- If the log is empty, say there is nothing to promote and stop.
- If the check prints `DIVERGED`, master has commits that next lacks (usually a hotfix that was never merged back). Tell the user to merge master into next first (via a PR), then stop.

Also check that the latest release run on `next` is green:

```bash
gh run list --workflow release.yml --branch next --limit 1 --json status,conclusion,headSha,displayTitle
```

If it failed, stop and tell the user. Master runs the same lint and tests before publishing, so it would fail too and nothing would release. (An in-progress run is worth mentioning but not a blocker.)

## 2. Decide the release type

Re-read `release.config.js` and `RELEASE_PROCESS.md` rather than trusting this summary. Currently:

- `breaking` type or a `BREAKING CHANGE:` footer: major
- `feat`, `refactor`: minor
- `fix`, `perf`, `chore`: patch
- `docs`, `style`, `test`, `build`, `ci`: no release
- `!` (as in `feat!:`) is not recognized and releases nothing
- A revert only patches if its body has `This reverts commit <sha>`

Take the highest level across all commits in the list. Then pick the PR title:

| Release | PR title |
| ------- | -------- |
| major | `breaking(): next` |
| minor | `feat(): next` |
| patch | `fix(): next` |

Why this matters: the repo's merge commit title is the PR title, and semantic-release analyzes it along with the other commits. A `feat(): next` title on a branch with only fixes forces an unwanted minor release (this happened with 13.10.0). Match the title to the highest commit.

Never title the PR `chore(Release): ...`. The workflow treats a HEAD commit with that prefix as a release commit and skips the fast-forward of `next`.

If no commit triggers a release, tell the user that merging will not publish to npm (docs still deploy) and ask whether to proceed. If they do, use a non-releasing title such as `docs(): next`. Warn them up front that this path needs a follow-up: the workflow only fast-forwards `next` after a `chore(Release):` commit, so after the merge master will have a merge commit that `next` lacks. A PR merging master into next is required afterwards, otherwise later preflights report `DIVERGED`. Title that PR with a non-releasing type such as `ci(): merge master into next`; a releasing type would publish an extra `-next` prerelease.

Compute the expected version from the latest stable tag on master (this excludes prerelease tags) and show it:

```bash
git describe --tags --abbrev=0 --match 'v[0-9]*' --exclude '*-*' origin/master
```

Bump that version by the release type (major, minor, or patch).

## 3. Find or create the PR

```bash
gh api 'repos/bullhorn/novo-elements/pulls?state=open&base=master&head=bullhorn:next' --jq '.[] | {number, title, html_url}'
```

Build the body from:

1. A short description: `Promote next to master; expected release X.Y.Z (type)`.
2. The commit list from step 1.
3. The checklist from `.github/PULL_REQUEST_TEMPLATE.md` (read it; do not copy from memory).
4. As the last line: `🤖 Generated with [Claude Code](https://claude.com/claude-code)`

Write the body to a scratch file with the Write tool (not a shell variable: shell state does not persist between Bash calls, and the template's backticked commands would execute inside a double-quoted string). Show the user the title and body and ask for confirmation before changing anything on GitHub.

- No open PR, create:
  ```bash
  gh api -X POST repos/bullhorn/novo-elements/pulls -f base=master -f head=next -f title='<title>' -F body=@<body-file>
  ```
- Open PR exists with the wrong title or a stale body, update:
  ```bash
  gh api -X PATCH repos/bullhorn/novo-elements/pulls/<n> -f title='<title>' -F body=@<body-file>
  ```

`-F key=@file` reads the value from the file; keep the title as `-f`.

Print the PR URL (`html_url`).

## 4. Hand off

Tell the user:

- Do not merge from here; the user merges.
- The PR needs 2 approvals.
- Merge with **Create a merge commit**, not squash and not rebase. The workflow fast-forwards `next` to `master` after the release, and that only works if `next` is an ancestor of `master`.

Then stop and wait. Continue only when the user says the PR is merged.

## 5. Verify the release

First confirm the PR is merged:

```bash
gh api repos/bullhorn/novo-elements/pulls/<n> --jq '{merged, merge_commit_sha}'
```

If `merged` is false, tell the user it is not merged yet and stop.

Then find the run for the merge. Don't just take the latest run on master: it may be an older one. The run's head SHA is the PR's merge commit, not the `chore(Release)` commit that ends up as the master tip (that one is pushed with `[skip ci]`):

```bash
SHA=<merge_commit_sha from above>
gh run list --workflow release.yml --branch master --event push --commit "$SHA" --json databaseId,status,conclusion
```

If the list is empty, the run may not have started yet; retry every 30 seconds for up to about 5 minutes, then report that no run was found.

The run can take longer than a Bash call is allowed to run (the release job has a 35 minute timeout, plus docs). Either run `gh run watch <run-id> --exit-status` with `run_in_background`, or poll about every 60 seconds until the status is `completed`:

```bash
gh run view <run-id> --json status,conclusion
```

A watch that was killed or timed out is not a failed release; check the run status before concluding anything.

On the no-release path (non-releasing title), skip the npm, git, and GitHub release checks below. Verify only that the run and its Publish Docs jobs succeeded, and remind the user about the master-into-next PR.

Otherwise, check each of these:

- **npm.** Always pass `--registry`; the local npm config points at an internal mirror.
  ```bash
  npm view novo-elements dist-tags --registry https://registry.npmjs.org
  ```
  `latest` should equal X.Y.Z. The new version can take 5 or more minutes to appear after publish, so poll every minute or so before calling it a failure.
- **Git.**
  ```bash
  git fetch origin
  git log -1 --format=%s origin/master    # expect: chore(Release): X.Y.Z [skip ci]
  git rev-parse origin/next origin/master # expect: identical
  ```
  If `next` was not fast-forwarded, the run log has a warning. Tell the user to merge master into next manually through a PR.
- **GitHub release.** `gh release view vX.Y.Z`
- **Docs.** The Publish Docs jobs in the same run are green, and `curl -sI https://bullhorn.github.io/novo-elements/docs/` returns 200.

If a step fails, point the user to the recovery section of `RELEASE_PROCESS.md`: delete the tag, revert the `chore(Release)` commit on master, then use **Run workflow**, not **Re-run jobs**. Do not run the recovery steps yourself without being asked.

## 6. Final output

Report:

- Version: X.Y.Z
- Release: https://github.com/bullhorn/novo-elements/releases/tag/vX.Y.Z
- Next step: in the novo repo, run `/bump-novo-elements X.Y.Z`
