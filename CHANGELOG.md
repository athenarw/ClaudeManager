# Changelog

Newest first.

## Unreleased

- **VS Code chat names.** Rows for the VS Code extension now show the chat's title instead of "VS Code chat". The title comes from the Claude Code session transcript (`%CLAUDE_CONFIG_DIR%` or `%USERPROFILE%\.claude\projects\...\<session id>.jsonl`), whose last 1 MB always carries the current title; failing that, `custom-title.json`, then the first prompt. The session ID comes from `--resume` / `--session-id` on the agent's command line, or the `CLAUDE_CODE_SESSION_ID` environment variable.

## 2026-12-02

- **Open chat works again for the Claude desktop app.** Chat titles are read from both the Code (`claude-code-sessions`) and Cowork (`local-agent-mode-sessions`) session records. Cowork agents carry no host session ID, so they're matched by the `--resume` ID on their command line.
- **Cowork agents are labelled Cowork** instead of Claude Code.
- **Code sessions switch the desktop app to the Code view** before clicking the chat, since the Home view's sidebar only lists Cowork tasks.
- **Sidebar matching** tolerates the status word the app now appends to entries (for example "My chat Done") and entries that aren't plain buttons.
- **New console modes** `-Chats` and `-Sidebar` show what ClaudeManager sees, to diagnose Open chat.
- **Jobs panel configuration moved out of the code** into `ClaudeManager.local.json` (gitignored) or `settings.json`; `ClaudeManager.example.json` shows the format. Without configuration the panel shows a single "not configured" line. This changes behaviour: existing setups need a `ClaudeManager.local.json` to keep their Jobs panel.
- Added the README.
