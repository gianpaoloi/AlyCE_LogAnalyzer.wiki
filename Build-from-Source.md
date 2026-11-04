# Build from Source

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- MAUI workload for Windows: `dotnet workload install maui-windows`

## Projects

| Project | Target | Description |
|---|---|---|
| `LogAnalyzer.Maui` | `net10.0-windows10.0.19041.0` | **Main**: Windows desktop app (MAUI + Blazor Hybrid) |
| `LogAnalyzer.Core` | `net10.0` | Shared logic, log parsing and the whole UI |
| `LogAnalyzer` | `net10.0` | Alternative Blazor Server variant (self-hosted web app) |
| `LogAnalyzer.Tests` | `net10.0` | Unit tests for `LogAnalyzer.Core` |

Every page lives in `LogAnalyzer.Core`, so the desktop app and the web host look the same: they are two hosts around
one set of Blazor components.

## Run in development

```powershell
cd LogAnalyzer.Maui
dotnet run -f net10.0-windows10.0.19041.0
```

## Run the tests

```powershell
dotnet test LogAnalyzer.Tests/LogAnalyzer.Tests.csproj
```

The release workflow runs the same tests and will not publish if they fail.

## Build a release package locally

```powershell
cd LogAnalyzer.Maui
.\create-release-package.ps1
# Output ZIP is placed in .\dist\
```

To reproduce the exact release artifacts (installer and ZIP from one publish), see the
[README](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/README.md#reproduce-the-release-artifacts-locally).
The installer needs [Inno Setup 6](https://jrsoftware.org/isinfo.php).

## Versions in a dev build

A local build has no tag to read its version from, so it shows the `ApplicationDisplayVersion` fallback in
`LogAnalyzer.Maui.csproj`, together with the commit it was built from. That is how to tell a dev build from a
released one. See [Release Process](Release-Process) for how versions are set.
