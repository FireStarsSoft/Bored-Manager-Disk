# Changelog

All notable changes to the Disk & storage module. Versions are independent of the app's.

## 2.1.2

- **Declares the storage it uses.** Bored Manager 0.5.0 lets a module say in its
  manifest what it needs kept for it, and grants that rather than applying one
  fixed cap to everything. This module asks for what it already used: the same
  512 KB for its settings and for what it remembers per machine.
  It writes one history stream of its own (`disk`) and is granted 32 MB of the
  metrics store for it.
- **Nothing else changed**, and nothing about it needs a newer app. `minAppVersion`
  is untouched: an app that has never heard of a `storage` block ignores it, so
  this release installs on 0.4.3 exactly as the previous one did. On 0.5.0 and
  later it also shows up in Settings → Data & storage with its own figures.

## 2.1.1

- **The module now lives in its own repository** and is installed rather than
  shipped: [FireStarsSoft/Bored-Manager-Disk](https://github.com/FireStarsSoft/Bored-Manager-Disk).
  Bored Manager 0.4.3 is the first release that does not bundle it - get it
  from Settings → Modules (the official list, `FireStarsSoft/Bored-Manager-Disk`, or the
  release zip). An install that already has the bundled version keeps working
  untouched across the app update, and updating to 2.1.1 keeps its history
  and its File systems widget setting: nothing about the module's behaviour,
  manifest ids or stored shapes changed here.
- README: an Installing section, since the module is no longer in the app
  download, and a link back to the repository.
- `minAppVersion` corrected to **0.4.0**. The manifest said `0.0.1`, but 2.1.0
  gates the per-process I/O sweep on `ctx.streamActive`, which the app only
  provides from 0.4.0. On anything older the install passed the version gate
  and then threw during activation.

## 2.1.0

- The per-process I/O sweep no longer runs for a surface that does not show it.
  The fast poller reads /proc/<pid>/io for every readable process on the target
  every one to five seconds, and it was started whenever any surface of this
  module was open - including the File systems page and the Overview card,
  which read only the slow storage stream and never show a process at all. It
  now follows the streams the open surface actually reads (ctx.streamActive),
  so the Devices page pays for it and nothing else does. "Always" detail
  polling is unchanged.

## 2.0.4

- README brought level with the v2 pages: the sidebar rows describe the actual
  Devices and File systems pages (no "busiest device"/"total capacity" stats,
  no IOPS chart - the IOPS reading is a stat with a sparkline), and the Files
  list names the ui/ specs instead of renderer/ files that no longer exist.

## 2.0.3

- **Fixed: the File systems section's refresh button always showed "never"
  for its age**, even right after a df/lsblk refresh had just completed - the
  section had a refresh control but nothing feeding it a timestamp. It now
  resolves the age from the storage stream's own `t`.

## 2.0.2

- **Fixed: the Throughput chart always showed the last five minutes, ignoring
  the page's chart window, and could never show more even with metrics
  history enabled.** It now honours the window like every other chart, and
  can go back as far as history is kept.
- **Fixed: the on-disk history recorded IOPS under `riops`/`wiops` while the
  live chart used `readIops`/`writeIops`.** A chart spanning the archive/live
  seam would show one and then the other for the same field; both now agree.

## 2.0.1

- **Fixed: the "Manual only" storage reading could take the server down.** With
  the storage interval set to manual, the module takes one `df`/`lsblk`
  reading on activation so the tables are not empty. Those get up to twenty
  seconds; disabling or reloading the module in that window left the reading
  to emit against a revoked context, from a promise nobody was holding.

## 2.0.0

- Moved to API v2: the UI is declared in `ui/pages/*.json` (Devices + File systems) and `ui/widgets/filesystems.json`. The app renders the pages; this module no longer ships React. Install, update and reload no longer rebuild or restart the app.

## 1.0.0

- First version as a Bored Manager module. The probes, the tables and the two-speed polling are unchanged.
- The storage reading (df, inodes, lsblk) no longer has a separate "File systems" collector switch: it runs whenever this module is enabled, and the module itself is the switch.
- The File systems Overview widget is enabled through Settings → Overview, and the whole module can be disabled or uninstalled in Settings → Modules. The Overview's Disk I/O card is unaffected - it belongs to the app.
