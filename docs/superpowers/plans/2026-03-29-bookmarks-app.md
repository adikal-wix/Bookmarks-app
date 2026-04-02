# Bookmarks App Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file `index.html` bookmark manager with folders, drag-to-reorder, search, import/export, and light/dark/auto theming — all backed by localStorage.

**Architecture:** One `index.html` file with clearly commented sections: CSS variables, HTML structure, a pure-function data layer, a UI render layer, and event handlers. The data layer is written as testable pure functions (no DOM side-effects) that can be verified in the browser console before wiring up. All persistence goes through a single `save()` function that catches localStorage quota errors.

**Tech Stack:** Vanilla HTML5, CSS custom properties, ES6 JavaScript (no modules — inline `<script>`), HTML5 Drag-and-Drop API, `navigator.clipboard`, `URL` constructor, `prefers-color-scheme` media query.

---

## File Structure

```
index.html          — entire app (single file)
  ├── <head>        — CSS variables, reset, component styles
  ├── <body>        — nav bar, grid area, modal, toast
  └── <script>      — data layer → UI layer → event handlers
```

---

## Task 1: HTML Skeleton + CSS Variables

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the HTML skeleton with all structural elements**

```html
<!DOCTYPE html>
<html lang="en" data-theme="auto">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bookmarks</title>
  <style>
    /* ── THEME VARIABLES ───────────────────────────── */
    :root {
      --bg:        #f8fafc;
      --surface:   #ffffff;
      --surface2:  #f1f5f9;
      --border:    #e2e8f0;
      --text:      #1e293b;
      --text2:     #64748b;
      --accent:    #3b82f6;
      --accent-h:  #2563eb;
      --danger:    #ef4444;
      --shadow:    0 1px 3px rgba(0,0,0,.08), 0 1px 2px rgba(0,0,0,.04);
      --radius:    10px;
      --transition: 150ms ease;
    }
    [data-theme="dark"] {
      --bg:        #0f172a;
      --surface:   #1e293b;
      --surface2:  #334155;
      --border:    #334155;
      --text:      #f1f5f9;
      --text2:     #94a3b8;
      --shadow:    0 1px 3px rgba(0,0,0,.3);
    }

    /* ── RESET & BASE ──────────────────────────────── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      transition: background var(--transition), color var(--transition);
    }

    /* ── TOP NAV ───────────────────────────────────── */
    .nav {
      position: sticky; top: 0; z-index: 100;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 0 16px;
      display: flex;
      align-items: center;
      gap: 8px;
      height: 56px;
    }
    .nav-logo {
      font-weight: 700;
      font-size: 15px;
      color: var(--text);
      white-space: nowrap;
      margin-right: 4px;
    }
    .tab-strip-wrapper {
      flex: 1;
      overflow-x: auto;
      display: flex;
      align-items: center;
      gap: 2px;
      scrollbar-width: none;
    }
    .tab-strip-wrapper::-webkit-scrollbar { display: none; }
    .tab {
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      white-space: nowrap;
      color: var(--text2);
      border: none;
      background: none;
      position: relative;
      user-select: none;
    }
    .tab:hover { background: var(--surface2); color: var(--text); }
    .tab.active { background: var(--accent); color: #fff; }
    .tab-delete {
      display: none;
      position: absolute;
      top: -4px; right: -4px;
      width: 16px; height: 16px;
      border-radius: 50%;
      background: var(--danger);
      color: #fff;
      font-size: 10px;
      line-height: 16px;
      text-align: center;
      cursor: pointer;
      border: none;
    }
    .tab:hover .tab-delete { display: block; }
    .btn-add-folder {
      padding: 5px 10px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 600;
      border: 1px dashed var(--border);
      background: none;
      color: var(--text2);
      cursor: pointer;
      white-space: nowrap;
      flex-shrink: 0;
    }
    .btn-add-folder:hover { border-color: var(--accent); color: var(--accent); }
    .nav-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }
    .search-input {
      padding: 6px 10px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--surface2);
      color: var(--text);
      font-size: 13px;
      width: 180px;
      outline: none;
    }
    .search-input:focus { border-color: var(--accent); }
    .btn {
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      white-space: nowrap;
    }
    .btn:hover { background: var(--surface2); }
    .btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }
    .btn-primary:hover { background: var(--accent-h); border-color: var(--accent-h); }
    .btn-danger { color: var(--danger); border-color: var(--danger); }
    .btn-danger:hover { background: var(--danger); color: #fff; }

    /* ── MAIN GRID ─────────────────────────────────── */
    .main { padding: 24px 16px; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 12px;
    }
    .empty-state {
      grid-column: 1/-1;
      text-align: center;
      padding: 64px 0;
      color: var(--text2);
      font-size: 15px;
    }

    /* ── BOOKMARK CARD ─────────────────────────────── */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      cursor: pointer;
      position: relative;
      box-shadow: var(--shadow);
      transition: box-shadow var(--transition), transform var(--transition);
    }
    .card:hover { box-shadow: 0 4px 12px rgba(0,0,0,.12); transform: translateY(-1px); }
    .card.drag-over { border-color: var(--accent); }
    .card.dragging { opacity: .4; }
    .card-header { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; }
    .card-favicon {
      width: 32px; height: 32px;
      border-radius: 6px;
      object-fit: contain;
      flex-shrink: 0;
    }
    .card-favicon-avatar {
      width: 32px; height: 32px;
      border-radius: 6px;
      display: flex; align-items: center; justify-content: center;
      font-size: 14px; font-weight: 700; color: #fff;
      flex-shrink: 0;
    }
    .card-title { font-weight: 600; font-size: 14px; color: var(--text); }
    .card-desc {
      font-size: 12px;
      color: var(--text2);
      line-height: 1.5;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }
    .card-actions {
      display: none;
      position: absolute;
      top: 8px; right: 8px;
      gap: 4px;
    }
    .card:hover .card-actions { display: flex; }
    .card-action-btn {
      width: 28px; height: 28px;
      border-radius: 6px;
      border: none;
      background: var(--surface2);
      color: var(--text2);
      cursor: pointer;
      font-size: 13px;
      display: flex; align-items: center; justify-content: center;
    }
    .card-action-btn:hover { background: var(--border); color: var(--text); }

    /* ── MODAL ─────────────────────────────────────── */
    .modal-backdrop {
      display: none;
      position: fixed; inset: 0;
      background: rgba(0,0,0,.4);
      z-index: 200;
      align-items: center;
      justify-content: center;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: var(--surface);
      border-radius: 14px;
      padding: 24px;
      width: min(480px, 95vw);
      box-shadow: 0 20px 60px rgba(0,0,0,.2);
    }
    .modal-title { font-size: 17px; font-weight: 700; margin-bottom: 20px; }
    .field { margin-bottom: 16px; }
    .field label { display: block; font-size: 12px; font-weight: 600; color: var(--text2); margin-bottom: 6px; text-transform: uppercase; letter-spacing: .5px; }
    .field-row { display: flex; gap: 6px; }
    .field input, .field select, .field textarea {
      width: 100%;
      padding: 8px 10px;
      border-radius: 7px;
      border: 1px solid var(--border);
      background: var(--surface2);
      color: var(--text);
      font-size: 14px;
      outline: none;
      font-family: inherit;
    }
    .field input:focus, .field select:focus { border-color: var(--accent); }
    .field-error { font-size: 11px; color: var(--danger); margin-top: 4px; display: none; }
    .favicon-preview-row { display: flex; align-items: center; gap: 10px; margin-top: 8px; }
    .modal-footer { display: flex; justify-content: flex-end; gap: 8px; margin-top: 20px; }

    /* ── TOAST ─────────────────────────────────────── */
    .toast {
      position: fixed;
      bottom: 24px; left: 50%;
      transform: translateX(-50%) translateY(80px);
      background: var(--text);
      color: var(--bg);
      padding: 10px 18px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 500;
      z-index: 500;
      transition: transform .25s ease;
      pointer-events: none;
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    /* ── CONFIRM DIALOG ────────────────────────────── */
    .confirm-modal {
      background: var(--surface);
      border-radius: 14px;
      padding: 24px;
      width: min(380px, 95vw);
      box-shadow: 0 20px 60px rgba(0,0,0,.2);
    }
    .confirm-title { font-size: 16px; font-weight: 700; margin-bottom: 8px; }
    .confirm-body { font-size: 14px; color: var(--text2); margin-bottom: 20px; line-height: 1.5; }
    .confirm-footer { display: flex; flex-direction: column; gap: 8px; }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav class="nav">
    <span class="nav-logo">⚡ Bookmarks</span>
    <div class="tab-strip-wrapper" id="tabStrip"></div>
    <button class="btn-add-folder" id="btnAddFolder">＋ Folder</button>
    <div class="nav-actions">
      <input class="search-input" id="searchInput" type="search" placeholder="Search…">
      <button class="btn" id="btnTheme">🖥 Auto</button>
      <button class="btn" id="btnImport">Import</button>
      <button class="btn" id="btnExport">Export</button>
      <button class="btn btn-primary" id="btnAddBookmark">+ Add</button>
    </div>
  </nav>
  <input type="file" id="importFile" accept=".json" style="display:none">

  <!-- MAIN GRID -->
  <main class="main">
    <div class="grid" id="grid"></div>
  </main>

  <!-- ADD/EDIT MODAL -->
  <div class="modal-backdrop" id="bookmarkModal">
    <div class="modal">
      <div class="modal-title" id="modalTitle">Add Bookmark</div>
      <div class="field">
        <label>Title *</label>
        <input type="text" id="fieldTitle" placeholder="GitHub">
        <div class="field-error" id="errTitle">Title is required</div>
      </div>
      <div class="field">
        <label>URL *</label>
        <div class="field-row">
          <input type="url" id="fieldUrl" placeholder="https://github.com" style="flex:1">
          <button class="btn" id="btnPaste" type="button">Paste</button>
        </div>
        <div class="field-error" id="errUrl">Enter a valid URL</div>
      </div>
      <div class="field">
        <label>Description</label>
        <input type="text" id="fieldDesc" placeholder="Optional description">
      </div>
      <div class="field">
        <label>Folder *</label>
        <select id="fieldFolder"></select>
      </div>
      <div class="field">
        <label>Custom Favicon URL <span style="font-weight:400;text-transform:none">(optional)</span></label>
        <input type="url" id="fieldFavicon" placeholder="https://example.com/icon.png">
        <div class="favicon-preview-row">
          <div id="faviconPreview"></div>
          <button class="btn" id="btnResetFavicon" type="button" style="font-size:12px">Reset to auto</button>
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn" id="btnModalCancel">Cancel</button>
        <button class="btn btn-primary" id="btnModalSave">Save</button>
      </div>
    </div>
  </div>

  <!-- CONFIRM / DELETE-FOLDER MODAL -->
  <div class="modal-backdrop" id="confirmModal">
    <div class="confirm-modal">
      <div class="confirm-title" id="confirmTitle"></div>
      <div class="confirm-body" id="confirmBody"></div>
      <div class="confirm-footer" id="confirmFooter"></div>
    </div>
  </div>

  <!-- TOAST -->
  <div class="toast" id="toast"></div>

  <script>
    // ── DATA LAYER ──────────────────────────────────────────────────────────
    // (Tasks 2–3 fill this section)

    // ── UI LAYER ────────────────────────────────────────────────────────────
    // (Tasks 4–10 fill this section)

    // ── EVENT HANDLERS ──────────────────────────────────────────────────────
    // (Tasks 4–10 fill this section)
  </script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify structure**

Open `index.html` in a browser. Check:
- Nav bar visible with logo, empty tab strip, search, theme button, import/export/add buttons
- No console errors
- Dark area (main) shows below nav

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: HTML skeleton with CSS variables and layout structure"
```

---

## Task 2: Data Layer

**Files:**
- Modify: `index.html` — fill the `DATA LAYER` script section

All functions are pure or operate only on the in-memory `state` object. `save()` is the only function that touches `localStorage`.

- [ ] **Step 1: Write the data layer**

Replace the `// (Tasks 2–3 fill this section)` comment under `DATA LAYER` with:

```js
// ── DATA LAYER ──────────────────────────────────────────────────────────

const STORAGE_KEY = 'bookmarks-app-data';
const THEME_KEY   = 'bookmarks-theme';
const AVATAR_PALETTE = ['#4f46e5','#f59e0b','#10b981','#3b82f6','#ef4444','#8b5cf6','#06b6d4','#f97316'];

function uuid() {
  return crypto.randomUUID ? crypto.randomUUID()
    : 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, c => {
        const r = Math.random()*16|0;
        return (c==='x'?r:(r&0x3|0x8)).toString(16);
      });
}

function hashCode(str) {
  let h = 0;
  for (let i = 0; i < str.length; i++) h += str.charCodeAt(i);
  return h;
}

function hostnameOf(url) {
  try { return new URL(url).hostname; } catch { return url; }
}

function avatarColor(url) {
  return AVATAR_PALETTE[hashCode(hostnameOf(url)) % AVATAR_PALETTE.length];
}

function autoFaviconUrl(url) {
  const host = hostnameOf(url);
  return `https://www.google.com/s2/favicons?domain=${host}&sz=64`;
}

// ── State ────────────────────────────────────────────────────────────────
let state = { folders: [], bookmarks: [] };

function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) state = JSON.parse(raw);
  } catch { /* corrupt data — start fresh */ }
}

function save() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  } catch (e) {
    if (e.name === 'QuotaExceededError') showToast('Could not save — storage is full.');
  }
}

// ── Folder CRUD ──────────────────────────────────────────────────────────
function createFolder(name) {
  const order = state.folders.length;
  const folder = { id: uuid(), name, order };
  state.folders.push(folder);
  save();
  return folder;
}

function renameFolder(id, name) {
  const f = state.folders.find(f => f.id === id);
  if (f) { f.name = name; save(); }
}

function deleteFolder(id, targetId) {
  // targetId: move bookmarks here. null = delete bookmarks too.
  if (targetId) {
    state.bookmarks.forEach(b => { if (b.folderId === id) b.folderId = targetId; });
  } else {
    state.bookmarks = state.bookmarks.filter(b => b.folderId !== id);
  }
  state.folders = state.folders.filter(f => f.id !== id);
  reorderFolders(state.folders.map(f => f.id));
  save();
}

function reorderFolders(orderedIds) {
  orderedIds.forEach((id, i) => {
    const f = state.folders.find(f => f.id === id);
    if (f) f.order = i;
  });
  state.folders.sort((a, b) => a.order - b.order);
  save();
}

// ── Bookmark CRUD ────────────────────────────────────────────────────────
function createBookmark({ title, url, description, folderId, faviconCustom }) {
  const order = state.bookmarks.filter(b => b.folderId === folderId).length;
  const bm = {
    id: uuid(), folderId, title, url,
    favicon: autoFaviconUrl(url),
    faviconCustom: faviconCustom || null,
    description: description || '',
    order, tags: []
  };
  state.bookmarks.push(bm);
  save();
  return bm;
}

function updateBookmark(id, fields) {
  const bm = state.bookmarks.find(b => b.id === id);
  if (!bm) return;
  Object.assign(bm, fields);
  if (fields.url) bm.favicon = autoFaviconUrl(fields.url);
  save();
}

function deleteBookmark(id) {
  state.bookmarks = state.bookmarks.filter(b => b.id !== id);
  save();
}

function reorderBookmarks(folderId, orderedIds) {
  orderedIds.forEach((id, i) => {
    const b = state.bookmarks.find(b => b.id === id);
    if (b) b.order = i;
  });
  save();
}

function bookmarksInFolder(folderId) {
  return state.bookmarks
    .filter(b => b.folderId === folderId)
    .sort((a, b) => a.order - b.order);
}

function sortedFolders() {
  return [...state.folders].sort((a, b) => a.order - b.order);
}
```

- [ ] **Step 2: Verify data layer in browser console**

Open `index.html`, open DevTools console and run:

```js
// Seed test data
createFolder('Work');
createFolder('News');
createBookmark({ title: 'GitHub', url: 'https://github.com', folderId: state.folders[0].id });
createBookmark({ title: 'HN', url: 'https://news.ycombinator.com', folderId: state.folders[1].id });

// Verify
console.log(state.folders.length === 2);          // true
console.log(state.bookmarks.length === 2);        // true
console.log(bookmarksInFolder(state.folders[0].id).length === 1); // true
console.log(hostnameOf('https://github.com'));     // "github.com"
console.log(autoFaviconUrl('https://github.com')); // "https://www.google.com/s2/favicons?domain=github.com&sz=64"
console.log(avatarColor('https://github.com'));    // one of the palette colors

// Verify persistence
save();
const raw = localStorage.getItem('bookmarks-app-data');
console.log(JSON.parse(raw).folders.length === 2); // true
```

All assertions must log `true`. Clear localStorage after testing: `localStorage.clear()`.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: data layer with localStorage CRUD and pure helper functions"
```

---

## Task 3: Theme Toggle

**Files:**
- Modify: `index.html` — fill the `EVENT HANDLERS` section with theme logic

- [ ] **Step 1: Write theme logic**

Add to the `EVENT HANDLERS` section:

```js
// ── THEME ────────────────────────────────────────────────────────────────
const THEMES = ['auto', 'light', 'dark'];
const THEME_LABELS = { auto: '🖥 Auto', light: '☀ Light', dark: '🌙 Dark' };

let currentTheme = localStorage.getItem(THEME_KEY) || 'auto';

function applyTheme(theme) {
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  const isDark = theme === 'dark' || (theme === 'auto' && prefersDark);
  document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
  document.getElementById('btnTheme').textContent = THEME_LABELS[theme];
}

function cycleTheme() {
  currentTheme = THEMES[(THEMES.indexOf(currentTheme) + 1) % THEMES.length];
  localStorage.setItem(THEME_KEY, currentTheme);
  applyTheme(currentTheme);
}

// React to OS-level theme changes when in Auto mode
window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', () => {
  if (currentTheme === 'auto') applyTheme('auto');
});

document.getElementById('btnTheme').addEventListener('click', cycleTheme);

// Apply theme on load
applyTheme(currentTheme);
```

- [ ] **Step 2: Verify in browser**

Open `index.html`. Check:
- Button shows "🖥 Auto" initially
- Clicking cycles to "☀ Light" → page goes light
- Clicking again: "🌙 Dark" → page goes dark
- Clicking again: "🖥 Auto" → restores OS preference
- Reload page — theme preference is remembered

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: light/dark/auto theme toggle with OS preference listener"
```

---

## Task 4: Toast Helper

**Files:**
- Modify: `index.html` — add `showToast` to UI layer before it's used by other tasks

- [ ] **Step 1: Write toast function**

Add to the `UI LAYER` section (before the event handlers):

```js
// ── TOAST ────────────────────────────────────────────────────────────────
let toastTimer;
function showToast(msg, duration = 3000) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), duration);
}
```

- [ ] **Step 2: Verify in browser console**

```js
showToast('Hello from toast!');
// Toast slides up from bottom, disappears after 3s
showToast('Error message', 5000);
// Toast shows for 5s
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: toast notification helper"
```

---

## Task 5: Folder Tabs + Bookmark Grid Render

**Files:**
- Modify: `index.html` — add `renderTabs()`, `renderGrid()`, `renderFavicon()` to UI layer; wire up initial load

- [ ] **Step 1: Write render functions**

Add to the `UI LAYER` section:

```js
// ── STATE: active tab & search ───────────────────────────────────────────
let activeFolder = 'all'; // 'all' or a folder id
let searchQuery  = '';
let isDragging   = false;

// ── FAVICON RENDER ───────────────────────────────────────────────────────
function renderFaviconEl(bm, size = 32) {
  const wrapper = document.createElement('div');

  function showAvatar() {
    const avatar = document.createElement('div');
    avatar.className = 'card-favicon-avatar';
    avatar.style.width  = size + 'px';
    avatar.style.height = size + 'px';
    avatar.style.background = avatarColor(bm.url);
    avatar.textContent = (bm.title || '?')[0].toUpperCase();
    wrapper.appendChild(avatar);
  }

  const src = bm.faviconCustom || bm.favicon;
  if (!src) { showAvatar(); return wrapper; }

  const img = document.createElement('img');
  img.className = 'card-favicon';
  img.style.width = size + 'px';
  img.style.height = size + 'px';
  img.src = src;
  img.alt = '';
  img.onerror = () => {
    img.remove();
    showAvatar();
  };
  wrapper.appendChild(img);
  return wrapper;
}

// ── TABS ─────────────────────────────────────────────────────────────────
function renderTabs() {
  const strip = document.getElementById('tabStrip');
  strip.innerHTML = '';

  // "All" tab
  const all = document.createElement('button');
  all.className = 'tab' + (activeFolder === 'all' ? ' active' : '');
  all.textContent = 'All';
  all.dataset.id = 'all';
  strip.appendChild(all);

  sortedFolders().forEach(f => {
    const tab = document.createElement('button');
    tab.className = 'tab' + (activeFolder === f.id ? ' active' : '');
    tab.dataset.id = f.id;
    tab.draggable = true;

    const label = document.createElement('span');
    label.textContent = f.name;
    tab.appendChild(label);

    // Hide × if only one folder
    if (state.folders.length > 1) {
      const del = document.createElement('button');
      del.className = 'tab-delete';
      del.textContent = '×';
      del.title = 'Delete folder';
      del.dataset.folderId = f.id;
      tab.appendChild(del);
    }

    strip.appendChild(tab);
  });
}

// ── GRID ─────────────────────────────────────────────────────────────────
function renderGrid() {
  const grid = document.getElementById('grid');
  grid.innerHTML = '';

  let bms;
  if (searchQuery) {
    const q = searchQuery.toLowerCase();
    bms = state.bookmarks.filter(b =>
      b.title.toLowerCase().includes(q) ||
      b.url.toLowerCase().includes(q) ||
      (b.description || '').toLowerCase().includes(q)
    );
  } else if (activeFolder === 'all') {
    bms = [...state.bookmarks].sort((a, b) => a.order - b.order);
  } else {
    bms = bookmarksInFolder(activeFolder);
  }

  if (bms.length === 0) {
    const empty = document.createElement('div');
    empty.className = 'empty-state';
    empty.textContent = searchQuery ? 'No results found.' : 'No bookmarks yet. Click + Add to get started.';
    grid.appendChild(empty);
    return;
  }

  const draggable = !searchQuery && activeFolder !== 'all';

  bms.forEach(bm => {
    const card = document.createElement('div');
    card.className = 'card';
    card.dataset.id = bm.id;
    card.draggable = draggable;

    const header = document.createElement('div');
    header.className = 'card-header';
    header.appendChild(renderFaviconEl(bm));

    const title = document.createElement('div');
    title.className = 'card-title';
    title.textContent = bm.title;
    header.appendChild(title);
    card.appendChild(header);

    if (bm.description) {
      const desc = document.createElement('div');
      desc.className = 'card-desc';
      desc.textContent = bm.description;
      card.appendChild(desc);
    }

    const actions = document.createElement('div');
    actions.className = 'card-actions';
    actions.innerHTML = `
      <button class="card-action-btn" data-action="edit" data-id="${bm.id}" title="Edit">✏️</button>
      <button class="card-action-btn" data-action="delete" data-id="${bm.id}" title="Delete">🗑️</button>
    `;
    card.appendChild(actions);

    grid.appendChild(card);
  });
}

// ── INITIAL RENDER ────────────────────────────────────────────────────────
load();
renderTabs();
renderGrid();
```

- [ ] **Step 2: Verify in browser**

Open `index.html`. Open console and seed data:
```js
createFolder('Work');
createBookmark({ title:'GitHub', url:'https://github.com', folderId: state.folders[0].id, description:'Code hosting' });
renderTabs(); renderGrid();
```
Check:
- "All" and "Work" tabs appear; "All" is active
- GitHub card appears with favicon (or letter avatar), title, description
- Hovering card reveals edit/delete buttons
- × appears on Work tab (only one folder, so it should be hidden — only shows when > 1 folders)
- Add a second folder: `createFolder('News'); renderTabs()` — × now appears on hover of both tabs

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: folder tabs and bookmark grid render with favicon fallback"
```

---

## Task 6: Tab Interaction (click, rename, add folder)

**Files:**
- Modify: `index.html` — add tab click, rename, and add-folder event handlers

- [ ] **Step 1: Write tab interaction handlers**

Add to the `EVENT HANDLERS` section:

```js
// ── TAB INTERACTIONS ─────────────────────────────────────────────────────

// Tab click — switch active folder
document.getElementById('tabStrip').addEventListener('click', e => {
  const del = e.target.closest('.tab-delete');
  if (del) {
    e.stopPropagation();
    openDeleteFolderDialog(del.dataset.folderId);
    return;
  }
  const tab = e.target.closest('.tab');
  if (!tab) return;
  activeFolder = tab.dataset.id;
  searchQuery = '';
  document.getElementById('searchInput').value = '';
  renderTabs();
  renderGrid();
});

// Tab double-click — inline rename
document.getElementById('tabStrip').addEventListener('dblclick', e => {
  const tab = e.target.closest('.tab');
  if (!tab || tab.dataset.id === 'all') return;
  const folderId = tab.dataset.id;
  const label = tab.querySelector('span');
  const original = label.textContent;

  const input = document.createElement('input');
  input.value = original;
  input.style.cssText = 'width:80px;font:inherit;border:none;outline:none;background:transparent;';
  label.replaceWith(input);
  input.focus(); input.select();

  function commit() {
    const name = input.value.trim() || original;
    renameFolder(folderId, name);
    renderTabs(); renderGrid();
  }
  function cancel() { renderTabs(); }

  input.addEventListener('keydown', e => {
    if (e.key === 'Enter') { e.preventDefault(); commit(); }
    if (e.key === 'Escape') { e.preventDefault(); cancel(); }
  });
  input.addEventListener('blur', () => setTimeout(commit, 0));
});

// Add folder button
document.getElementById('btnAddFolder').addEventListener('click', () => {
  const strip = document.getElementById('tabStrip');
  const input = document.createElement('input');
  input.placeholder = 'Folder name';
  input.style.cssText = 'padding:4px 8px;border-radius:6px;border:1px solid var(--accent);font:inherit;font-size:13px;outline:none;width:110px;background:var(--surface);color:var(--text);';
  strip.appendChild(input);
  input.focus();

  function confirm() {
    const name = input.value.trim();
    input.remove();
    if (name) {
      const f = createFolder(name);
      activeFolder = f.id;
      renderTabs(); renderGrid();
    }
  }
  input.addEventListener('keydown', e => {
    if (e.key === 'Enter') confirm();
    if (e.key === 'Escape') input.remove();
  });
  input.addEventListener('blur', confirm);
});

// Delete folder dialog
function openDeleteFolderDialog(folderId) {
  const folder = state.folders.find(f => f.id === folderId);
  const others = sortedFolders().filter(f => f.id !== folderId);

  const title = document.getElementById('confirmTitle');
  const body  = document.getElementById('confirmBody');
  const footer = document.getElementById('confirmFooter');
  title.textContent = `Delete "${folder.name}"?`;
  body.textContent  = 'What should happen to its bookmarks?';
  footer.innerHTML  = '';

  // "Move to" option
  const moveRow = document.createElement('div');
  moveRow.style.cssText = 'display:flex;gap:8px;align-items:center;';
  const sel = document.createElement('select');
  sel.style.cssText = 'flex:1;padding:7px;border-radius:6px;border:1px solid var(--border);background:var(--surface2);color:var(--text);font:inherit;';
  others.forEach(f => {
    const opt = document.createElement('option');
    opt.value = f.id; opt.textContent = f.name;
    sel.appendChild(opt);
  });
  const moveBtn = document.createElement('button');
  moveBtn.className = 'btn btn-primary';
  moveBtn.textContent = 'Move & Delete';
  moveBtn.onclick = () => {
    deleteFolder(folderId, sel.value);
    if (activeFolder === folderId) activeFolder = 'all';
    closeConfirm(); renderTabs(); renderGrid();
  };
  moveRow.appendChild(sel); moveRow.appendChild(moveBtn);
  footer.appendChild(moveRow);

  // "Delete too" option
  const delBtn = document.createElement('button');
  delBtn.className = 'btn btn-danger';
  delBtn.textContent = 'Delete Bookmarks Too';
  delBtn.onclick = () => {
    deleteFolder(folderId, null);
    if (activeFolder === folderId) activeFolder = 'all';
    closeConfirm(); renderTabs(); renderGrid();
  };
  footer.appendChild(delBtn);

  const cancelBtn = document.createElement('button');
  cancelBtn.className = 'btn';
  cancelBtn.textContent = 'Cancel';
  cancelBtn.onclick = closeConfirm;
  footer.appendChild(cancelBtn);

  document.getElementById('confirmModal').classList.add('open');
}

function closeConfirm() {
  document.getElementById('confirmModal').classList.remove('open');
}
document.getElementById('confirmModal').addEventListener('click', e => {
  if (e.target === document.getElementById('confirmModal')) closeConfirm();
});
```

- [ ] **Step 2: Verify in browser**

Seed two folders and a bookmark. Then:
- Click folder tab → grid updates to show only that folder's bookmarks
- Click "All" → all bookmarks shown
- Double-click a folder tab → inline input appears, rename works (Enter/Escape)
- Click "＋ Folder" → inline input in tab strip, Enter creates folder
- Click × on a folder (when >1 exist) → delete dialog appears with Move/Delete options

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: folder tab click, rename, add, and delete interactions"
```

---

## Task 7: Add / Edit Bookmark Modal

**Files:**
- Modify: `index.html` — add modal open/close, form validation, favicon preview, paste button, save handler

- [ ] **Step 1: Write modal logic**

Add to the `EVENT HANDLERS` section:

```js
// ── BOOKMARK MODAL ────────────────────────────────────────────────────────
let editingId = null; // null = adding, string = editing

function populateFolderDropdown(selectedId) {
  const sel = document.getElementById('fieldFolder');
  sel.innerHTML = '';
  sortedFolders().forEach(f => {
    const opt = document.createElement('option');
    opt.value = f.id; opt.textContent = f.name;
    if (f.id === selectedId) opt.selected = true;
    sel.appendChild(opt);
  });
}

function openAddModal() {
  editingId = null;
  document.getElementById('modalTitle').textContent = 'Add Bookmark';
  document.getElementById('fieldTitle').value = '';
  document.getElementById('fieldUrl').value = '';
  document.getElementById('fieldDesc').value = '';
  document.getElementById('fieldFavicon').value = '';
  document.getElementById('errTitle').style.display = 'none';
  document.getElementById('errUrl').style.display = 'none';
  const defaultFolder = activeFolder !== 'all'
    ? activeFolder
    : (sortedFolders()[0]?.id || '');
  populateFolderDropdown(defaultFolder);
  updateFaviconPreview();
  document.getElementById('bookmarkModal').classList.add('open');
  document.getElementById('fieldTitle').focus();
}

function openEditModal(id) {
  const bm = state.bookmarks.find(b => b.id === id);
  if (!bm) return;
  editingId = id;
  document.getElementById('modalTitle').textContent = 'Edit Bookmark';
  document.getElementById('fieldTitle').value = bm.title;
  document.getElementById('fieldUrl').value = bm.url;
  document.getElementById('fieldDesc').value = bm.description || '';
  document.getElementById('fieldFavicon').value = bm.faviconCustom || '';
  document.getElementById('errTitle').style.display = 'none';
  document.getElementById('errUrl').style.display = 'none';
  populateFolderDropdown(bm.folderId);
  updateFaviconPreview();
  document.getElementById('bookmarkModal').classList.add('open');
}

function closeModal() {
  document.getElementById('bookmarkModal').classList.remove('open');
}

function updateFaviconPreview() {
  const url       = document.getElementById('fieldUrl').value;
  const override  = document.getElementById('fieldFavicon').value.trim();
  const preview   = document.getElementById('faviconPreview');
  preview.innerHTML = '';

  const fakeBm = {
    url: url || 'https://example.com',
    title: document.getElementById('fieldTitle').value || '?',
    favicon: autoFaviconUrl(url || 'https://example.com'),
    faviconCustom: override || null,
  };
  preview.appendChild(renderFaviconEl(fakeBm, 32));
}

function validateModal() {
  let ok = true;
  const title = document.getElementById('fieldTitle').value.trim();
  const url   = document.getElementById('fieldUrl').value.trim();
  if (!title) { document.getElementById('errTitle').style.display = 'block'; ok = false; }
  else         { document.getElementById('errTitle').style.display = 'none'; }
  try { new URL(url); document.getElementById('errUrl').style.display = 'none'; }
  catch { document.getElementById('errUrl').style.display = 'block'; ok = false; }
  return ok;
}

function saveModal() {
  if (!validateModal()) return;
  const title       = document.getElementById('fieldTitle').value.trim();
  const url         = document.getElementById('fieldUrl').value.trim();
  const description = document.getElementById('fieldDesc').value.trim();
  const folderId    = document.getElementById('fieldFolder').value;
  const faviconCustom = document.getElementById('fieldFavicon').value.trim() || null;

  if (editingId) {
    updateBookmark(editingId, { title, url, description, folderId, faviconCustom });
  } else {
    createBookmark({ title, url, description, folderId, faviconCustom });
  }
  closeModal();
  renderGrid();
}

// Paste button
document.getElementById('btnPaste').addEventListener('click', async () => {
  try {
    const text = await navigator.clipboard.readText();
    document.getElementById('fieldUrl').value = text;
    updateFaviconPreview();
  } catch {
    const btn = document.getElementById('btnPaste');
    const orig = btn.textContent;
    btn.textContent = 'Permission denied';
    setTimeout(() => btn.textContent = orig, 2000);
  }
});

// Reset favicon
document.getElementById('btnResetFavicon').addEventListener('click', () => {
  document.getElementById('fieldFavicon').value = '';
  updateFaviconPreview();
});

// Live favicon preview on field change
document.getElementById('fieldUrl').addEventListener('input', updateFaviconPreview);
document.getElementById('fieldFavicon').addEventListener('input', updateFaviconPreview);

// Modal buttons
document.getElementById('btnAddBookmark').addEventListener('click', openAddModal);
document.getElementById('btnModalCancel').addEventListener('click', closeModal);
document.getElementById('btnModalSave').addEventListener('click', saveModal);
document.getElementById('bookmarkModal').addEventListener('click', e => {
  if (e.target === document.getElementById('bookmarkModal')) closeModal();
});

// Card edit/delete delegation
document.getElementById('grid').addEventListener('click', e => {
  const actionBtn = e.target.closest('[data-action]');
  if (actionBtn) {
    e.stopPropagation();
    const id = actionBtn.dataset.id;
    if (actionBtn.dataset.action === 'edit') openEditModal(id);
    if (actionBtn.dataset.action === 'delete') {
      deleteBookmark(id);
      renderGrid();
    }
    return;
  }
  const card = e.target.closest('.card');
  if (card && !isDragging) {
    const bm = state.bookmarks.find(b => b.id === card.dataset.id);
    if (bm) window.open(bm.url, '_blank', 'noopener');
  }
});
```

- [ ] **Step 2: Verify in browser**

- Click "+ Add" → modal opens, folder dropdown pre-selects active/first folder
- Type title and invalid URL → clicking Save shows inline errors
- Type valid URL → errors clear, favicon preview updates live
- Click Paste → pastes clipboard URL (may prompt browser permission)
- Save → bookmark appears in grid, modal closes
- Click edit button on card → Edit modal opens with pre-filled values
- Change favicon URL in edit modal → preview updates live; "Reset to auto" clears it
- Click × on card → bookmark removed from grid
- Click card body → opens URL in new tab

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add/edit bookmark modal with favicon preview and paste button"
```

---

## Task 8: Search

**Files:**
- Modify: `index.html` — wire up search input

- [ ] **Step 1: Write search handler**

Add to the `EVENT HANDLERS` section:

```js
// ── SEARCH ────────────────────────────────────────────────────────────────
document.getElementById('searchInput').addEventListener('input', e => {
  searchQuery = e.target.value.trim();
  renderGrid();
});
```

- [ ] **Step 2: Verify in browser**

With multiple bookmarks across folders:
- Type in search → grid filters live across all folders
- Cards are not draggable while search is active (correct — `draggable` is `false` in `renderGrid` when `searchQuery` is set)
- Clear search → grid restores to active folder view

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: real-time search across all bookmarks"
```

---

## Task 9: Drag-to-Reorder

**Files:**
- Modify: `index.html` — add DnD handlers for bookmark cards and folder tabs

- [ ] **Step 1: Write drag-and-drop handlers**

Add to the `EVENT HANDLERS` section:

```js
// ── DRAG TO REORDER ───────────────────────────────────────────────────────
let dragSrcId   = null; // bookmark id being dragged
let dragTabId   = null; // folder id being dragged

// ── Bookmark card DnD ────────────────────────────────────────────────────
const grid = document.getElementById('grid');

grid.addEventListener('dragstart', e => {
  const card = e.target.closest('.card');
  if (!card) return;
  isDragging = true;
  dragSrcId = card.dataset.id;
  card.classList.add('dragging');
  e.dataTransfer.effectAllowed = 'move';
});

grid.addEventListener('dragend', e => {
  const card = e.target.closest('.card');
  if (card) card.classList.remove('dragging');
  isDragging = false;
  dragSrcId = null;
  document.querySelectorAll('.card.drag-over').forEach(c => c.classList.remove('drag-over'));
});

grid.addEventListener('dragover', e => {
  e.preventDefault();
  const card = e.target.closest('.card');
  if (card && card.dataset.id !== dragSrcId) {
    document.querySelectorAll('.card.drag-over').forEach(c => c.classList.remove('drag-over'));
    card.classList.add('drag-over');
  }
});

grid.addEventListener('dragleave', e => {
  const card = e.target.closest('.card');
  if (card) card.classList.remove('drag-over');
});

grid.addEventListener('drop', e => {
  e.preventDefault();
  const target = e.target.closest('.card');
  if (!target || !dragSrcId || target.dataset.id === dragSrcId) return;

  // Collect current DOM order of card ids, then swap
  const cards = [...grid.querySelectorAll('.card')];
  const ids = cards.map(c => c.dataset.id);
  const fromIdx = ids.indexOf(dragSrcId);
  const toIdx   = ids.indexOf(target.dataset.id);
  ids.splice(fromIdx, 1);
  ids.splice(toIdx, 0, dragSrcId);

  reorderBookmarks(activeFolder, ids);
  renderGrid();
});

// ── Folder tab DnD ───────────────────────────────────────────────────────
const tabStrip = document.getElementById('tabStrip');

tabStrip.addEventListener('dragstart', e => {
  const tab = e.target.closest('.tab');
  if (!tab || tab.dataset.id === 'all') return;
  dragTabId = tab.dataset.id;
  e.dataTransfer.effectAllowed = 'move';
});

tabStrip.addEventListener('dragend', () => { dragTabId = null; });

tabStrip.addEventListener('dragover', e => {
  e.preventDefault();
  e.dataTransfer.dropEffect = 'move';
});

tabStrip.addEventListener('drop', e => {
  e.preventDefault();
  const target = e.target.closest('.tab');
  if (!target || !dragTabId || target.dataset.id === dragTabId || target.dataset.id === 'all') return;

  const tabs = [...tabStrip.querySelectorAll('.tab[data-id]')]
    .filter(t => t.dataset.id !== 'all');
  const ids = tabs.map(t => t.dataset.id);
  const fromIdx = ids.indexOf(dragTabId);
  const toIdx   = ids.indexOf(target.dataset.id);
  ids.splice(fromIdx, 1);
  ids.splice(toIdx, 0, dragTabId);

  reorderFolders(ids);
  renderTabs();
});
```

- [ ] **Step 2: Verify in browser**

With 2+ bookmarks in the same folder:
- Switch to that folder tab
- Drag a bookmark card over another → blue border highlight appears on target
- Drop → cards reorder, order persists on page reload
- On "All" tab or with search active → cards are not draggable (no drag cursor)

With 2+ folders:
- Drag a folder tab over another → tabs reorder
- Reload → folder order persists

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: drag-to-reorder bookmark cards and folder tabs"
```

---

## Task 10: Import / Export

**Files:**
- Modify: `index.html` — add import/export handlers

- [ ] **Step 1: Write import/export**

Add to the `EVENT HANDLERS` section:

```js
// ── EXPORT ────────────────────────────────────────────────────────────────
document.getElementById('btnExport').addEventListener('click', () => {
  const json = JSON.stringify(state, null, 2);
  const blob = new Blob([json], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'bookmarks.json';
  a.click();
  URL.revokeObjectURL(a.href);
  showToast('Exported bookmarks.json');
});

// ── IMPORT ────────────────────────────────────────────────────────────────
document.getElementById('btnImport').addEventListener('click', () => {
  document.getElementById('importFile').value = '';
  document.getElementById('importFile').click();
});

document.getElementById('importFile').addEventListener('change', async e => {
  const file = e.target.files[0];
  if (!file) return;
  try {
    const text = await file.text();
    const data = JSON.parse(text);
    if (!Array.isArray(data.folders) || !Array.isArray(data.bookmarks)) {
      showToast('Import failed — invalid file.');
      return;
    }

    // Build folderId map: importedId → existing or new id
    const folderIdMap = {};
    data.folders.forEach(impF => {
      const existing = state.folders.find(
        f => f.name.toLowerCase() === impF.name.toLowerCase()
      );
      if (existing) {
        folderIdMap[impF.id] = existing.id;
      } else {
        const newF = { id: uuid(), name: impF.name, order: state.folders.length };
        state.folders.push(newF);
        folderIdMap[impF.id] = newF.id;
      }
    });

    // Import bookmarks
    const existingUrls = new Set(state.bookmarks.map(b => b.url.toLowerCase()));
    let added = 0;
    data.bookmarks.forEach(impB => {
      if (existingUrls.has(impB.url.toLowerCase())) return;
      const resolvedFolderId = folderIdMap[impB.folderId];
      if (!resolvedFolderId) return; // orphaned bookmark — skip
      const order = state.bookmarks.filter(b => b.folderId === resolvedFolderId).length;
      state.bookmarks.push({
        id: uuid(), folderId: resolvedFolderId,
        title: impB.title || impB.url,
        url: impB.url,
        favicon: autoFaviconUrl(impB.url),
        faviconCustom: impB.faviconCustom || null,
        description: impB.description || '',
        order, tags: []
      });
      existingUrls.add(impB.url.toLowerCase());
      added++;
    });

    save();
    renderTabs(); renderGrid();
    showToast(`Imported ${added} bookmark${added !== 1 ? 's' : ''} across ${Object.keys(folderIdMap).length} folder${Object.keys(folderIdMap).length !== 1 ? 's' : ''}.`);
  } catch {
    showToast('Import failed — invalid file.');
  }
});
```

- [ ] **Step 2: Verify in browser**

- Click Export → `bookmarks.json` downloads with current data
- Modify the exported file (add a new bookmark manually or duplicate with a new URL)
- Click Import, select the modified file → toast confirms import count
- Duplicate URL in import → skipped (count reflects only new ones)
- Import a malformed JSON file → error toast, data unchanged

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: JSON import and export with merge deduplication"
```

---

## Task 11: Edge Cases & Final Polish

**Files:**
- Modify: `index.html` — handle empty state on load, add `load()` call guard, final cleanup

- [ ] **Step 1: Guard empty state on first load**

Ensure that if `state.folders` is empty after `load()`, we don't render a broken UI. Update the initial render block (at the bottom of the UI layer, after `load()`):

```js
// ── INITIAL RENDER ────────────────────────────────────────────────────────
load();

// Ensure there's at least one folder on first run
if (state.folders.length === 0) {
  createFolder('General');
  activeFolder = state.folders[0].id;
}

renderTabs();
renderGrid();
```

- [ ] **Step 2: Fix "All" tab → active folder default for add modal**

Review `openAddModal()` — when `activeFolder === 'all'` and there are folders, it should select the first sorted folder. Confirm this already works from Task 7. If `sortedFolders()[0]` is undefined (no folders at all), `populateFolderDropdown` will have no options — this can't happen now that Task 11 Step 1 guarantees at least one folder.

- [ ] **Step 3: Final browser walkthrough**

Complete a full end-to-end test:

1. Open `index.html` fresh (clear localStorage: `localStorage.clear(); location.reload()`)
2. "General" folder auto-created; "+ Add" defaults to General
3. Add 3 bookmarks across 2 folders (create a second folder first)
4. Verify favicons load (or show letter avatars)
5. Rename a folder — persists on reload
6. Drag reorder bookmarks in a folder — order persists on reload
7. Drag reorder folder tabs — persists on reload
8. Search for a bookmark by partial title — finds it across folders; drag is disabled
9. Clear search — returns to active folder view
10. Export → inspect `bookmarks.json`
11. Clear all data: `localStorage.clear(); location.reload()`
12. Import the exported file → all data restored
13. Toggle theme Light → Dark → Auto — persists on reload
14. Test on a narrow viewport (< 400px) — grid reflows to 1 column, nav wraps gracefully
15. Open DevTools → no console errors

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: first-run default folder and final polish"
```
