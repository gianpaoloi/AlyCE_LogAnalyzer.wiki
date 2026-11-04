# Troubleshooting

## The app will not start

- Make sure you are on Windows 10 version 1809 (build 17763) or later, or Windows 11, on x64.
- Extract the ZIP to a folder with a shorter path.
- As a last resort, run it as administrator.

## "WebView2 Runtime required" or "Couldn't find a compatible WebView2 Runtime"

The Microsoft Edge WebView2 Runtime is missing. The app's interface runs inside it.

- Answer **Yes** to the message to open the download page, or get the **Evergreen Standalone Installer (x64)** from
  [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).
- It installs without administrator rights and needs no reboot.
- Re-running `Setup.exe` also installs it automatically.
- Corporate machines may block the download. Ask IT for "Microsoft Edge WebView2 Runtime", a standard Microsoft
  component.

## Logs will not load

- Check the files are plain text, one JSON object per line. See [Log Format](Log-Format).
- Check the app has read access to the files and folder.
- Try a smaller subset of files to find the one causing trouble.

## Live watch shows nothing

- **File Live Watch:** check the path, and that the file is still being written. Tick **from start** to read the
  existing contents.
- **Network Live Watch:** see [If nothing appears](Network-Live-Watch#if-nothing-appears).

## Slow performance

- Close other applications to free memory.
- Hide columns you do not need.
- Filter to a smaller time range.

## Where is my version?

The version is shown at the bottom of the navigation sidebar. Click it to copy the exact version and commit. Please
include that in any bug report.

## Reporting a problem or asking for a feature

- In the app, open **Feedback**. It builds a GitHub issue pre-filled with your text.
- Or open an issue directly: [Issues](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/issues).

A good bug report includes the app version, the page you were on, steps to reproduce, what you expected and what
happened.
