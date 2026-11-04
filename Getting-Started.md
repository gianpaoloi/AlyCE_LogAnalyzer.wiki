# Getting Started

## 1. Install

**Recommended: the installer.** Download `AlyCE-LogAnalyzer-Setup-{version}.exe` from the
[Releases](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/releases) page. It installs per user (no admin rights),
adds Start-menu entries, and installs the WebView2 runtime if it is missing.

**Portable: the ZIP.** Download `AlyCE-LogAnalyzer-{version}-win-x64.zip`, extract it anywhere and run
`Launch.bat`. Nothing is installed and nothing is written to the registry. The WebView2 runtime must already be
present. Useful on locked-down machines, network shares or USB sticks.

> winget (`winget install TeamSystem.AlyCELogAnalyzer`) is **work in progress** — it works only once the manifest
> has been accepted into the winget community repository.

## 2. Open your first logs

1. Launch the app. The **Load files** panel is on the Overview page.
2. Either type a folder path (local or `\\server\share`) and press **Load**, or use **Browse…** to pick one.
   You can also drag `.log` files or a `.zip` onto the drop zone.
3. Tick **include DEBUG** only if you need debug lines — they use much more memory.
4. Wait for the progress bar (`parsing N / M files`, then `sorting and computing statistics`).

Once the load succeeds the panel collapses to a one-line summary, and the screen is left for the logs.

> Want something to play with? The repository ships sample logs in
> [`Example-Logs/`](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/tree/main/Example-Logs). Load that folder and
> the screenshots in the README reproduce.

## 3. Next steps

- Read the [User Guide](User-Guide) for what each page does.
- Check [Log Format](Log-Format) if your files do not load as expected.
- Set up [Network Live Watch](Network-Live-Watch) to watch an application without a file.

The built-in **Quick Start** page (in the sidebar) has the same workflow and format notes, so you can work offline.
