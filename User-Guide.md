# User Guide

The sidebar groups the pages in two:

- **File analysis** — logs already written to disk: Overview, Explorer, Triage.
- **Live watch** — events arriving as you look: File Live Watch, Network Live Watch.

Plus the **Browse…** file dialog, the **Quick Start** page and the **Feedback** page.

---

## Overview — is anything wrong?

The landing page after a load. It shows how many entries came in, from how many files, across how many
environments and loggers, and how many are errors or warnings. Below that, log volume is stacked by level over the
whole time span, with errors and warnings on their own axis so a spike stands out.

![Overview](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/docs/screenshots/01-overview.png?raw=true)

## Explorer — every line, filterable

The full table.

- **Search** the message text.
- **Filter** by level, environment, company or time from the column headers.
- **Add columns…** to show optional columns such as correlation id, user or thread.
- **Log volume chart:** drag across the bars to restrict everything below to that period. Click a level in the
  legend to drop it. Hover a bar for exact counts.
- Click any row to open the full entry: all fields, the complete message and stack trace, and copy buttons.

**Download** exports what you are currently looking at — with filters applied — as CSV or in the original log format.

![Explorer](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/docs/screenshots/02-explorer.png?raw=true)

## Triage — group the noise

The same errors and warnings, collapsed by message **signature** rather than listed one by one. Volatile parts of a
message (ids, GUIDs, paths, durations, numbers, quoted values) are masked before grouping, so one bug that fired 153
times is one row. Rows are ordered by how often each occurred. Click a row to expand the occurrences behind it.

This is usually the fastest way into an unfamiliar log: read fifteen rows instead of fifteen thousand.

![Triage](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/docs/screenshots/03-triage.png?raw=true)

## File Live Watch — tail a file as it is written

Follow a log while it grows, on a local path or a UNC share.

- Tick **from start** to read the existing contents first.
- The same column filters apply to the tail, so you can watch only errors from one environment.
- Untick **auto-scroll** to freeze the view on the lines shown. The tail keeps reading and buffering in the background,
  and a **Show N new lines** button catches you up. This lets you click a row without it sliding away.

![File Live Watch](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/docs/screenshots/04-live-watch.png?raw=true)

## Network Live Watch — no file at all

Receives log events pushed over UDP from NLog's `NLogViewer` target. Useful when the log sits on a machine you cannot
reach, rotates away quickly, or the interesting run lasts thirty seconds. Full setup in
[Network Live Watch](Network-Live-Watch).

## Browse… — pick a file instead of typing a path

A filesystem browser: drives, then folders, then files with size and modified date, newest first.

- **Add to favorites** pins folders you use often. Favorites, and the paths you have typed before, are remembered
  between runs.
- Right-click a file to open it straight away.
- Local paths and UNC shares both work, because the browser runs on the same machine that reads the logs.

**Shortcut:** in Windows Explorer, right-click any `.log` file and choose **Open with AlyCE Log Analyzer**. The
installer adds this entry.

![Browse dialog](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/blob/main/docs/screenshots/06-file-browser.png?raw=true)

## Pasting log lines

Copy some JSON log lines from anywhere (a file, a ticket, a chat) and press **Ctrl+V** on a page with the load
panel, outside a text field, or click **Paste**. The lines are appended to what is loaded, under a
`clipboard-HHmmss` source name.

## Filtering rules

- Multiple filters combine (AND).
- Filters persist when you switch tabs.
- The volume chart always reflects the filters currently applied.

## Exporting

**Download** writes what you see (filters applied) to CSV or as original `.log` lines. A Network Live Watch capture
exported this way can be loaded again on Overview or Explorer like any other log.

## Quick Start and Feedback

- **Quick Start** — in-app documentation of the log format and the workflow. Its text is read from
  `README-HOW-TO.txt` shipped with the app.
- **Feedback** — builds a new GitHub issue pre-filled with your text, labelled `enhancement` or `bug`. Nothing is sent
  from the app; the issue is created only when you press **Submit new issue** on GitHub. For a bug, the report can
  include machine details (Windows version, CPU architecture, .NET runtime, memory, culture, local time). Untick
  them if you prefer. The user name, computer name and file paths are never included.
