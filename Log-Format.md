# Log Format

The parser reads **one JSON object per line**. Each line is one log entry. Blank lines and lines that are not
JSON objects are skipped.

## Example

```json
{ "time": "2026-07-08 00:00:00.1600", "level": "WARN", "environment": "GDB_TSE10_2189", "username": "admin", "company": "0", "message": "MakeSubscriptionOptions - A FW Job has been invoked but it would be good to specify the destination input module!", "logger": "TeamSystem.AlyCE" }
```

Real samples are in [`Example-Logs/`](https://github.com/gianpaoloi/AlyCE_LogAnalyzer/tree/main/Example-Logs).

## Fields

| Field | Used for |
|---|---|
| `time` | Timestamp, used for the time filter and volume chart |
| `level` | Level filter and colour (`TRACE`/`DEBUG`/`INFO`/`WARN`/`ERROR`…) |
| `logger` | Logger tree in the Explorer and live pages |
| `message` | Message text, search, and signature grouping in Triage |
| `threadid` | Shown as the thread column when added |
| `environment` | Environment column and filter |
| `company` | Company column and filter |
| `username` | User column when added |

Fields not listed above are ignored.

## Loading

- **Folder:** every `.log` file in the folder is read.
- **ZIP:** `.log` files inside the archive are read directly.
- **Drag and drop, or Paste:** dropped files and pasted lines are appended to what is loaded.
- **Include DEBUG:** DEBUG lines are skipped unless this is ticked, to save memory.

## Troubleshooting a file that will not load

- Make sure the file is plain text, one JSON object per line.
- Check that the app can read the file (permissions, or a locked share).
- Load a smaller subset first to isolate a bad file.
- If the page says only DEBUG lines were found, tick **include DEBUG**.

See also [Troubleshooting](Troubleshooting).
