---
name: app-navigation-graph
version: 1.0.0
description: Analyze an application codebase and generate a Mermaid flowchart of its complete navigation structure (screens, dialogs, tabs, deep links, conditional routes, back navigation), plus a detailed screen inventory with source references. Use this whenever the user asks for a navigation map, screen flow, page flow, route graph, "how do users get from A to B", or wants to document or review an app's navigation, on any platform (iOS, Android, web, Flutter, React Native, desktop). Invoke with /app-navigation-graph [project path].
triggers:
  - navigation graph
  - navigation map
  - screen flow
  - page flow
  - route graph
  - 導覽圖
  - 頁面流程圖
  - 畫面流程
---

# App Navigation Graph Generator

Analyze an application codebase and produce a Mermaid graph of its **complete navigation
structure**: how users move between screens, pages, dialogs and meaningful UI states.

The result must be a real directed graph, not a feature list. Many screens are reachable
from several places, a screen can lead to many others, and users go back and forth. Keep
all of that (many-to-many edges, multiple paths, cycles). The skill is technology
independent: it works the same way for SwiftUI, UIKit, Jetpack Compose, Android
fragments, Flutter, React Native, web routers, Electron, and so on.

Two rules sit above everything else:

- **Never invent a navigation path.** Every node and edge must be backed by a concrete
  place in the source. If a relationship cannot be verified, keep it in the graph but mark
  it uncertain, and list it in the unresolved section. A wrong edge is worse than a
  missing one, because readers will trust the graph.
- **Do not modify application source code.** This is a read-only analysis. The only files
  you write are the two deliverables.

## Step 1 — Detect the stack and locate navigation code

Identify the platform and framework first, because that decides where navigation lives:

| Stack | Where navigation usually lives |
|---|---|
| SwiftUI | `NavigationStack` / `NavigationLink` / `.navigationDestination`, `TabView`, `.sheet` / `.fullScreenCover` / `.alert` / `.confirmationDialog`, `@State` selection enums, `onOpenURL` |
| UIKit | `UINavigationController.push…`, `present(…)`, segues in storyboards, coordinators, `UITabBarController` |
| Jetpack Compose | `NavHost` / `NavController.navigate(route)`, `composable("route")`, `BottomNavigation`, `Dialog`, deep link `navDeepLink` |
| Android Views | `FragmentTransaction`, nav graph XML (`res/navigation/*.xml`), `startActivity(Intent)`, `AndroidManifest.xml` intent filters |
| Flutter | `Navigator.push` / named routes / `go_router` / `auto_route`, `showDialog`, `showModalBottomSheet` |
| React Native | `react-navigation` stack/tab/drawer navigators, `navigation.navigate` |
| Web | router config (React Router, Vue Router, Next.js pages/app dir, Angular routes), `<Link>` / `router.push`, modals |

Then find the entry point (root view, `MainActivity`, `App`, `index`) and follow it
outward. Read the actual code; README files and existing docs are hints only, because they
drift out of date and the point of this skill is to reflect what the code does today.

Useful searches: the framework's navigation API names, route/destination enums, tab
enums, `sheet`/`modal`/`dialog`, `deeplink`/`onOpenURL`/`intent-filter`, and `dismiss`/
`pop`/`goBack` for back navigation.

## Step 2 — Decide what counts as a node

A node is a place the user can *be*:

- A screen or page.
- A dialog, modal, bottom sheet or alert that carries a real decision or content
  (a confirmation dialog that leads somewhere counts; a transient toast does not).
- A meaningful UI state that changes what the user can do next (for example
  "editor with unsaved changes", "paywall shown", "onboarding step 2").
- An external destination: system settings, the browser, the Photos app, a store page,
  another app via URL scheme.

Not every view is a node. Reusable components, list rows, toolbars and overlays that do
not change *where the user is* stay inside their parent node. When in doubt, ask whether
the user would describe it as "being on" that thing.

Give every node a unique, readable ID (`EditDiy`, `SettingsReviewTemplates`,
`ExtPhotosApp`). One node per destination: if the same screen is reached from three
places, that is three edges into one node, never three nodes. Group related screens into
feature modules with `subgraph`.

## Step 3 — Collect edges with their evidence

An edge is a navigation action or transition. For each one, record what you will need in
the details file, at the moment you find it, because going back later to re-locate a
hundred call sites is expensive:

- Source node and destination node.
- The triggering action in user terms ("Tap Save", "Swipe back", "Select tab Favorites",
  "Open deep link `palettewall://item/{id}`").
- The source file path and the function / view / handler that performs the navigation.
- The destination route or identifier used in the code.
- Any condition: authentication, permission, purchase state, feature flag, first launch,
  build configuration (`#if DEBUG`), platform version.

Include:

- **Back navigation** (system back, dismiss, cancel buttons) where the code handles it or
  where the framework provides it. For a plain stack push, one labelled "Back" edge is
  enough; do not duplicate the obvious for every screen if a note in the overview covers
  it, but do draw explicit back edges that go somewhere *other* than the previous screen
  (for example "Save → pop to root").
- **Conditional navigation** with the condition in the label, e.g.
  `Home -->|Tap item, locked| Paywall` and `Home -->|Tap item, unlocked| Editor`.
- **Deep links and external launches**, both inbound (URL → screen) and outbound
  (screen → external app).
- **Cycles**: `Editor → Paywall → Editor`, tab switches, "create another" loops.

Distinguish confirmed edges from uncertain ones. A dynamic route built from a string the
code assembles at runtime, a navigation performed through reflection or a plugin, or a
destination you could not open are all "uncertain" until proven; draw them with a dotted
arrow and list them in the unresolved section.

## Step 4 — Generate the Mermaid graph

Write a `flowchart TD` (or `LR` if the app is wide rather than deep). Guidelines:

- Node labels are readable names; IDs are stable identifiers.
- Label every edge with the user action (`-->|Tap Favorite|`).
- Use `subgraph` per feature module (Onboarding, Home, Editor, Settings, …).
- Give screens, dialogs and external destinations distinct styles with `classDef`, for
  example:

  ```
  classDef screen fill:#e8f0fe,stroke:#1a56db,color:#111;
  classDef dialog fill:#fff4e5,stroke:#b35c00,color:#111;
  classDef external fill:#eeeeee,stroke:#555,stroke-dasharray:4 2,color:#111;
  classDef state fill:#e6f7ee,stroke:#0f7b3e,color:#111;
  ```

- Uncertain edges use dotted arrows: `A -.->|Probably: tap banner| B`.
- Keep it readable. If the full graph exceeds roughly 40 nodes, keep one overview graph
  at feature-module level and add one graph per module below it. A single unreadable
  graph helps nobody.

Validate the Mermaid before delivering. Mermaid is strict about a few things that are
easy to get wrong: edge labels containing `|` or `"`, node labels with parentheses or
brackets (wrap them: `A["Edit (DIY)"]`), IDs that start with a digit, and `end` as a bare
node ID. If a Mermaid CLI (`mmdc`) or a Node runtime is available, render the file to
catch errors; otherwise re-read the graph line by line for those traps.

Example of the shape wanted:

```mermaid
flowchart TD
  subgraph Home
    HomeGrid["Home grid"]:::screen
    Paywall["Paywall"]:::dialog
  end
  subgraph Editor
    EditDiy["DIY editor"]:::screen
    ExportResult["Export result sheet"]:::dialog
  end
  ExtPhotos["Photos app"]:::external

  HomeGrid -->|"Tap item (unlocked)"| EditDiy
  HomeGrid -->|"Tap item (locked)"| Paywall
  Paywall -->|Purchase / watch ad| EditDiy
  Paywall -->|Close| HomeGrid
  EditDiy -->|Tap Save| ExportResult
  ExportResult -->|Open Photos| ExtPhotos
  ExportResult -->|Done| EditDiy
  EditDiy -->|Back| HomeGrid
```

## Step 5 — Deliverables

Unless the user names another location, write both files to `docs/navigation/` in the
project root (create it if missing). Report the paths when done.

### `APP_NAVIGATION_MAP.md`

1. One-paragraph overview: platform, navigation framework, entry point, how tabs /
   stacks / modals are organised, and the back-navigation convention (so the graph does
   not need a back edge on every screen).
2. The Mermaid graph (or overview graph + per-module graphs).
3. Legend for the node styles and the dotted "uncertain" arrows.
4. Feature / module grouping: a short list of which screens belong to which module.

### `APP_NAVIGATION_DETAILS.md`

1. **Screen inventory**: a table with node ID, display name, type (screen / dialog /
   state / external), source file, and the route or identifier.
2. **Navigation relationships**: a table with source, destination, triggering action,
   condition (or "—"), source file and function, and status (confirmed / uncertain).
3. **Conditional navigation**: each condition explained once (what state it reads, where
   it is decided), so readers can understand the gates without opening the code.
4. **Deep links and external destinations**.
5. **Unverified or unresolved paths**: what you saw, why it could not be confirmed, and
   where someone should look.

Write both files in the language the user is conversing in, keeping code identifiers,
file paths and Mermaid as-is.

## Step 6 — Final cross-check before reporting

Before you declare the work done, go through the graph once more against the code:

- Every edge in the Mermaid appears in the relationships table with a file reference,
  and vice versa.
- No destination appears as two differently named nodes.
- Every tab, every `sheet`/`dialog`/`modal` call, every route definition you found has
  been placed somewhere (as a node, inside a parent node, or in the unresolved list).
- The Mermaid renders (or has been read through for the syntax traps above).

Then report: the two file paths, the counts of screens and edges, the modules found, any
limitations (areas of the code you could not analyse, generated or obfuscated code,
navigation driven by server config), and the unresolved relationships.
