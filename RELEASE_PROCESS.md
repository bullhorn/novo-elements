# Release Process

[Bullhorn Developer Branch Ops](https://bullhorn.atlassian.net/wiki/x/IAAFTg)

## Automatic

The [release action](https://github.com/bullhorn/novo-elements/actions/workflows/release.yml) runs automatically
on every push to **master** and **next**. semantic-release looks at every commit since the last release on that
branch; if any has a releasing type (see table below), it publishes, otherwise nothing happens. PR titles are
linted, so the PR title (the squash or merge commit) normally decides, but conventional commit messages inside a
merge-commit PR also count. On master that includes everything merged from next since the last stable release.
The release job runs lint and tests before publishing, so a push whose lint or tests fail does not release.

Merging the `next` -> `master` PR releases master, as does any other releasing commit pushed to master
(e.g. a `fix:` hotfix). After a master release, next is fast-forwarded to master. If next has commits master
doesn't (the usual case after a hotfix pushed to master), the fast-forward is skipped with a warning and master must
be merged into next manually, so next gets the fix and the version bump.

The action can still be run manually for a Dry Run, to retry a failed release, or to release beta/maintenance
branches.

semantic-release pushes the git tag (and on master the release commit) before `npm publish`. If the npm publish
step fails, a plain re-run releases nothing. To recover, delete the tag for that version
(`git push origin :refs/tags/vX.Y.Z`); on master also revert the `chore(Release)` commit (otherwise the changelog
gets a duplicate entry); then start the release workflow manually (Run workflow) on that branch, not "Re-run jobs",
or publish manually (see below). Dry Run checks npm auth (the OIDC exchange) but never runs `npm publish`.

Commits pushed to master that change only CI or docs should use `ci:` or `docs:` (no release). `chore:` publishes a patch.

npm publishing uses npm trusted publishing (OIDC) from `release.yml`; there is no npm token secret.

- **master**: stable release (e.g. `13.7.0`). Pushes a `chore(Release): x.y.z [skip ci]` commit to master
  that bumps the version in every `package.json`
  (see [tools/release/bump-version-files.js](tools/release/bump-version-files.js)) and updates `CHANGELOG.md`,
  then publishes to npm on the `latest` tag.
- **next** / **beta**: prerelease (e.g. `13.7.0-next.1`). Publishes to npm on the `next` / `beta` tag.
  No commit is pushed; only the git tag.

Master releases also create a [GitHub Release](https://github.com/bullhorn/novo-elements/releases) with the
generated notes. Prereleases do not.

The demo site is published to GitHub Pages on master after the release job succeeds (whether or not a version
was published). If lint/tests or the release job fail, docs are not published. The release job calls the
[publish docs workflow](https://github.com/bullhorn/novo-elements/actions/workflows/publish-docs.yml), which
builds from the tip of master (including the release commit if there was one). This is skipped for prereleases
and dry runs. If the docs job fails, the npm release is unaffected; re-run the failed job or run the publish
docs workflow manually on master.

Check **Dry Run** to see the next version and release notes without publishing, tagging, or pushing.

The version is decided by semantic-release from commit messages since the last release:

| Commit type                                    | Release |
| ---------------------------------------------- | ------- |
| `breaking()` or a `BREAKING CHANGE:` footer    | major   |
| `feat()`, `refactor()`                         | minor   |
| `fix()`, `perf()`, `chore()`                   | patch   |

Other types (`docs`, `style`, `test`, ...) do not trigger a release.

Don't use `!` (e.g. `feat!:`); it is not recognized and releases nothing. Use `breaking(...)` or a
`BREAKING CHANGE:` footer.

A revert releases a patch only when the commit message includes `This reverts commit <sha>`.

The action pushes to master and next with `secrets.API_TOKEN_GITHUB`, which must belong to a repo admin to
bypass branch protection.

### Manual (if automatic fails)

    # Update the version in package.json, package-lock.json, projects/novo-elements/src/package.json,
    #   projects/novo-examples/package.json, projects/schematics/package.json, tools/vitest-builder/package.json
    # Add an entry to CHANGELOG.md
    # npm test
    # npm run lint
    # npm run build:ci
    # Commit, then tag the commit as vX.Y.Z and push the commit and tag
    # cd dist/novo-elements && npm publish (requires a maintainer npm login with 2FA)
    # Merge master into next
