# Changelog

Every `Version: X` commit bumps `ITAMCore.VERSION` in index.html (shown in the
sidebar and on the Settings page) and adds one entry here. Tags `vX` mark each release.

## 2.66.000 (2026-12-20)

A start screen that is easier to choose from. **The JSON keys and the 31-column CSV format do not
change.**

- **The likely choice is one filled button** (Connect data folder, Reconnect, or Open it-assets.json…
  in Firefox and Safari), instead of a highlighted box that looked already chosen.
- **The other ways to open are one list**, a row each with an arrow, and **demo data and a new
  inventory are two tiles** under "Or start without a file". Every option is still a button.
- **The arrow keys, Home and End move between the options**; Enter or Space opens one.
- **A file dragged over the start screen** shows what a drop does, and a line says it can be dropped.
- **An error shows above the options**, in a box screen readers announce, where a phone shows it
  without scrolling (it was below every option).
- Opening the inventory on the website shows a spinner on its option while it reads.
- Shorter option text, so on a phone the whole screen fits without scrolling. The README names
  the website option as the app does.

## 2.65.000 (2026-12-20)

Subnets and VLANs from Excel, a CSV format table in Settings, a map click that lights only direct
neighbors, and the fixes from a handover QA pass. **The JSON keys and the 31-column CSV format do
not change.**

- **VLAN / Subnet imports the way spreadsheets write it.** The documented `VLAN 40 / 10.0.40.0/23`
  always worked; these did not, and the subnets went missing without a word:
  - separate *VLAN* and *Subnet* columns (and a *Subnet Mask* column), in either order: one was
    dropped, and the column matching step could not take both. They are now joined into the
    documented form, and the preview says so;
  - a mask instead of a prefix (`10.0.40.0 255.255.254.0`, `10.0.40.0/255.255.254.0`) and spaces
    around the slash (`10.0.40.0 / 23`);
  - CSV files Excel saves in the Windows code page or as "Unicode Text" (UTF-16), which turned
    accented names and non-breaking spaces into `�`.

  A value with no subnet (`VLAN 40`) is named in the preview, since it cannot appear on the
  Subnets page. A column layout remembered by 2.64 or older, which left *Subnet* ignored on every
  later import of that sheet, sends it to VLAN / Subnet again. A subnet written from a host
  address (`10.0.50.1/24`) no longer leaves the address in its label.
- **Settings → Data & files → CSV format** (also in the command palette) shows the README's CSV
  table: every column with its example and notes, and the inventory's own custom fields. A test
  keeps it the same as the README.
- **A workbook is explained instead of opened as columns.** Dropping an `.xlsx`, `.xls`,
  OpenDocument or Numbers file (or a picture) showed its zipped bytes as columns to match. The
  import now says to save it as CSV UTF-8 first, and the start screen says what a dropped
  spreadsheet is and where it goes instead of reporting bad JSON. The import's file picker lists
  workbooks so the message can be seen.
- **Map: a click lights the device and its direct neighbors only** (the devices one cable away),
  not the whole chain up to the core and everything below it.
- **A file without ids no longer doubles its assets when two people save it.** An asset with no
  `id` (a file written by a script or by hand) got a new random id on every load, so merging two
  teammates' saves kept both copies. The id now comes from the hostname, the same on every
  computer.
- **J and K step through the details panel as far as you like.** In the inventory they stopped
  after the first step, because drawing the panel for the next asset dropped the keyboard focus.
  Focus now stays on the panel's title, which also lets a screen reader announce each asset.
- **Smaller fixes:**
  - one asset whose name is too long for a QR code no longer stops every selected label from
    printing: its label prints without a code;
  - calendar export escapes a bare carriage return in a name, which some calendar apps read as a
    new line;
  - a CSV ending in a DOS end-of-file mark still imports.

## 2.64.000 (2026-12-19)

VM group connector, VM MAC addresses, a `data/` folder for every JSON file, American English
throughout, and the fixes from a full QA and UX review. **The JSON keys and the 31-column CSV
format do not change.**

- **The line from a hypervisor to its VM group now always touches both.** On larger maps the
  host card is drawn bigger and shrinks back as you zoom in, but the line still started from the
  bigger card; a fixed 17-unit offset also assumed the "N VMs" badge was always shown. The line
  now starts at the card (or its badge) as drawn and ends on the frame, at every zoom level, in
  both layouts, and for a host dragged beside, above or below its frame.
- **VM MAC addresses are no longer reported as not valid.** The MAC field was read with the IP
  field's parser, so a label with a comma (`00:50:56:aa:bb:cc (Network adapter 1, VM Network)`)
  broke into pieces that were each "not a MAC", and VMs sharing that label were reported as
  duplicates. The field now accepts:
  - colon, dash, Cisco dotted, bare 12-digit and space-separated forms;
  - one-digit octets as macOS `arp` prints them;
  - labels before the MAC (`vNIC1: …`, `virtio=…`);
  - several MACs separated by ` / ` or ` | `;
  - characters picked up when copying from vCenter;
  - `auto`, `dynamic` or `generated` for MACs the hypervisor assigns. All-zero and all-FF
    MACs count as placeholders too.

  Truncated MACs, serial numbers and other look-alikes are still rejected. The asset form
  saves every accepted form, tidies a MAC when you leave its box, and shows a problem under the
  row it belongs to. Data health names only the bad entry, and the details panel marks it.
  Duplicates match whichever way a MAC is written, and a plain search word no longer matches
  letters inside a MAC (`mac:` still finds any form).
- **Every JSON file lives in `data/`.** `it-assets.json`, `it-assets-log.json` and `backups/`
  moved into `data/` in the repository.
  - Choosing the app's folder uses its `data/` folder. A folder in the old layout, including
    one an older version remembered, is moved into `data/`: each file is copied, checked and
    only then removed, and everything is undone if a step fails.
  - Only the real `it-assets.json` triggers a move. Backup, exported and dated copies are never
    moved, and a `backups` folder is refused.
  - This browser remembers the `data/` folder itself. Settings → Data & files shows
    *Data folder* with Change folder, Reload from disk and Forget folder….
  - When the app is hosted on a website, *Open the inventory on this website* reads
    `data/it-assets.json` from the site. The top bar says *From this website (read-only)*, saving
    downloads copies, and a damaged change log no longer stops the inventory from opening.
- **American English everywhere** (recognize, color, center, license, fiber, gray, canceled…),
  with `lang="en-US"`.
  - Dates, times, numbers and money always use US formats ("Dec 18, 2026", "3:04 PM"),
    including report subtitles and Data health messages.
  - The British forms still work where you type them: `[fibre]` in a CSV, and "stocktake" or
    "cost centre" in the command palette.
  - Custom fields can be searched by their label as well as their key (`costcenter:` and
    `costcentre:` both work).
- **Start screen and connect box:** plainer wording, keyboard focus starts on the first option
  and stays in the box, Esc closes the connect box, and the box follows the light, dark and pink
  themes. A remembered folder also offers *Choose a different folder*.
- **Dashboard:** *Coming up* lists overdue items in their own *Overdue* section. An empty
  warranty chart says so. *No site* opens the assets with no site, using the new search term
  `site:none` (`no:site` still means "no Site of its own").
- **Toasts** pause while you point at or focus them, and warnings and toasts with an action stay
  until dismissed. They also show above an open dialog.
- **Smaller fixes:**
  - a *Skip to main content* link;
  - Settings → Data & files wraps cleanly at phone width;
  - aligned values in the details panel;
  - the connection editor's header on phones;
  - the Classification options in Settings → Team settings are no longer cut off on phones;
  - a 20,000-character MAC field no longer freezes the dashboard;
  - print headers no longer end in "by" when no name is set.

## 2.63.000 (2026-12-16)

Which MAC belongs to which IP, in an asset's details. Nothing in the JSON or CSV format changes.

- **IP and MAC addresses table** in the details panel's Network section, for an asset with more
  than one IP or MAC (or a labelled one): one row per interface, its label, IP address and MAC
  address side by side under named columns, the primary marked. A missing half reads *no IP* or
  *no MAC* instead of a blank, so a MAC without an IP is no longer a stray line.
- **Pairings that are assumed say so.** A single MAC without a label now appears on the
  primary IP's row (as in the asset form) instead of in a separate MAC row, with a note saying
  why; unlabelled MACs paired with unlabelled IPs in order get a note too. Giving an IP and a
  MAC the same label pairs them for certain.
- Every IP and MAC has a copy button that names what it copies; the buttons show on hover and
  keyboard focus, and stay visible on touch screens.
- On a phone each interface is a small card with its IP and MAC labelled.
- README: the *Connection types* heading is back (the 2.62 docs rewrite had renamed it, which
  the app's own wording does not use).

## 2.62.000 (2026-12-16)

A pink theme. Dark stays the default; nothing in the JSON or CSV format changes (the theme is
kept in each browser, as before).

- **Pink** (Settings → Appearance → Theme, or *Pink theme* in the command palette): blush page,
  white cards, plum text, rose and berry accents and charts, rounder corners, a soft pink wash on
  the welcome screen and sidebar, and a plum toast. Status colours stay green, amber, violet and
  red-orange, so a problem never looks like a pink accent; every text colour on every background
  meets 4.5:1.
- **The bot turns pink and wears a raspberry bow** in the pink theme, wherever it appears
  (sidebar, welcome screen, Settings, empty inventory) and on the browser tab icon.
- With no choice saved, the theme is dark (light only when the system asks for light), never
  pink. The light / dark toggle goes from pink to dark.
- In the desktop app, pink is passed on as light plus a "pink" style, so a desktop that knows
  only light and dark shows light and does not undo pink.

## 2.61.000 (2026-12-16)

Software licences removed, at your request: a licence is not an asset. **The CSV format does
not change** (it never had licences). **The JSON keeps its shape**: the app no longer reads or
writes the top-level `licenses` list, and a file that has one keeps it exactly as it is through
every save and merge, so nothing in it is lost. Delete it from the file by hand if you like.

- **Gone:** the Licences page and its sidebar item and badge (and *G then L*), the licence form,
  *Assign a licence* and the Licences section in an asset's details, the licences CSV export,
  the *Licence compliance* report, licence renewals in the *Warranty and end of life* report
  (formerly *Warranty, end of life and renewals*) and in the calendar export, the licence
  data-health checks (over-assigned, expired, assigned to deleted assets), licence seats moving
  when duplicates are merged or assets deleted, licence changes in the save dialog, change
  log, undo and teammate merges, the licences in the demo data, and the commands *Go to
  Licences* and *Add licence…*.
- Older entries about licences in the change log still read as they did.
- A remembered choice of the licence report opens the register instead, and a calendar export
  last made from the Licences page (licence dates only) offers every kind of date again.

## 2.60.000 (2026-12-16)

How the book value is worked out. Nothing in the JSON or CSV format changes.

- **Calculator button beside *Book value today*** on the dashboard's Asset value card. It opens
  the working behind the figure:
  - **The formula.** Book value = purchase cost × days left ÷ days of life: straight line from
    the purchase date to the replacement date (the end-of-life date, else purchase date + the
    typical life for its type, listed with the lives in use).
  - **A worked example** with your own numbers, for the asset that costs most (choose any other):
    its dates, days of life, days left, the sum (`$14,800.00 × 1,326 ÷ 1,826 = $10,747.43`),
    the share of its cost left, and how much it loses a day.
  - **How today's total adds up**: assets grouped by the rule that valued them (losing value,
    past the replacement date at $0, and those counted at full cost because they have no
    purchase date, dates out of order, or a purchase date after today), with their cost and
    book value, totalling the card's figure to the cent. Each count lists those assets; assets
    with no cost are listed too. *Asset by asset* opens the fixed asset register.
- The values themselves are unchanged: the dialog and the card use the same working.

## 2.59.000 (2026-12-16)

A Site field, and a by-site map without network frames. **The CSV gains one optional column,
*Site*, at the end (column 31), at your request**; files without it import exactly as before.
In the JSON, `site` is written only on assets that have one, so existing files are unchanged.

- **By site, no network highlights.** Each site's panel is now the only frame: networks are no
  longer framed or tinted inside it, and the legend drops its network group. The uplink tree
  still frames networks as before.
- **Site field.** In the asset form (beside the location), the details panel, the inventory's Site
  column, bulk edit, and the CSV (*Site*, also read from *Site Name*, *Site Code* or *Campus*).
  It is kept in capitals, so `hq` and `HQ` are one site.
- **Where a site comes from.** Its own Site; else the Site of the nearest device up its uplinks;
  else the old guess (the code in a switch's hostname, else the first word of the location). An
  empty Site in the form says which site the asset will get and why, and the table and details
  panel show a guessed site faintly, with its source.
- **Sites dialog** (command palette *Sites…*, or *Display → Name the sites…* on the by-site map):
  every site as worked out now, with its assets and how they got it. Saving writes the names
  into the Site field in one undo step: rename a wrong guess (`ACC` → `MAIN`), give two the
  same name to merge them, or empty one to guess again.
- The map, the Site filter, `site:` search, audits and reports all follow the Site field.
  `has:site` / `no:site` find what still lacks one. A hostname series brings its site when adding.

## 2.58.000 (2026-12-16)

Adding assets, made for adding many. Nothing in the JSON or CSV format changes.

- **Add & next.** A second button (Ctrl/⌘ Shift Enter) adds the asset and keeps the form open
  for the next one with the same details. The hostname counts on, keeping its zeros
  (`WS-HQ-101` → `WS-HQ-102`, `AP-09` → `AP-10`, names in use skipped); each IP address moves to
  the next free one in its subnet (DHCP stays DHCP, labels stay); a racked device moves to the
  next free unit above. The serial, MACs, ports and notes empty, and the cursor waits in the
  serial field, ready for the next scan. The form lists what it has added, *Cancel* becomes
  *Done*, and closing it says what was added, with Undo for all of it.
- **Several at once.** *How many* (up to 200) turns the serial field into a list, one per line in
  the order of the names: scan them one after another, and a scan past the count raises it. The
  names, first addresses, serials and rack units are previewed before adding; each one is checked
  (a name or address already in use is named), and they are added in one undo step. MACs and
  ports belong to one device, so they are left for later.
- **Start from a similar asset.** *Copy details from* takes any hostname; *Same as …* takes the
  last one added. Either fills in everything but its name (the next in its series), serial,
  addresses, ports, notes, rack unit and service log, and what was typed for the new one stays.
  *Duplicate* in the asset menu does the same, named as the next in the series instead of `-COPY`.
- **Empty fields fill themselves** from what similar assets share (two in three of them agree),
  with a note under the field saying where it came from: a known hostname series brings its type,
  place, model and owner; a model brings its maker, type and specs; an uplink brings its location.
  Nothing typed is ever replaced.
- **Undo last**, in the form, takes the last add back and puts it in the form to fix.
- **Enter moves to the next field** while adding, instead of adding a half-filled asset (a barcode
  scanner presses Enter after each code). Ctrl/⌘ Enter adds, as before. Where the browser can read
  barcodes, a *Scan* button beside the serial reads it with the camera (each code a line when
  adding several).
- **The top bar fits a 1024 px screen** with unsaved changes: the search box shrinks before the
  bar runs off the side.

## 2.57.000 (2026-12-16)

The by-site map, redrawn. Nothing in the JSON or CSV format changes.

- **Each site shows its own cables.** Inside its panel a site is cabled like the uplink tree:
  uplinks, the links between neighbours and rings, a pair's shared bus, bundles between its
  networks, and the `+N links` tab for the rest. Before, no cable was drawn until a device was
  clicked, so a site was a column of unconnected cards.
- **Links to other sites are named, then shown on click.** A card with a cable to another site
  carries a tag that says where it goes and which way: `↑ HQ` (its uplink is in HQ, on top of the
  card, where an uplink comes in), `↓ ANNEX` (it feeds devices there) or `↔ 3 sites`. Each site's
  header (or its name chip, zoomed out) sums up its own. Click a device to draw its cables to other
  sites; click a site's name or tag to draw all of them, highlighted, with the sites at the other
  end outlined. A second click, a click on empty space or Escape hides them. *Display* can still
  draw them always.
- **A device cabled only to another site is no longer "not connected".** It stands in its site
  like any other, and a device whose uplink is in another site starts its own tree there, beside
  its partner (a distribution pair uplinked to two cores is a pair again, not one under the other).
- **A dashed uplink along a shared trunk.** An additional uplink laid out under the device it goes
  to (the cable that closes a ring, say) shares that device's trunk with solid cables: only its
  own drop is dashed now, as typed cables already did, so one line is never drawn in two styles.

## 2.56.000 (2026-12-15)

A new network map engine. Same features, same files: nothing in the JSON or CSV format changes.

- **The map is planned for the screen it is shown on.** Every network, tree and branch keeps a set
  of shapes it can take, from wide and low to narrow and tall, and the engine packs them in rows
  (a line-breaking method, as in typesetting) to find the arrangement that makes the most names
  readable at fit. Devices others depend on count for more. Where a branch folds is taken from the
  network itself, not from fixed widths.
- **Infrastructure grows on big maps.** Firewalls, routers and core, distribution and access
  switches (and, less, hypervisors) are drawn larger when the map is zoomed out, so their names can
  still be read; they shrink back to normal size as you zoom in. On a small map nothing grows at the
  cost of a name: a growth that would hide names a smaller one shows is never chosen.
- **Room for names follows the zoom.** Network names, captions and the gaps between frames keep a
  readable size on screen, and frame contents move down only where they would sit under the name.
- **Pairs share a bus.** Devices of one role that serve the same devices (two cores, a spine pair,
  an HA pair) stand side by side, with what they serve drawn once below them. The second one's
  uplinks are one dashed line onto the shared bus, not one cable per device.
- **Rings and lines look like rings and lines.** Devices cabled in a ring or a chain sit in one row
  in cable order, neighbours joined by straight links, the ring closed by one arch; a long row
  turns back like a snake.
- **Links that cost no clutter are always drawn:** links between neighbours on a row, ring links
  and a pair's shared bus. Other additional uplinks still show when you click a device. Between two
  separate trees only the most important tie is drawn.
- **Cable weight shows load:** an uplink is thicker the more devices depend on it.
- **Captions** over devices hung from another network (`↑ SW-ACC-3 · 7`), type names on the board
  of unconnected devices, network cards tinted by role, and port jacks coloured by the status of
  what is plugged in.
- **Cut names keep whole parts:** `TEL-…-11` instead of `T…B-11`; long names on large cards use two
  lines.
- **A card dropped on another slides to the nearest free place**, so cards never hide each other
  or the cables into them.
- **Full screen, a resized window or a turned phone re-plan the map for the new shape.** The last
  plans are kept, so leaving full screen is instant. A map planned while hidden is planned again,
  before it is drawn, when you open it.
- **Phones on their side** no longer get a paper-thin strip: the view opens on the top of the map at
  a readable zoom. Very large maps can be zoomed out until all of them shows.
- **Faster:** the shapes of blocks are worked out once and reused, so planning 2,500 devices takes
  under a second.
- Tests (not committed): core tests for the engine (shape curves, line breaking, row packing, and
  the whole planner on 60 random networks: every device placed, nothing overlapping, frames holding
  their devices, nothing above its uplink); a browser scenario for drops, full screen, PNG export
  and a phone on its side; the map audits now use each card's real size.

## 2.55.000 (2026-12-15)

- **Cables that come together into one uplink no longer glitch.** Where cables share a corner, or
  one lands on another's straight run, the corner is drawn square, so the lines meet at the junction
  dot instead of each rounding it its own way and leaving a bump and a gap.
- **Dimmed cables are solid colours faded towards the background**, not see-through lines. Before,
  a trunk shared by many cables added up to a dark line while its branches stayed faint. Network
  bundles are drawn the same way.
- **The highlight glow is drawn once, under every highlighted cable**, so a shared trunk is not
  twice as bright and the glow never covers a highlighted line.
- **Dashed cables on one line keep their dashes in step.** The pattern is pinned to the map, so
  dash lands on dash and the line is not noisy and half solid.
- **Only cables of one kind and type share a fan trunk.** A dashed extra uplink no longer runs on
  top of a solid uplink.
- **Routed cables keep off the edges of network and site frames, and off network bundles.** They
  can still cross them, but a cable no longer runs along a frame's border or disappears under a
  thick bundle.
- **Cable labels keep clear of points where cables meet or cross.**
- Hops over crossing cables are worked out again whenever the set of drawn cables changes, not
  only when their number does.
- New test audit (not committed): `cables.mjs` checks what the map actually strokes, over every
  test topology in both layouts: at rest, with a hub or an end device clicked, and zoomed in.

## 2.54.000 (2026-12-15)

- **The map works from the keyboard.** Tab to the map; the arrow keys walk it like a tree (up to the
  uplink, down to what a device feeds, left and right along a row), Home goes to the top, Enter opens
  the details, Esc clears the selection, + − 0 zoom and fit. The view glides to the device (jumps with
  reduced motion) and a screen reader reads it out: name, type, address, status, row and uplink.
- **Highlight search steps through its matches.** Enter shows them all, then each in turn with the view
  following (Shift+Enter goes back); a count sits beside the box ("3 / 12").
- **Status is not told by colour alone.** On the map and in its legend: online ●, warning ▲,
  maintenance ◆, offline ■.
- **No text is cut short without a way to read it.** Anywhere in the app, pointing at or focusing text
  that ends in "…" shows it in full.
- Row checkboxes in the inventory are 24px on phones and touch screens; the empty Racks page offers
  *Add asset* and a way to the inventory.
- New test audits (not committed): map structure by asset type (`maptypes.mjs`) and a UX audit of every
  page (`ux.mjs`).

## 2.53.000 (2026-12-15)

- **The map is readable at every zoom.** Between 30% and 62% zoom card text was drawn at 4–8px (noise,
  not text). Cards now have three levels of detail: full cards close up; in between, the name (and the
  type when there is room) at a fixed readable size across the card's whole width; far out, plain boxes
  with name chips for each site and network. A name too long for its card is cut in the middle, keeping
  the end that tells devices apart (`PLC…-07`, not `PLC-…`).
- **Cable labels never collide.** A port label takes the first clear spot along its cable, and is left
  out rather than drawn over a card or another label; labels appear only once they are at least 8px.
- **Fans: one trunk instead of a ribbon.** When a device with many cables into another network or site
  is clicked, its cables leave by one port and share their way, branching near the devices (a confluent
  drawing), instead of a ribbon of parallel lines that looped over the frame's header.
- **Wrapped rows drop straight down.** When a device's branches wrap into a second row, the lane to the
  lower row is kept free in the middle of the first row, right under the device, instead of along the
  map's left edge (a data-centre spine's cable to a leaf below it was 5.6 times longer than needed).
- **By site fills the screen.** Sites are packed at the row width that shows the whole map at the largest
  zoom (a two-site office went from 20% of the screen to 71%, zoomed from 37% to 70%); a small site is
  never too narrow for its name.
- A readability test (`tests/e2e/readability.mjs`) scores every layout: overlaps, occlusion, crossings,
  corners, detours, upward flow, on-screen text size, unnamed frames, chrome covering cards, screen use and
  contrast, in both layouts and themes.

## 2.52.000 (2026-12-15)

- **The map has a new look.** Same layout, new drawing:
  - devices are cards with a soft shadow, the device family's colour along the left edge, a
    tinted icon tile, hostname, address and type, and the status as a dot on the right (with a
    halo when it is not online);
  - small tabs on each card's edges: the owner (other owners, with a lock), the network role
    from its row (CN, CDN, DN, AN), its hidden additional links (+N) and *Pinned*;
  - network frames have a header chip with the network's colour, name, range and size; VM groups
    and the trunk into them are lighter; the traced path glows softly;
  - the toolbar has a two-way **Uplink tree / By site** switch; the legend is grouped (Devices,
    Cables, Groups, Status) and folds away (remembered); the zoom buttons show the zoom level
    (click it for 100%); an **overview** appears in the corner once part of the map is out of
    view (click or drag it to move, scroll on it to zoom); the hint fades once you move the map.
- **By site, rebuilt.** Each site is a panel laid out exactly like the uplink tree: rows by role
  (routers, CN, CDN, DN, AN, devices, VMs), its networks framed, VMs grouped under their host.
  The site holding the top of the uplink chain comes first. Cables are drawn only for the device
  you click (its uplinks, what hangs below it, its path), routed around devices and between
  sites; *Display → draw every cable* shows them all. Zoomed out, each site keeps a readable
  name chip, and network chips step below it instead of disappearing.

## 2.51.000 (2026-12-15)

- **Cables look like one set.** Typed cables (fibre, DAC, WAN, VPN, stack, wireless, serial) were
  drawn in full-strength orange, purple, green… and heavier than the pale grey plain cables, so
  a few glared over the rest, and a typed drop off a shared bus jumped from grey to bright colour.
  Each type is now a soft tint of the plain cable colour at nearly the same weight (a stack link
  stays a little thicker); additional uplinks and VM links are tinted the same way. The plain
  cable colour is a touch stronger so every wire reads clearly, in light and dark themes. Full
  colour is kept for what you point at: a hovered cable and the selected device's path.
- The legend swatches now show exactly the colours the cables are drawn in (the plain *Uplink*
  swatch was darker than the real cables). Junction dots and cable-end dots match their cable.

## 2.50.000 (2026-12-15)

- **The two sides of a meshed core sit side by side.** When a network's halves share no
  primary uplink (each under its own CN, tied only by additional uplinks or port links), they
  were laid out as separate trees and packed one above the other. Trees tied by any cable now
  stay on one row, however wide, in their network frame or without networks.
- **Those ties are always drawn.** An additional uplink or port link that is the only
  connection between two such trees is shown without clicking; the other secondary links
  still wait for a click.
- **CN / CDN branches no longer wrap below each other** inside a tree when they are cabled to
  each other or there are at most four of them, so every CDN stays on the CDN row. Larger
  fan-outs of unrelated branches still wrap to keep big maps readable.
- **Zoomed out, network name chips stay inside their frame** (a short frame drops the count,
  then shortens the name), and the tiny in-frame title no longer smudges the corner.

## 2.49.000 (2026-12-15)

- **Fixed: a core switch drawn below the switches it serves.** The CN, CDN and DN layers
  are meshed, so which of a device's links is "primary" is often arbitrary. A CN / CDN / DN
  now never drops below its row because of its *Primary Uplink*: it hangs under its primary
  uplink when that is a higher layer, else under a higher device among its additional
  uplinks, else beside a peer of its own layer, else alone on its row. Its primary cable is
  still drawn, crossing if it must. Routers and access switches keep following their cabling.
- **Only primary uplinks are drawn.** Additional uplinks and port links show when a device is
  clicked (with a *+N* badge otherwise), and no longer pop in and out on hover. *Display* can
  still draw them always. Existing saved preferences are switched over once.
- **Wire glitches fixed:**
  - while the layout animates, cables that need routing and the bundles between networks
    are no longer drawn as straight lines across other devices and networks that then snap
    into place;
  - a selected device's cables inside a bundle are routed around devices instead of drawn
    through them;
  - a device dropped next to a tight stacked column no longer leaves its cables through
    the stacked devices (no free port above a stacked device made the router give up);
    stacked devices keep their side entry when their uplink is dragged;
  - animated traffic is off by default (its dots read as specks and colour flicker on the
    wires); *Display → Animated traffic* turns it back on.

## 2.48.000 (2026-12-14)

- **Fixed: a cable's port label showed `?` for a port that was known.** When only one
  device listed the connection in its *Interfaces* (the server's `eth0>CDN-HQ-DIST-01:ge-0/0/11`,
  nothing on the switch), the map labelled the cable `? ↔ eth0`. Each end now takes its own
  entry, or else the port the other end names for it: `ge-0/0/11 ↔ eth0`. A port nobody
  names still shows `?`. The details panel already read it this way; the map now matches.

## 2.47.000 (2026-12-14)

- **Declare a device's network role in the Asset Type cell:** `Switch [CN]`, `Switch [CDN]`,
  `Switch [DN]`, `Switch [AN]` or `Router [RTR]` (also `[core]`, `[access]`, `[LCS]`…, any
  case). The declared role decides the device's row on the map, ahead of the hostname
  prefix and its position, and sets its tier when uplinks are split on import. Any type
  can carry one (`Router [CN]` for a router acting as the core).
- **No new column.** The role rides inside the existing Asset Type cell, and files without
  roles read exactly as before. In the JSON data file it is an optional `role` key after
  `category`, written only when a role is declared (`"role": "cn"`). Exports write it back
  as `Switch [CN]`, so a CSV round trip keeps it.
- A merge import that brings the Asset Type column sets or clears the role with it; one
  without that column leaves roles alone. An unknown code (`Switch [XX]`) still imports
  the type and is listed in the import summary.
- In the app: a *Network role* choice under the asset type in the form (automatic by
  default), a role badge in the inventory's Type column and the details panel, and the
  search `role:cn`, `role:an`, `role:none`.
- The CSV template's core and access switch examples now read `Switch [CN]` and
  `Switch [AN]`; the README has a *Network roles* section, including what to check when a
  core switch shows up low (its *Primary Uplink* must name the device above it).
- **Fixed: cables drawn through devices after an edit.** Any change that did not move a
  device (a note, a role) left the map's routed cables pointing at the old cable objects,
  so cables between networks and others that need routing were drawn straight through the
  devices in their way until something moved. Routes now carry over to the rebuilt cables.

## 2.46.000 (2026-12-14)

- **No tier labels on the map.** The role rows from 2.45 stay (routers and firewalls, CN,
  CDN, DN, AN, physical devices, VMs, top to bottom in every network), but the labels in
  the left margin and the dashed lines between roles are gone, and so is the margin they
  needed: the map is as compact as before.

## 2.45.000 (2026-12-14)

- **The network map reads top to bottom by role, inside every network:** routers and
  firewalls, CN, CDN, DN, AN, physical devices, then VMs. Every device of a role shares
  one row, wherever it is cabled (a server cabled straight to the CDN sits on the devices
  row, not beside the DN), and separate parts of one network line up on the same rows.
- **Each row is labelled** in a gutter on the network's left (a pill reading RTR, FW, CN,
  CDN, DN, AN, DEV or VM, with its name underneath), with a faint dashed line where one
  role ends and the next begins. Labels follow the devices as they move and hide when
  zoomed far out.
- **Roles:** routers and firewalls by type; switches by the `CN-` / `CDN-` / `DN-` /
  `AN-` (`LCS-`) prefix, else a word in the name (CORE, SPINE; DIST, AGG, MDF; ACCESS,
  IDF, LEAF, TOR), else by position: a switch that other switches uplink to (also by a
  backup uplink) is core, or distribution when it hangs off another switch; one with no
  switches below it is access.
- **Exceptions follow the cabling.** A device cabled to one of its own kind (a firewall in
  front of the router, daisy-chained access switches) takes the next row down. A device
  whose uplink is a lower-class one (a router behind an access switch, a switch behind a
  desk PC) sits directly under that uplink, with what hangs off it below.
- A lone device with nothing below it no longer wraps onto a lower band of a very wide
  tree: it stays on its row beside its siblings (a second spine switch used to drop to
  the bottom of the map).

## 2.44.000 (2026-12-14)

- **The CSV template has 13 example rows, and every column is filled in.** They cover
  network gear, a server and the VM it hosts, a Wi-Fi access point, laptops deployed and
  in stock, a UPS, a branch printer out for repair, an OT controller, a firewall still on
  order and a retired switch. Together they show every status, five lifecycle states,
  labelled, IPv6 and DHCP addresses, labelled MACs, redundant uplinks, rack positions,
  copper and fibre links, port counts and power draw. Columns are unchanged.
- **The README column table** has one row per column, with several real examples each
  drawn from the template, and clearer notes (rack height defaults, who sets
  *Last Audited* and *Last Seen*, cost without a currency sign).

## 2.43.000 (2026-12-14)

- **Assignment and disposal are gone, fields and features** (a format change made on request).
  Removed: *Assigned To*, *Due Back*, *Disposed On*, *Disposal Method*, *Data Wipe*,
  *Disposal Reference* and *Disposal Proceeds*, from the CSV template, exports and import, the
  asset form, details panel, inventory columns and bulk edit. The CSV and the README now have
  30 columns; every other column keeps its name and order.
- Features removed with them: the **People** page, **check-out / check-in** (details panel,
  selection bar and Scan), **handover forms** and return receipts, due-back dates and the
  overdue badge, the **Dispose** dialog and disposal certificates, the *Assignments* and
  *Disposal register* reports, the overdue-loan and missing-data-wipe health checks, due-back
  calendar events, the `due:`, `user:` / `assigned:` and `is:assigned` / `is:unassigned`
  searches and the *Overdue returns* view, licence seats assigned to people, and the
  *People affected* counts in *If it fails…* and the single-points-of-failure report.
- *Disposed* stays as a Lifecycle value. On phones, **Audit** takes the bottom-bar place the
  People page had.
- **Nothing is lost from older files.** A CSV that still has any of these columns imports
  normally, each value kept in the notes as `Header: value` (`Assigned To: J. Chen`); a JSON
  data file does the same when it is opened, and a licence's people move to its notes
  (`Assigned people: …`). The keys are dropped on the next save.

## 2.42.000 (2026-12-14)

- **Asset tags are gone, everywhere** (a format change made on request). The *Asset Tag*
  column is no longer in the CSV template, exports or the import, and the field is gone from
  the asset form, details panel, inventory columns, search (`assettag:`), duplicate and health
  checks, reports, handover and disposal forms, the people view and the demo data. The CSV
  and the README now have 37 columns; every other column keeps its name and order.
- Printed labels: the QR code holds the hostname (or a link that opens the asset); the
  *Asset tag* line and the "no asset tag" note are gone. The Scan and Audit screens look a
  code up by serial, hostname, label link or MAC, and an unknown code becomes the serial of a
  new asset.
- **Nothing is lost from older files.** A CSV that still has an *Asset Tag* column imports
  normally, each value kept in the notes as `Asset Tag: IT-0001`; a JSON data file with asset
  tags does the same when it is opened (and the key is dropped on the next save).

## 2.41.000 (2026-12-14)

- **The import speaks the template's language.** *Columns recognised*, the *Match the columns*
  picker, the preview headings and the import warnings now name every field exactly as the CSV
  template and the README do (*Physical Rack*, *Owner*, *Rack U*, *Rack Height*, *Hardware /
  Virtual Resources Specs*, *Disposal Reference*, *Last Seen*…), listed in template order,
  instead of the app's own labels (*Location / rack*, *Owner / unit*, *Rack position (U)*,
  *Height (U)*, *Specs / resources*, *Disposal certificate*, *Last seen on network*…).
- The set of importable fields is now defined as the template's own column list, so the
  README table, the in-app template, `templates/asset-import-template.csv` and the import are
  the same 38 columns by construction (plus the inventory's custom fields, one column each, as
  the README describes). The CSV format itself is unchanged.

## 2.40.000 (2026-12-14)

A stress-and-polish release: the map stays readable whatever the network looks like, and the
app was put through fuzzing, a 3,000-step random "monkey" run, hostile data and 20,000-asset
estates. Everything found was fixed.

- **No more spaghetti between networks.** Cables between two networks are drawn as one bundle
  with a count (*31 links*, plus the type when they share one). Bundles are routed on a grid
  through the gaps between frames, never across another network; bundles leaving the same
  network share one trunk that branches, and the busiest get the straightest path. A hub
  network (HQ wired to twelve branches) fans out the same way, so its single cables no longer
  cross: the WAN test map went from 12 crossings to none. Counts sit on the part of the bundle
  that is its own, clear of frames and of each other, shrinking to a badge in narrow gaps.
  Hover a bundle for its networks; click to list its cables, and click one to edit it. A
  selected or hovered device's cables are drawn one by one.
- **Meshes wait for a selection.** When extra uplinks form a mesh (leaf-spine fabrics,
  dual-homed access switches, more than 12 and over 15% of the cables), they show when you
  select or hover one of their devices, with a *+N* badge meanwhile; the legend says so.
  *Display* still lets you show them always.
- Zoomed-out network names no longer pile up: the biggest networks are labelled first, a
  label that would cover another is left out, tiny frames get none, and long names are cut.
  A network named with thousands of characters no longer stretches the map.
- **A damaged data file still opens.** Instead of refusing the whole file over one bad
  entry, the loader skips entries that are not asset records, names an asset without a
  hostname after its asset tag, serial or IP (or `UNNAMED-n`), and gives a repeated id a
  suffix, listing every repair in the load message.
- **Single points of failure are found in a fraction of a second.** The analysis uses a
  dominator tree: 20,000 assets take about 0.2 s instead of 32 s, with identical results.
- Data that happens to use JavaScript's built-in names (a category, status or network called
  `constructor`, `__proto__`, `toString`…) no longer breaks search, the map or the reports.
- *If it fails…* no longer stops on an uplink that names a missing asset.
- A port name containing `;` or a line break no longer corrupts the CSV Interfaces cell
  (they become spaces).

## 2.39.000 (2026-12-14)

- **Connection types.** Each cable can be Copper, Fibre, DAC / twinax, Wireless, Stack / HA,
  VPN / tunnel, WAN / ISP or Serial / console. The CSV columns do not change: the type is
  written in brackets at the end of an entry in the existing Interfaces cell
  (`xe-0/1/0>SW-CORE:xe-0/0/1 [fiber]`), common words are understood (`fibre`, `cat6`, `wifi`,
  `ipsec`, `mpls`…), and files without types read exactly as before. In the JSON an interface
  gains a `type` key only when one is set.
- On the map each typed cable has its own colour and line style on its own leg (shared trunks
  and buses stay neutral), a label with its type, and an entry in the legend. The details
  panel's Connections tab and interface table show it, and the asset form's interface rows
  have a type picker.
- **Cables are clickable along their whole length again.** Before, a tree cable only
  responded on its short last drop into the device; now any point on it highlights a cable,
  and on a shared bus the one whose drop is nearest the pointer is picked, so moving along a
  bus walks through the cables. Clicking opens the **Connection** editor: one row per cable
  with both ports (optional) and its type. Saving redraws the map at once (port labels set
  there used to appear only after the next re-layout).


A density and noise pass over the whole interface: more on screen, less repeated ink.

- **The details panel closes when you click outside it**: on empty map space, the page title,
  the sidebar, anywhere else. Clicking another device or inventory row switches the panel to
  that asset instead; clicking the same device keeps it open; dragging to pan the map, and
  clicks inside dialogs or menus opened from the panel, leave it open.
- **Denser layout everywhere**: a narrower sidebar and shorter top bar, tighter page, card,
  dashboard tile, settings and details-panel spacing, and 38 px inventory rows (30 px compact).
- **Quieter inventory**: status is a coloured dot with its label instead of a filled pill,
  "Deployed" (the normal lifecycle) is greyed so the exceptions stand out, cells stay on one
  line with an ellipsis and show their full text on hover, and the table fills the window.
- **Subnets as one list**: each subnet is a single row (CIDR and VLAN, usage, next free
  addresses, conflict flags) inside one card; the address map and list open beneath it.
- **Shorter racks**: 22 px per rack unit on desktop (26 px on touch screens, to keep tap
  targets usable), so a 42U rack takes about 170 px less height.
- Smaller summary tiles on People, Licences and Subnets; shorter dashboard labels.


- **The details panel closes when you click outside it**: on empty map space, the page title,
  the sidebar, anywhere else. Clicking another device or inventory row switches the panel to
  that asset instead; clicking the same device keeps it open; dragging to pan the map, and
  clicks inside dialogs or menus opened from the panel, leave it open.

## 2.36.000 (2026-12-14)

Network map layout, tested on generated fleets of 80 to 5,000 devices (with and without networks)
and on odd data (uplink loops, missing uplinks, one switch with 2,000 endpoints, 500 unlinked
devices).

- **Network frames are titled with the name only** (no "Network" prefix).
- **Screen-shaped maps.** Networks, and separate trees when no networks are set, are packed into
  rows; several row widths are tried and the one that fits the screen at the largest zoom wins.
  A 3,000-device map went from 27:1 (one strip) to about 1.5:1.
- **Wide branches wrap.** When one device's children would make a row far wider than needed,
  they are laid out in bands one below the other, the cables to the lower bands running down a
  lane on the left. A switch or hypervisor with hundreds of endpoints or VMs gets more columns.
- **Fast with thousands of devices.** Cables are routed once when the map comes to rest (not on
  every animation frame; at 1,200 devices the map used to take ~2 minutes to settle, now under a
  second), the route check runs once per frame instead of once per cable, crossings are worked
  out only when cables change, and off-screen parts are not drawn.
- **Readable when zoomed out.** Below 55% zoom each network carries a label of constant on-screen
  size with its name and device count, and devices are drawn as plain boxes.
- **No cable through a device, even on huge maps.** Very large maps use a coarser routing grid
  instead of skipping routing, and a long cable the search cannot place gets a square route
  through free corridors (and lanes beside the network frames) instead of a straight line.

## 2.35.000 (2026-12-14)

- **Network frames look like the VM groups.** Each network on the uplink
  map is a tinted frame with an icon and a bold title ("Network HQ ·
  10.1.0.0/16 · 15 devices"), highlighted when one of its devices is
  hovered or selected. Devices with no network sit in a dashed
  *No network* frame. The legend has a *Network* entry.
- Frames appear once at least one device has a *Network*; set it on the
  top device of each network and the devices below it follow.

## 2.34.000 (2026-12-14)

- **Network field instead of tags.** Tags are gone; each asset has one
  *Network* (form, details, inventory column and filter, bulk edit, search
  `network:OT`). The network map groups devices by it.
- **CSV:** the *Tags* column is now *Network*, in the same place (column 29,
  between *Last Seen* and *Notes*); no other column moved. A file that still
  has a *Tags* column imports with `net:NAME` as the network and other tags
  added to the notes.
- **Data file:** assets have `network` instead of `tags`. An older file is
  converted when opened: a `net:NAME` tag becomes the network, other tags are
  kept in the notes ("Tags: …"), so nothing is lost.
- Audit now adds a dated note ("Missing at audit on …") to missing assets
  instead of a *missing* tag; network scans no longer add *discovered* /
  *not-seen* tags (their note and *Last seen* already say it).

## 2.33.000 (2026-12-14)

- **Separate networks on the uplink map, from tags.** Tag a device
  `net:NAME` (in the existing *Tags* field / CSV column) to put it in a
  network; untagged devices follow the device they uplink to. Each network is
  drawn in its own titled frame ("OT · 172.16.0.0/18 · 12 devices"), placed
  below the network it uplinks into, side by side otherwise. With no `net:`
  tags the map looks as before.
- **No cable runs through a device.** Redundant uplinks, port links, cables
  between networks and cables of a dragged device are routed on a grid
  through the gaps, around every device, its owner chip and VM frames, and
  preferably not across another network.
- **Devices linked only by a backup uplink or a port link** are no longer
  listed under *Not connected*: they sit next to the device they link to (in
  the same network). A tagged device with no links sits in its network.
- No change to the data files or the CSV format: networks use the Tags column.

## 2.32.000 (2026-12-14)

- **Several MACs per device, each tied to its IP.** The *MAC Address* field
  takes several MACs the same way *IP Address* takes several addresses, each
  with a label in brackets: an IP and a MAC with the same label are the same
  interface (`10.0.20.11 (Management), 10.0.30.11 (iDRAC)` with
  `00:1A:2B:3C:4D:10 (Management), 00:1A:2B:3C:4D:11 (iDRAC)`).
  - Asset form: one row per interface with its IP, MAC and label. A second
    MAC without a label is refused, so a MAC never ends up on the wrong IP
  - Details panel lists each IP with its MAC
  - Duplicate checks, the duplicates finder, scan matching and label lookup
    see every MAC. A network scan never overwrites a device that has several
  - CSV template's server example shows two labelled interfaces
- **Compatible:** no column or JSON field was added, renamed or moved. A
  single MAC (with or without a single IP) imports, saves and exports exactly
  as before; a regression test checks it.

## 2.31.000 (2026-12-14)

- **CSV format restored and frozen.** Versions 2.24–2.28 had inserted the
  *Ports*, *Power (W)* and disposal columns in the middle of the CSV export
  and template. The original 31 columns (*Hostname* … *Interfaces*) are back
  in their original order, with the newer columns after them. Files in the
  original format still import exactly as before; a regression test now
  imports the original template on every release and checks the columns and
  values, so this cannot change again unnoticed.

## 2.30.000 (2026-12-14)

- **Network map: easy to tell what is connected.** The tidy layout stays, and
  nothing is hidden any more:
  - Every connection is drawn by default, redundant uplinks included. Hiding
    them until a device is selected is now an option (Display → *Only for
    the selected device*)
  - Cables that only cross jump over each other with a small hop; a real
    branch gets a junction dot, so a split never looks like a crossing
  - A dot where each cable meets a device
  - Redundant uplinks into the same row each get their own lane instead of
    sharing one line
- **Boxes sized to their content.** Each device box is as wide as its own
  name, address and type, instead of every box taking the widest one's width.
  The tree is spaced by real widths, so nothing overlaps and the map is
  narrower.

## 2.29.000 (2026-12-14)

- **Firmware and OS drift.** Assets of the same type running the same OS
  family are compared by version number (`Junos 22.4R2`, `ESXi 8.0U3`,
  `Windows 11 23H2`, `TrueNAS 13.0-U6`…); any behind the newest version in
  use is flagged. Nothing to set up: it reads the *OS / firmware* field.
  - *behind* badge in the inventory's OS column and in the details, with
    the newest version in use and how many assets run it
  - Dashboard note per family, e.g. "3 switches on older Junos than 22.4R2,
    the newest in use: …"
  - Search `is:outdated`; suggested view *Firmware behind*
  - New report **Firmware and OS versions**: every asset in a family, those
    behind first
  - Disposed and retired assets, and families of one, are left out

## 2.28.000 (2026-12-14)

- **Switch port capacity.** New field **Ports** (form, details, *Ports*
  column, CSV `Ports`) for switches, routers, firewalls and other network
  gear. Ports in use are counted from what is recorded: every named port
  (its own interfaces, and ports other devices name on it) plus one per
  connected device (downstream, uplink, additional uplink) with no port
  recorded on either side.
  - The Connections tab shows *in use / free* with a meter, each named port
    and its peer, and the connections without a port; the overview shows
    the count with a link to it
  - More connections than ports is a warning; 90% and above is noted on the
    dashboard
  - Search `ports:full`, `ports:free`, `ports:>90` (% in use), `ports:none`
    (network gear without a count)
  - New report **Port capacity**: ports, in use, free and load per device,
    fullest first
- CSV import template regenerated with the Ports column

## 2.27.000 (2026-12-14)

- **Disposal records.** *Dispose…* in an asset's menu, or *Dispose* in the
  selection bar for many at once: date, method (recycled, sold, donated,
  returned to vendor / lessor, destroyed, lost or stolen), data wipe
  (software erase, drives destroyed, drives removed and kept, no data, not
  done), certificate number and, for one asset, proceeds.
  - The dialog warns about what else changes: holders are checked in, the
    rack unit is freed, licence seats are released, and devices that uplink
    to it are listed so they can be re-pointed
  - Prints a **certificate of asset disposal** (serials, data handling,
    signatures for IT and the disposal company)
  - Five new fields in *Purchase & lifecycle*, shown in the form once the
    lifecycle is *Disposed*, and in CSV import / export
  - A disposed laptop, server, storage, workstation, phone or printer with no
    data wipe recorded is a warning on the dashboard
  - New report **Disposal register**: method, data wipe, certificate, book
    value on the disposal date, proceeds and gain or loss
- CSV import template regenerated with the new columns

## 2.26.000 (2026-12-14)

- **Rack power and capacity.** New field **Power (W)** (form, details,
  *Power* column, CSV `Power (W)`): what a device draws; on a UPS / PDU it is
  the capacity it supplies, which becomes the rack's budget. Devices without
  a figure count at a typical draw for their type (switch 120 W, server
  450 W…), shown as `~120 W` so you know it is an estimate.
  - Each rack on the Racks page shows draw against capacity with a meter,
    heat in BTU/h and the biggest draws; the rack list shows the load %
  - A rack above 80% of its capacity is a warning, above 100% a critical
    issue on the dashboard
  - New report **Rack space and power**: units used and free, draw,
    capacity, load and heat per rack
  - Search `power:>300`, `watts:<100`
- Fixed: the outage impact dialog's *Go down* and *People affected* numbers
  were not shown in red (wrong colour variable)

## 2.25.000 (2026-12-14)

- **A cleaner network map.** The uplink tree is redrawn to keep cables apart:
  - every device sits centred over the devices that uplink to it, so primary
    uplinks never cross;
  - cables are square with rounded corners and a switch's cables share one
    trunk and bus (like an org chart) instead of fanning out as curves;
  - a switch with many endpoints stacks them in columns hanging off one spine
    line, so wires no longer pass behind other devices;
  - branches are re-ordered so redundant (additional) uplinks run as short as
    possible, and those uplinks route on their own lane just above the device;
  - redundant uplinks and port links show as a **+N links** badge and are
    drawn when you select or hover one of their devices; *Display → Always
    show them* draws them all. A meshed test network (dual cores, every
    switch dual-homed) went from 40 cable crossings to none.
- **Network tiers removed** (from 2.24): the CN / CDN / DN / AN / Servers
  bands, the *Network tier* field, column, `tier:` search and CSV column are
  gone; the map has two layouts again, *Uplink tree* and *By site*.
- **Outage impact** (asset menu, *If this fails…* on the Connections tab,
  *If it fails…* on the map, or the palette): pick one or more devices and
  see what goes down, what stays up only on a redundant uplink, the people
  and VMs affected and the sites hit. *Show on map* highlights it, *List in
  inventory* filters to it, *Copy summary* for a change ticket.
  - Search `down:SW-HQ-CORE-01` (or several, comma-separated) and
    `behind:…` (also counts assets that only lose redundancy)
  - New report **Single points of failure**: every device whose failure
    alone takes others offline, worst first, with people and VMs affected

## 2.24.000 (2026-12-14)

- **Network map: the original tiered structure is back.** The default layout
  (*Network tiers*) draws one band per tier, top to bottom: **CN · Core
  network**, **CDN · Core distribution**, **DN · Distribution**, **AN ·
  Access**, then **Servers / Devices**, with each device placed under its
  uplink and a hypervisor's VMs grouped beneath it. Files that saved the
  "hierarchy" layout open in it. The free-form tree from 2.x is still there
  as *Uplink tree*.
  - The tier comes from the hostname as in the original naming (`CN-`,
    `CDN-`, `DN-`, `AN-` / `LCS-`), then role words (`CORE`, `DIST`, `MDF`,
    `IDF`, `F1`…); firewalls and routers sit in CN. A switch with neither is
    distribution when other switches hang off it, otherwise access.
  - New field **Network tier** (form, details, column, CSV `Network Tier`
    with `CN` / `CDN` / `DN` / `AN` / `Servers / Devices`) to set it by hand;
    search `tier:cdn`
- **Several IP addresses per asset, each with a label**: the form has one row
  per address (address + label such as Management, iDRAC / iLO, Storage,
  Backup) and *Add address*; the first is the primary. Stored in the same IP
  field and CSV column as `10.1.20.11 (Management), 10.1.20.211 (iDRAC)`, so
  older files and imports keep working.
  - Details list every address with its label; the inventory and map show
    the primary with a **+N** badge (hover for the rest)
  - Every address counts for subnets, conflicts, network scans and search
    (`ip:10.1.20.211`, `idrac`); `is:multihomed` lists assets with more than
    one; a scan that finds a new address replaces only the primary one
- **Scan an asset** (scan button in the top bar, or the command palette):
  camera, USB / Bluetooth scanner or a typed tag, serial, hostname, MAC or
  label link opens a card for the asset with *Open details*, *Check out / in*
  and *Mark audited*; optionally mark every asset scanned as audited; an
  unknown code offers *Add an asset with this tag*
- Fixed: on the map, a zone's label and its count overlapped

## 2.23.000 (2026-12-14)

- **Handover forms** to print and sign:
  - **Issue form** when checking assets out: tick *Print a handover form to
    sign* in the check-out dialog (remembered for next time)
  - **Return receipt** when checking in: tick *Print a return receipt*
  - **Current holdings** for anyone, from the printer button on their card on
    the People page (handy when someone leaves)
- Each form lists asset, tag, serial, type and model, due-back dates and a
  column for condition and accessories, with a reference number, the return-by
  date, your default owner as the organisation, the classification banner and
  name / signature / date lines for both sides
- The terms printed above the signatures can be edited in the People form
  dialog (saved in this browser; *Use the default text* restores them)

## 2.22.000 (2026-12-14)

- **Fixed: white buttons on the network map in dark mode.** The labels of
  Display, Re-layout, PNG and Full screen shared a class name with the
  printable QR labels and picked up their white background.
- **Fixed: the app was zoomed out on phones.** With ten views the bottom
  navigation was wider than a phone screen, so the browser shrank the whole
  app when it was opened on a phone. Phones now show Dashboard, Inventory,
  Map, People and **More** (Racks, Subnets, Licences, Audit, Activity,
  Settings); badges from the views under More show as a dot on it.
- The network map on a phone opens at a readable zoom from the top instead of
  shrinking the whole diagram to fit.
- "View rack" and other text links are larger tap targets on touch screens.
- **CSV import template**: download it from Settings → Data & files, the
  Export menu or the command palette. It has every column the import
  understands (custom fields included) and example rows that import cleanly;
  `templates/asset-import-template.csv` holds the same file.

## 2.21.000 (2026-12-13)

- **Reports** (Export menu, command palette, or *Register* on the dashboard's
  Asset value card): preview, print or download as CSV
  - **Fixed asset register**: cost, depreciation and book value of every
    physical asset on any date (for year-end), by site, with totals
  - **Warranty, end of life and renewals** up to a horizon, including dates
    already passed and licence renewals / support ends
  - **Assignments**: who holds what, with overdue returns
  - **Licence compliance**: seats bought against assigned, renewal, annual cost
  - **Counts by site and type** and **spend by year and vendor**
  - Site filter, totals row, the classification banner on printouts, and a
    click on an asset in the preview opens it; the last report is remembered

## 2.20.000 (2026-12-13)

- **Racks**: a new page (G then R) with a front elevation of every rack
  - A rack is a location: any location with "Rack" in its name, or where an
    asset has a rack position
  - Devices are drawn at their units, sized by height and edged in their
    status colour; click one to open it
  - **Place** an unplaced device: the free units where it fits light up,
    click one to set its position
  - Overlapping devices are flagged on the rack and in Data health
  - Per-rack used and free units, and a printable elevation
- New fields **Rack position (U)** (lowest unit, 1 = bottom) and **Height
  (U)** (defaults: 1U, servers, storage and UPS 2U) in the form, details
  ("U22–U23", with *View rack*), CSV import and export; virtual machines,
  laptops, phones and retired assets are never racked
- The demo data has two racks, with one device left to place

## 2.19.000 (2026-12-13)

- **Network scan import** (Subnets → Import scan, or the command palette):
  load an **nmap XML** file or paste an **ARP table** (`arp -a` on macOS,
  Linux or Windows), **DHCP leases** or any list of IP and MAC addresses,
  and compare it with the inventory
  - Known devices are matched by MAC, then name, then IP, and get **Last
    seen** = today; a missing IP or MAC is filled in, and a different one
    is offered for you to tick
  - Devices not in the inventory are listed with their name, vendor and OS
    guess; ticked ones are added (type "Other", tagged `discovered`) and
    shown in the inventory afterwards
  - Active assets in the scanned range that did not answer are listed and
    can be tagged `not-seen` (seeing them again removes the tag)
  - Everything is one undoable change, noted in the change log
- New field **Last seen on network** (details, form, column, CSV) and the
  search `seen:today`, `seen:<7`, `seen:stale` (over 30 days), `seen:never`

## 2.18.000 (2026-12-13)

- **Subnets** (IP address management): a new page (G then N) built from the
  VLAN / subnet field ("VLAN 10 / 10.1.1.0/24") and the IP field
  - Each subnet shows its VLAN, usage bar (used of usable addresses) and the
    next three free addresses; click one to add an asset with that IP and
    subnet already filled in
  - **Addresses** opens an address map (used, free, conflict,
    network/broadcast; click a cell to open the asset or add one) and a table
    of every address in use
  - Address conflicts (two assets on one IP) and assets whose IP is outside
    their own subnet are flagged; addresses in no known subnet are listed
  - Totals, search by subnet, VLAN, address or hostname, and a CSV export
- **Next free** button beside the IP field in the asset form, whenever the
  VLAN / subnet field holds a subnet
- The asset form warns when an IP is outside the asset's subnet, and Data
  health reports it
- Fixed: an icon defined twice in 2.16.000 replaced the original merge icon

## 2.17.000 (2026-12-13)

- **Custom fields**: add your own asset fields in Settings → Team settings
  (or from the command palette), e.g. cost centre, PO number, support
  contract
  - Types: text (with suggestions from existing values), number, date,
    choice (a fixed list) and link (opens in a new tab)
  - They appear in the asset form (validated), the details panel, bulk edit,
    as inventory columns (a new field is added as a column for you), in CSV
    export, and CSV import matches columns with the same name
  - Search by name: `costcentre:IT-100`, `ponumber:>1000`, `no:costcentre`;
    plain search also matches custom values
  - Shared through `it-assets.json` (`customFields`), recorded in the change
    log, merged with teammates' saves field by field like built-in fields
  - Deleting a field removes its values too (undoable; the log keeps them)
- The demo data has a *Cost centre* choice field and a *Support contract*
  field

## 2.16.000 (2026-12-13)

- **Find and merge duplicates**: assets that share a serial number, MAC
  address or asset tag (typically the same device imported twice) are
  grouped for review, from the dashboard's Data health card ("Merge
  duplicates"), its duplicate warnings, or the command palette
  - The merge dialog shows both records side by side, keeps the more complete
    one by default (switchable), and asks only about fields where the two
    really differ (case-only differences in serials and tags are not asked)
  - Empty fields are filled from the other record; tags, ports and service
    history are combined; the other record's notes are appended
  - Uplinks, port connections and licence seats that pointed at the removed
    record are moved to the kept one; a "due back" date stays with the
    person it belongs to
  - One undoable change; the change log keeps a copy of the removed record
  - **Merge** also appears in the selection bar when exactly two assets are
    selected
- Placeholder serials and asset tags such as "N/A", "none" or "0000" are no
  longer reported as duplicates

## 2.15.000 (2026-12-13)

- **Service history**: log repairs, maintenance, upgrades, incidents and
  inspections against an asset, with date, what was done, cost, ticket / RMA
  number, who did it and downtime
  - A **Service** tab in the asset details lists the records newest first,
    with the number of records, total service cost (and the last 12 months)
    and the **total cost of ownership** (purchase plus service)
  - **Log service** from the details panel, the asset's ⋯ menu, or for a
    whole selection at once (e.g. the same firmware upgrade on every switch)
  - Records can be edited and deleted; every change is undoable and is
    written to the change log as before → after lines
  - Two people logging work on the same asset at the same time is merged
    record by record, never a conflict
  - New inventory columns *Service cost* and *Total cost*; `has:service`
    search, and plain search also matches record summaries and ticket numbers
- Stored on each asset in `it-assets.json` as a `service` list (only written
  when there are records)
- The demo data has service history on four assets

## 2.14.000 (2026-12-13)

- **Calendar export (.ics)**: download upcoming dates as all-day calendar
  events for Outlook, Google Calendar or Apple Calendar
  - Warranty ends, end of life, replacement due by age, due back from a
    person, and licence renewals / end of support; choose which, how far
    ahead (3 months to any time) and a reminder (1 to 60 days before)
  - Events carry the asset's tag, location, make and model, and a link that
    opens the asset in the app; licence events show seats used, cost and
    contract number
  - Event ids are stable, so importing a newer export updates events instead
    of duplicating them
  - Retired and disposed assets and past dates are left out
  - From the Export menu, the command palette, the dashboard's "Coming up"
    card and the Licences page (which preselects licence dates); the choices
    are remembered
- The file follows RFC 5545 (CRLF line endings, lines folded at 75 bytes
  without splitting characters, escaped text)

## 2.13.000 (2026-12-13)

- **Licences**: a new page (G then L) for software licences and subscriptions
  - Name, vendor, subscription or perpetual, seats, cost per month/year/once,
    renewal (or end of support) date, licence key or contract number, notes
  - Seats are assigned to assets (by hostname) and/or people; a seat meter
    shows use and flags over-assignment
  - Totals: annual spend, renewals within 60 days, expired, over-assigned and
    unused seats; filters for "Needs attention" and "Over-assigned"; CSV export
  - The sidebar flags licences that are expired or over-assigned, and these
    show up in the dashboard's data-health list along with seats held by
    assets that were deleted
  - Asset details list the asset's licences, with "Assign a licence"
  - Deleting an asset frees its seats
- Licences are stored in `it-assets.json` under `licenses` (written only once
  there are some), saved, undone and discarded like any other edit, logged in
  the change log (added/updated/deleted, with before → after values) and
  merged with a teammate's save: different licences merge cleanly, and if you
  both changed the same licence your version is kept and you are told
- The demo data has four licences, including one that has lapsed and one with
  too few seats

## 2.12.000 (2026-12-13)

- **Column matching for CSV imports**: when a spreadsheet has columns the app
  does not recognise, no obvious hostname column, or columns it could only
  guess at (e.g. "Cost Center" looks like a cost), a matching step shows each
  column with example values and lets you choose the field it feeds
  - "Add to notes" keeps a column's values as "Column: value" lines in the
    asset's notes, so nothing has to be thrown away
  - Unrecognised columns are highlighted and guesses are marked
  - The layout is remembered in this browser, so the next export from the
    same system imports straight away
  - The import preview has **Change columns** to adjust the matching
- Previously, unrecognised columns were skipped silently and a file without a
  "Hostname" column could not be imported at all

## 2.11.000 (2026-12-13)

- **Replacement plan** on the dashboard: physical, active assets by the year
  they are due for replacement (overdue, this year and the next four), with
  the purchase cost of each year as a budget estimate. Click a year for the
  list; **CSV** exports the full plan with dates and book values
- An asset is due at its end-of-life date, otherwise at its purchase date plus
  a typical life for its kind (network 7 years, compute and storage 5,
  end-user 4, phones 3, printers 6, power 8); these live in the type table at
  the top of the code, so a team can change them
- **Asset value** card: purchase value, straight-line book value today, and
  the cost of everything due in the next 12 months
- Details panel shows **Replace by** (and why) and **Book value**; new
  optional inventory columns **Replace by**, **Book value** and **Due back**
- Search: `replace:overdue`, `replace:2027`, `replace:<365`, `replace:none`

## 2.10.000 (2026-12-13)

- **Saved views** in the inventory: the new **Views** button saves the current
  search, filters and sort under a name (kept in this browser), and lists
  them for one-click recall; **Manage saved views** renames or deletes them
- **Suggested views** for the weekly questions, each with its live count and
  hidden when empty: Needs attention, Warranty ends within 90 days, Out of
  warranty but still deployed, Past end of life, Overdue returns, In stock to
  hand out, Not audited in a year, Missing serial number, Unsaved changes
- The Views button shows the name of the view you are looking at
- Ctrl+K finds saved and suggested views by name
- The column chooser button is now labelled **Columns**

## 2.09.000 (2026-12-13)

- **Check out / check in**: from an asset's details (or several at once with
  **Assign** in the inventory selection bar)
  - Check out: assign to a person, team or desk (suggested from names already
    in use), an optional **due back** date with 1 week / 2 weeks / 1 month /
    3 months shortcuts, and an optional new location; the asset becomes
    Deployed
  - Check in: back to In stock, In repair or Retired, stored at a location
    the app remembers for next time
  - Every check-out and check-in is one undoable change and is signed in the
    change log
- **People** page (G then P): everyone holding assets, overdue returns first,
  with what each person has and when it is due; filters for due soon and
  overdue, **Check in all** for when someone leaves, and a CSV export
- New field **Due back** (form, details panel, CSV import/export)
- Overdue loans are flagged on the People menu item and in the dashboard's
  data-health list
- Search: `due:overdue`, `due:soon`, `due:<14`, `due:none`, `is:assigned`
- Demo data includes an overdue loaner laptop

## 2.08.000 (2026-12-13)

- **Asset labels with QR codes**: select assets and choose **Labels** (also
  in an asset's ⋯ menu, the Export menu and Ctrl+K)
  - Layouts: 2 × 1 in label-printer roll (one label per page), Letter sheet
    of 30 (5160-type) and A4 sheet of 21 (L7160-type), with "skip labels
    already used" for part-used sheets
  - Each label: QR code, hostname (sized to fit), asset tag, serial and a
    bottom line such as "Property of Network Team"; live preview
  - The QR code holds the asset tag (hostname if none), which any handheld
    scanner and the Audit camera read; or, on a hosted copy, a link that opens
    the asset in the app
  - Built-in QR encoder, no external service: checked by printing to PDF and
    scanning the printed codes back
- Links of the form `index.html#asset=<id>` open that asset's details once the
  inventory is loaded (during an audit they count as a scan)

## 2.07.000 (2026-12-13)

- **Audit mode (stocktake)**, a new Audit page (G then U):
  - Pick a site and/or a location, then scan each label with a barcode
    scanner, the camera (browsers that can read barcodes), or type the asset
    tag, serial, hostname, MAC or a unique IP and press Enter
  - Every scan gives instant feedback (colour, message, optional beep and
    vibration): found, already scanned, recorded in another room, or not in
    the inventory at all, with **Add asset** prefilled from the code
  - Tabs for To find, Found, Found elsewhere and Not in inventory; tick an
    asset found by hand, undo a scan, open any asset's details
  - The session is kept in this browser, so a reload or a closed laptop loses
    nothing; the sidebar shows its progress
  - **Finish** applies the result as one undoable change: stamp Last audited
    on everything that turned up, move assets found here to this location,
    optionally tag missing assets "missing", and download a CSV report. The
    save note records which audit made the change
  - Audit coverage per site: how many physical, active assets were audited in
    the last year, overdue or never; every number opens the matching list
- Search: `audited:never`, `audited:stale` (over a year or never),
  `audited:recent`, `audited:<30`, `audited:>180`
- Settings: switch off the scan sounds
- Demo data has a realistic mix of audit dates

## 2.06.002 (2026-12-13)

- The Activity badge in the sidebar no longer shows "0" when nothing is
  unsaved (a style rule was overriding the hidden state)
- Inventory filters that offer only one choice (every asset in one site or one
  lifecycle stage) are hidden, so the toolbar fits on one row
- One "Add asset" button on wider screens: the inventory toolbar repeats it only
  on phones, where the top bar has none
- Dashboard skips the "Assets by site" card when there is only one site; status
  and type get the room instead
- Map legend no longer runs under the zoom buttons
- Clean-up: the app icon is drawn from one definition instead of three copies;
  unused styles removed

## 2.06.001 (2026-12-12)

- Internal clean-up: renamed internal identifiers and wording

## 2.06.000 (2026-12-12)

- Simpler demo data: one small office with 16 devices instead of 42 across
  two buildings. Firewall, router, a core switch, two floor switches, one
  hypervisor with 3 VMs, a NAS, a UPS, a wireless AP, two laptops, a
  workstation and a printer, all in one easy-to-follow tree. It still shows
  each feature once: a device owned by another team (the firewall), warning,
  maintenance and offline states, warranty and end-of-life alerts, and port
  names on the firewall-to-router wire
- Map legend lists only what is on the map (additional uplinks, port links,
  hypervisor groups) and explains the maintenance status colour
- Dashboard: "1 warning" instead of "1 warnings"

## 2.05.001 (2026-12-12)

- Network map opens with every device in view, instead of starting at a
  fixed readable zoom anchored to the top. The fit allows for hypervisor
  frames, owner chips and VM badges, and keeps clear of the legend and the
  hint; the Fit button and window resizes use the same view
- Zoom range extended down to 5% so very large networks still fit

## 2.05.000 (2026-12-12)

- Network map: a hypervisor's VMs now sit inside a tinted frame titled
  "Hosted on <host> · N VMs", joined to the host by a single trunk instead
  of one dotted wire per VM. The host shows an "N VMs" badge, and hovering
  or selecting the host or any of its VMs highlights the whole group
- A VM you drag out of the frame (pinned) gets its own wire back
- Legend: "VM on host" is now "VMs hosted on a hypervisor"

## 2.04.002 (2026-12-12)

- Routers have their own colour (orchid) on the map, in the inventory and on
  the dashboard, so they stand out from switches and firewalls; the map legend
  lists it as "Router". Checked with the palette validator: it adds no new
  hard-to-tell-apart colour pair

## 2.04.001 (2026-12-12)

- Network map: device icons are centred in their tiles again, and devices owned
  by another team keep their type colour (the dashed outline, hatching and lock
  chip still show they belong to someone else)
- Full QA pass over every page, panel, dialog and menu, at four screen sizes
  in both themes:
  - Primary buttons and avatars are darker, so white text meets WCAG AA
    contrast in dark mode
  - The top bar no longer pushes the page sideways at laptop widths (the user
    chip shrinks to its avatar and shows your name on hover)
  - Bulk edit fields and the name prompt have accessible labels
  - Bigger touch targets on phones and tablets: row checkboxes, switches,
    status legend, owner pills and tag remove buttons
  - On phones the map toolbar is icon-only, and the legend folds behind a
    Legend button so it doesn't cover the map
  - The map refits when the window is resized, until you pan or zoom yourself
- Checked with 3,000 assets: every view renders in under 50 ms

## 2.04.000 (2026-12-12)

- Settings page redesigned: one readable column with a section menu that
  follows your scrolling (chips on phones), and each section labelled
  "This browser only" or "Shared with the team"
- Your name is edited inline; map display options (port labels, additional
  uplinks, animated traffic) are all here
- Team settings show a "Save so everyone sees them" bar while unsaved; the
  owned-by-others count links to the matching inventory list
- Classification options show a live preview of each banner
- Data & files: source status, asset/save/log/format summary, and grouped
  import, export (JSON, CSV, log), backups and open-file actions
- Help & about: shortcuts and search syntax; diagnostics folded away
- Toasts moved to the bottom-right corner (above the classification banner
  and the phone navigation) so they no longer cover the content

## 2.03.000 (2026-12-12)

- Default owner (Settings): the team the inventory belongs to, stored in the
  shared file and logged; a blank asset owner counts as the default owner
- Assets owned by anyone else are differentiated on the network map: dashed
  outline, hatching, grey icon and a lock chip with the owner's name, plus a
  legend entry, hover text and "Show: ours / other owners" filters
- The details panel says who owns such an asset and to coordinate changes with
  them; the inventory shows a lock next to the hostname
- Search: `is:external` and `is:mine`
- Changing the default owner merges with teammates' saves and appears in the
  Activity log
- The drawer heading no longer shows a focus box when the panel opens

## 2.02.000 (2026-12-12)

- Network map nodes redesigned: device icon, full hostname, full IP and type on
  every node (nodes size themselves so nothing is cut off; extra IPs show as +N,
  a non-online status is spelled out)
- Standard network-diagram icons: router (circle with arrows), switch (box with
  crossing arrows), server (rack unit), storage (disk cylinder), VM (server in a
  dashed frame), virtual desktop (dashed monitor); used on the map, inventory
  and dashboard alike
- The map opens at a readable zoom starting from the top of the network; Fit
  (F) still shows everything

## 2.01.000 (2026-12-12)

- New app icon: Bitsy, a little rack-server buddy, in the sidebar, start screen,
  browser tab, empty inventory and About card
- Bitsy blinks and flickers its status lights, flashes its antenna while saving,
  hops after a successful save, frowns when the data folder is unreachable, and
  says hello when clicked (animations stop with reduced motion)

## 2.00.003 (2026-12-12)

- Rebalanced the sidebar: the app name sits in a header band aligned with the top bar, and the footer has a matching divider

## 2.00.002 (2026-12-12)

- Removed the logo mark from the sidebar and the start screen

## 2.00.001 (2026-12-12)

- CUI classification banner is green
- Top search box: roomier padding, placeholder on one line (truncates instead of wrapping)
- Test suites and tooling are git-ignored and were removed from unpushed history;
  only the app, docs and data files are tracked

## 2.00.000 (2026-12-12)

Complete overhaul. Same single `index.html`, same data folder, same files:
version 1 inventories and logs open unchanged.

- New layout: sidebar with Dashboard, Inventory, Map, Activity and Settings;
  command palette (Ctrl+K), keyboard shortcuts, light/dark themes, phone layout
- Dashboard: KPIs, status, lifecycle, type, site and warranty charts, upcoming
  dates, data-health checks, recent activity; everything clickable
- Inventory: search syntax, facets, sortable/configurable columns, bulk edit,
  details panel with connections and per-asset history
- New fields: asset tag, lifecycle, make, serial, OS, specs, owner, assigned to,
  vendor, cost, purchase/warranty/EOL/audit dates, tags; unknown fields preserved
- Validation: duplicate hostname blocks saving; duplicate IP/MAC/serial,
  uplink loops and broken references warn
- Change log: one entry per asset with before/after values, author, batch, save
  note and context; revert updates and restore deleted assets from the log
- Safe saving: undo/redo for every change, write-if-unchanged, three-way merge
  with a teammate's save and a per-field conflict chooser
- Map rewritten: hierarchy and by-site layouts, compact pods, path tracing,
  port labels, highlight search, saved pins, PNG export
- CSV/JSON import with preview (merge or replace, matched by hostname or id)
  and CSV/JSON/log exports
- Tests: 121 core checks and a headless-Chromium browser suite (kept local)

## 1.08.010 (2026-12-12)

- Committed test harness (dependency-free runner + Vitest wrapper) and Playwright scaffold

## 1.08.009 (2026-12-12)

- Version stamp + CHANGELOG + tags

## 1.08.008 (2026-12-12)

- Perf pass

## 1.08.007 (2026-12-12)

- Single first-run gate

## 1.08.006 (2026-12-12)

- Backup restore picker

## 1.08.005 (2026-12-12)

- In-app change-log viewer

## 1.08.004 (2026-12-12)

- Terminology unification

## 1.08.003 (2026-12-12)

- Filtered exports

## 1.08.002 (2026-12-12)

- Uplink cycle and dangling-reference warnings

## 1.08.001 (2026-12-12)

- CSV formula guard, duplicate-IP warning, OS theme default

## 1.08.000 (2026-12-12)

- Styled dialogs with undo toasts replace native popups

## 1.07.001 (2026-12-11)

- Phone card layout and touch refinements

## 1.07.000 (2026-12-11)

- Touch support, mobile layout, demo in connect dialog

## 1.06.001 (2026-12-11)

- Load demo data on hosted builds

## 1.06.000 (2026-12-11)

- Read-only info popup on double-click

## 1.05.004 (2026-12-11)

- Settings menu with theme and classification

## 1.05.003 (2026-12-11)

- Add README with setup and usage guide

## 1.05.002 (2026-12-11)

- Import/export round-trip fixes and dead code removal

## 1.05.001 (2026-12-11)

- Hover highlight for clickable wires

## 1.05.000 (2026-12-11)

- Clickable wires with interface labels and editor

## 1.04.000 (2026-12-11)

- Per-connection interface tracking

## 1.03.001 (2026-12-11)

- Classification menu button with full CUI wording

## 1.03.000 (2026-12-11)

- Classification banner selector with shared persistence

## 1.02.000 (2026-12-11)

- Phase 1: keyboard access, dialog contract, reduced motion, honest colors

## 1.01.000 (2026-12-11)

- Phase 0: undo, safe conflicts, strict imports, unique hostnames

## 1.00.001 (2026-12-11)

- Make dark theme the default

## 1.00.000 (2026-12-11)

- Initial commit
