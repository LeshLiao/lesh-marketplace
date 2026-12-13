---
name: lesh-plugin-doctor
description: Check that the installed lesh-marketplace plugins are fully set up (API keys and tokens set, MCP servers connected and logged in, other setup steps done) and tell the user how to fix what is missing. If the user does not say which plugin, ask with a multi-select popup menu. Invoke with /lesh-plugin-doctor [plugin name | all].
triggers:
  - plugin doctor
  - check plugin setup
  - 檢查 plugin
  - plugin 設定檢查
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---

# Plugin doctor

Check whether the user's installed `lesh-marketplace` plugins have everything they need to work: API keys, tokens, MCP logins and other setup steps. Report what is missing and how to fix it. This skill only reads; it never changes anything.

## Step 1 — List the installed lesh-marketplace plugins

```bash
claude plugin list --json | jq -r '.[]
  | select(.id | endswith("@lesh-marketplace"))
  | .id as $id
  | ([.. | strings | scan("\\$\\{([A-Za-z_][A-Za-z0-9_]*)")[]] | unique | join(" ")) as $vars
  | "\($id)\t\(.version)\t\(.enabled)\t\(.installPath)\t\($vars)"'
```

Each line is: `id`, `version`, `enabled`, `installPath`, and the environment variables the plugin's MCP config refers to (as `${NAME}`). Only plugins from `lesh-marketplace` are listed. Every other plugin (built-in, synced, or from another marketplace) is out of scope: do not check it, do not offer it in the menu, and do not mention it in the report, even if the user has it installed.

## Step 2 — Choose which plugin to check

- If the user named a plugin (a full id, or a part of the name such as `english`), check that one. If the name matches no plugin from step 1, say it is not a `lesh-marketplace` plugin and stop. If they said `all`, check every plugin from step 1.
- If they did not say, do not guess. Use the **AskUserQuestion** tool with one **multi-select** question (`multiSelect: true`), so the user can tick several plugins at once, for example the first and the third. Its options are:
  1. `All plugins` — check every installed plugin
  2. one option per installed plugin, labelled with its name (the part of the id before `@`)

  Check every plugin the user ticked. If `All plugins` is among the ticked options, check all of them, whatever else is ticked.

  The menu holds at most four options. If more than three plugins are installed, list `All plugins` plus the first three, and say in the question that any other plugin name can be typed in.
- If only one plugin is installed, skip the menu and check it.

## Step 3 — Run the checks for each chosen plugin

### 3a. Enabled

A plugin with `enabled` false is installed but switched off. Report it and skip the other checks for it.

### 3b. API keys and tokens

For every variable name from step 1, check that it has a value, either in the current environment or in the `env` block of a settings file. Replace `NAMES` with the names, separated by spaces:

```bash
for v in NAMES; do
  if [ -n "${!v:-}" ]; then echo "$v: set"
  elif cat ~/.claude/settings.json .claude/settings.json .claude/settings.local.json 2>/dev/null \
      | jq -es --arg v "$v" 'any(.[]; ((.env // {})[$v] // "") | length > 0)' >/dev/null 2>&1
  then echo "$v: set in settings, not loaded yet (restart Claude Code)"
  else echo "$v: MISSING"; fi
done
```

Also look for `${NAME}` references outside the MCP config, and check those names the same way:

```bash
grep -rhoE '\$\{[A-Za-z_][A-Za-z0-9_]*\}' "<installPath>/hooks" "<installPath>/.mcp.json" 2>/dev/null | sort -u
```

Ignore every name that starts with `CLAUDE_` (such as the plugin root variable): Claude Code fills those in itself.

### 3c. MCP servers

```bash
claude mcp list 2>&1 | grep -F "plugin:<plugin name>:"
```

`<plugin name>` is the part of the id before `@`. Read the status at the end of each line:

- `✔ Connected`: fine.
- `! Needs authentication`: the server uses an OAuth login. The fix is to type `/mcp`, pick the server and log in.
- `✗ Failed` or anything else: the server could not be reached. If one of its variables is missing in 3b, that is the likely cause; otherwise the token may be wrong or expired, or the server is down.

A server that is listed in step 1 but absent here was not loaded: the fix is `/reload-plugins` or a restart.

### 3d. Other setup steps

Read `<installPath>/README.md` and look for setup steps that the checks above do not cover, such as a program that must be installed, a repository that must be cloned, or a token file that must exist. Check each one that can be checked with a read-only command (`command -v python3`, `test -e <path>`, `git -C <path> remote get-url origin`). If a step cannot be checked from here, list it as "check by hand" instead of guessing.

## Step 4 — Report

One table for each plugin checked:

| Check | Status | How to fix |
|---|---|---|
| `GITHUB_PERSONAL_ACCESS_TOKEN` | ✅ set | |
| MCP `heptabase` | ⚠️ needs login | Type `/mcp`, pick `heptabase`, log in |

Use ✅ for fine, ⚠️ for needs action, ❌ for missing or failed. Give a fix for every row that is not ✅, taken from the plugin's README where it has one (for a missing variable: where to get the key, and that it goes in the `env` block of `~/.claude/settings.json`, followed by a restart).

End with one line: either that every chosen plugin is fully set up, or how many items need action.

## Rules

- Never print, quote or log the value of a key or token, not even part of it. Report only `set` or `MISSING`. Do not run `env`, `printenv`, `echo $NAME` or `cat` on a settings file or token file.
- Read only. Do not edit settings files, install, update, enable or remove plugins, or start a login. Tell the user what to do instead.
- Do not edit files under `~/.claude/plugins/`.
