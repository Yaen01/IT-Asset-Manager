# IT Asset Manager

A single-file web app for tracking IT assets. No install, no server, no
account: open `index.html` in a browser. The inventory lives in a JSON file in
a shared folder, and every save appends a signed, field-level entry to a
change log beside it.

## Open it

- Double-click `index.html`, or host the folder (e.g. GitHub Pages).
- **Chrome or Edge** can read and save the shared file directly. Firefox and
  Safari work too: open the file, and saving downloads updated copies.
- Inside the desktop app, file access goes through the desktop app.

## First run

The start screen offers four choices:

1. **Connect data folder** – pick the synced folder (OneDrive/SharePoint
   works well) that holds `it-assets.json`. The browser remembers it.
2. **Open it-assets.json…** – work on a file without a folder connection.
3. **Explore with demo data** – a small fictional office (16 devices); nothing is
   saved unless you choose to.
4. **Start a new inventory** – begin empty, add assets or import a spreadsheet.

The first save asks for your name; it signs your log entries.

## What's inside

- **Dashboard** – asset counts, operational status, lifecycle, types, sites,
  warranty expirations by month, upcoming warranty/EOL dates, a data-health
  check (duplicate IPs/MACs/serials, broken uplinks, loops, missing fields),
  a replacement plan by year with its budget, asset value (straight-line book
  value) and recent activity. Every number is clickable and opens the matching list.
- **Inventory** – fast table with search syntax (`status:offline`,
  `type:switch site:HQ`, `warranty:<30`, `audited:stale`, `due:overdue`, `has:serial`, `has:service`, `seen:stale`, `is:multihomed`, `down:SW-CORE-01` (what goes offline if it fails), `behind:SW-CORE-01`, `power:>300`, `is:outdated`, `is:changed`, `is:external`, `-retired`
  … press the ⓘ next to the search box), filters, sortable and configurable
  columns, density, multi-select with bulk edit / mark audited / export /
  delete, saved and suggested views (Views button), and a details panel with
  overview, connections and history tabs (a click outside it closes it;
  clicking another asset switches to that one).
- **Network map** – a tidy uplink tree (each device centred over what uplinks
  to it, square cables sharing one bus per switch like an org chart, busy
  switches' endpoints stacked on a spine, branches ordered so redundant
  uplinks stay short; every connection drawn, redundant uplinks on their
  own lanes; cables that only cross hop over each other and real branches get
  a junction dot; boxes as wide as their own labels; **networks from
  the *Network* field** (see below), each in its own titled frame; cables that are not
  a plain parent-to-child connection are routed through the gaps, never
  through a device; a device linked only by a backup uplink or a port link
  sits next to the device it links to; **built for large fleets**: networks
  and separate trees are packed into rows shaped like the screen, a switch
  with hundreds of endpoints gets as many columns as it needs, very wide
  branches wrap into bands joined by a side lane, and maps of thousands of
  devices stay smooth: cables are routed once when the map settles, off-screen
  parts are skipped, and when zoomed far out devices are drawn as plain boxes
  with each network's name in a readable label) or a by-site layout, pan/zoom/pinch, drag
  to pin a device (pins are saved in the file), click to trace upstream and
  downstream paths, click a wire to edit its ports, highlight search, PNG
  export and full screen.
- **Service history** – repairs, maintenance, upgrades and incidents per
  asset with cost, ticket/RMA and downtime; total cost of ownership; log the
  same work on many assets at once. Concurrent records from teammates merge
  without conflicts.
- **Racks** – front elevations of every rack from each asset's location,
  rack position and height; place devices by clicking a free unit, spot
  overlaps, print a rack. Each rack shows its power draw against the
  capacity of its UPS / PDU (the *Power (W)* field; devices without a figure
  count at a typical draw for their type), heat in BTU/h, the biggest
  draws, and warns at 80% and over capacity.
- **Firmware drift** – assets of the same type running the same OS family
  (Junos, FortiOS, ESXi, Windows…) are compared by version; any behind the
  newest one in use is marked *behind* in the inventory and details, listed
  on the dashboard, found with `is:outdated`, and shown in the *Firmware and
  OS versions* report. No setup: it reads the *OS / firmware* field.
- **Ports** – give a switch, router or firewall its port count and see
  ports in use and free (named ports from interfaces, plus one per
  connected device without a port recorded), with a meter on its
  Connections tab, a *Ports* column, `ports:full` / `ports:free` /
  `ports:>90` searches, a *Port capacity* report, and a warning when more
  devices are connected than it has ports.
- **Subnets** – IP address management from the VLAN / subnet field: one row
  per subnet with usage, next free addresses and conflicts, and an address map
  and list that open beneath it; "Next free" fills the IP in the asset form.
- **Network scan import** – compare an nmap XML scan, ARP table or DHCP
  lease list with the inventory: mark devices as seen, fill in missing
  IP/MAC addresses, add unknown devices and find ones that went quiet
  (`seen:stale`).
- **People** – who holds what: check assets out to a person (with an optional
  due-back date) and check them in again, overdue returns first, and
  "Check in all" when someone leaves. Print a **handover form** to sign when
  assets go out, a **return receipt** when they come back, or a list of what
  someone holds.
- **Licences** – software licences and subscriptions: seats assigned to
  assets or people (over-assignment flagged), annual spend, renewal and
  end-of-support dates with 60-day warnings, licence keys and contract numbers,
  CSV export. Asset details list each asset's licences.
- **Audit** – a stocktake mode: choose a site or room, scan labels with a
  barcode scanner or the camera (or type serials, hostnames, MACs), and
  see what is missing, what turned up in the wrong room and what is not in
  the inventory. Finishing stamps *Last audited*, can move misplaced assets
  and add a dated note to missing ones, all as one undoable change, with a CSV report. Audit
  coverage per site shows what is overdue.
- **Scan** – the scan button in the top bar reads an asset label with the
  camera, a USB / Bluetooth scanner or a typed code and opens that asset,
  with check-in / check-out and *mark audited* right there.
- **Labels** – print QR asset labels for any selection on a label printer
  (2 × 1 in) or Letter/A4 label sheets. The code holds the hostname (or a link
  that opens the asset), so any scanner and the Audit camera read it.
- **Disposal** – dispose of one asset (asset menu) or many (*Dispose* in the
  selection bar): date, method (recycled, sold, donated, returned, destroyed,
  lost or stolen), data wipe and certificate number are recorded on each
  asset; holders are checked in, rack units and licence seats freed; prints
  a disposal certificate to sign. A disposed device that held data with no
  wipe recorded is flagged, and the *Disposal register* report shows book
  value at disposal, proceeds and gain or loss.
- **Outage impact** – pick devices (asset menu, *If this fails…* on the
  Connections tab, *If it fails…* on the map, or the palette) to see what
  goes down, what only loses its redundant uplink, which people and VMs are
  affected; show it on the map or list it in the inventory. The *Single
  points of failure* report ranks every device by what its failure takes
  down.
- **Reports** – fixed asset register with depreciation on any date,
  expiring warranties / end of life / renewals, assignments, licence
  compliance, counts by site and type, spend by year and vendor, rack space and
  power, port capacity, firmware versions,
  disposals, and single
  points of failure; preview,
  print or CSV.
- **Calendar** – export warranty ends, end-of-life and replacement dates,
  due-back dates and licence renewals as an .ics file with reminders
  (Export menu, dashboard or Licences page).
- **Activity** – the change log: who changed what and when, with before →
  after values, save notes, filters, CSV export, **Revert** for an update and
  **Restore** for a deleted asset. Unsaved edits are listed beside it.
- **Settings** – theme, density, your name, the classification banner and the
  **default owner** (both stored in the file so the whole team shares them),
  data folder, backups restore, JSON/CSV import and export, diagnostics.
- **Import** – CSV or JSON, merge or replace, with a preview. Columns the
  app does not recognise (or only guesses) are matched in a step that shows
  example values; unmatched data can go into notes. Layouts are remembered.
- **Custom fields** – define your own fields (text, number, date, choice,
  link) for the whole team; they work in the form, details, bulk edit,
  columns, CSV and search (`costcentre:IT-100`, `ponumber:>1000`).
- **Duplicates** – find assets that share a serial or MAC and
  merge them field by field; connections, licence seats and service history
  move to the record you keep.
- **Ownership** – set a default owner and every asset owned by someone else is
  marked on the map (dashed, hatched, lock chip with the owner's name), flagged
  in the inventory and details panel, and searchable with `is:external`.

Fields per asset: hostname, type, status, lifecycle, IP addresses (each with an optional label), MAC,
VLAN, location, rack position and height, primary and additional uplinks, interfaces/ports, last seen on the network, specs,
make, model, serial, OS, owner, assigned to, due back, vendor, cost, purchase date,
warranty end, end of life, last audited, network, notes and service history,
plus any custom fields your team defines (stored as `x_…` keys). Unknown fields in the
file are kept as they are. Licences are stored in the same file under
`licenses`.

## CSV import format

Download a ready-made template from **Settings → Data & files → CSV template**
(also in the Export menu and the command palette), or start from
[`templates/asset-import-template.csv`](templates/asset-import-template.csv).
One row per asset; only **Hostname** is required.

**The format is frozen for compatibility** (and so is the structure of the JSON data files). The original columns, from
*Hostname* to *Interfaces*, keep their order and meaning. Two changes were
made on request: in 2.34 *Tags* was replaced by *Network* in the same place
(a file that still has a *Tags* column imports with `net:NAME` as the network
and any other tags added to the notes), and in 2.42 *Asset Tag* was removed
(a file that still has an *Asset Tag* column imports normally, and each value
is kept in the notes as `Asset Tag: IT-0001`; a JSON file with asset tags
does the same when it is opened). Newer columns (*Ports*,
*Power (W)*, the disposal columns) come after them and are optional; leave
them out and nothing changes.

The columns below are exactly the ones the import understands and the
template carries, nothing more and nothing less, and the import screens
(*Columns recognised*, *Match the columns*, the preview) call them by these
names. Column names in your file are matched loosely (`IP`, `Serial`, `Make`
work too), and anything unrecognised can be matched by hand to one of these
columns, added to notes, or left out.

| Column | Example | Notes |
| --- | --- | --- |
| Hostname | `SW-HQ-CORE-01` | Required, unique |
| Serial Number | `JN1234567` | |
| Asset Type | `Switch` | Firewall, Router, Switch, Wireless AP, Server / Hypervisor, Storage / SAN / NAS, Virtual Server (VM), Virtual Desktop (VDI), Workstation, Laptop, Mobile Device, Printer / MFP, VoIP Phone, UPS / PDU, Other (short forms like `SW`, `VM` work) |
| Status | `Online` | Online, Warning, Maintenance, Offline |
| Lifecycle | `Deployed` | Planned, In stock, Deployed, In repair, Retired, Disposed (empty = Deployed) |
| IP Address | `10.0.0.2` | One address, or several in the same cell (see *Several IP and MAC addresses* below). IPv4 (optionally with a prefix, `10.0.0.2/24`), IPv6 or `DHCP`. A value that is not an address still imports, kept as written, with a warning |
| MAC Address | `00:1A:2B:3C:4D:02` | One MAC, or several in the same cell, each labelled like the IP it belongs to (see below). `00:1A:2B:3C:4D:02`, `00-1a-2b-3c-4d-02`, `001A.2B3C.4D02` and `001A2B3C4D02` are all accepted and stored as `00:1A:2B:3C:4D:02`. A value that is not a MAC still imports, kept as typed, and is flagged |
| VLAN / Subnet | `VLAN 1 / 10.0.0.0/24` | The CIDR feeds the Subnets page |
| Primary Uplink, Additional Uplinks | `FW-HQ-01` | Hostnames of other assets (in the file or the inventory) |
| Physical Rack | `HQ Server Room Rack A` | The location; for a VM, `Hosted on <host>` |
| Rack U, Rack Height | `40`, `1` | Lowest unit (1 = bottom) and height in units |
| Owner, Assigned To, Due Back | `IT Department`, `Jane Doe`, `2027-06-30` | |
| Manufacturer, Model, OS / Firmware Version, Hardware / Virtual Resources Specs | `Juniper`, `EX4100-48P` | |
| Vendor, Purchase Date, Purchase Cost | `CDW`, `2025-01-15`, `6400` | Dates as YYYY-MM-DD; cost as a number |
| Warranty Expires, End of Life, Last Audited, Last Seen | `2030-01-15` | YYYY-MM-DD |
| Network | `OT` | The network the device belongs to (one name). Empty: the network of the device it uplinks to. See *Networks* below |
| Notes | | Free text |
| Interfaces | `ge-0/0/1>FW-HQ-01:port2 [fiber]` | `port>peer-host:peer-port`, several separated by `;`; an optional connection type in brackets at the end (see below) |
| Ports | `48` | Number of ports on a switch, router or firewall |
| Power (W) | `450` | Watts the device draws; on a UPS / PDU, the capacity it supplies |
| Disposed On, Disposal Method, Data Wipe, Disposal Reference, Disposal Proceeds | `2026-06-01`, `Recycled`, `Wiped`, `COD-0142`, `0` | Method: Recycled, Sold, Donated, Returned, Destroyed, Lost or stolen, Other. Data wipe: Wiped, Drives physically destroyed, Drives removed and kept, No data, Not done |
| *Custom fields* | | One column per field, named by its label |

### Connection types

The type of a cable goes in the **Interfaces** cell, in brackets after the entry.
No new column is needed, and files without types read exactly as before:

```csv
Hostname,Primary Uplink,Interfaces
SW-HQ-F1-01,SW-HQ-CORE-01,xe-0/1/0>SW-HQ-CORE-01:xe-0/0/1 [fiber]
WAP-HQ-F1-01,SW-HQ-F1-01,eth0>SW-HQ-F1-01:ge-0/0/12 [copper]
```

| Type | Also accepted in brackets | On the map |
| --- | --- | --- |
| `copper` | ethernet, cat6, utp, rj45 | the normal cable line |
| `fiber` | fibre, optical, sfp, smf, mmf, om4, os2 | orange |
| `dac` | twinax, direct attach, aoc | purple |
| `wireless` | wifi, wlan, radio, ptp, mesh | blue, dotted |
| `stack` | stacking, ha, cluster, mlag, vpc | amber, thick |
| `vpn` | tunnel, ipsec, gre, wireguard, sd-wan | magenta, dash-dot |
| `wan` | isp, internet, mpls, circuit, lte, 5g | green |
| `serial` | console, rs232, usb | grey, dotted |

Anything else in brackets is left as part of the port name. On the map, click
any cable to set its ports and type (ports are optional: a cable with only a
type is recorded as `uplink` on the downstream device). The type is shown on
the cable, in the legend and on the details panel's Connections tab.

### Networks (map frames)

Give a device a **Network** (one name per device, e.g. `OT`, `Guest Wi-Fi`,
`HQ`; matched ignoring case). On the uplink map each network gets its own
tinted frame, styled like the VM groups under a hypervisor, titled with its
name, address range and device count. Nothing is grouped until at least one
device has a Network.

```csv
Hostname,Primary Uplink,Network
FW-OT-01,,OT
SW-OT-CORE-01,FW-OT-01,
PLC-L1-01,SW-OT-CORE-01,
```

- A device with no Network is in the network of the device it uplinks to,
  so setting it on the top device of a network is usually enough (above, the
  switch and the PLC are in *OT*).
- Give a device another network than its uplink's and its uplink is drawn as
  a cable between the two networks.
- Cables between two networks are drawn as **one bundle** with a count
  (*28 links*, with the type when they all share one), routed through the gaps
  between frames, never across another network. Bundles leaving the same
  network share a trunk that branches, so a hub (HQ with a cable to every branch)
  fans out instead of criss-crossing. Hover a bundle for its networks, click it
  to list its cables (click one to edit it); a selected device's own cables are
  drawn one by one.
- A **mesh of additional uplinks** (leaf-spine, dual-homed access switches)
  is shown when you select or hover one of its devices, with a *+N* badge
  meanwhile; a few extra uplinks are always drawn. *Display* lets you show them
  always or only on selection.
- With no networks set the map looks as it always has.
- The inventory has a *Network* column and filter, bulk edit can set it, and
  search takes `network:OT`.

### Several IP and MAC addresses

A device with several interfaces keeps all its addresses in its one **IP
Address** cell and all its MACs in its one **MAC Address** cell. Write a label
in brackets after each one: **an IP and a MAC with the same label belong to the
same interface.** The first IP is the primary one (used by the map, subnets and
duplicate checks).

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

- Separate the entries with **semicolons** (first row) or with commas, but a
  cell that contains commas **must be in double quotes** (second row),
  otherwise the commas split it into separate columns.
- A single IP and a single MAC need no labels (third row): the MAC belongs to
  the primary IP. This is the original format and imports exactly as before.
- Labels are free text (`Management`, `iDRAC`, `vMotion`, `Backup`…) and are
  matched ignoring case. A MAC whose label matches no IP is kept on its own
  (an interface with no IP address); an IP may have no MAC.
- In the app, the asset form has one row per interface (IP, MAC, label), and
  the details panel lists each IP with its MAC.


## Saving and teamwork

- Edits stay in the page until you save (**Ctrl+S**; **Ctrl+Shift+S** adds a
  note). **Ctrl+Z / Ctrl+Shift+Z** undo and redo any change.
- The app only writes when the file on disk is the one it loaded. If a
  teammate saved in the meantime, their changes are merged with yours
  automatically; if you both changed the same field, you choose which value
  to keep.
- A teammate's save is picked up within seconds when you have no edits.
- If the change log file is damaged, the app never overwrites it and warns
  you instead.
- A data file with a bad entry still opens: entries that are not asset records
  are skipped, an asset with no hostname is named after its serial or IP (or `UNNAMED-1`…), and a repeated id gets a suffix. The load message
  lists every repair so nothing changes silently.
- A `backups/` folder keeps one snapshot per file per day (30 days). It is
  git-ignored.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application |
| `it-assets.json` | The inventory (`schemaVersion: 2`; version 1 files open unchanged) |
| `it-assets-log.json` | Change log, newest last, capped at 5,000 entries |
| `backups/` | Automatic daily snapshots, local only |

## Testing

Test suites and tooling (`tests/`, `package.json`) are kept on the developer's
machine and are git-ignored, so they are never committed or pushed. Where they
exist, `node tests/run.mjs` runs the core logic checks and the headless-browser
checks.

## Shortcuts

| Keys | Action |
|---|---|
| Ctrl/⌘ K | Search assets and commands |
| Ctrl/⌘ S / Shift S | Save / save with a note |
| Ctrl/⌘ Z, Ctrl/⌘ Shift Z | Undo, redo |
| N | Add asset |
| / | Search the inventory |
| G then D / I / M / P / R / N / L / U / A / S | Go to a view (on phones the last six are under **More**) |
| ↑ ↓, Enter, Space, E | Move, open, select, edit in the table |
| J / K | Next / previous asset in the details panel |
| F, +, − | Fit, zoom on the map |
| Esc | Close menu, dialog, panel or full-screen map |
| ? | All shortcuts |
