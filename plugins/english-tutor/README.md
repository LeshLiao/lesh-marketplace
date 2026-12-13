# english-tutor

Claude Code plugin for the [english-tutor](https://github.com/LeshLiao/english-tutor) project. Bundles the skills that check English sentences and record mistakes through the `english-practice` MCP server.

Since 1.2.0 the plugin is self-contained: it ships the `english-practice` MCP connection (`.mcp.json`, Streamable HTTP to the Lightsail deployment) and the `UserPromptSubmit` hook, so every project on every machine gets the same behaviour. The server and backend code live in the english-tutor repo.

## Install

```bash
claude plugin marketplace add LeshLiao/lesh-marketplace     # once, if not already added
claude plugin install english-tutor@lesh-marketplace
```

Then give Claude Code the API key of the deployed MCP server. `.mcp.json` expands `${ENGLISH_PRACTICE_API_KEY}`, so put it in `~/.claude/settings.json` (not in git):

```json
{ "env": { "ENGLISH_PRACTICE_API_KEY": "<API_KEY from /home/ubuntu/sourceCode/english-tutor/.env on the server>" } }
```

Restart Claude Code. `/mcp` should show `plugin:english-tutor:english-practice` connected. Tool names carry the plugin prefix: `mcp__plugin_english-tutor_english-practice__save_sentence` etc.

If you still have a project-level `english-practice` server registered (`claude mcp list`), remove it with `claude mcp remove english-practice`, otherwise the tools appear twice.

## Hook

`hooks/hooks.json` registers `hooks/check_english.py` on `UserPromptSubmit`. For every prompt that looks like an English sentence (4–300 words, no CJK, no code, no secrets, not a `/` or `!` command) it spawns a background `claude -p` that checks the sentence and saves it with `source = hook` **only when it contains at least one mistake** (correct sentences are not saved by the hook; the `english-check` skill still saves them), and prints a one-line `✨ English hook: analysing in background: …` notice. Logs go to `~/.claude/english-tutor-hook/logs/` (override with `ENGLISH_HOOK_LOG_DIR`). It never blocks the conversation.

Each run's outcome is written to `logs/last-run.json`. When a run fails for a technical reason (not logged in, MCP server unreachable, rate limit, non-zero exit), the next `✨` notice adds a `⚠ previous run failed: …` line pointing at the child log, so a silent failure is visible in the conversation.

### Background login (recommended)

The background `claude -p` is a separate detached process: it cannot reuse the interactive session's in-memory login and has to read and refresh the stored credentials itself. On a stale access token, a rotated refresh token, or a locked macOS Keychain it fails with "not logged in" while the chat keeps working. Give it its own long-lived token instead, once per machine:

```bash
claude setup-token                                   # prints a long-lived OAuth token (needs a Claude subscription)
mkdir -p ~/.claude/english-tutor-hook
printf '%s' '<token>' > ~/.claude/english-tutor-hook/token
chmod 600 ~/.claude/english-tutor-hook/token
```

When that file exists the hook passes its content to the child as `CLAUDE_CODE_OAUTH_TOKEN` (only for the background run; your interactive login is untouched). Without the file the child uses the normal session login as before. Override the path with `ENGLISH_HOOK_TOKEN_FILE`. The child log header shows which one was used (`auth: token file` or `auth: session login`).

## Update

```bash
claude plugin marketplace update lesh-marketplace
claude plugin update english-tutor@lesh-marketplace
```

## Skills

| Command | What it does |
|---|---|
| `/english-tutor:english-check <sentence>` | Calls `list_error_types` and `get_recent_mistakes`, finds and classifies every mistake (reusing existing category names), saves the sentence with `save_sentence` (`source: skill`; correct sentences are saved too, with no errors), replies in a fixed 原句 / 修正 / 說明 / 錯誤 format, and flags error types the user repeated recently（最近第 N 次）. |
| `/english-tutor:english-stats [period]` | Calls `get_error_stats` (optionally for "this week", "last 30 days", …) and shows a table of error types, counts and one latest example each, plus a one-line focus suggestion. |
| `/english-tutor:english-review [error_type] [count]` | Calls `search_sentences`, shows a few past wrong sentences for the user to rewrite, then grades the rewrites against the stored corrections. |
| `/english-tutor:english-new <word>` | Explains a new vocabulary word (part of speech + 繁體中文 meaning), writes two very simple example sentences with translations, and saves it with `save_vocabulary`. Saved words appear on the dashboard's 單字 page (`/vocabulary`); saving the same word again updates it. |

Checking rules shared by the hook and the skills: only real grammar, spelling and word-choice mistakes are reported; **capitalization is never checked** (lowercase `i` or a lowercase sentence start is left as-is and not counted as an error). **The hook also never checks punctuation** (a missing comma or final period is left as-is); the `english-check` skill still reports punctuation mistakes.

MCP tools used (all prefixed `mcp__plugin_english-tutor_english-practice__`): `list_error_types`, `save_sentence`, `get_error_stats`, `search_sentences`, `get_recent_mistakes`, `save_vocabulary`. `search_vocabulary` lists saved words on request, and `dismiss_sentence` is called directly when the user says a record was a false positive; no skill is needed.

## Layout

```
english-tutor/
├── .claude-plugin/plugin.json
├── .mcp.json                 # english-practice over Streamable HTTP, key from ${ENGLISH_PRACTICE_API_KEY}
├── hooks/
│   ├── hooks.json            # UserPromptSubmit → check_english.py
│   └── check_english.py
├── skills/
│   ├── english-check/SKILL.md
│   ├── english-stats/SKILL.md
│   ├── english-review/SKILL.md
│   └── english-new/SKILL.md
└── README.md
```

## Changelog

- **1.3.0** (2026-12-13): renamed the plugin from `english-tutor-plugin` to `english-tutor`. Skills are now invoked as `/english-tutor:<skill>`, MCP tools are prefixed `mcp__plugin_english-tutor_english-practice__`, and the install ID is `english-tutor@lesh-marketplace`; uninstall the old plugin and install the new one.
- **1.2.6** (2026-12-05): new skill `english-new` for learning a vocabulary word (two simple example sentences, saved with `save_vocabulary`). Requires an english-tutor deployment with the vocabulary tools.
- **1.2.4** (2026-11-15): the `UserPromptSubmit` hook no longer saves correct sentences; only sentences with at least one mistake are stored.
- **1.2.3** (2026-11-15): the `UserPromptSubmit` hook no longer checks punctuation (only grammar, spelling and word choice).
- **1.2.2** (2026-11-15): hook prompt and `english-check` never flag capitalization; `english-review` grades rewrites case-insensitively.
- **1.2.1** (2026-11-08): point the `english-practice` MCP connection at the new Tokyo Lightsail IP.
- **1.2.0** (2026-11-02): ship the `english-practice` MCP connection (`.mcp.json`, HTTP to Lightsail, key via `${ENGLISH_PRACTICE_API_KEY}`) and the `UserPromptSubmit` hook; skills switch to the plugin-prefixed tool names.
- **1.1.0** (2026-11-02): `english-check` now calls `get_recent_mistakes` and flags repeated error types; new skills `english-stats` and `english-review`. Requires the step-07 MCP tools.
- **1.0.0** (2026-11-02): initial release with `english-check` (moved out of the english-tutor repo's `.claude/skills/`).
