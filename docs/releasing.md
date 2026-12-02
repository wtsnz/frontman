# Releasing

Read when cutting a release.

A release is a `vX.Y.Z` Git tag on `main` and a GitHub release with that version's CHANGELOG
notes. Applications install a tag with `{:frontman, github: "wtsnz/frontman", tag: "vX.Y.Z"}`.
Nothing is published to Hex.

## Choose the version

Frontman follows [Semantic Versioning](https://semver.org). Before 1.0, a breaking change bumps
the minor version (0.1.0 to 0.2.0) and anything else bumps the patch version (0.1.0 to 0.1.1).
Use a suffix such as `0.2.0-rc.1` for a prerelease. The workflow marks those as prereleases on
GitHub.

## Prepare the release

Open a pull request that:

1. Sets `version` in `mix.exs`.
2. Moves the entries under `## Unreleased` in `CHANGELOG.md` into a new `## X.Y.Z (YYYY-MM-DD)`
   section below it, leaving `## Unreleased` empty.
3. Updates the `tag: "vX.Y.Z"` install snippets in `README.md` and `docs/setup.md`.

Check it before you merge:

```sh
scripts/release-notes X.Y.Z
```

The script fails if `mix.exs`, the install snippets or the CHANGELOG don't match the version.
Otherwise it prints the release notes.

## Tag it

After the pull request merges, tag the merge commit and push the tag:

```sh
git checkout main && git pull
git tag -a vX.Y.Z -m vX.Y.Z
git push origin vX.Y.Z
```

The [Release workflow](../.github/workflows/release.yml) runs the full CI checks against the
tag, confirms the tag is on `main`, runs `scripts/release-notes`, and creates the GitHub release.
If any step fails, no release is created. Delete the tag with
`git push origin :refs/tags/vX.Y.Z && git tag -d vX.Y.Z`, fix the problem in a new pull request,
and tag again.

## Update applications

Bump the `tag:` in each application's `mix.exs` and run `mix deps.update frontman`.
The [starter](https://github.com/wtsnz/frontman_starter) pins a tag the same way.
