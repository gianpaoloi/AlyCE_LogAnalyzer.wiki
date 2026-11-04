# Release Process

**The git tag is what makes a release.** Pushing `v1.2.3` builds release `1.2.3`. No file decides that.

The full, authoritative version of this is in the
[README](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/README.md#publishing-a-new-release). This page is
the short checklist.

## 1. Get the code onto `main`

```bash
git checkout main
git pull
```

Everything for the release must be merged. The workflow **refuses to release a tag that is not an ancestor of
`main`**.

Run the tests before tagging, so a failure shows up now rather than after the tag exists:

```bash
dotnet test LogAnalyzer.Tests/LogAnalyzer.Tests.csproj
```

## 2. Write the changelog, then set the version

Under `## [Unreleased]` in [`CHANGELOG.md`](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/CHANGELOG.md),
write what changed. That section becomes the **release notes**, so it is what users read. `set-version.ps1` warns
if it is empty.

```powershell
./set-version.ps1 1.2.3 -WhatIf    # see what would change; writes nothing
./set-version.ps1 1.2.3
git add -A
git commit -m "Set version 1.2.3"
```

The script updates the project and installer versions, the winget manifests, the README dev-build version, and cuts
*Unreleased* into `## [1.2.3] — <date>`.

Options: `-Date` (changelog date), `-NoChangelog`, `-Tag` (creates the local tag, never pushes), `-Force`.

## 3. Tag and push

```bash
git tag -a v1.2.3 -m "v1.2.3"
git push origin main
git push origin v1.2.3
```

(Or let `./set-version.ps1 1.2.3 -Tag` create the tag. It refuses to run on a dirty tree.)

## 4. Watch the workflow

The GitHub Actions release workflow builds, tests, publishes the self-contained app, creates the installer and ZIP,
writes SHA256 checksums, and creates the GitHub release. Tags containing a `-` (for example `v1.3.0-rc1`) are
published as **prereleases**.

## 5. Update winget (the one manual step)

1. Take the installer URL and its **SHA256** from the release notes.
2. Update `PackageVersion` and those two values in the three files under `winget/manifests/`.
3. Fork [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs), copy the three files to
   `manifests/t/TeamSystem/AlyCELogAnalyzer/1.2.3/`, and open a pull request. The winget bot validates it.

## If something goes wrong

A *published* release is visible to users, so prefer a new patch version over rewriting one. To retry a tag that
failed before anything was published:

```bash
git push --delete origin v1.2.3   # remove the remote tag
git tag -d v1.2.3                 # and the local one
# fix, commit to main, then tag again
```

To rehearse the pipeline, tag `v0.0.1-test`. It publishes as a prerelease. Delete the tag and release afterwards.

## Version rules

- Tags must be `v<major>.<minor>.<patch>`. The `v` is stripped for the version.
- `minor` and `patch` must be 99 or less. The build number is `major*10000 + minor*100 + patch`.
- `v1.2` and `v1.2.3.4` fail the version step. `release-1.2.3` is ignored (no `v` prefix).
