# lesh-marketplace

- Before bumping or pushing a new plugin version, read and follow `doc/release-checklist.md` (includes updating the version in root `README.md`).
- When you add or change a skill, agent, hook or MCP server in any plugin, check whether it brings a new setup requirement (an API key or token, an MCP login, a program that must be installed, a repo that must be cloned, a file that must exist). If it does, document it in that plugin's `README.md` and update `plugins/lesh-common/skills/lesh-plugin-doctor/SKILL.md` if its checks would not already catch it. If nothing needs to change there, leave it alone.
