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
  value; the calculator button beside *Book value today* shows the formula, a
  worked example for any asset, and how the total adds up) and recent activity.
  Every number is clickable and opens the matching list.
- **Inventory** – fast table with search syntax (`status:offline`,
  `type:switch site:HQ`, `warranty:<30`, `audited:stale`, `has:serial`, `no:site`, `has:service`, `seen:stale`, `is:multihomed`, `down:SW-CORE-01` (what goes offline if it fails), `behind:SW-CORE-01`, `power:>300`, `is:outdated`, `is:changed`, `is:external`, `-retired`
  … press the ⓘ next to the search box), filters, sortable and configurable
  columns, density, multi-select with bulk edit / mark audited / export /
  delete, saved and suggested views (Views button), and a details panel with
  overview, connections and history tabs (a click outside it closes it;
  clicking another asset switches to that one).
- **Network map** – **rows by role inside every network, top to bottom:
  routers and firewalls, core (CN), core / distribution (CDN), distribution
  (DN), access (AN), physical devices, VMs**. A role declared in the Asset
  Type cell (`Switch [CN]`, see *Network roles*) wins; otherwise switches take their role from the hostname prefix (`CN-`,
  `CDN-`, `DN-`, `AN-` / `LCS-`), else a word in the name (CORE / SPINE,
  DIST / AGG / MDF, ACCESS / IDF / LEAF / TOR), else where they sit (a switch
  other switches uplink to is core, or distribution under another switch;
  one without is access). A device cabled to one of its own kind (a firewall
  in front of the router, daisy-chained access switches) takes the next row
  down, and one whose uplink is a lower-class device (a router behind an
  access switch) sits directly under that uplink, with what hangs off it
  below. Within the rows it is a tidy uplink tree (each device centred over what uplinks
  to it, square cables sharing one bus per switch like an org chart, busy
  switches' endpoints stacked on a spine, branches ordered so redundant
  uplinks stay short; every connection drawn, redundant uplinks on their
  own lanes; cables that only cross hop over each other and real branches get
  a junction dot; boxes as wide as their own labels; **networks from
  the *Network* field** (see below), each in its own titled frame; cables that are not
  a plain parent-to-child connection are routed through the gaps, never
  through a device; a device linked only by a backup uplink or a port link
  sits next to the device it links to; **planned for the screen it is shown
  on**: every network, tree and branch has a range of shapes (wide and low to
  narrow and tall) and the map takes the arrangement that makes the most names
  readable, counting most the devices others depend on; on big maps the
  infrastructure cards (and, less, hypervisors) are drawn larger so their names
  stay readable from far out, shrinking back as you zoom in, but never at the
  cost of names a smaller growth would show; full screen, a resized window or a
  turned phone re-plan it for the new shape; devices of one role that serve
  the same devices (a core pair, a spine pair) stand side by side over one
  shared bus; devices cabled in a ring or a chain sit in one row in cable order,
  the ring closed by one arch; an uplink is drawn thicker the more devices
  depend on it; **built for large fleets**: networks
  and separate trees are packed into rows shaped like the screen, a switch
  with hundreds of endpoints gets as many columns as it needs, very wide
  branches wrap into bands joined by a side lane, and maps of thousands of
  devices stay smooth: cables are routed once when the map settles, off-screen
  parts are skipped, and when zoomed far out devices are drawn as plain boxes
  with each network's name in a readable label) or a **by-site layout** (each
  site, from the *Site* field, in its own panel, laid out and cabled like the uplink tree: rows by role,
  VM groups, every cable inside the site drawn; the site is the only frame, so
  networks are not framed or tinted inside it. A cable to
  another site is named at both ends by a tag on the card and on the site's
  header (`↑ HQ`: its uplink is in HQ; `↓ ANNEX`: it feeds devices there) and is
  drawn when you click the device, or all of a site's when you click its name or
  tag, routed between the panels and highlighted; *Display* can draw them always),
  pan/zoom/pinch, drag to pin a device
  (pins are saved in the file; a card dropped on another slides to the
  nearest free place), click to trace upstream and downstream paths
  (they glow), click a wire to edit its ports, highlight search, PNG export
  and full screen. Each device is a card with its family colour along the
  edge, its status on the right, and tabs for its owner, its network role
  (CN, CDN, DN, AN) and its hidden links; a sectioned legend that folds away,
  a zoom readout (click for 100%) and an overview in the corner once you zoom
  in (click or drag it to move around). **Readable at every zoom:** close up a
  card shows everything; further out it shows only the name (and type when
  there is room) at a size you can read, cut in the middle when it must,
  keeping whole parts and the end that tells devices apart (`TEL-…-11`); far out devices are boxes
  and every site and network keeps a name chip. Port labels on cables appear
  only where they can be read and never cover a card, another label or a point
  where cables meet or cross. Several cables of one kind and type from one
  device into another network or site leave by one port and run as one trunk
  that branches near the devices. Where cables meet, the corner is square and
  carries a dot; dimmed cables are solid, so a shared trunk is no darker than
  its branches; dashed cables on one line keep their dashes in step; and no
  cable runs along a frame's edge or hides under a network bundle. Rows that wrap join their
  parent by a lane right under it. **Keyboard:** Tab to the map, then the arrow
  keys walk it like a tree (up to a device's uplink, down to what it feeds, left
  and right along its row), Home goes to the top, Enter opens the details, Esc
  clears, + − 0 zoom and fit; the view follows and a screen reader reads each
  device out. In the highlight box, Enter shows every match, then steps through
  them one by one (Shift+Enter goes back), with a count beside the box. A
  device's status is shown by shape as well as colour (online ●, warning ▲,
  maintenance ◆, offline ■).
- **Adding assets** – the *Add asset* form is made for adding many. *Add &
  next* (Ctrl/⌘ Shift Enter) adds the asset and keeps the form open with the
  same details: the hostname counts on (`WS-HQ-101` → `WS-HQ-102`), the IP
  addresses move to the next free ones and the rack unit to the next free U,
  while the serial, MACs, ports and notes empty, and the cursor waits in the
  serial field for the next scan. *How many* adds several at once: scan or
  paste one serial per line, see the names before adding, and they are added
  as one undo step. *Copy details from* (any hostname) or *Same as …* (the
  last one added) fills in everything but what belongs to one device. Empty
  fields fill themselves from what similar assets share: a known hostname
  series brings its type, place and model, a model its maker and specs, an
  uplink its location; nothing typed is ever replaced. Enter moves to the next
  field, so a barcode scanner can fill one and move on. *Duplicate* names the
  copy as the next in its series. *Undo last* in the form takes an add back
  and puts it in the form to fix.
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
- **Licences** – software licences and subscriptions: seats assigned to
  assets (over-assignment flagged), annual spend, renewal and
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
  with *mark audited* right there.
- **Labels** – print QR asset labels for any selection on a label printer
  (2 × 1 in) or Letter/A4 label sheets. The code holds the hostname (or a link
  that opens the asset), so any scanner and the Audit camera read it.
- **Outage impact** – pick devices (asset menu, *If this fails…* on the
  Connections tab, *If it fails…* on the map, or the palette) to see what
  goes down, what only loses its redundant uplink, and which VMs go
  with it; show it on the map or list it in the inventory. The *Single
  points of failure* report ranks every device by what its failure takes
  down.
- **Reports** – fixed asset register with depreciation on any date,
  expiring warranties / end of life / renewals, licence
  compliance, counts by site and type, spend by year and vendor, rack space and
  power, port capacity, firmware versions, and single
  points of failure; preview,
  print or CSV.
- **Calendar** – export warranty ends, end-of-life and replacement dates,
  and licence renewals as an .ics file with reminders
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
make, model, serial, OS, owner, vendor, cost, purchase date,
warranty end, end of life, last audited, network, site, notes and service history,
plus any custom fields your team defines (stored as `x_…` keys). Unknown fields in the
file are kept as they are. Licences are stored in the same file under
`licenses`.

## CSV import format

Download a ready-made template from **Settings → Data & files → CSV template**
(also in the Export menu and the command palette), or start from
[`templates/asset-import-template.csv`](templates/asset-import-template.csv).
One row per asset; only **Hostname** is required. The template's 13 example
rows (delete them before you fill it in) show every column in use: network
gear, a server and the VM it hosts, a Wi-Fi access point, laptops deployed
and in stock, a UPS, a branch printer out for repair, an OT controller, a
firewall still on order and a retired switch.

**The format is frozen for compatibility** (and so is the structure of the JSON data files). The original columns, from
*Hostname* to *Interfaces*, keep their order and meaning. A few changes
were made on request: in 2.34 *Tags* was replaced by *Network* in the same place
(a file that still has a *Tags* column imports with `net:NAME` as the network
and any other tags added to the notes), in 2.42 *Asset Tag* was removed, and in 2.43 *Assigned To*, *Due Back* and
the disposal columns (*Disposed On*, *Disposal Method*, *Data Wipe*,
*Disposal Reference*, *Disposal Proceeds*) were removed. A file that still
has any of these columns imports normally, and each value is kept in the
notes as `Header: value` (`Assigned To: J. Chen`); a JSON file with these
fields does the same when it is opened. The newer columns *Ports*,
*Power (W)* and *Site* (2.59) come after the original ones and are optional; leave them out
and nothing changes.

The columns below are exactly the ones the import understands and the
template carries, nothing more and nothing less, and the import screens
(*Columns recognised*, *Match the columns*, the preview) call them by these
names. Column names in your file are matched loosely (`IP`, `Serial`, `Make`
work too), and anything unrecognised can be matched by hand to one of these
columns, added to notes, or left out.

| Column | Examples | Notes |
| --- | --- | --- |
| Hostname | `SW-HQ-CORE-01`, `VM-APP-01`, `LT-HQ-101`, `PRN-AUS-01` | Required, unique |
| Serial Number | `JN1234567`, `C02XK1M3Q6L4`, `PF3ABCDE` | Empty for VMs and items not yet received |
| Asset Type | `Switch`, `Switch [CN]`, `Switch [AN]`, `Router [CN]`, `Server / Hypervisor`, `Virtual Server (VM)`, `Laptop`, `UPS / PDU`, `SW`, `VM` | Firewall, Router, Switch, Wireless AP, Server / Hypervisor, Storage / SAN / NAS, Virtual Server (VM), Virtual Desktop (VDI), Workstation, Laptop, Mobile Device, Printer / MFP, VoIP Phone, UPS / PDU, Other (short forms like `SW`, `VM` work). Optionally a **network role** in brackets at the end: `[RTR]`, `[CN]`, `[CDN]`, `[DN]` or `[AN]` (see *Network roles* below) |
| Status | `Online`, `Warning`, `Maintenance`, `Offline` | Online, Warning, Maintenance, Offline |
| Lifecycle | `Deployed`, `Planned`, `In stock`, `In repair`, `Retired` | Planned, In stock, Deployed, In repair, Retired, Disposed (empty = Deployed) |
| IP Address | `10.0.0.2/24`, `10.0.20.101, fd00:20::101`, `10.0.0.1 (LAN), 203.0.113.10 (WAN)`, `DHCP` | One address, or several in the same cell (see *Several IP and MAC addresses* below). IPv4 (optionally with a prefix, `10.0.0.2/24`), IPv6 or `DHCP`. A value that is not an address still imports, kept as written, with a warning |
| MAC Address | `00:1A:2B:3C:4D:02`, `00-1a-2b-3c-4d-50`, `001A.2B3C.4D60`, `00:1A:2B:3C:4D:01 (LAN), 00:1A:2B:3C:4D:09 (WAN)` | One MAC, or several in the same cell, each labelled like the IP it belongs to (see below). `00:1A:2B:3C:4D:02`, `00-1a-2b-3c-4d-02`, `001A.2B3C.4D02` and `001A2B3C4D02` are all accepted and stored as `00:1A:2B:3C:4D:02`. A value that is not a MAC still imports, kept as typed, and is flagged |
| VLAN / Subnet | `VLAN 1 / 10.0.0.0/24`, `VLAN 40 / 10.0.40.0/23`, `192.168.10.0/24` | The CIDR feeds the Subnets page |
| Primary Uplink | `FW-HQ-01`, `SW-HQ-CORE-01`, `SRV-HQ-01` (a VM's host) | Hostname of the device it connects to (in the file or the inventory) |
| Additional Uplinks | `SW-HQ-F1-01`, `SW-HQ-CORE-02, SW-HQ-F1-01` | Redundant links: hostnames separated by commas |
| Physical Rack | `HQ Server Room Rack A`, `HQ Floor 1 IDF`, `Austin Branch, Front Office`, `Hosted on SRV-HQ-01` | The location; for a VM, `Hosted on <host>` |
| Owner | `IT Department`, `Facilities`, `Finance Applications`, `Austin Office` | The team or department responsible |
| Manufacturer | `Juniper`, `Dell`, `Apple`, `Siemens` | |
| Model | `EX4100-48P`, `PowerEdge R660`, `MacBook Air 13 M3`, `Smart-UPS SRT 3000` | |
| OS / Firmware Version | `Junos 23.4R2`, `VMware ESXi 8.0 U2`, `Windows 11 Pro 23H2`, `Firmware V3.1` | Compared across same-model devices to spot firmware drift |
| Hardware / Virtual Resources Specs | `48x 1G PoE+, 4x 10G SFP+`, `2x Xeon Gold 6430 / 512 GB RAM`, `4 vCPU / 16 GB RAM / 120 GB disk` | Free text |
| Rack U | `40`, `20`, `1` | Lowest unit the device occupies (1 = bottom) |
| Rack Height | `1`, `2` | Height in units (empty = the usual height for the type, e.g. 2 for a server, otherwise 1) |
| Vendor | `CDW`, `SHI`, `Dell`, `Staples` | Who you bought it from |
| Purchase Date | `2025-01-15`, `2016-03-14` | YYYY-MM-DD |
| Purchase Cost | `6400`, `2150.50`, `549.99` | A number, no currency sign needed |
| Warranty Expires | `2030-01-15`, `2025-05-10` (already expired) | YYYY-MM-DD |
| End of Life | `2033-01-15`, `2022-10-31` (already past) | YYYY-MM-DD |
| Last Audited | `2026-11-03`, `2026-06-18` | YYYY-MM-DD; set for you when an audit finds the device |
| Last Seen | `2026-12-13`, `2026-11-28` | YYYY-MM-DD; set for you by network discovery |
| Network | `HQ`, `OT`, `Guest Wi-Fi`, `Austin Branch` | The network the device belongs to (one name). Empty: the network of the device it uplinks to. See *Networks* below |
| Notes | `PSU 2 fan alarm, ticket INC-4821`, `Out for fuser repair, RMA 55102` | Free text |
| Interfaces | `eth0>SW-HQ-F1-01:ge-0/0/12 [copper]`, `ge-0/0/1>FW-HQ-01:port2 [copper];xe-0/2/0>SW-HQ-F1-01:xe-0/1/0 [fiber]` | `port>peer-host:peer-port`, several separated by `;`; an optional connection type in brackets at the end (see below) |
| Ports | `52`, `28`, `4` | Number of ports on a switch, router, firewall or server |
| Power (W) | `740`, `21`, `2700` (a UPS's capacity) | Watts the device draws; on a UPS / PDU, the capacity it supplies |
| Site | `HQ`, `Austin`, `Plant 2` | The site the device is at, a short name or code (kept in capitals: `hq` and `HQ` are one site). Empty: the site of the device it uplinks to; with no Site anywhere up the chain, guessed as before (the code in a switch's hostname, `SW-HQ-CORE-01` → HQ, else the first word of the location). See *Sites* below |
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
| `fiber` | fibre, optical, sfp, smf, mmf, om4, os2 | soft orange |
| `dac` | twinax, direct attach, aoc | soft purple |
| `wireless` | wifi, wlan, radio, ptp, mesh | soft blue, dotted |
| `stack` | stacking, ha, cluster, mlag, vpc | soft amber, a little thicker |
| `vpn` | tunnel, ipsec, gre, wireguard, sd-wan | soft magenta, dash-dot |
| `wan` | isp, internet, mpls, circuit, lte, 5g | soft green |
| `serial` | console, rs232, usb | grey, dotted |

Anything else in brackets is left as part of the port name. On the map, click
any cable to set its ports and type (ports are optional: a cable with only a
type is recorded as `uplink` on the downstream device). The type is shown on
the cable, in the legend and on the details panel's Connections tab.
Typed cables are tints of the normal cable colour at about the same weight, so
they read as one set with the plain ones; a hovered cable and the selected
device's path are drawn in the full accent colour.

### Network roles

The map puts every network in rows by role: routers and firewalls, core (CN),
core / distribution (CDN), distribution (DN), access (AN), physical devices,
VMs. To say outright which role a device has, put it in brackets at the end of
its **Asset Type** cell. No new column is needed, and files without roles read
exactly as before:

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
| `RTR` | router, edge | routers and firewalls (top) |
| `CN` | core | core |
| `CDN` | | core / distribution |
| `DN` | dist, distribution | distribution |
| `AN` | access, lcs | access |

A declared role wins over the hostname (`CN-`, `CDN-`, `DN-`, `AN-` prefixes)
and over where the device is cabled. Without one, the role comes from the
hostname, then from a word in it (CORE, SPINE, DIST, MDF, ACCESS, IDF, LEAF,
TOR), then from its position. Any type can carry a role (`Router [CN]` for a
router acting as the core). An unknown code (`Switch [XX]`) imports the type
and is listed in the import summary. In the app the role is the *Network role*
choice under the asset type; search with `role:cn` or `role:none`.

The core layers (CN, CDN, DN) are meant to be meshed, so their rows hold
whatever their cabling says: a CN, CDN or DN is never pulled below its row by
its *Primary Uplink*. It hangs under its primary uplink when that is a higher
layer; otherwise under a higher device in its *Additional Uplinks*; otherwise
beside a peer of its own layer; otherwise on its own on its row. Its primary
cable is still drawn, crossing other cables if it must. Routers, firewalls and
access switches follow their cabling: one whose primary uplink is a lower-class
device is drawn directly under that uplink.

Two sides of a network that share no primary uplink (each under its own core
switch, tied together only by *Additional Uplinks* or port links) are drawn
**side by side** on the same rows, however wide that makes the map, and the
links tying them together are always drawn. Core and core / distribution
branches under one device stay on their row too when they are cabled to each
other, or when there are no more than four of them.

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
- The map draws **only primary uplinks**, plus the most important link tying
  two separate trees, links between neighbours on a row, ring links and the
  shared bus of a pair (they add next to no lines). A device's other additional uplinks and
  port links appear when you click it (a *+N* badge shows how many it has) and
  go away when you click elsewhere; hovering shows nothing new. *Display* can
  draw them always instead (untick *Only when a device is clicked*).
- With no networks set the map looks as it always has. The by-site layout
  does not frame networks: there the site is the only frame.
- The inventory has a *Network* column and filter, bulk edit can set it, and
  search takes `network:OT`.

### Sites

Give a device a **Site** (a short name or code: `HQ`, `Austin`, `Plant 2`) in
the asset form, by bulk edit, or in the CSV's *Site* column. Sites are kept in
capitals, so `hq` and `HQ` are one site. The by-site map, the inventory's Site
column and filter, `site:HQ` in search, audits by site and the reports' site
option all go by it.

- A device with no Site takes the Site of the nearest device up its uplinks,
  so setting it on a site's firewall or core switch is often enough.
- With no Site anywhere up the chain, the site is guessed as before: the code
  in a switch's hostname (`SW-HQ-CORE-01` → HQ), else the first word of the
  location. The form, the details panel and the inventory show such a site
  faintly, with where it comes from.
- **Sites…** (command palette, or *Display → Name the sites…* on the by-site
  map) lists every site as it is worked out now, with its assets and how many
  are guessed. Saving writes the names into the Site field of every asset
  listed, in one undo step: rename a wrong guess (`ACC` → `MAIN`), give two
  the same name to merge them, or empty one to go back to guessing.
- `has:site` and `no:site` find the assets with and without a Site of their own.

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
exist, `node tests/run.mjs` runs the core logic checks (the map engine among
them, on random networks) and the headless-browser checks, and `node tests/e2e/readability.mjs` scores the map on a dozen network
shapes, in both layouts and both themes, at fit and zoomed on a clicked device:
overlapping cards, cables through cards or labels, colliding labels and tabs,
crossings, corners and detours, upward flow, the smallest text drawn on screen,
frames without a readable name, cards under the legend or buttons, how much of
the screen the map uses, and text contrast (metrics after Dunne & Shneiderman
and Purchase). It fails on any finding. `node tests/e2e/maptypes.mjs` checks the
map's structure for ten mixes of asset types (every type at once, Wi-Fi clients,
PCs behind desk phones, a VDI farm, cloud VMs with no host, a UPS/PDU chain, a
router WAN, HA pairs, roles set by hand, a 180-device switch),
`node tests/e2e/cables.mjs` checks what the map actually strokes where cables
meet (lines on one path in different styles, dashes out of step, lines a hair
apart or under a bundle, hops drawn at joins, rounded shared corners, stray
junction dots, cable ends off their cards, cables along frame edges, labels on
junctions) at rest, with a device clicked and zoomed in, and
`node tests/e2e/ux.mjs` audits every page for text cut short without a tooltip,
controls hidden under others, targets under 24px, dialogs that leak focus or do
not give it back, 320px reflow, reduced motion, empty and stress data
(80-character names, Chinese, Arabic, emoji, huge costs) and keyboard-only use.

## Shortcuts

| Keys | Action |
|---|---|
| Ctrl/⌘ K | Search assets and commands |
| Ctrl/⌘ S / Shift S | Save / save with a note |
| Ctrl/⌘ Z, Ctrl/⌘ Shift Z | Undo, redo |
| N | Add asset |
| Ctrl/⌘ Enter, Ctrl/⌘ Shift Enter | In the asset form: add (or save), add and start the next |
| / | Search the inventory |
| G then D / I / M / P / R / N / L / U / A / S | Go to a view (on phones the last six are under **More**) |
| ↑ ↓, Enter, Space, E | Move, open, select, edit in the table |
| J / K | Next / previous asset in the details panel |
| F, +, − | Fit, zoom on the map |
| Esc | Close menu, dialog, panel or full-screen map |
| ? | All shortcuts |
