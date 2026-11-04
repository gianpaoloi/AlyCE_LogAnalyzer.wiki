# AlyCE Log Analyzer — Wiki

**AlyCE Log Analyzer** reads, filters and tails structured application logs on Windows. Point it at a folder
of `.log` files, or a ZIP straight off a server, and it parses them into something you can search, chart,
group by error and watch live. It is a desktop app, not a service: the logs never leave the machine.

![Overview page](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/docs/screenshots/01-overview.png?raw=true)

## Start here

| If you want to… | Read |
|---|---|
| Install the app and open your first logs | [Getting Started](Getting-Started) |
| Know what each page does and how to filter | [User Guide](User-Guide) |
| Understand the log lines the app expects | [Log Format](Log-Format) |
| Watch an application live, without a log file | [Network Live Watch](Network-Live-Watch) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Know how updates reach you | [Updates](Updates) |
| Build it or cut a release (for maintainers) | [Build from Source](Build-from-Source) · [Release Process](Release-Process) |

## Quick links

- **Download:** [Releases](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/releases)
- **Source and issues:** [Repository](https://github.com/gianpaoloi/AlyCE_LogAnalyzer) · [Open issues](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/issues)
- **Changes by version:** [CHANGELOG.md](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/CHANGELOG.md)
- **Main README:** [README.md](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/README.md)

## Requirements at a glance

- Windows 10 version 1809 (17763) or later, or Windows 11 — x64
- No .NET runtime needed (self-contained build)
- Microsoft Edge WebView2 Runtime (bundled with Windows 11; the installer adds it when missing)

---

*Maintainer: Gianpaolo Iannetta. Found a bug or have an idea? Use the **Feedback** page inside the app, or open an
issue on GitHub.*
