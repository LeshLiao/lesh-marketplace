---
name: proj-version-update
version: 1.0.0
description: Keep a visible version number and a hidden last-updated time on the homepage of a web project, and install a standing rule so the version is bumped whenever the code changes. First run sets the project up; later runs bump the version. Invoke with /proj-version-update [version], e.g. /proj-version-update v2.0.0.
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

Keeps a visible version number and a hidden last-updated timestamp on the homepage of a web project, and installs a standing rule so the version is bumped whenever the code changes.

If the user passed a version as the argument (for example `v2.0.0`), that is the version to use. Otherwise follow the default rules below.

## 1. Check whether the project is already set up

The project is set up only if **both** of these exist:

- The marker `<!-- proj-version-update -->` in the project's instruction file (`CLAUDE.md`, or `AGENTS.md` if the project uses that instead).
- An element with `id="proj-version"` in the homepage source.

Search for both before changing anything.

- Both exist: go to step 3.
- Only one exists: create the missing one (step 2a or 2b) and do not duplicate the other.
- Neither exists: do step 2.

## 2. First-time setup

### 2a. Add the rule to the instruction file

Use `CLAUDE.md` if it exists, otherwise `AGENTS.md`; if neither exists, create `CLAUDE.md`. Append this block exactly once:

```markdown

<!-- proj-version-update -->
## Version rule
- The version and last-updated time live in the `#proj-version` element on the homepage.
- Whenever a task changes the project's code, bump the version once at the end of the task (not once per file edit) and set the last-updated time to the current local date and time.
- Default bump: add 1 to the last number, with no carry-over. v1.0.9 -> v1.0.10 -> v1.0.11.
- If the user names a version (for example v2.0.0), use exactly that version instead.
- Changes to documentation or comments alone do not bump the version.
```

### 2b. Add the version badge to the homepage

Find the visible main title of the homepage (the page heading or site name a visitor sees, not the `<title>` tag). In a framework project this is in the component that renders the homepage header. If you cannot tell which file is the homepage or which element is its title, ask the user instead of guessing.

Insert the badge immediately to the right of the title text:

- **Text**: the version, e.g. `v1.0.10`. Starting version: the one the user gives; otherwise the version in `package.json` if there is one (prefixed with `v`); otherwise `v1.0.0`.
- **Style**: `font-size: 11px`, gray (e.g. `#999`), normal weight, a small left margin, aligned to the title's text baseline so the bottoms of the letters line up.
- **Visibility**: the version is always visible. The last-updated time is hidden and appears in a small bubble (tooltip) above the badge on hover, on keyboard focus, and on click or tap (click toggles it, so it works on touch screens).
- **Time format**: `YYYY-MM-DD HH:mm` in the local time of the machine doing the update, e.g. `2026-12-24 16:57`. Get it from the system clock (`date "+%Y-%m-%d %H:%M"`); never guess it.

Reference implementation for plain HTML. Adapt it to the project's stack (JSX, Vue, Tailwind, etc.) and keep `id="proj-version"` and `data-updated`:

```html
<h1>My Site <span id="proj-version" tabindex="0" data-updated="2026-12-24 16:57">v1.0.10</span></h1>

<style>
  #proj-version { position: relative; margin-left: 6px; font-size: 11px; font-weight: normal;
    color: #999; vertical-align: baseline; cursor: pointer; }
  #proj-version::after { content: attr(data-updated); position: absolute; left: 50%; bottom: 100%;
    transform: translateX(-50%); margin-bottom: 4px; padding: 3px 6px; border-radius: 4px;
    background: #333; color: #fff; font-size: 11px; white-space: nowrap; display: none; }
  #proj-version:hover::after, #proj-version:focus::after, #proj-version.show::after { display: block; }
</style>

<script>
  document.getElementById('proj-version')
    .addEventListener('click', e => e.currentTarget.classList.toggle('show'));
</script>
```

If the title uses flex layout, use `align-items: baseline` on the container instead of `vertical-align`.

After first-time setup the badge already shows the starting version and the current time, so skip step 3 and go to step 4.

## 3. Update the version (project already set up)

1. Read the current version from `#proj-version`.
2. Work out the new version: the one the user named, otherwise last number + 1 with no carry-over (v1.0.9 -> v1.0.10).
3. Get the current time from the system clock (`date "+%Y-%m-%d %H:%M"`); never guess it.
4. Update the badge text and `data-updated`. Change nothing else on the page.

## 4. Report

Finish by telling the user the current version and the last-updated time, for example:

```
Version: v1.0.11, updated 2026-12-24 16:57
```

On first-time setup, also say which files were changed.
