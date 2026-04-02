# Bookmarks App — Design Spec

**Date:** 2026-03-29
**Status:** Approved

---

## Overview

A single-file HTML bookmark manager. No build step, no backend, no dependencies. Opens directly in a browser from `file://` or any static host. All data persists in `localStorage`.

---

## Architecture

**Single `index.html`** organized into clearly separated sections:

1. `<head>` — CSS variables for light/dark themes
2. `<body>` — top nav bar + main grid area + modal overlay
3. Data layer (JS) — localStorage read/write, data model functions
4. UI layer (JS) — render functions
5. Event handlers (JS) — interactions, drag-and-drop

No frameworks, no build tools, no external dependencies.

---

## Layout

**Top navigation bar (left → right):**
- App name/logo
- Folder tabs: "All" + one tab per folder (scrollable if many); tabs are draggable to reorder
- "＋ Folder" button — fixed at the right end of the tab strip, always visible (not scrollable with tabs)
- Search input
- Theme toggle button (cycles: Light → Dark → Auto)
- Import / Export buttons
- "+ Add Bookmark" button

**Main area:** responsive CSS grid using `auto-fill` + `minmax(220px, 1fr)`. Cards reflow automatically to any screen width or resolution.

---

## Data Model

Stored in `localStorage` under the key `bookmarks-app-data`:

```json
{
  "folders": [
    { "id": "uuid", "name": "Work", "order": 0 }
  ],
  "bookmarks": [
    {
      "id": "uuid",
      "folderId": "uuid",
      "title": "GitHub",
      "url": "https://github.com",
      "favicon": "https://www.google.com/s2/favicons?domain=github.com&sz=64",
      "faviconCustom": null,
      "description": "Code hosting",
      "order": 0,
      "tags": []
    }
  ]
}
```

**Notes:**
- `tags: []` is reserved for future use — no migration needed when tags are added.

---

## Favicon Strategy

**Fallback chain (in priority order):**

1. `faviconCustom` — if set and the image loads successfully → show it.
2. If `faviconCustom` is set but the image fails to load → skip `favicon`, go directly to letter-avatar. (The user overrode the auto favicon intentionally; do not silently revert to it.)
3. `favicon` (auto-fetched URL) — if `faviconCustom` is null and the image loads → show it.
4. If `favicon` fails to load or is empty → show letter-avatar.

**Letter-avatar:** first letter of the title in uppercase, white text, on a background color from a fixed palette of 8 using `hashCode(hostname) % 8`. `hostname` is `new URL(bookmark.url).hostname` (e.g. `github.com`). `hashCode` sums the char codes of that hostname string. Palette: `#4f46e5 #f59e0b #10b981 #3b82f6 #ef4444 #8b5cf6 #06b6d4 #f97316`.

**Auto-fetch URL:** `https://www.google.com/s2/favicons?domain=<domain>&sz=64`. Fetched client-side on bookmark add/save. No CORS issues.

**Custom override:** user supplies any image URL in the edit form. "Reset to auto" link sets `faviconCustom` to null and reverts to the auto-fetched favicon.

---

## Bookmark Card (Rich Style)

Each card displays:
- Favicon (32px, with fallback chain above)
- Title (bold)
- Optional description (secondary text, truncated to 2 lines with `line-clamp`)
- Hover overlay revealing Edit (pencil) and Delete (trash) icon buttons

**Click behavior:** Clicking the card (not the edit/delete buttons) opens the URL in a new tab. Set a module-level `isDragging` flag to `true` on `dragstart` and `false` on `dragend`. In the card's `onclick` handler, bail out if `isDragging` is true. This guards against browser inconsistencies in whether `click` fires after a drag.

---

## Add / Edit Modal

Single modal used for both adding and editing. Fields:
- **Title** — text input (required)
- **URL** — text input (required) + **Paste** button (`navigator.clipboard.readText()`)
- **Description** — optional text input
- **Folder** — dropdown (required; see default folder rules below)
- **Favicon override** — text input for custom image URL + "Reset to auto" link + live 32px favicon preview (shows the fallback chain result live as fields change)

**Default folder in dropdown:**
- Active specific folder tab → that folder pre-selected.
- "All" tab active → first folder by `order` pre-selected.
- Edit modal → bookmark's current folder pre-selected.

---

## Folder Management

- **"＋ Folder" button** is fixed at the right end of the tab strip (always visible). Clicking it opens a small inline text input after the last folder tab. Enter confirms (creates folder), Escape cancels.
- **Rename:** double-click a folder tab → tab becomes an inline text input. Enter or blur commits the rename. Escape cancels and reverts. On blur, use `setTimeout(0)` to defer the rename commit so the browser's natural click event on whatever the user clicked next fires after the commit — no synthetic events or flag coordination needed.
- **Delete:** hovering a folder tab reveals a × button. Clicking × shows a modal dialog with two options:
  - "Move bookmarks to:" + dropdown of all folders except the one being deleted (always shown; pre-selects the first remaining folder) + Confirm button
  - "Delete bookmarks too" + Confirm button
- **After deletion:** if the deleted folder was the active tab, switch to "All". Otherwise keep the current tab active.
- **Last folder protection:** if only one folder exists, its × button is hidden.

---

## Drag-to-Reorder

- **Bookmark cards are draggable only when a specific folder tab is active** (not "All", not during active search). This avoids cross-folder ambiguity.
- **Bookmark drag scope:** reorders within the same folder only. Moving a bookmark to a different folder is done via the edit modal's folder dropdown. Cards cannot be dropped onto folder tabs.
- **Folder tabs** are always draggable to reorder (independent of active tab or search state).
- `order` is updated by renumbering all siblings sequentially (0, 1, 2, …) based on their new DOM order after drop. All sibling records are written to `localStorage` on every drop — no fractional or gap strategy.

---

## Search

- Real-time filter as the user types (no submit required).
- Searches `title`, `url`, and `description` fields, case-insensitive.
- **Scope:** always searches all bookmarks regardless of active folder tab. Folder tab indicators remain visually unchanged; the grid shows all matching results.
- **During active search:** bookmark drag-and-drop is disabled (search results can span folders; reordering is undefined across folders).
- **Clearing search** (empty input) restores the view to bookmarks in the currently active folder tab.

---

## Import / Export

- **Export:** serialises the full `bookmarks-app-data` object to formatted JSON, downloads as `bookmarks.json`.
- **Import:** opens a file picker. The import file must be the full `bookmarks-app-data` shape (an object with `folders` array and `bookmarks` array — i.e. a file previously exported by this app). On file load:
  1. Parse JSON; if malformed or missing `folders`/`bookmarks` arrays, show error toast and abort — no data changed.
  2. Build a map of `importedFolderId → existingOrNewFolderId`:
     - For each object in the imported `folders` array: if a folder with the same `name` (case-insensitive) already exists in the current data, map the imported `id` to that existing folder's `id`. Otherwise create a new folder with a new UUID and map accordingly.
  3. For each object in the imported `bookmarks` array: resolve its `folderId` using the map from step 2. If a bookmark with the same `url` (case-insensitive) already exists anywhere, skip it. Otherwise add it with a new UUID and the resolved `folderId`.
  4. Show toast: "Imported X bookmarks across Y folders."

---

## Theme & Dark Mode

CSS custom properties (`--bg`, `--surface`, `--text`, `--border`, `--accent`, etc.) on `:root` for light mode, overridden on `[data-theme="dark"]` for dark mode.

**Three modes** cycled via a single toggle button (click to advance: Auto → Light → Dark → Auto):

| Mode | Button label | Behavior |
|---|---|---|
| Auto | 🖥 Auto | Applies theme based on `window.matchMedia('(prefers-color-scheme: dark)')`. Attaches a `change` listener so the theme updates live when the OS switches without a page reload. |
| Light | ☀ Light | Forces light theme |
| Dark | 🌙 Dark | Forces dark theme |

Preference saved to `localStorage` under `bookmarks-theme`. Default on first load: **Auto**.

---

## Error Handling & Edge Cases

| Scenario | Behavior |
|---|---|
| faviconCustom image fails to load | Skip auto favicon; show letter-avatar |
| Auto favicon image fails to load | Show letter-avatar |
| Clipboard paste permission denied | Paste button shows "Permission denied" tooltip for 2s |
| `localStorage` write fails (quota exceeded) | Toast: "Could not save — storage is full." Failed write not persisted; pre-existing data unaffected |
| Invalid URL on add/edit | Inline error below URL field; Save button disabled until `new URL(value)` succeeds |
| Import file malformed or invalid JSON | Error toast: "Import failed — invalid file." No data changed |
| Only one folder exists | × delete button hidden on that folder tab |
| Search active + drag attempted | Bookmark cards have `draggable="false"` during active search |

---

## Future Considerations (Out of Scope for v1)

- Tags — data model has `tags: []` ready; UI filter/chip UI needs adding
- PWA / offline support
- Sync across devices
