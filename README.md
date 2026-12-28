# morz-ribbon-style-toolbar

A Ribbon-style formatting toolbar plugin for the Morz editor.

It rearranges the single-row formatting bar into a two-row grouped Ribbon: all **25 native buttons** are kept, and **Body** and **Underline** — previously buried in menus — are promoted to first-level buttons, for **27 buttons** in total.

**Takes over on enable**: once mounted, the native format bar is hidden automatically and only the Ribbon remains at the top of the editor; turning the plugin off restores the native bar.

> Chinese documentation: [README.zh.md](README.zh.md). On Morz 0.3.17+, the plugin intro dialog picks the README that matches the UI language.

## Layout within groups

Row-major, two items per row in each group (columns = ⌈items / 2⌉), so semantically adjacent items in the same group always stay side by side instead of staggering vertically:

| Group | Row 1 | Row 2 |
|---|---|---|
| Edit | Undo, Redo | Clear formatting |
| Heading | H2, H3 | Heading ▾, Body |
| Font | Bold, Italic, Underline | Highlight, Comment, Formats ▾ |
| Block | Bulleted list, Numbered list, Task list | Quote, Callout |
| Insert | Table, Image, Table of contents | YAML, Emoji, Code block |
| View | Focus mode, Fullscreen | Reading mode |

## Installation

**Plugin marketplace**: Morz → Settings → Third-party plugins → Marketplace → search for "Ribbon Toolbar".

**Manual**: copy `manifest.json`, `main.js`, and `icon.svg` into `%APPDATA%\com.morz.editor\plugins\morz-ribbon-toolbar\`, then go to Settings → Third-party plugins → **Refresh** → enable.
If that directory does not exist: Settings → Third-party plugins → "Open folder", copy this folder in, then refresh.

## Behavior

| Item | Description |
|---|---|
| Mount point | `ctx.ui.floatingHost` (fallback `.editor-pane`), `position:sticky` at the top of the editor; follows the host if it moves to another pane when switching documents |
| Repeated activation | Idempotent: stale `.mzr-ribbon` nodes and injected styles are removed before mounting, so hot reload never stacks two bars |
| Collapse / expand | Office-style: a persistent arrow on the right collapses the two-row Ribbon into a **28px group bar** (6 group-name pills); click a group name to pop up all of its commands, click the arrow again to expand. Double-clicking a group name toggles too; state is persisted across restarts. Command palette: "Ribbon: Collapse / expand toolbar" |
| Fully hidden | Second button at the top right (crossed-out eye): the Ribbon disappears from the page entirely and the native format bar comes back. Three ways back: **double-click the top edge of the editor**, command palette "Ribbon: Show / hide toolbar", or the "Hide Ribbon completely" switch in settings. Persisted across restarts |
| Scope | Markdown document views only. Three checks: `ctx.views.active().kind === "editor"`, the editor DOM is still attached and has size, and the path ends with `.md` / `.markdown` / `.mdx`; blank pages, attachments, and plugin views (e.g. Calendar) show no Ribbon and restore the native bar |
| View switching | Re-evaluated immediately on `ctx.views.onChange` and `ctx.active.onPathChange`; a low-frequency 400ms heartbeat compares the result as a fallback and only touches the DOM when it changes |
| Unload | `deactivate` and `ctx.onDispose` share one idempotent cleanup: remove Ribbon nodes, popups, and injected styles, and restore the native format bar — no ghost toolbar left over after safe mode / crash recovery |
| Hide native bar | Enabled by default: hides the whole `.toolbar-top-slot` (reclaiming its 41px, no blank gap); can be turned off in settings to let both bars coexist |
| Popups | Heading ▾ (7 items), Formats ▾ (9 items), Emoji (46), and per-group fold popups are drawn by the plugin; `position:fixed` keeps them inside the viewport |
| Language (i18n) | Follows the host UI language. Manifest provides English `name` / `description` plus `nameI18n.zh` / `descriptionI18n.zh`; every runtime string goes through `ctx.i18n.t(key, { en, zh })`. Hosts without `ctx.i18n` fall back to Chinese |

## Command mapping (27 items)

| Category | Count | Implementation |
|---|---|---|
| Direct `ctx.editor.runCommand` | 21 | Clear formatting, H2/H3, heading menu, Body, Bold, Italic, Underline, Highlight, Comment, 9 format-menu items, Lists ×3, Quote, Callout, Table, TOC, YAML, Code block, Fullscreen |
| Custom / approximate | 4 | Undo, Redo (SDK does not expose history; shortcuts are forwarded), Local image (`input[type=file]` + `vault.writeBlob`), Emoji (built-in panel) |
| Gaps | 2 | Focus mode, Reading mode — built into the host with no public plugin API; clicking shows a clear notice |

## Known limitations

- Inline-format "active" states are approximate (based on text markers near the cursor), not exact syntax-tree parsing
- "Body" (demote to paragraph) relies on `setHeading(0)`, which is undocumented in the SDK; a notice appears on failure
- Hiding the native bar relies on `.toolbar-top-slot` / `.toolbar-top` class names, internal structure not promised by the docs, so it may break after a host redesign
- Undo/redo dispatches `Ctrl/Cmd+Z` to the editor rather than an official command channel
- With split panes only one Ribbon is mounted; the inactive pane no longer has its own toolbar

## Permissions

| Permission | Purpose |
|---|---|
| `workspace` | Mount the Ribbon into the editor area and hide the native format bar |
| `views` | Read `ctx.views.active()` to tell whether the current view is a document view |
| `editor:insert` | Dispatch all formatting commands through `runCommand` |
| `editor:direct` | Read selection and cursor state to show active button states |
| `settings` | Persist "Hide native format bar" and other switches |
| `vault:write` | Write local images into `assets/` |

## Changelog

- **0.2.0** Adopted the recommended `morz.` plugin id prefix: the manifest `id` changed from `morz-ribbon` to `morz.ribbon-toolbar`, and the manual install folder in this README follows it (`plugins\morz-ribbon-toolbar\`). No functional changes. Note that settings are keyed by plugin id, so preferences reset once, and older `morz-ribbon` installs appear as a separate marketplace entry
- **0.1.7** Added i18n support and split the README by language. `manifest.json` now uses English `name` / `description` with `nameI18n.zh` / `descriptionI18n.zh` and `category: editing`; every user-visible string in `main.js` (button labels, menus, popups, notices, settings schema, command names, ARIA labels) now goes through `ctx.i18n.t(key, { en, zh })` and follows the host UI language, falling back to Chinese on hosts without `ctx.i18n`. English group names are wider, so folded group chips get a wider width tier (`mzr-en`) synced with the width calculation. Also fixed text-icon glyphs in the fold popup being squeezed into 16px and touching the label. `README.md` is now English, with the Chinese version in `README.zh.md`
- **0.1.6** Fixed "plugin incompatible and force-disabled": lowered `minAppVersion` from `0.3.0` to `0.1.0`. Morz carries two version series — the public `0.1.x` (currently 0.1.15) and the core `0.3.x` (0.3.15 inside the exe); a `0.3.0` threshold compared against the public version was treated as "Morz needs an update" and disabled the plugin. Also verified against SDK capability set v1.2: `ctx.editor.view/cm/runCommand`, `ctx.views.active/onChange`, `ctx.ui.floatingHost`, `ctx.settings.*`, `ctx.timers`, and `ctx.onDispose` are all within contract, so no code change was needed
- **0.1.5** Added the "Fully hidden" button (crossed-out eye): hides the Ribbon from every view in one click and restores the native format bar; recoverable via double-click on the top of the editor, the command palette, or the settings switch. **Also fixed a CSS structure bug**: a `.mzr-ribbon.is-off{display:none}` rule had been inserted inside the `.mzr-ribbon` rule, invalidating the whole rule including `padding` / `width` and making `is-off` hiding never take effect — the direct cause of "Ribbon still shows in non-md views"
- **0.1.4** Reworked the collapsed state into an Office-style group bar (28px): persistent expand/collapse arrow on the right, click a group name to pop up its commands, double-click a group name to toggle; persisted. In the event of showing on a non-Markdown view, a 28px strip no longer crowds the editor
- **0.1.3** Fixed "Ribbon still mounted on plugin views (Calendar etc.)": added the `views` permission (without it `ctx.views` was unavailable, so the check fell back to path only — which still pointed at the last `.md` while on a plugin view), added the hard check "editor DOM is still attached and has size", and a 400ms heartbeat fallback; cleanup now removes nodes and styles on unload so safe mode leaves no ghost toolbar
- **0.1.2** Restricted to Markdown document views only (release withdrawn): checked `ctx.views.active().kind` and the document extension
- **0.1.1** First public release. Measures width from the parent container, fixing the toolbar being covered when the right panel opens; narrow screens fold whole groups into "Group ▾" while keeping the two-row structure and height; repeated mounts are idempotent
- **0.1.0** 25-command mapping, 6 groups, two popup menus

## Release info

| Item | Value |
|---|---|
| Repository | https://github.com/juestchaos/morz-ribbon-style-toolbar |
| Plugin id | `morz.ribbon-toolbar` |
| Version / tag | `0.2.0` |
| Releases | https://github.com/juestchaos/morz-ribbon-style-toolbar/releases |
| Minimum client | `0.1.0` (no gate; the public 0.1.x and core 0.3.x series coexist, a hard threshold causes false mismatches) |
| Entry | `main.js`, exports `activate` / `deactivate` |
| License | MIT |

## Author

PKMer
