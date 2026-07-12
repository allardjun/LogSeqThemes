# TIPS.md — Theming Logseq (and porting Roam CSS)

Notes from porting `dracula-jun` and `base-v1` from Roam → Logseq.
Written for future-me, who will have forgotten all of this.

---

## 1. Where the source of truth actually is

There is no good published "list of Logseq CSS variables." The docs are
incomplete and the community lists on the web are **stale** — they reference
`--ls-*` names that newer builds no longer read first (see §2). Don't trust them.

**Read the app's own CSS instead.** The file that matters:

```
https://raw.githubusercontent.com/logseq/logseq/master/src/main/frontend/common.css
```

Useful branches: `master`, `feat/db` (the DB-version rewrite).

Fast recon:

```bash
curl -s https://raw.githubusercontent.com/logseq/logseq/master/src/main/frontend/common.css -o common.css

# every themeable variable the app actually reads
grep -oE '\-\-(ls|lx|rx)-[a-z0-9-]+' common.css | sort -u

# how a given surface resolves (this is the important one)
grep -n 'background-color: var(' common.css | head -20
```

**Gotcha:** the GitHub REST API (`api.github.com/repos/.../git/trees`) rate-limits
unauthenticated requests fast, and returns a JSON *error body* with HTTP 200-ish
framing — so a naive parse silently yields nothing. Skip the API. Hit
`raw.githubusercontent.com` directly and check the HTTP code:

```bash
curl -s -o out.css -w "%{http_code}" "$url"
```

**Better than all of the above:** just open DevTools in Logseq
(`Ctrl/Cmd+Shift+I`), inspect the element, and read the computed style. It tells
you the *real* winning selector and the *real* variable chain in your installed
version, which is the only version that matters. Do this first, not last.

---

## 2. THE BIG FOOTGUN: `--lx-*` shadows `--ls-*`

This is why my first theme "loaded" but the background never changed.

Current Logseq resolves surfaces through a **fallback chain**:

```css
background-color: var(--lx-gray-01, var(--ls-primary-background-color, hsl(var(--background))));
```

Read that carefully. `--lx-gray-01` is tried **first**. It is *defined* in modern
builds. Therefore `--ls-primary-background-color` — the variable every tutorial
on the internet tells you to set — **is never reached**. Your override is dead
code. No error, no warning, just a stubbornly default background.

**Rule: to change a color, override the variable that appears FIRST in the
fallback chain, not the one you recognize.**

Three generations of tokens coexist:

| Prefix  | What it is                          | Priority |
|---------|-------------------------------------|----------|
| `--lx-*` | Newer semantic ramp (Radix-style)  | **Wins** |
| `--ls-*` | Legacy Logseq vars                 | Fallback |
| `--rx-*` | Raw Radix scale                    | Last resort |

Safest move: **set both `--lx-*` and `--ls-*`.** Costs nothing, survives version
drift in either direction.

### The `--lx-gray-*` ramp (Radix 12-step semantics)

`01` = deepest background → `12` = strongest text. Approximate roles:

```
01 app background        07 UI border
02 subtle background     08 hovered border
03 UI element bg         09 solid bg
04 hovered UI bg         10 hovered solid
05 active bg / border    11 low-contrast text
06 subtle border         12 high-contrast text
```

Only a handful (`01, 04, 05, 06, 11, 12`, plus `--lx-gray-05-alpha`) were
actually referenced in the `common.css` I read; the rest I filled in by Radix
convention. If a mid-tone looks wrong, that's the place to look. Same ramp
shape for `--lx-accent-*` (links, tags).

---

## 3. Variable-name collisions with the design system

Logseq ships shadcn/Tailwind tokens in the global scope. If your theme defines a
palette variable with a colliding name, **you break the app's own styling.**

Names that are ALREADY TAKEN — never define these in `:root`:

- `--background`, `--foreground`
- `--accent`, `--primary`, `--secondary`, `--muted`, `--border`, `--ring`

They hold **HSL triples** (`0 0% 100%`), not hex, because they're consumed as
`hsl(var(--background))`. Assign a hex to `--background` and every consumer
computes `hsl(#282a36)` → invalid → element falls back or goes transparent.

**Rule: namespace your palette.** `--col-*` for raw hues, `--app-*` /
`--bg-*` / `--text-*` for semantic roles. (This is exactly why `base-v1`'s
`--accent` had to become `--app-accent` in the port.)

---

## 4. Selectors that actually exist (verified)

Roam's Blueprint class names have **zero** Logseq equivalents. Don't port them —
delete them. Logseq's real names:

| Thing              | Selector |
|--------------------|----------|
| Page title         | `h1.title`, `h1.title input`, `.ls-page-title-container` |
| Inline code        | `:not(pre) > code` |
| Tag                | `a.tag` |
| Page ref `[[x]]`   | `.page-ref` (brackets: `.bracket`) |
| Block ref          | `.block-ref` |
| Bold               | `strong`, `.bold` |
| Checkbox           | `.form-checkbox` (`:checked` for DONE) |
| Selected block     | `.block-highlight`, `.ls-block.selected` |
| Highlight `==x==`  | `mark` |
| Main canvas        | `#main-content-container`, `.cp__sidebar-main-content` |
| Left / right bars  | `#left-sidebar`, `#right-sidebar` |
| Header             | `#head`, `.cp__header` |

**Note:** `.page-title` / `.ls-page-title` do **not** exist. I guessed them
first and the monospace-title rule silently no-op'd. Verify in DevTools.

---

## 5. Roam → Logseq translation table

| Roam | Logseq |
|------|--------|
| `.roam-body-main` / `.roam-app` | `--lx-gray-01` (+ `#main-content-container`) |
| `.roam-sidebar-container` | `#left-sidebar` |
| `.rm-title-display` / `.rm-title-textarea` | `h1.title` |
| `.rm-page-ref-link-color` | `.page-ref` |
| `.rm-page-ref-brackets` | `.bracket` |
| `.rm-block-ref` | `.block-ref` |
| `.rm-bold` | `.bold` |
| `.check-container input:checked ~ .checkmark` | `.form-checkbox:checked` |
| `.roam-highlight` | `mark` |
| `.bp3-*` (all of it) | **nothing — delete** |
| `.kanban-*`, `.rm-clickable-pill`, `.rm-all-pages *` | no equivalent |

**Payoff:** the port is ~4× shorter. Most Roam theme CSS is specificity combat
against Blueprint. Logseq's semantic variables do that work for you — set a dozen
vars and popovers, menus, tables, settings all follow automatically.

---

## 6. Code blocks

Logseq renders fenced blocks with **CodeMirror 5** (`.CodeMirror`,
`.cm-keyword`, `.cm-string`, …), *not* CodeMirror 6. So any `.ͼa`-style CM6 rules
ported from modern Roam are inert — retarget them onto CM5 token classes.

Write selectors **without** the theme prefix (`.CodeMirror span.cm-keyword`, not
`.cm-s-default .cm-keyword`) so they apply regardless of the configured code
theme. If a token color still refuses to take, a named theme is overriding it:
Settings → Editor → code theme → `default`.

---

## 7. Practical workflow

- Install path: `<graph>/logseq/custom.css`. In-app: `⋯` → **Open custom.css**;
  after editing, `⋯` → **Reload** (a full restart is rarely needed).
- `custom.css` loads **last**, so equal specificity beats the app's own rules.
  You still need `!important` where Logseq itself used it.
- **Debug ritual for "my rule did nothing":** DevTools → inspect → look at the
  Styles pane. Either (a) your selector doesn't match the DOM (§4), or (b) your
  variable is being shadowed earlier in a fallback chain (§2). It is almost
  always one of those two.
- Keep the layered structure: **palette → semantic roles → component rules.**
  Reskinning then means editing only the palette block. This survived the port
  intact and is the main reason `base-v1` was easy to move.
- Logseq theming is version-sensitive. Re-check `common.css` after big upgrades —
  especially the DB version, which is a substantial CSS rewrite.
