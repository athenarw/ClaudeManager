# ClaudeManager

A Task-Manager-style window for every Claude process on a Windows PC: Claude Code agents, the scripts they start, the Claude desktop app, and leftover orphan processes. It shows what each one is using and lets you end it or jump straight to the chat that's running it.

## What it shows

ClaudeManager scans the whole Windows process table, not just one folder or session, and sorts what it finds into:

| Type | What it is |
| --- | --- |
| **Claude Code** | An agent (`claude.exe`, or node running claude-code) started from a terminal, the VS Code extension, the Claude desktop app or the SDK |
| **Cowork** | An agent running a Cowork task in the Claude desktop app |
| **Script** | Anything an agent started (python, node, PowerShell, cmd, git, MCP servers...), at any depth |
| **Claude Desktop** | The desktop app and its helper processes |
| **Orphan** | A process whose parent has exited but whose command line points at Claude (optionally also any interpreter whose parent has exited) |

For each process it shows CPU %, memory, disk I/O, threads, uptime and the full command line. You can **End Task** or **End Process Tree** from the toolbar, the right-click menu or the Delete key.

## Open chat

Every agent and script row has an **Open chat** button that jumps to the chat running it:

- **VS Code extension:** opens the session through the extension's own `vscode://` link.
- **Claude desktop app:** brings the app forward and clicks the chat in its sidebar using Windows UI Automation. For Claude Code sessions it switches the app to the Code view first. If it can't find the entry, it just brings the app forward and says so in the status bar.
- **Terminal / CLI:** brings forward the terminal window the agent runs in.

Scripts open the chat of the agent that started them. Chat names come from the desktop app's own session records and, for VS Code chats, from the Claude Code session transcript in `%USERPROFILE%\.claude\projects` (or `%CLAUDE_CONFIG_DIR%`). Both are only read, never changed.

## Jobs panel (optional)

The panel at the bottom ("Show jobs") shows whether your automated jobs ran today and how they ended. It's re-read every 30 seconds: errors and stale runs show in red, "not run today" in amber.

Each job appends one JSON line per start and end to a shared status file, for example:

```json
{"ts":"2026-01-01T08:00:00-08:00","job":"morning-report","event":"end","status":"ok","source":"scheduled","summary":"3 items","counts":{"items":3}}
```

`status` is one of `ok`, `error`, `partial` or `skipped`. A start with no matching end within two hours shows as stale.

To set it up, copy `ClaudeManager.example.json` to `ClaudeManager.local.json` next to the script or exe and edit it:

| Key | Meaning |
| --- | --- |
| `statusFile` | Path of the JSON-lines status file. Environment variables such as `%USERPROFILE%` are expanded. |
| `jobs` | Job names expected every day. Leave it out to show every job found in the file. |
| `recursiveDesktopLog` | Optional path of a Recursive Desktop `layout.log`, shown as an extra row. |

`ClaudeManager.local.json` is gitignored, so your paths stay on your machine. Without it, the panel shows one "not configured" line.

## Running it

- **`ClaudeManager.exe`:** a self-contained launcher with the script and icon built in. It runs one window at a time; launching it again brings the existing window forward.
- **`ClaudeManager.cmd`:** double-click to run the script directly with no console window.
- **`powershell -ExecutionPolicy Bypass -File ClaudeManager.ps1`:** run from a terminal.

Requires Windows 10 or 11 and Windows PowerShell 5.1, which comes with Windows. Nothing to install.

### Console modes

| Switch | Does |
| --- | --- |
| `-List` | Print the process table and exit |
| `-Jobs` | Print the Jobs panel and exit |
| `-Chats` | For each agent, show the session IDs it carries and whether a desktop chat matched (to diagnose blank chat names) |
| `-Sidebar` | List the desktop app's sidebar entries and view switches that Open chat can click (to diagnose Open chat) |
| `-Theme Light\|Dark` | Force the theme for this run |
| `-RefreshSeconds N` | Refresh interval (default 3) |
| `-Screenshot file.png` | Save a picture of the window and exit (for testing) |

Light or dark theme follows Windows on first run; the **Dark mode** checkbox choice is remembered in `%APPDATA%\ClaudeManager\settings.json`.

## Building the exe

The exe contains a copy of the script as it was at build time, so rebuild after editing `ClaudeManager.ps1`:

```
powershell -ExecutionPolicy Bypass -File build\Build.ps1
```

It uses the C# compiler that ships with Windows (.NET Framework 4.x). Add `-NewIcon` to redraw the icon.

## Notes

- Open chat relies on the Claude desktop app's sidebar and session records, which can change between app versions. If it stops finding chats, `-Chats` and `-Sidebar` show what it sees.
- ClaudeManager is not affiliated with Anthropic.
