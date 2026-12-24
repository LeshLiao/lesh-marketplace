# lesh-marketplace

Plugins:

| Plugin | Current version |
|---|---|
| lesh-common | **1.14.0** |
| english-tutor | **1.3.0** |

## Install plugin

### lesh-common

```bash
claude plugin marketplace add LeshLiao/lesh-marketplace
# install
claude plugin install lesh-common@lesh-marketplace
# update
claude plugin marketplace update lesh-marketplace
claude plugin update lesh-common@lesh-marketplace
# restart claude code
```

- Run `/mcp` and complete the OAuth login for `heptabase`.
- For the `github` MCP (needed by `create-github-issue`), create a token at https://github.com/settings/tokens and add it to `~/.claude/settings.json`:

  ```json
  { "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "<your token>" } }
  ```
- `note-to-heptabase` needs a local clone of `LeshLiao/heptabase-assets` with SSH push access (for images).

### english-tutor

```bash
claude plugin marketplace add LeshLiao/lesh-marketplace
# install
claude plugin install english-tutor@lesh-marketplace
# update
claude plugin marketplace update lesh-marketplace
claude plugin update english-tutor@lesh-marketplace
# restart claude code
```

- Add the API key to `~/.claude/settings.json`:

  ```json
  { "env": { "ENGLISH_PRACTICE_API_KEY": "<the key>" } }
  ```
- The auto-check hook needs `python3` and the `claude` CLI.
- Optional: save a token from `claude setup-token` in `~/.claude/english-tutor-hook/token` so the hook does not depend on your session login.
