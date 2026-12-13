# lesh-marketplace

Plugins:

| Plugin | Current version |
|---|---|
| lesh-common-plugin | **1.6.0** |
| english-tutor-plugin | **1.2.6** |

## Install plugin

### lesh-common-plugin

```bash
claude plugin marketplace add LeshLiao/lesh-marketplace
# install
claude plugin install lesh-common-plugin@lesh-marketplace
# update
claude plugin marketplace update lesh-marketplace
claude plugin update lesh-common-plugin@lesh-marketplace
# restart claude code
```

- Run `/mcp` and complete the OAuth login for `heptabase` and `github`.
- `create-github-issue` needs the `gh` CLI, logged in with `gh auth login`.
- `note-to-heptabase` needs a local clone of `LeshLiao/heptabase-assets` with SSH push access (for images).

### english-tutor-plugin

```bash
claude plugin marketplace add LeshLiao/lesh-marketplace
# install
claude plugin install english-tutor-plugin@lesh-marketplace
# update
claude plugin marketplace update lesh-marketplace
claude plugin update english-tutor-plugin@lesh-marketplace
# restart claude code
```

- Add the API key to `~/.claude/settings.json`:

  ```json
  { "env": { "ENGLISH_PRACTICE_API_KEY": "<the key>" } }
  ```
- The auto-check hook needs `python3` and the `claude` CLI.
- Optional: save a token from `claude setup-token` in `~/.claude/english-tutor-hook/token` so the hook does not depend on your session login.
