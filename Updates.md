# Updates

The desktop app checks for a newer release on its own. Once per run it asks GitHub for the latest release of this
repository. If that release is newer than the running version, the sidebar shows an **Update to vX.Y.Z** line above
the version.

Clicking it shows the release notes and a **Download and install** button. The app:

1. downloads `AlyCE-LogAnalyzer-Setup-{version}.exe`,
2. checks it against the SHA256 published with the release,
3. runs it silently.

The app closes while it installs and starts again on the new version. No admin rights are needed.

## What the app offers, by install type

| How you installed | What the app offers |
|---|---|
| Setup `.exe` | Download and install, in place |
| Portable ZIP, or a build from source | The release page only. Installing would leave the running copy on the old version. |
| Self-hosted web build (`LogAnalyzer`) | The release page only |

## Network behaviour

A check that cannot complete (offline, behind a proxy, or past GitHub's anonymous rate limit) shows nothing and is
retried later in the session.

This is the app's **only outbound network request**. To switch it off, set in `appsettings.json`:

```json
{ "LogAnalyzer": { "Updates": { "Enabled": false } } }
```

| Setting | Default | Meaning |
|---|---|---|
| `LogAnalyzer:Updates:Enabled` | `true` | Contact GitHub at all |
| `LogAnalyzer:Updates:Repository` | `gianpaoloi/AlyCE_LogAnalyzer` | Repository whose releases are read |
| `LogAnalyzer:Updates:CheckIntervalHours` | `6` | How long an answer is reused before asking again |

## Which versions are offered

- Only tags of the form `vMAJOR.MINOR.PATCH` are offered. Comparison follows SemVer precedence, so `1.10.0` beats
  `1.9.0`, and `1.3.0` beats `1.3.0-rc1`.
- GitHub's *latest release* excludes prereleases, so a `v1.3.0-rc1` release is never offered as an update. Release
  candidates do not reach users who did not ask for them.
