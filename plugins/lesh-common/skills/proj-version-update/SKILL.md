---
name: proj-version-update
version: 1.2.2
description: Keep a visible version number and a hidden last-updated time on the homepage of a web project, and install a standing rule so the version is bumped whenever the code changes. In a monorepo it tracks two versions, the web component and the backend, gives the backend a version API, and shows both in the bubble. First run sets the project up; later runs bump the version. Invoke with /proj-version-update [component] [version], e.g. /proj-version-update v2.0.0 or /proj-version-update backend v2.0.0.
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

Keeps a visible version number and a hidden last-updated timestamp on the homepage of a web project, and installs a standing rule so the version is bumped whenever the code changes. In a monorepo it tracks two versions, the web component and the backend, gives the backend a version API, and shows both in the bubble.

If the user passed a version as the argument (for example `v2.0.0`, or `backend v2.0.0` in a monorepo), that is the version to use. Otherwise follow the default rules below.

## 1. Work out the project layout

- **Single project**: the repository is one web project. There is one version.
- **Monorepo**: the repository root holds several component folders, each its own project (it has its own `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` or similar), for example `frontend`, `backend`, `mcp-server`.

In a monorepo, only two components are versioned. Each is named by its folder name, exactly as written on disk:

- The **web component**: the folder that contains the homepage, e.g. `frontend`.
- The **backend component**: the folder with the HTTP API the web component calls, e.g. `backend`.

If more than one folder could be the web component or the backend, ask the user which one to use. If there is no backend folder, treat the repository as a single project.

Every other folder (for example `mcp-server`, `scripts`, `infrastructure`) is not versioned: it gets no version, no line in the bubble, no version file and no endpoint, and changes inside it bump nothing.

## 2. Check whether the project is already set up

The project is set up only if **both** of these exist:

- The marker `<!-- proj-version-update -->` in the instruction file at the repository root (`CLAUDE.md`, or `AGENTS.md` if the project uses that instead).
- An element with `id="proj-version"` in the homepage source.

Search for both before changing anything.

- Both exist: go to step 4.
- Only one exists: create the missing one (step 3a or 3b) and do not duplicate the other.
- Neither exists: do step 3.

In a monorepo that is already set up, also check the backend for its `version.json` and version API (step 3c) and the live lookup in the web component (step 3d), and add whatever is missing.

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
- Versioned components: `frontend` (web) and `backend`. Each has its own version and last-updated time. No other folder is versioned.
- `frontend`: its version is the text of the `#proj-version` element on the homepage.
- `backend`: its version lives in `backend/version.json` and is served at `GET /api/v1/version`. The same values are copied into the `backend` line in the `data-updated` attribute of `#proj-version`.
- Lines in `data-updated` have the form `<folder>: <version>  <time>` (two spaces before the time, no parentheses).
- Whenever a task changes code in `frontend` or `backend`, bump that component's version once at the end of the task (not once per file edit) and set its last-updated time to the current local date and time. Update every place that version is stored. Leave the other component untouched.
- Editing the `#proj-version` element to record the backend's version is not a change to `frontend` and does not bump it.
- Changes in any other folder bump nothing.
- Default bump: add 1 to the last number, with no carry-over. v1.0.9 -> v1.0.10 -> v1.0.11.
- If the user names a version for a component (for example backend v2.0.0), use exactly that version.
- Changes to documentation or comments alone do not bump a version.
```

### 3b. Add the version badge to the homepage

Find the visible main title of the homepage (the page heading or site name a visitor sees, not the `<title>` tag). In a framework project this is in the component that renders the homepage header. If you cannot tell which file is the homepage or which element is its title, ask the user instead of guessing.

Insert the badge immediately to the right of the title text:

- **Text**: the version of the web project (in a monorepo, the web component's version only), e.g. `v1.0.11`.
- **Starting version**, per component: the one the user gives; otherwise the `version` in that component's manifest (`package.json` etc.) if there is one, prefixed with `v`; otherwise `v1.0.0`.
- **Gap**: exactly two spaces between the title text and the badge, at the title's own font size, so the badge does not sit too close to the title. Write them as two non-breaking spaces (`&nbsp;&nbsp;` in HTML, `{'\u00A0\u00A0'}` in JSX), because ordinary spaces collapse into one. Do not add a left margin on top of them.
- **Style**: `font-size: 11px`, gray (e.g. `#999`), normal weight, aligned to the title's text baseline so the bottoms of the letters line up.
- **Visibility**: the version is always visible. The bubble (tooltip) is hidden and appears above the badge on hover, on keyboard focus, and on click or tap (click toggles it, so it works on touch screens).
- **Time format**: `YYYY-MM-DD HH:mm` in the local time of the machine doing the update, e.g. `2026-12-24 16:57`. Get it from the system clock (`date "+%Y-%m-%d %H:%M"`); never guess it.

Bubble content, stored in `data-updated`:

- **Single project**: the last-updated time only, e.g. `2026-12-24 16:57`.
- **Monorepo**: two lines in the form `<folder>: <version>  <time>`, with exactly two spaces between the version and the time and no parentheses. The web component comes first, then the backend, left-aligned:

```
frontend: v1.0.11  2026-12-24 16:57
backend: v2.0.9  2026-12-24 16:57
```

Reference implementation for plain HTML (monorepo shown; a single project has just the time in `data-updated`). Adapt it to the project's stack (JSX, Vue, Tailwind, etc.) and keep `id="proj-version"` and `data-updated`.

Lines are separated by a real line break: write `&#10;` in an HTML attribute, and `\n` inside a JSX or template string. Keep `white-space: pre` so the two spaces and the line break are shown as written.

```html
<h1>My Site&nbsp;&nbsp;<span id="proj-version" tabindex="0"
  data-updated="frontend: v1.0.11  2026-12-24 16:57&#10;backend: v2.0.9  2026-12-24 16:57">v1.0.11</span></h1>

<style>
  #proj-version { position: relative; font-size: 11px; font-weight: normal;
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

If the title uses flex layout, use `align-items: baseline` on the container instead of `vertical-align`. Spaces between flex items are dropped, so there make the gap with `margin-left: 0.5em` on a wrapper that has the title's font size (about the width of two spaces). If the bubble would be cut off at the top of the page, show it below the badge instead (`top: 100%` and `margin-top` in place of `bottom` and `margin-bottom`).

### 3c. Monorepo only: version file and version API for the backend

**Version file.** Create `version.json` in the backend folder. This file is the source of truth for the backend's version:

```json
{ "name": "backend", "version": "v2.0.9", "updated": "2026-12-24 16:57" }
```

Make sure the file ships with the service (included in the build output, Docker image or deploy package).

**Version API.** Add `GET /api/v1/version` to the backend. It returns the contents of `version.json` as JSON with status 200, needs no authentication, and returns nothing else (no environment details, commit hashes, dependency lists or secrets). Read the file once at startup. Write the route in the framework and style the backend already uses, next to its existing routes. If the route already exists, leave it alone and only make sure it returns these three fields.

**Cross-origin.** If the web component calls the backend on a different origin, allow `GET` on this one route from the web component's origin, using the backend's existing CORS setup.

### 3d. Monorepo only: show the live backend version in the bubble

The backend line written in `data-updated` is what the bubble shows until the backend answers. When the bubble is first opened, the page asks the backend for its real version and replaces that line.

- Build the URL from the web component's existing API base URL configuration; do not hard-code a host.
- If the call fails, times out (3 seconds), or returns something unexpected, replace the backend line with `backend: v - . - . -` (no time), so it is clear the backend could not be reached. Never show an error message in the bubble.

Reference implementation, to adapt to the project's stack (`backend` is the backend's folder name, and the fetch URL must use the project's API base URL):

```html
<script>
  const badge = document.getElementById('proj-version');
  let loaded = false;
  function setBackendLine(text) {
    badge.dataset.updated = badge.dataset.updated.split('\n')
      .map(line => line.startsWith('backend:') ? `backend: ${text}` : line)
      .join('\n');
  }
  async function loadBackendVersion() {
    if (loaded) return;
    loaded = true;
    try {
      const res = await fetch('/api/v1/version', { signal: AbortSignal.timeout(3000) });
      if (!res.ok) throw new Error();
      const v = await res.json();
      if (!v.version || !v.updated) throw new Error();
      setBackendLine(`${v.version}  ${v.updated}`);
    } catch {
      setBackendLine('v - . - . -');
    }
  }
  ['mouseenter', 'focus', 'click'].forEach(ev => badge.addEventListener(ev, loadBackendVersion));
</script>
```

After first-time setup the badge already shows the starting versions and the current time, so skip step 4 and go to step 5.

## 4. Update the version (project already set up)

1. Read the current values: the badge text and `data-updated` in `#proj-version`, and in a monorepo the backend's `version.json`. If `version.json` and the backend's badge line disagree, `version.json` wins.
2. Decide what to bump:
   - Single project: the one version.
   - Monorepo: the component the user named (web or backend); otherwise whichever of the two had code changes in this task (check with `git status` / `git diff --stat` when the repository uses git). If that is still unclear, ask the user. Never bump a component that did not change, and never bump anything for changes in other folders.
3. Work out each new version: the one the user named, otherwise last number + 1 with no carry-over (v1.0.9 -> v1.0.10).
4. Get the current time from the system clock (`date "+%Y-%m-%d %H:%M"`); never guess it. Only the bumped component gets the new time.
5. Write the new values everywhere they are stored:
   - Web project or web component: the badge text and its line (or the time) in `data-updated`.
   - Backend: its `version.json` and its line in `data-updated`.
6. If `data-updated` has lines in an older format (time in parentheses) rewrite them to the current format, and remove lines for folders that are not versioned. If the gap between the title and the badge is not the two spaces described in step 3b (for example a single space with a small left margin), change it to two spaces. Change nothing else on the page.

## 5. Report

Finish by telling the user the current version and last-updated time, in a code block, in the same form as the bubble: `<name>: <version>  <time>` with two spaces before the time and no parentheses.

Single project (use the project's folder name):

```
my-site: v1.0.11  2026-12-24 16:57
```

Monorepo:

```
frontend: v1.0.11  2026-12-24 16:57
backend: v2.0.9  2026-12-24 16:57
```

Below the block, say in one line which component was bumped this time. On first-time setup, also say which files were changed, including the backend's new `GET /api/v1/version` route.
