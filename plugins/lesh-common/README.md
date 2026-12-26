# lesh-common

Personal Claude Code plugin by Lesh Liao. Bundles everyday skills, one agent, and three MCP servers (Heptabase, Context7, GitHub).

## Install from Github

```bash
claude plugin marketplace add LeshLiao/lesh-marketplace
claude plugin install lesh-common@lesh-marketplace
```

# After install:
   /Users/yourname/.claude/plugins/marketplaces/lesh-marketplace

Restart Claude Code afterwards. Plugins and skills load at session start.

## Contents

### Skills

| Command | What it does |
|---|---|
| `/lesh-common:app-navigation-graph [project path]` | Analyzes an app codebase (any platform) and writes `docs/navigation/APP_NAVIGATION_MAP.md` (Mermaid navigation flowchart) and `APP_NAVIGATION_DETAILS.md` (screen inventory, every edge with file references, conditional routes, unresolved paths). Read-only; never edits app source. |
| `/lesh-common:create-github-issue <problem>` | Investigates the problem in the codebase first (root cause + solution), then creates a concise GitHub issue. Asks which repo via popup menu if not specified. |
| `/lesh-common:git-simple-commit` | Reads the git diff and commits with a simple English message: one line for small changes, up to three lines for larger ones. |
| `/lesh-common:note-to-heptabase <memo>` | Writes the memo as a Heptabase card, places it on the "Note" whiteboard, applies every existing tag that fits, and embeds a relevant image (found online or supplied by the user) self-hosted in `LeshLiao/heptabase-assets` with a source caption. |
| `/lesh-common:update-lesh-installed-plugins` | Refreshes all marketplaces and updates every installed plugin to its latest version, then reminds you to type `/reload-plugins`. Slash-command only. |
| `/lesh-common:lesh-plugin-doctor [plugin \| all]` | Checks that the installed `lesh-marketplace` plugins are fully set up: API keys and tokens set, MCP servers connected and logged in, other README setup steps done. Shows a multi-select popup menu if no plugin is named. Read-only; never prints key values. |
| `/lesh-common:proj-version-update [component] [version]` | Keeps a small version badge next to a web project's homepage title, with the last-updated time shown in a tooltip. In a monorepo it tracks two versions, the web component and the backend, adds a `version.json` and `GET /api/v1/version` to the backend, and shows both in the tooltip. First run adds the badge and a version rule to `CLAUDE.md`; later runs bump the last number (or set the version you name). |
| `/lesh-common:taichung-weather-call-agent` | Manually runs the `taichung-weather` agent in a forked context. Slash-command only; the model never auto-invokes it. |

### Agent

- **taichung-weather**: reports today's weather for Taichung, Taiwan. Triggers on questions like "台中今天天氣" or "Taichung weather today". Uses web search only, runs on Haiku.

### MCP servers

- **context7**: `https://mcp.context7.com/mcp` (HTTP). Up-to-date library docs and code examples for any framework. No login needed; ask Claude to "use context7" when you want current API docs. Optional: an API key from context7.com raises rate limits, added as a `CONTEXT7_API_KEY` header in `.mcp.json`.
- **heptabase**: `https://api.heptabase.com/mcp` (HTTP). Needed by `note-to-heptabase`.
  On first use run `/mcp` and complete the OAuth login. Open the auth link in Edge:

  ```bash
  open -a "Microsoft Edge" "<auth url>"
  ```
- **github**: `https://api.githubcopilot.com/mcp/` (HTTP). Official GitHub MCP server — repos, issues, PRs, code search, etc. Needed by `create-github-issue`. Authenticates with a personal access token (the `/mcp` OAuth login does not work for this server): create one at https://github.com/settings/tokens (classic: `repo` scope; fine-grained: Issues read/write, Contents read, Metadata read) and add it to `~/.claude/settings.json` (not in git):

  ```json
  { "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "<your token>" } }
  ```

## Layout

```
lesh-common/
├── .claude-plugin/plugin.json   # manifest (name, version, author)
├── .mcp.json                    # heptabase + context7 + github MCP servers
├── agents/taichung-weather.md
├── skills/
│   ├── app-navigation-graph/SKILL.md
│   ├── create-github-issue/SKILL.md
│   ├── git-simple-commit/SKILL.md
│   ├── note-to-heptabase/SKILL.md
│   ├── lesh-plugin-doctor/SKILL.md
│   ├── proj-version-update/SKILL.md
│   ├── taichung-weather-call-agent/SKILL.md
│   └── update-lesh-installed-plugins/SKILL.md
└── README.md
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name`, `description`, and optional `version` / `triggers` frontmatter.
2. Bump `version` in `.claude-plugin/plugin.json` and add a dated changelog entry: `- **x.y.z** (YYYY-MM-DD): what changed.`
3. Run `claude plugin validate .` from the marketplace root.
4. Reinstall or update the plugin, then restart Claude Code.

## Publish to GitHub

The git repository is the **marketplace root** (`~/sourceCode/marketplace/lesh-marketplace`), not this plugin folder. Claude Code registers a marketplace by repo, and it must find `.claude-plugin/marketplace.json` at the repo root.

### First-time push

1. Create an empty repo on GitHub named `lesh-marketplace` under the LeshLiao account. Do not add a README, .gitignore, or license there.

   ```bash
   open -a "Microsoft Edge" "https://github.com/new"
   ```

2. Initialise git at the marketplace root and make the first commit:

   ```bash
   cd ~/sourceCode/marketplace/lesh-marketplace
   git init -b main
   printf '.DS_Store\n' > .gitignore
   git add .
   git commit -m "Initial marketplace: lesh-common 1.2.0"
   ```

3. Connect the remote and push. This machine reaches the LeshLiao account through the SSH alias `github_Lesh`, so use that host instead of `github.com`:

   ```bash
   git remote add origin git@github_Lesh:LeshLiao/lesh-marketplace.git
   git push -u origin main
   ```

4. Register the GitHub marketplace in Claude Code and install the plugin:

   ```bash
   claude plugin marketplace add LeshLiao/lesh-marketplace
   claude plugin install lesh-common@lesh-marketplace
   ```

   If the repo is private, `claude plugin marketplace add` needs git access to it. Because the SSH alias is not `github.com`, use the explicit SSH URL instead:

   ```bash
   claude plugin marketplace add git@github_Lesh:LeshLiao/lesh-marketplace.git
   ```

5. Restart Claude Code. Check with `/plugin` that lesh-common is listed and enabled.

### Publishing an update

1. Edit the plugin, then bump `version` in `.claude-plugin/plugin.json` and add a dated changelog line below (`- **x.y.z** (YYYY-MM-DD): ...`).
2. Validate, commit, and push:

   ```bash
   cd ~/sourceCode/marketplace/lesh-marketplace
   claude plugin validate .
   git add .
   git commit -m "lesh-common 1.x.0: <what changed>"
   git push
   ```

3. Pull the new version into Claude Code and restart:

   ```bash
   claude plugin marketplace update lesh-marketplace
   claude plugin update lesh-common@lesh-marketplace
   ```

## Changelog

- **1.15.0** (2026-12-26): added `app-navigation-graph` skill: analyzes an app codebase and generates a Mermaid navigation graph plus a screen/edge inventory with source references (`docs/navigation/`).
- **1.14.2** (2026-12-24): `proj-version-update`: the badge now sits two spaces after the homepage title instead of one space plus a small margin, which was too close.
- **1.14.1** (2026-12-24): `proj-version-update`: when the backend version call fails or times out, the tooltip now shows `backend: v - . - . -` instead of keeping the stored value.
- **1.14.0** (2026-12-24): `proj-version-update` in a monorepo now versions only the web component and the backend. The backend gets a `version.json` and a `GET /api/v1/version` route, and the tooltip fetches the live backend version when first opened. Other folders are no longer versioned.
- **1.13.0** (2026-12-24): `proj-version-update` now supports monorepos: one version and last-updated time per component folder, all listed in the badge tooltip, and only the components whose code changed are bumped. The report now uses the same `<name>: <version>  <time>` form as the tooltip.
- **1.12.0** (2026-12-24): added `proj-version-update` skill: puts a version badge with a hidden last-updated tooltip next to a web project's homepage title, adds a version rule to the project's `CLAUDE.md`, and bumps the version on later runs.
- **1.11.2** (2026-12-13): `lesh-plugin-doctor` now checks and lists only plugins from `lesh-marketplace`; plugins from other sources are ignored.
- **1.11.1** (2026-12-13): `lesh-plugin-doctor` menu is now multi-select, so several plugins can be checked in one run; fixed the plugin root variable being expanded inside the skill text.
- **1.11.0** (2026-12-13): added `lesh-plugin-doctor` skill: checks that installed plugins have their API keys, tokens and MCP logins set up, and says how to fix what is missing. Asks which plugin with a popup menu if not specified.
- **1.10.0** (2026-12-13): renamed the plugin from `lesh-common-plugin` to `lesh-common`. Skills are now invoked as `/lesh-common:<skill>` and the install ID is `lesh-common@lesh-marketplace`; uninstall the old plugin and install the new one.
- **1.9.0** (2026-12-13): added `update-lesh-installed-plugins` skill: refreshes all marketplaces, updates every installed plugin to its latest version, and reminds you to run `/reload-plugins`.
- **1.8.0** (2026-12-13): merged `git-commit-one-line` and `git-commit-three-bullet-point` into one skill, `git-simple-commit`: one line for a simple change, up to three lines when the diff has several distinct changes.
- **1.7.0** (2026-12-13): `create-github-issue` now uses the github MCP server (`search_issues`, `list_label`, `issue_write`) instead of the `gh` CLI; `gh` is no longer needed. The github MCP server now authenticates with `${GITHUB_PERSONAL_ACCESS_TOKEN}` from `~/.claude/settings.json`.
- **1.6.0** (2026-10-18): `note-to-heptabase` now applies every matching existing tag, embeds images self-hosted in the `heptabase-assets` GitHub repo (so links never rot) with an image-source caption, and uploads images the user drags or pastes into Claude Code.
- **1.5.1** (2026-09-23): `git-commit-one-line` and `git-commit-three-bullet-point` no longer add AI attribution (no `Co-Authored-By` trailer); commit messages stay clean.
- **1.5.0** (2026-09-20): added `create-github-issue` skill (investigate first, popup repo menu, concise issue via `gh`).
- **1.4.0** (2026-09-19): added GitHub MCP server (official remote server, OAuth).
- **1.3.0** (2026-09-11): added `taichung-weather-call-agent` skill (slash command that runs the `taichung-weather` agent).
- **1.2.0** (2026-09-08): added Context7 MCP server.
- **1.1.0** (2026-09-08): added `note-to-heptabase` skill.
- **1.0.0** (2026-09-08): initial release with the two git-commit skills, `taichung-weather` agent, and Heptabase MCP config.
