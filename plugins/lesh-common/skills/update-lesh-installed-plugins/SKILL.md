---
name: update-lesh-installed-plugins
description: Update every installed Claude Code plugin to its latest version, then tell the user to reload. Invoke with /update-lesh-installed-plugins.
disable-model-invocation: true
allowed-tools:
  - Bash
---

# Update all installed plugins

Update every marketplace plugin the user has installed, then report what changed.

## Steps

1. Refresh all marketplaces so the latest versions are known:

   ```bash
   claude plugin marketplace update
   ```

2. List the installed plugins:

   ```bash
   claude plugin list --json
   ```

   Keep each entry's `id`, `version` and `scope`. Skip entries whose `id` ends in `@builtin` or `@synced`, or whose `version` is `unknown`: they are not installed from a marketplace and cannot be updated this way.

3. Update each remaining plugin in its own scope. Run them one after another in a single Bash call:

   ```bash
   claude plugin update <id> -s <scope>
   ```

   If one plugin fails, keep going with the rest and report the error at the end.

4. Report a short table: plugin, old version, new version (or "already latest" / the error).

5. Reload:
   - If at least one plugin was updated, end with this line, because you cannot run the reload yourself, it is a built-in command only the user can type:

     > Type `/reload-plugins` to apply the updates in this session.

   - If nothing was updated, say everything is already up to date and do not ask for a reload.

## Rules

- Only update plugins that appear in the `claude plugin list --json` output from step 2. A plugin that is available in a marketplace but not installed must be left alone: never run `claude plugin update` or `claude plugin install` for it.
- Do not install, enable, disable or remove any plugin. Only update.
- Do not edit files under `~/.claude/plugins/` by hand.
