<p align="center">
  <img src="docs/banner.svg" alt="IT Asset Manager: every device, cable and rack, from one HTML file. No install, no server, no account." width="100%">
</p>

A single-file web app for tracking IT assets. Open `index.html` in a browser:
there is nothing to install, and no server or account. The inventory is a JSON
file in the `data/` folder next to `index.html`, in a shared folder, and every
save adds signed, field-level entries to a change log beside it.

## Getting started

1. Open `index.html`: double-click it, or host the folder (for example, on GitHub Pages).
2. Choose how to start:
   - **Connect data folder**: pick the synced folder (OneDrive or SharePoint
     works well) that holds `index.html`, or its `data/` folder. The app reads
     and saves the files in `data/`, and the browser remembers that folder: on
     the next visit one click allows access again. *Forget* in
     **Settings → Data & files** clears it.
   - **Open the inventory on this website**: shown when the app is hosted
     (for example on GitHub Pages) with `data/` next to `index.html`. Read-only
     there: saving downloads the updated files.
   - **Open it-assets.json…**: work on a file without connecting a folder. You
     can also drop the file (with `it-assets-log.json`) onto the start screen.
   - **Explore with demo data**: a small fictional office of 16 devices.
     Nothing is saved unless you choose to.
   - **Start a new inventory**: begin empty, then add assets or import a
     spreadsheet.
3. The first save asks for your name, which signs your entries in the change log.

**Chrome and Edge** read and save the folder directly. **Firefox and Safari**
open the file, and saving downloads updated copies. In the desktop app, the
app handles the files.

## Saving and teamwork

![Chrome or Edge, Firefox or Safari and the desktop app all read and save one shared folder holding data/it-assets.json, data/it-assets-log.json and data/backups. On save, if the file changed since you opened it, the other changes are merged with yours and you pick the value where you both changed one field; then the file is written and the log signed.](docs/how-it-works.svg)

- Edits stay in the page until you save (**Ctrl/⌘ S**, or **Ctrl/⌘ Shift S**
  to add a note). **Ctrl/⌘ Z** and **Ctrl/⌘ Shift Z** undo and redo any change.
- The app writes only if the file on disk is still the one it loaded. If a
  teammate saved first, their changes are merged with yours; where you both
  changed the same field, you choose which value to keep.
- With no unsaved edits, a teammate's save shows up within seconds.
- A damaged change log is never overwritten: the app warns you instead. A data
  file with bad entries still opens: entries that are not asset records are
  skipped, an asset with no hostname is named after its serial or IP (or
  `UNNAMED-1`…), a repeated id gets a suffix, and every repair is listed. An
  asset with no id (a file written by a script) gets one from its hostname,
  the same on every computer, so teammates' saves still merge.
- The first save each day copies the files into `data/backups/`, kept for 30
  days.
- **Every JSON file lives in `data/`.** A folder from before (the files at its
  top, next to `index.html`) is moved in when you connect it: the app copies
  the files and `backups/` into `data/`, reads every copy back to check it,
  and only then removes the originals. If anything fails, nothing is removed
  and the files are used where they are. Older versions of the app also look
  in `data/` first, so teammates who have not updated yet choose the folder
  once more and carry on.

| File | Contents |
|---|---|
| `index.html` | The whole application |
| `data/it-assets.json` | The inventory (`schemaVersion: 2`; version 1 files open unchanged) |
| `data/it-assets-log.json` | The change log, newest last, capped at 5,000 entries |
| `data/backups/` | Daily snapshots, local only (git-ignored) |

## Features

**Overview**

- **Dashboard**: counts, status, lifecycle, types, sites (when there are
  several), warranty expirations by month, dates coming up, data health, a
  replacement plan by year with its budget, asset value and recent activity.
  Most figures open the assets behind them.
- **Data health** checks for duplicate IPs, MACs and serials, uplinks to
  missing assets, uplink loops, invalid IPs and MACs, IPs outside their subnet,
  past end of life and expired warranties, rack overlaps and power, ports
  nearly full or over, firmware drift, and interface records that disagree.
- **Asset value** is straight-line book value. The calculator button beside
  *Book value today* shows the formula, a step-by-step example for any asset, and
  how the total adds up.

![Book value = purchase cost × days left ÷ days of life. HV-HQ-01 cost $14,800 on Aug 3, 2025 and is due for replacement on Aug 3, 2030, 1,826 days later. On Dec 16, 2026, 1,326 days are left: $14,800.00 × 1,326 ÷ 1,826 = $10,747.43.](docs/book-value.svg)

**Inventory**

- **Table**: search (see [Search](#search)), filters, sortable and configurable
  columns, density, multi-select with bulk edit, mark audited, export and
  delete, and saved and suggested views. The details panel has Overview,
  Connections, Service and History tabs.
- **Adding assets** is made for adding many. *Add & next* (Ctrl/⌘ Shift Enter)
  keeps the form open: the hostname counts on (`WS-HQ-101` → `WS-HQ-102`), IPs
  move to the next free ones and the rack unit to the next free U, and the
  serial, MACs, ports and notes clear for the next scan. *How many* adds
  several at once from one serial per line, as one undo step. *Copy details
  from*, *Duplicate* and *Undo last* are in the form, and empty fields fill in
  from similar assets, never over what you typed.
- **Custom fields** (text, number, date, choice or link) are shared by the
  team and work in the form, details, bulk edit, columns, CSV and search.
- **Import** CSV or JSON, merging or replacing, with a preview. Unknown columns
  are matched in a step that shows example values, unmatched data can go into
  the notes, and column layouts are remembered.
- **Duplicates**: assets that share a serial or MAC are merged field by field;
  connections and service history move to the record you keep.
- **Service history**: repairs, maintenance, upgrades and incidents per asset,
  with cost, ticket or RMA and downtime; total cost of ownership; one record
  logged on many assets at once.
- **Ownership**: with a default owner set, assets owned by someone else are
  marked on the map, flagged in the inventory and found with `is:external`.

**Infrastructure**

- **Network map**: see [Network map](#network-map).
- **Racks**: front elevations from each asset's location, rack position and
  height. Click a free unit to place a device, spot overlaps, print a rack.
  Each rack shows its power draw against its UPS / PDU capacity (devices with
  no *Power (W)* figure count at a typical draw for their type), heat in BTU/h
  and the biggest draws, with a warning above 80% and over capacity.
- **Subnets**: one row per subnet from the VLAN / subnet field, with usage,
  next free addresses and conflicts. *Next free* fills the IP in the asset form.
- **Ports**: give a device its port count to see ports in use and free, a
  *Ports* column, `ports:full` / `ports:free` / `ports:>90`, a *Port capacity*
  report, and a warning when more devices are connected than it has ports.
- **Firmware drift**: active assets of the same type and OS family (Junos,
  FortiOS, ESXi, Windows…) are compared by version; any behind the newest in
  use is marked *behind*, listed on the dashboard and found with `is:outdated`.
- **Outage impact**: pick devices to see what goes down, what loses only a
  redundant uplink, and which VMs go with them, on the map or as a list. The
  *Single points of failure* report ranks every device by what its failure
  takes down.
- **Network scan import**: compare an nmap XML scan, an ARP table or DHCP
  leases with the inventory to mark devices seen, fill in missing IPs and MACs,
  add unknown devices and find ones that went quiet (`seen:stale`).

**Audits, labels and reports**

- **Audit**: an inventory count by site or room. Scan labels with a barcode scanner or
  the camera (or type serials, hostnames or MACs) to see what is missing,
  misplaced or not in the inventory. Finishing stamps *Last audited*, can move
  misplaced assets and note missing ones, all as one undoable change, with a
  CSV report. Coverage per site shows what is overdue.
- **Scan** (top bar): read a label with the camera, a USB or Bluetooth scanner
  or a typed code to open that asset and mark it audited.
- **Labels**: QR labels for a label printer (2 × 1 in) or Letter and A4
  sheets. The code holds the hostname, or a link that opens the asset when the
  app is hosted.
- **Reports**: fixed asset register with depreciation on any date, warranty
  and end of life, counts by site and type, spend by year and vendor, firmware
  versions, port capacity, rack space and power, and single points of failure.
  Preview, print or CSV.
- **Calendar**: warranty ends, end-of-life and replacement dates as an .ics
  file with reminders (Export menu or dashboard).
- **Activity**: the change log, with before and after values, save notes,
  filters, CSV export, **Revert** for an update and **Restore** for a deleted
  asset. Unsaved edits are listed beside it.
- **Settings**: theme (dark, the default; light; or pink, with a bow on the
  bot), density and your name; the classification banner and default owner,
  stored in the file for the whole team; data folder, backup restore, JSON and
  CSV import and export, and diagnostics.

### Search

Press ⓘ beside the inventory's search box for the full list.

| Type | To find |
|---|---|
| `switch`, `"floor 2"` | Assets with these words in any field |
| `status:offline`, `type:switch`, `site:HQ`, `network:OT`, `role:cn`, `model:ex4100` | A match in one field |
| `warranty:<30`, `warranty:expired`, `eol:soon` | Dates, in days from today (`soon`: within 90 days) |
| `audited:stale`, `seen:stale` | Not audited in the last year (or never); last seen on the network over 30 days ago |
| `has:serial`, `no:site`, `has:service` | A field filled in or empty (`no:site`: no Site of its own) |
| `site:none` | No site at all: none set and none inferred from the uplinks |
| `mac:00-50-56-a1-b2-c3`, `mac:a1b2` | A MAC address, written any way (colons, dashes, dots or none) |
| `is:outdated`, `is:changed`, `is:external`, `is:multihomed` | Firmware behind, unsaved changes, owned by someone else, more than one IP |
| `down:SW-CORE-01`, `behind:SW-CORE-01` | What goes offline if it fails; also what loses a redundant uplink |
| `power:>300`, `ports:full`, `ports:>90` | Power draw in watts; port use |
| `costcenter:IT-100`, `ponumber:>1000` | Custom fields, by label (the demo's Cost center also answers to its key, `costcentre:`) |
| `-retired` | Leave out what matches |

## Network map

![Rows on the map, top to bottom: routers and firewalls, core (CN), core / distribution (CDN), distribution (DN), access (AN), physical devices, VMs. A switch's row comes from, in order: a role in brackets in its Asset Type, a hostname prefix, a word in its hostname, or where it is cabled.](docs/map-rows.svg)

- **Two layouts.** The *uplink tree* puts each network (from the *Network*
  field) in its own titled frame, with devices in rows by role. *By site* gives
  each site (from the *Site* field) its own panel, laid out the same way; a
  cable to another site is tagged at both ends (`↑ HQ`, `↓ ANNEX`) and drawn
  when you click the device or the site's name.
- **Planned for the screen.** The map takes the arrangement that keeps the most
  names readable, and plans again for full screen, a resized window or a rotated
  phone. Maps of thousands of devices stay smooth.
- **Interactive.** Pan, zoom and pinch; drag a device to pin it (pins are saved
  in the file); click a device to light up its direct neighbors (the devices
  one cable away) and fade the rest; click a cable to set its ports and type;
  highlight search matches; PNG export; full screen. An overview appears in the
  corner once you zoom in.
- **Uncluttered.** Primary uplinks, and the few other links that hold the
  drawing together, are always drawn. A device's other uplinks and port links
  appear when you click it (a *+N* badge shows how many); *Display* can show
  them all the time.
- **Accessible.** Status shows by shape as well as color (online ●, warning ▲,
  maintenance ◆, offline ■). Tab to the map, then the arrow keys walk the tree,
  Home goes to the top, Enter opens the details, + − 0 zoom and fit, and a
  screen reader reads each device out.

## CSV import format

Download the template from **Settings → Data & files → CSV template** (also in
the Export menu and the command palette), or start from
[`templates/asset-import-template.csv`](templates/asset-import-template.csv).
**CSV format**, beside it, shows the table below in the app.
One row per asset; only **Hostname** is required. The template's 13 example
rows (delete them before you fill it in) use every column. From Excel, save
the sheet as **CSV UTF-8 (Comma delimited)**: a workbook (`.xlsx`, `.xls`) is
not read, and the app says so.

**The format is frozen for compatibility**, and so is the structure of the JSON
file. The original columns, *Hostname* to *Interfaces*, keep their order and
meaning; *Ports*, *Power (W)* and *Site* (2.59) come after them and are
optional. Columns removed on request still import: a *Tags* column (replaced
by *Network* in 2.34) gives a `net:NAME` tag as the network and puts other tags
in the notes, and *Asset Tag* (2.42), *Assigned To*, *Due Back* and the
disposal columns (2.43) go into the notes as `Header: value`. A JSON file with
those fields is read the same way.

Column names are matched loosely (`IP`, `Serial` and `Make` work), and anything
unrecognized can be matched by hand, added to the notes, or left out.

| Column | Example | Notes |
| --- | --- | --- |
| Hostname | `SW-HQ-CORE-01` | Required, unique |
| Serial Number | `JN1234567` | Empty for VMs and items not yet received |
| Asset Type | `Switch`, `Switch [CN]`, `VM` | Firewall, Router, Switch, Wireless AP, Server / Hypervisor, Storage / SAN / NAS, Virtual Server (VM), Virtual Desktop (VDI), Workstation, Laptop, Mobile Device, Printer / MFP, VoIP Phone, UPS / PDU or Other; short forms like `SW` and `VM` work. Optionally a [network role](#network-roles) in brackets |
| Status | `Online` | Online, Warning, Maintenance or Offline |
| Lifecycle | `Deployed` | Planned, In stock, Deployed, In repair, Retired or Disposed; empty means Deployed |
| IP Address | `10.0.0.2/24`, `DHCP` | IPv4 (with an optional prefix), IPv6 or `DHCP`; [several](#several-ip-and-mac-addresses) are allowed. Anything else imports as written, with a warning |
| MAC Address | `00:1A:2B:3C:4D:02` | `00-1a-2b-3c-4d-02`, `001A.2B3C.4D02`, `001A2B3C4D02`, `0:1a:2b:3c:4d:2` and `00 1A 2B 3C 4D 02` are stored as `00:1A:2B:3C:4D:02`; [several](#several-ip-and-mac-addresses) are allowed. `Dynamic` or `Auto` (a MAC the hypervisor gives a VM) is kept as written. Anything else imports as typed and is flagged |
| VLAN / Subnet | `VLAN 40 / 10.0.40.0/23` | The CIDR feeds the Subnets page. A mask works too (`VLAN 40 / 10.0.40.0 255.255.254.0`), and separate VLAN and Subnet columns are joined into this form |
| Primary Uplink | `SW-HQ-CORE-01` | Hostname of the device it connects to (for a VM, its host) |
| Additional Uplinks | `SW-HQ-CORE-02, SW-HQ-F1-01` | Redundant links, separated by commas |
| Physical Rack | `HQ Server Room Rack A`, `Hosted on SRV-HQ-01` | The location; for a VM, `Hosted on <host>` |
| Owner | `IT Department` | The team or department responsible |
| Manufacturer | `Juniper` | |
| Model | `EX4100-48P` | |
| OS / Firmware Version | `Junos 23.4R2` | Compared across assets of the same type and OS family to spot firmware drift |
| Hardware / Virtual Resources Specs | `2x Xeon Gold 6430 / 512 GB RAM` | Free text |
| Rack U | `40` | Lowest unit the device occupies (1 = bottom) |
| Rack Height | `2` | Height in units; empty means 2 for servers, storage and UPS / PDU, otherwise 1 |
| Vendor | `CDW` | Who you bought it from |
| Purchase Date | `2025-01-15` | YYYY-MM-DD |
| Purchase Cost | `2150.50` | A number; no currency sign needed |
| Warranty Expires | `2030-01-15` | YYYY-MM-DD |
| End of Life | `2033-01-15` | YYYY-MM-DD |
| Last Audited | `2026-11-03` | YYYY-MM-DD; set when an audit finds the device |
| Last Seen | `2026-12-13` | YYYY-MM-DD; set by a network scan import |
| Network | `OT` | One name; empty means the network of its uplink (see [Networks and sites](#networks-and-sites)) |
| Notes | `RMA 55102` | Free text |
| Interfaces | `ge-0/0/1>FW-HQ-01:port2 [copper]` | `port>peer-host:peer-port`, several separated by `;`, with an optional [connection type](#connection-types) in brackets |
| Ports | `52` | How many ports the device has |
| Power (W) | `740`; `2700` on a UPS | Watts the device draws; on a UPS / PDU, the capacity it supplies |
| Site | `HQ` | A short name or code, stored in uppercase; empty means inferred (see [Networks and sites](#networks-and-sites)) |
| *Custom fields* | | One column per field, named by its label |

Assets also keep their service history, map pins and any custom fields (stored
as `x_…` keys) in the JSON file, and unknown fields are kept as they are.
Software licenses are not tracked (removed in 2.61): a `licenses` list in an
older file stays in the file, unread.

### Connection types

![Connection types on the map: copper is the plain gray cable; fiber an orange tint; dac a purple tint; wireless blue and dotted; stack amber and thicker; vpn magenta, dash-dot; wan green; serial gray and dotted.](docs/connection-types.svg)

Put the type in brackets after an **Interfaces** entry; files without types
read as before. Anything else in brackets stays part of the port name.

```csv
Hostname,Primary Uplink,Interfaces
SW-HQ-F1-01,SW-HQ-CORE-01,xe-0/1/0>SW-HQ-CORE-01:xe-0/0/1 [fiber]
WAP-HQ-F1-01,SW-HQ-F1-01,eth0>SW-HQ-F1-01:ge-0/0/12 [copper]
```

| Type | Also accepted in brackets |
| --- | --- |
| `copper` | ethernet, cat6, utp, rj45 |
| `fiber` | fibre, optical, sfp, smf, mmf, om4, os2 |
| `dac` | twinax, direct attach, aoc |
| `wireless` | wifi, wlan, radio, ptp, mesh |
| `stack` | stacking, ha, cluster, mlag, vpc |
| `vpn` | tunnel, ipsec, gre, wireguard, sd-wan |
| `wan` | isp, internet, mpls, circuit, lte, 5g |
| `serial` | console, rs232, usb |

On the map, click a cable to set its ports and type. Ports are optional: a
cable with only a type is recorded as `uplink` on the downstream device.

### Network roles

Put a role in brackets at the end of the **Asset Type** cell to fix a device's
row on the map; files without roles read as before.

```csv
Hostname,Asset Type,Primary Uplink
RT-HQ-EDGE-01,Router,
HQ-SW-01,Switch [CN],RT-HQ-EDGE-01
HQ-SW-02,Switch [CDN],HQ-SW-01
ANNEX-SW-01,Switch [DN],HQ-SW-02
ANNEX-SW-F1,Switch [AN],ANNEX-SW-01
```

| Role | Also accepted in brackets | Row |
| --- | --- | --- |
| `RTR` | router, edge | Routers and firewalls (top) |
| `CN` | core | Core |
| `CDN` | | Core / distribution |
| `DN` | dist, distribution | Distribution |
| `AN` | access, lcs | Access |

Any type can carry a role (`Router [CN]` for a router acting as the core). An
unknown code (`Switch [XX]`) imports the type and is listed in the import
summary. In the app, the role is the *Network role* choice under the asset
type; search with `role:cn` or `role:none`.

CN, CDN and DN devices always stay on their own row, under a higher-layer
uplink when they have one. Routers, firewalls and access switches follow their
cabling: one uplinked to a lower-class device is drawn under it. Two sides of a
network that share no primary uplink are drawn side by side.

### Networks and sites

![Left: FW-OT-01 has Network OT; the switch and two PLCs below it, with no Network of their own, are in OT too. Right: a device's site is its own Site, else the nearest Site up its uplinks, else the code in the nearest switch's hostname, else the first word of its location.](docs/inheritance.svg)

```csv
Hostname,Primary Uplink,Network
FW-OT-01,,OT
SW-OT-CORE-01,FW-OT-01,
PLC-L1-01,SW-OT-CORE-01,
```

- **Network** (one name per device, matched ignoring case): each network gets
  its own frame on the uplink map, titled with its name, address range and
  device count. Nothing is grouped until a device has a Network. Cables between
  two networks are drawn as one bundle with a count (*28 links*); click it to
  list them. Search with `network:OT`.
- **Site** (a short name or code, stored in uppercase, so `hq` and `HQ` are one
  site): the by-site map, the Site column and filter, `site:HQ`, audits and
  reports all go by it. **Sites…** (command palette, or *Display → Name the
  sites…* on the by-site map) lists every site as it is currently inferred and
  writes the names into the Site field in one undo step: rename a guess, give
  two the same name to merge them, or clear one to guess again. `has:site` and
  `no:site` find assets with and without a Site of their own.

### Several IP and MAC addresses

A device keeps all its IPs in its one **IP Address** cell and all its MACs in
its one **MAC Address** cell, each with a label in parentheses. **An IP and a MAC
with the same label belong to the same interface.**

```csv
Hostname,IP Address,MAC Address
SRV-HQ-01,10.0.20.11 (Management); 10.0.30.11 (iDRAC),00:1A:2B:3C:4D:10 (Management); 00:1A:2B:3C:4D:11 (iDRAC)
SRV-HQ-02,"10.0.20.12 (Management), 10.0.30.12 (iDRAC)","00:1A:2B:3C:4D:12 (Management), 00:1A:2B:3C:4D:13 (iDRAC)"
SW-HQ-01,10.0.0.2,00:1A:2B:3C:4D:02
```

| Asset | Interface | IP | MAC |
| --- | --- | --- | --- |
| SRV-HQ-01 | Management (primary) | 10.0.20.11 | 00:1A:2B:3C:4D:10 |
| SRV-HQ-01 | iDRAC | 10.0.30.11 | 00:1A:2B:3C:4D:11 |
| SW-HQ-01 | (primary) | 10.0.0.2 | 00:1A:2B:3C:4D:02 |

- Separate entries with semicolons, or with commas inside double quotes;
  unquoted commas split the cell into separate columns.
- A single IP and a single MAC need no labels: the MAC belongs to the IP.
- Labels are free text (`Management`, `iDRAC`, `vMotion`…), matched ignoring
  case. A MAC whose label matches no IP is kept as an interface with no IP.
- MACs pasted from a hypervisor or a tool are read too: a label written before
  the MAC (`vNIC1: 00:50:56:…`, `Network adapter 1 = …`), a comma inside the
  parentheses (`(Network adapter 1, VM Network)`), several MACs separated by
  ` / ` or ` | `. Saving the form or importing writes them in the form above.
- The first IP is the primary one, shown on map cards and in the inventory.
  Subnets and duplicate checks use every address.
- The details panel shows them as a table, one row per interface: its label,
  IP and MAC side by side, *no IP* or *no MAC* where one is missing, and a note
  when a pairing is assumed rather than set by matching labels.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl/⌘ K | Search assets and commands |
| Ctrl/⌘ S, Ctrl/⌘ Shift S | Save; save with a note |
| Ctrl/⌘ Z, Ctrl/⌘ Shift Z (or Ctrl/⌘ Y) | Undo, redo |
| N | Add asset |
| Ctrl/⌘ Enter, Ctrl/⌘ Shift Enter | In the asset form: add (or save); add and start the next |
| / | Search the inventory |
| G then D / I / M / R / N / U / A / S | Dashboard, Inventory, Map, Racks, Subnets, Audit, Activity, Settings (on phones, Racks, Subnets, Activity and Settings are under **More**) |
| ↑ ↓, Enter, Space, E | In the table: move, open, select, edit |
| J / K | Next / previous asset in the details panel |
| F, +, − | Fit, zoom in, zoom out on the map |
| Esc | Close a menu, dialog, panel or the full-screen map |
| ? | All shortcuts |

## Testing

The test suites and tooling (`tests/`, `package.json`) stay on the developer's
machine and are git-ignored. Where present, `node tests/run.mjs` runs the core
logic and headless-browser checks, and `tests/e2e/` holds the QA sweep (every
view, dialog and menu at four screen sizes in all three themes) and the map's
readability, structure and cable-drawing checks. The diagrams in `docs/`
(all but the banner) are drawn by `node tests/docs/make-svgs.mjs`.
