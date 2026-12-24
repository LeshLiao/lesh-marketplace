---
name: proj-version-update
version: 1.1.0
description: Keep a visible version number and a hidden last-updated time on the homepage of a web project, and install a standing rule so the version is bumped whenever the code changes. In a monorepo it tracks one version per component folder and shows all of them in the bubble. First run sets the project up; later runs bump the version. Invoke with /proj-version-update [component] [version], e.g. /proj-version-update v2.0.0 or /proj-version-update backend v2.0.0.
triggers:
  - proj version update
  - bump project version
  - update the version badge
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - Grep
  - Glob
---

Keeps a visible version number and a hidden last-updated timestamp on the homepage of a web project, and installs a standing rule so the version is bumped whenever the code changes. In a monorepo it tracks one version per component folder and shows all of them in the bubble.

If the user passed a version as the argument (for example `v2.0.0`, or `backend v2.0.0` in a monorepo), that is the version to use. Otherwise follow the default rules below.

## 1. Work out the project layout

- **Single project**: the repository is one web project. There is one version.
- **Monorepo**: the repository root holds several component folders, each its own project (it has its own `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` or similar), for example `frontend`, `backend`, `mcp-server`. Each component has its own version and its own last-updated time. A component's name is its folder name, exactly as written on disk.

In a monorepo, the **web component** is the folder that contains the homepage. If more than one folder serves a web page, ask the user which one carries the badge.

## 2. Check whether the project is already set up

The project is set up only if **both** of these exist:

- The marker `<!-- proj-version-update -->` in the instruction file at the repository root (`CLAUDE.md`, or `AGENTS.md` if the project uses that instead).
- An element with `id="proj-version"` in the homepage source.

Search for both before changing anything.

- Both exist: go to step 4.
- Only one exists: create the missing one (step 3a or 3b) and do not duplicate the other.
- Neither exists: do step 3.

## 3. First-time setup

### 3a. Add the rule to the instruction file

Use the root `CLAUDE.md` if it exists, otherwise `AGENTS.md`; if neither exists, create `CLAUDE.md`. Append the matching block exactly once.

Single project:

```markdown

<!-- proj-version-update -->
## Version rule
- The version and last-updated time live in the `#proj-version` element on the homepage.
- Whenever a task changes the project's code, bump the version once at the end of the task (not once per file edit) and set the last-updated time to the current local date and time.
- Default bump: add 1 to the last number, with no carry-over. v1.0.9 -> v1.0.10 -> v1.0.11.
- If the user names a version (for example v2.0.0), use exactly that version instead.
- Changes to documentation or comments alone do not bump the version.
```

Monorepo (fill in the real folder names):

```markdown

<!-- proj-version-update -->
## Version rule
- Components: `frontend` (web component), `backend`, `mcp-server`. Each has its own version and last-updated time.
- All versions live in the `#proj-version` element on the homepage in `frontend`: the badge text is the web component's version, and `data-updated` holds one line per component in the form `<folder>: <version>  <time>` (two spaces before the time, no parentheses).
- Whenever a task changes a component's code, bump that component's version once at the end of the task (not once per file edit) and set its last-updated time to the current local date and time. Leave the other components' lines untouched.
- Editing the `#proj-version` element to record another component's version is not a change to the web component and does not bump it.
- Default bump: add 1 to the last number, with no carry-over. v1.0.9 -> v1.0.10 -> v1.0.11.
- If the user names a version for a component (for example backend v2.0.0), use exactly that version.
- Changes to documentation or comments alone do not bump a version.
- When a new component folder is added, add a line for it.
```

### 3b. Add the version badge to the homepage

Find the visible main title of the homepage (the page heading or site name a visitor sees, not the `<title>` tag). In a framework project this is in the component that renders the homepage header. If you cannot tell which file is the homepage or which element is its title, ask the user instead of guessing.

Insert the badge immediately to the right of the title text:

- **Text**: the version of the web project (in a monorepo, the web component's version only), e.g. `v1.0.11`.
- **Starting version**, per component: the one the user gives; otherwise the `version` in that component's manifest (`package.json` etc.) if there is one, prefixed with `v`; otherwise `v1.0.0`.
- **Style**: `font-size: 11px`, gray (e.g. `#999`), normal weight, a small left margin, aligned to the title's text baseline so the bottoms of the letters line up.
- **Visibility**: the version is always visible. The bubble (tooltip) is hidden and appears above the badge on hover, on keyboard focus, and on click or tap (click toggles it, so it works on touch screens).
- **Time format**: `YYYY-MM-DD HH:mm` in the local time of the machine doing the update, e.g. `2026-12-24 16:57`. Get it from the system clock (`date "+%Y-%m-%d %H:%M"`); never guess it.

Bubble content, stored in `data-updated`:

- **Single project**: the last-updated time only, e.g. `2026-12-24 16:57`.
- **Monorepo**: one line per component in the form `<folder>: <version>  <time>`, with exactly two spaces between the version and the time and no parentheses. The web component comes first, then the others in alphabetical order, left-aligned:

```
frontend: v1.0.11  2026-12-24 16:57
backend: v2.0.9  2026-12-24 16:57
mcp-server: v1.0.1  2026-12-24 16:50
```

Reference implementation for plain HTML (monorepo shown; a single project has just the time in `data-updated`). Adapt it to the project's stack (JSX, Vue, Tailwind, etc.) and keep `id="proj-version"` and `data-updated`.

Lines are separated by a real line break: write `&#10;` in an HTML attribute, and `\n` inside a JSX or template string. Keep `white-space: pre` so the two spaces and the line breaks are shown as written.

```html
<h1>My Site <span id="proj-version" tabindex="0"
  data-updated="frontend: v1.0.11  2026-12-24 16:57&#10;backend: v2.0.9  2026-12-24 16:57&#10;mcp-server: v1.0.1  2026-12-24 16:50">v1.0.11</span></h1>

<style>
  #proj-version { position: relative; margin-left: 6px; font-size: 11px; font-weight: normal;
    color: #999; vertical-align: baseline; cursor: pointer; }
  #proj-version::after { content: attr(data-updated); position: absolute; left: 0; bottom: 100%;
    margin-bottom: 4px; padding: 4px 8px; border-radius: 4px; background: #333; color: #fff;
    font-size: 11px; line-height: 1.5; text-align: left; white-space: pre; display: none; z-index: 10; }
  #proj-version:hover::after, #proj-version:focus::after, #proj-version.show::after { display: block; }
</style>

<script>
  document.getElementById('proj-version')
    .addEventListener('click', e => e.currentTarget.classList.toggle('show'));
</script>
```

If the title uses flex layout, use `align-items: baseline` on the container instead of `vertical-align`. If the bubble would be cut off at the top of the page, show it below the badge instead (`top: 100%` and `margin-top` in place of `bottom` and `margin-bottom`).

After first-time setup the badge already shows the starting versions and the current time, so skip step 4 and go to step 5.

## 4. Update the version (project already set up)

1. Read the current values from `#proj-version` (badge text and `data-updated`).
2. Decide what to bump:
   - Single project: the one version.
   - Monorepo: the components the user named; otherwise the components whose code changed in this task (check with `git status` / `git diff --stat` when the repository uses git). If that is still unclear, ask the user. Never bump a component that did not change.
3. Work out each new version: the one the user named, otherwise last number + 1 with no carry-over (v1.0.9 -> v1.0.10).
4. Get the current time from the system clock (`date "+%Y-%m-%d %H:%M"`); never guess it. Only the bumped components get the new time.
5. Update `data-updated`, and update the badge text only if the web project's own version changed. In a monorepo, if a component folder has no line yet, add one. If existing lines use an older format (time in parentheses), rewrite them to the current format. Change nothing else on the page.

## 5. Report

Finish by telling the user the current version and last-updated time, in a code block, in the same form as the bubble: `<name>: <version>  <time>` with two spaces before the time and no parentheses.

Single project (use the project's folder name):

```
my-site: v1.0.11  2026-12-24 16:57
```

Monorepo, every component listed:

```
frontend: v1.0.11  2026-12-24 16:57
backend: v2.0.9  2026-12-24 16:57
mcp-server: v1.0.1  2026-12-24 16:50
```

Below the block, say in one line which components were bumped this time. On first-time setup, also say which files were changed.
