# IT Asset Manager

A single-file web app for visualizing IT assets and managing configuration. No
install, no server, no account — open it in a browser and go. All data lives in
a shared JSON file your whole team reads and writes.

## Open it

- **Easiest:** double-click `index.html`, or host this folder with GitHub Pages
  (repo Settings → Pages → Deploy from branch) for a link that works anywhere.
- **Best browser:** Chrome or Edge on a computer unlocks everything, including
  saving straight to the shared file. Firefox and Safari can view, edit, and
  use Import/Export, but can't use the one-click folder save.

## First run (2 minutes)

1. On first open the app asks for a **data folder** — a synced folder your team
   shares (OneDrive/SharePoint works well). Pick it once; the browser
   remembers it.
2. No shared file yet? Click **Load Demo Data** (on the hosted site), start
   a **Blank Inventory**, or use **Import / Export** → **Import JSON** to
   load the included `it-assets.json` demo inventory (16 fictional devices).
3. Press **Ctrl+S**: type your name when asked. It's remembered in your browser
   and signs your entries in the change log.

## Daily use

- **Map:** drag to pan, scroll to zoom, drag a device to pin it. Click a device
  to trace its connections; click a **wire** to see and edit its interfaces.
  Hover any wire to highlight it first. On touch screens: drag to pan,
  pinch to zoom, tap to select, touch-and-hold a device to move it, and
  double-tap a device for its info sheet.
- **Inventory:** pick a building tile to list its devices, or use search. Each
  row has **Focus** (jump to it on the map), **Edit**, and **Delete**.
- **Add / edit:** **+ Add Asset**, fill the form, **Apply to Inventory**.
  Hostnames must be unique. Interfaces go one per line as
  `local>Peer:remote` (e.g. `xe-0/0/1>DN-ANNEX-MDF-01:ge-0/0/23`).
- **Saving:** the top bar shows **Unsaved Edits** whenever the file differs
  from disk. **Save to JSON File (Ctrl+S)** writes everything, including a
  signed entry per change in `it-assets-log.json`. **Ctrl+Z** undoes an
  import, clear, or delete.
- **Settings menu (gear, top right):** switch light/dark theme and show a
  classification banner (`UNCLASSIFIED` … `TOP SECRET/SCI`) across the top
  and bottom. The banner level is stored in the shared file so the team sees
  the same marking, and changes to it are logged.
- **Toolbar extras:** switch map layout (hierarchy / physical location),
  filter the view, toggle mesh paths and packets, **Re-Order Tiers** to clear
  manual pins, **Full Screen** for ops walls.

## Sharing with a team

- Everyone opens the same app and points it at the **same synced folder**.
  The app auto-loads teammates' saves within seconds and warns before you
  overwrite someone (your version is downloaded as a backup first).
- If you see `Sync conflict: also check it-assets-<name>.json`, OneDrive kept
  two copies after simultaneous saves — merge anything missing, then delete
  the extra copy and the warning clears.
- A `backups/` folder keeps one snapshot per file per day (pruned after 30
  days). It is git-ignored; never commit it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application |
| `it-assets.json` | The shared inventory (lives in your data folder) |
| `it-assets-log.json` | Signed change log, newest last (capped at 500 entries) |
| `backups/` | Automatic daily snapshots, local only |

## Testing

No install needed: `node tests/run.mjs` runs all 21 suites (~600 checks) against
`index.html` with plain Node. After `npm install`, `npm run test:vitest` runs the
same suites under Vitest, and `npm run test:e2e` runs the Playwright smoke spec
(requires `npx playwright install chromium`; the scaffold has never been executed
in this environment).

## Shortcuts

| Keys | Action |
|---|---|
| Ctrl/⌘ + S | Save to the shared file |
| Ctrl/⌘ + Z | Undo import / clear / delete (outside text fields) |
| Esc | Close dialog, then exit full-screen map |
| Enter / Space | Select the focused table row |
| Tab / Shift+Tab | Move through dialogs (trapped while open) |
