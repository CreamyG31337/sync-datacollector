# Sync DataCollector

A lightweight Windows GUI for **one-way file sync between a PC and survey data collectors**,
in **both directions**:

- **Push** design files (`.csv`, `.dxf`, LandXML `.xml`, Trimble `.ttm` surfaces, `.rxl`
  alignments, …) onto a collector before you head out.
- **Pull** field-collected data (jobs, scans, exports) *off* a collector onto a USB stick or
  a cloud-synced folder — keeping each collector's work separate so nothing collides.

It handles the two ways collectors actually connect:

- **MTP over USB** — collectors that mount as a "portable device" (no drive letter),
  which normal tools like `robocopy` / `Copy-Item` **cannot** reach.
- **Plain folder** — a USB stick, a network share, or the collector's own internal
  disk (useful when IT policy blocks the collector from connecting to the PC directly,
  so you stage to a USB stick and pull from it on the collector).

No install, no build step, **no third-party libraries**: a single PowerShell script +
WinForms GUI that runs on stock Windows (PowerShell 5.1 + .NET Framework 4.x).

> Not affiliated with, or endorsed by, any hardware manufacturer. "MTP" is a generic
> protocol; this tool works with any MTP-class device.

## Main screen

![Sync DataCollector main screen](docs/images/main%20screen.png)

---

## Features

- **Push and pull share one engine** — the same comparison, retry and verification logic drives
  both legs; only the direction and the safety rules differ.
- **A collector is the unit of configuration** — plug one in, and the app identifies it by
  **hardware serial** and locks to that collector's setup. Nothing to pick from a dropdown,
  and an unrecognised controller is never given another one's settings.
- **See what will happen before it happens** — **Check** fills a side-by-side compare grid:
  this PC on the left, the collector on the right, an arrow per file showing which way it
  moves and why. Both legs share the grid, so one glance covers the whole run. Preview and
  run are built from the same comparison pass, so they cannot disagree. **Sync is greyed out
  until you have checked** (Advanced lifts that), because a mirrored design leg deletes.
- **One button, two one-way legs** — *design* mirrors the project's drawings onto the
  collector; *export* pulls its field data into OneDrive. Not a two-way merge.
- **Everyday mode by default** — the window shows the project, which collector is plugged in,
  and **Sync**. Setup (paths, file types, naming, renaming things) sits behind an **Advanced**
  tick-box that starts off and is remembered per machine.
- **One baseline every collector shares, and nothing in the GUI can rewrite it** — the settings
  a collector uses live once under `defaults`. A newly detected collector is seeded from them,
  **Reset to defaults** puts one back on them, and the panel says whether you are looking at the
  baseline or a one-off tweak. Editing a collector changes that collector only; the baseline is
  changed by editing `config.json`, so no amount of clicking turns one person's experiment into
  everyone's default.
- **Projects are separate from collectors** — one active project supplies the design source,
  the export root and the on-device folder; every collector follows it.
- **`S:` maps itself** — the design tree lives in OneDrive, but every path calls it `S:`, which
  is a `subst` that dies with the logon session. The app re-creates it from `driveMap` at
  startup and before any leg that needs it, resolving `%OneDriveCommercial%` and friends so one
  shared `config.json` fits every crew member's profile. A letter that already works is never
  touched, and a letter held by a real disk is never taken over.
- **Mirrors your folder tree** under the destination (subfolders preserved).
- **Total-station scans stay whole** — when a `.jxl` is synced, its companion `<name> Files`
  folder (point cloud, photos, database — any file type, incl. empty subfolders) travels with it,
  even when Trimble Access left that folder beside the job in the project folder instead of
  exporting it.
- **Per-collector separation on pull** — exported files are prefixed with the collector that
  produced them (`TSC5-01_2100-25-346.csv`), so two crews exporting the same filename into one
  shared folder never collide. A per-collector subfolder is available instead.
- **Exports are never destroyed** — a pull never overwrites: a clashing name lands beside the
  original as `name (2).ext`, and prune is refused outright on a pull.
- **Knows one collector from another** — units are identified by **hardware serial** read from
  the USB descriptor, not by the model name they all share, and you can give each a friendly
  name. Two identical models connected at once makes it ask, never guess.
- **Dated path tokens** — `{year}` (`2026`), `{month}` (`08-AUG`), `{julian}` (`26-236`) and
  `{date}` (`2026-08-24`) expand in any path, so `…\BACKUP\{year}\{month}` files each pull into
  the right dated folder on its own. Today's values are shown in the app.
- **Different file types can be filed in different places** — one pull leg per **export
  route**, each with its own file types, destination and naming. Raw `.job` files go to the
  datalogger backup; the `.csv` and scans a surveyor exported go to the QC folder.
- **Superseded designs stay off the collector** — folder names listed in `excludeFolders`
  (default `SUPERSEDED`) are skipped at any depth, so obsolete drawings never reach the field.
- **Copies only new or changed files** — compares size and modified-time; re-syncs are fast.
- **Live check every run** — it re-reads what's actually on the target each time; it never
  trusts a cached list/manifest.
- **"Out of date" awareness** — a **Check** button says what needs syncing *without copying
  anything*. With the collector connected the answer is exact; with it unplugged the app
  falls back to what the last sync recorded and still tells you whether the design folder
  has moved on since. See below.
- **Additive by default; mirroring on request** — nothing is deleted unless a collector opts
  into **prune** on its design leg, which makes the tool *own* that folder. Never on exports.
- **Never forced to delete a good file** — when prune flags something on the collector that
  the design folder doesn't have, click the `X` and it becomes a `←`: the sync copies that
  file *into* the design folder instead of deleting it. Which also settles it for good, since
  from then on the source accounts for it.
- **Per-machine preferences in the registry** — the app folder (and its shared `config.json`)
  can live on OneDrive and run from several PCs/collectors; each machine remembers its own
  last project, and which collector it last chose, in `HKCU\Software\SyncDataCollector`
  instead of churning the shared file.
- **Keeps itself up to date** — a copy running from a git clone checks GitHub at startup and,
  if `main` has moved on, fast-forwards and restarts on the new version. The stick picks the
  new version up on its next sync from the office, and the tablet runs from the stick, so no
  other machine needs git. See *Updates* below.
- **One copy at a time** — starting the app while it is already open, from any folder, brings
  up the open window instead and says where that copy is running from. Two windows would be two
  engines working the same folders, and a stray copy is easy to come by on a stick.
- **The title bar says which copy this is** — e.g. `Sync Data Collector  -  D:\  (USB stick)`
  or `…  -  C:\Tools\SyncDataCollector`. The stick, the office and a tablet can each run their
  own copy with its own `config.json`, so where it runs from is worth seeing at a glance.
- **Old work clears itself, but only once it is in OneDrive** — after every Sync, Tidy offers
  to remove jobs and exports dated (in their name) more than a week ago that are proven to be
  in OneDrive. A tablet, which cannot see OneDrive, trusts a receipt the office writes onto the
  stick. See [Tidying old work](#tidying-old-work-off-the-collector).
- **Reliable MTP** — see below.

---

## How MTP works here (and why it's reliable)

Most MTP/WPD automation libraries open the device with `IPortableDevice`, which on some
real collectors (e.g. the Trimble TSC5) **hangs indefinitely** — freezing both the app and
File Explorer. This tool avoids that entirely: it drives MTP through the **Windows Shell
namespace** — the exact mechanism File Explorer uses — plus **`IFileOperation`** for the
actual transfers. Concretely:

- **Navigate / list / create folders / read size+date** via `Shell.Application`.
- **Copy / overwrite / delete** via `IFileOperation` — silent, synchronous (no progress
  dialogs, no "replace?" or "delete?" prompts), and it **coexists with an open Explorer
  window** on the device.
- **Size verification** after each upload; **retries** on transient failures.
- MTP devices report modified-times in **UTC**; the tool accounts for that so unchanged
  files are correctly skipped on re-sync.

All of this uses only built-in Windows components — nothing to download or install.

---

## Requirements

- Windows 10/11 (or a Windows data collector) with **PowerShell 5.1** and
  **.NET Framework 4.x** — both present on a default modern Windows.
- For **MTP** targets: the collector connected over USB, unlocked, and set to
  **File transfer (MTP)** mode. Nothing else to install.

---

## Quick start

1. **Get a config.** Copy `config.example.json` to `config.json`:
   ```powershell
   Copy-Item config.example.json config.json
   ```
   (`config.json` is git-ignored so your real network paths and project names never
   get committed.)
   Then point `driveMap` at your team folder so the app can create `S:` itself, rather than
   everyone keeping a personal "map S drive" `.bat` — see
   [The `S:` drive maps itself](#the-s-drive-maps-itself).
2. **Run it.** Double-click **`SyncDataCollector.cmd`**.
3. **Tick "Advanced"** — steps 4 and 5 are one-time setup, and the panels they describe are
   hidden until you do. Untick it afterwards; day to day nobody needs them.
4. **Set up the project** (once) — the paths every collector shares:
   - **Design source** — where the drawings live, e.g. `S:\Design`.
   - **Export root** — where pulled field data is filed. Supports `{year}` `{month}`
     `{julian}` `{date}`, so `…\Backup\{year}\{month}` files into
     `2026\8-AUG` on its own.
   - **Project on device** — the project folder on the collector, e.g.
     `Internal shared storage\Trimble Data\Projects\2100 - EXAMPLE SITE`.
5. **Plug in a collector.** It is detected by serial within a few seconds. The first time a
   controller is seen, press **Detect** and give it a short name — this becomes the export
   filename prefix, so pick it before the first export (already-exported files keep the old
   prefix). Its settings are copied from the defaults, so usually there is nothing more to do.
   What they mean:
   - **Design folder** / **Export folder** — subfolders under the project folder on the device.
   - **Design types** — defaults `.csv, .dxf, .xml, .ttm, .rxl`. `.xml` is only synced when it is
     really **LandXML** (root `<LandXML>`), so unrelated project XML is skipped.
   - **Export types** — defaults `.job, .jxl, .csv, .dxf, .rxl, .xml, .ttm`. Include `.jxl` to pull
     scans with their `<name> Files` folder. A `.ttm` the surveyor builds on the device is saved
     in the project folder, not `Exports` — give it a `root` route (see
     [Export routes](#export-routes-filing-different-file-types-in-different-places)).
   - **Skip folders** — folder names ignored at any depth, defaults `SUPERSEDED`.
   - **Export naming** — how files from different collectors are kept apart. See below.
   - **Mirror** — whether the design folder is owned by the tool. See below.
6. If you changed anything, press **Save settings** — nothing is written to `config.json` until
   you do. (To change what *every* collector starts from, edit the `defaults` block in
   `config.json`; see below.)
7. Press **Sync this collector**. Both legs run: design down, then exports up.

Press **Check** any time for what both legs *would* do — it writes nothing and deletes nothing.

A rolling `sync-log.txt` is written next to the app for later troubleshooting.

---

## The stick round trip (devices that can't do MTP)

Some devices can't be MTP collectors at all. A Windows tablet is the usual case: MTP is a
*peripheral-side* protocol, and Windows only ships the host half — there is no responder to
turn on, and adding one would mean a USB gadget-mode driver. The answer is not to fight that,
but to let a **USB stick carry everything**, in a four-leg round trip:

| | Runs on | Source → Destination |
|---|---|---|
| 1. design out | office PC | `S:\Design` → stick |
| 2. design in | tablet | stick → `C:\ProgramData\Trimble\Trimble Data\…` |
| 3. exports out | tablet | `C:\ProgramData\Trimble\Trimble Data\…\Exports` → stick |
| 4. exports in | office PC | stick → `S:\Backup\{year}\{month}` |

Legs 1 and 4 are one press of **Sync** against the stick's collector entry on the office PC.
Legs 2 and 3 are one press on the tablet. **On the tablet the stick simply plays the part `S:`
plays in the office** — linework comes off it, field data goes back onto it — and the tablet's
own disk is the collector.

### The stick is a self-contained kit

Nobody sets the tablet up by hand. Every sync to a USB target also writes, to the volume root:

- **the app itself** (`SyncDataCollector.ps1`, `SyncDataCollector.cmd`), so the tablet always
  runs the current version rather than whatever shipped months ago;
- **a generated `config.json`** for the tablet, derived from this PC's project and the stick's
  own settings.

It also creates the project's `Exports` folder on the stick if it is missing — the folder the
tablet config sends exports to. Until a tablet has exported anything, this PC's export legs then
find nothing to pull instead of failing with "Source folder not found" on every sync.

The surveyor plugs the stick in, double-clicks `SyncDataCollector.cmd` **at the stick's root**,
and presses **Sync**. It has to be that copy: the app reads the `config.json` next to itself, so
a copy of the office's app folder that happens to be on the stick runs with the *office* config
on the tablet — it looks for `S:`, finds nothing, and reports everything up to date. Keep the
stick to the one copy at its root.

That generated config is **derived, never a copy of ours**. Its stick-side paths use
`{apphome}`, so the tablet can mount the stick as any drive letter; its collector is the
tablet's local `C:\ProgramData\Trimble\Trimble Data\…`, which is where Trimble Access for
Windows keeps its projects; and it carries no network paths, no OneDrive, and no hardware
serials. This matters when the surveyor is a third party: nothing about the company's
storage layout travels, and the tablet never signs in to anything. Editing it on the tablet is
pointless — the next sync from the office overwrites it — but the collector's generated id is
preserved across regenerations, so sync-state and the device marker keep matching.

A tablet that keeps its data elsewhere can be pointed there with a top-level `"tabletDataRoot"`
in the office PC's `config.json` (the folder that *contains* `Trimble Data`). If the project
folder on the tablet is named differently from the controllers' — and renaming it is not safe,
since jobs reference their files by path — set the project's `"tabletProjectPath"` to its full
path on the tablet. Only the tablet end changes; the stick keeps the controllers' layout.

### Field data on the tablet

The tablet sends two things back, laid out the way the office's export routes read the stick:

- **`.job` files** from the project folder itself → the stick's project folder. A job changes
  every time it is opened, so a newer copy replaces the tablet's earlier one on the stick rather
  than piling up beside it.
- **`.ttm` surfaces** the surveyor built, also from the project folder itself → the stick's
  project folder, prefixed with the tablet's name. Only the project folder's own files are
  read, not its subfolders, so the surfaces the office sent never come back.
- **Everything else** (`.csv`, `.jxl` with its scan folder, `.dxf`, …) from the project's
  **`Exports`** folder → a folder named after the tablet in the stick's `Exports`
  (`Exports\T110-A\26-245-SCAN.jxl`). Not a filename prefix: a `.jxl` records its
  `<name> Files` folder's name inside itself, so renaming that folder would cut the job off
  from its point cloud and photos.

**Procedure: export into `Exports`.** Exports saved anywhere else in the project are not
collected — reading the whole project would also carry the design files in `Design` back to
the office as if they were field data. The app creates `Exports` on the tablet on its first sync
(only inside a project folder that already exists), so it is there to pick in Trimble Access.

### Telling tablets apart

One stick can serve several tablets, so the thing that has to be identifiable in an export
filename is the **tablet**, not the stick — the stick is the same for everyone. The generated
config therefore names the collector `%COMPUTERNAME%`, which each tablet resolves to itself:
one config file, a distinct label per machine, and nothing to type on a device with no real
keyboard. Jobs reach the stick prefixed (`T110-A_26-245.job`); exports arrive in a per-tablet
folder (`Exports\T110-A\…`), which keeps scan folders intact.

The office PC consequently does **not** label again on leg 4 — the stick's collector is set to
`exportCollision: "overwrite"`, and for a stick that setting wins over each export route's own
naming — or every job would read `USB-01_T110-A_26-245.job`. Despite
the name, `overwrite` only means "do not disambiguate by device"; a pull still never destroys
field data, landing a genuine clash as `name (2).ext`.

Two limits worth knowing. The label is whatever Windows calls the tablet, so a machine named
`DESKTOP-A1B2C3` produces exactly that in your export folder — rename the tablet if the name
should mean something. And because the generated config carries one collector id, tablets
sharing a stick share that id: each tablet keeps its own local marker, but the `sync-state.json`
on the stick records only the most recent tablet, so "last synced" is per-stick, not per-tablet.

---

## Pulling field data off collectors (reverse sync)

Set a profile's **Direction** to `pull`. Now the **collector is the source** and a **USB stick
or cloud-synced folder is the destination** (there's no NAS needed — any filesystem path works,
including a OneDrive/Drive/SharePoint local folder the cloud client syncs up). Two ways to run it:

- **On a PC with the collector on USB** → `Collector type = mtp`; pull straight off the device.
- **On the Windows collector itself** (e.g. a T110) → `Collector type = folder`; pull its local
  export folder to the USB stick. (TBC only exports into a *folder*, not the drive root — point
  the source at that export folder.)

Key pull behaviors:

- **Per-device subfolders** (`collisionMode: deviceSubfolder`, the default) — files land under
  `…\<destination>\<deviceName>\…`. The **Device name** doubles as the folder label, so two
  collectors that both exported `26-203….jxl` stay separate and nothing is lost.
- **`{julian}` in the destination** — e.g. `E:\FieldData\{julian}` files today's pull into
  `E:\FieldData\26-204\<device>\…`, so a whole day's work lands in one dated place.
- **Scans travel whole** — a total-station scan is a `.jxl` **plus** a `<name> Files` folder
  holding the point cloud / photos / scan database. Include `.jxl` in the file types and the
  companion folder is pulled in full (every file, any extension, including nested and empty
  subfolders) automatically.

Example pull profile:
```
Direction:      pull
Collector type: mtp            (or "folder" when running on the collector)
Device name:    TSC5           (also the per-device subfolder label)
Source:         Internal shared storage\Trimble Data\Projects\MyJob\Export
Destination:    E:\FieldData\{julian}
File types:     .job, .jxl, .csv, .dxf, .rxl, .xml
```

---

## Projects and collectors

The unit of configuration is a **collector**, keyed by its hardware serial — or, for a USB
stick, its volume serial. Plug one in and the app locks to that collector's setup — there is no
profile to remember to select, and an unrecognised serial is **refused rather than matched to
something else**, which is what makes adding a fourth controller safe.

Orthogonal to that is the **project**: the design source, the export root, and where the
project lives on the device. One project is active at a time and every collector follows it.
A site may keep the same project for years, but the two axes are genuinely independent, so
they are modelled separately.

A run is **two one-way legs, never a merge**:

| Leg | Direction | Behaviour |
|---|---|---|
| **design** | project design folder → collector | Mirrored: exclusions apply, and prune deletes anything the source does not have. |
| **export** | collector export folder → OneDrive | Additive: never prunes, and **never overwrites**. |

A failing leg does not stop the other — getting field data off a device matters more than
either leg on its own, so the export still runs if the design push fails.

### More than one folder going out: survey control

Not everything the crews need lives in the design folder. Survey control is kept in
`S:\Control`, and the design leg never touches it. A project can list
**extra design sources**, and each one gets its own mirrored leg into **its own folder** on the
device:

```json
"extraDesign": [
  { "name": "Survey control", "source": "S:\\Control",
    "subPath": "Control", "extensions": [".csv", ".jxl"] }
]
```

This puts the control `.csv` and `.jxl` files in `…\Projects\<job>\Control` on
every controller, stick and tablet. The leg runs right after the design leg, and Check shows it
as its own group.

**Why its own folder:** it cannot go inside `Design` on the device. That folder is a mirror
of `S:\Design`, so the next design sync would delete anything `S:\Design` does not have.
For the same reason the app refuses (and logs why) an extra source whose `subPath` is empty,
overlaps the design or export folder, or overlaps another extra source. Two mirrors writing to
one folder would delete each other's files on every sync.

Each extra leg follows the collector's `prune` and `excludeFolders`, like the design leg. One
difference: its deletions cannot be switched to **keep**. Keeping a file copies it back into
the source, which is not wanted for a control folder, so remove a file from the source if it
should go.

### USB sticks as collectors

A USB stick can be a collector in its own right (`type: "folder"`). Both legs work exactly as
they do for a controller — design pushed onto it, exports pulled off it, same file types, same
skip folders, same export naming — but over plain filesystem copies rather than MTP, which is
considerably faster.

Insert the stick and press **Detect**; it is offered alongside any connected controllers as
`<volume label> [USB D:]`. Name it as you would a controller, since that name still becomes the
export filename prefix.

Having a controller and the stick plugged in at once is normal rather than a problem, but the
tool will not guess between them: it says **"2 collectors connected — press Detect to choose"**
and leaves Check and Sync greyed out until you pick one. That choice is then **remembered**,
including across restarts, so a desk with both permanently connected does not need a Detect
click every launch. The status line names the one in use and says how many are connected:

```
TSC5-01 (JAJ000000001)  -  last synced 09-03 08:14   (2 connected - Detect to switch)
```

Press **Detect** again at any time to switch to the other. Unplugging the pinned device falls
back to whatever is left.

The stick is keyed on its **volume serial, not its drive letter**. Windows hands removable
media whatever letter happens to be free, so today's `D:` really can be tomorrow's `E:` — and a
mirrored design push aimed at "whatever is on `D:`" is exactly the accident worth engineering
out. Each sync locates the volume by serial and uses wherever it is mounted right now; if that
volume is not present the run is refused outright rather than falling back to a letter. A
**Check** still works with the stick unplugged, answering from the last sync recorded on this
PC, which is the point of that fallback.

Two consequences worth knowing: re-formatting a stick changes its volume serial, so it has to
be added again; and a stick with no volume serial at all is not offered, because there would be
nothing stable to lock onto.

#### The app rides along

Every sync to a USB target also copies **the app itself** to the volume root —
`SyncDataCollector.ps1` and `SyncDataCollector.cmd`, and only when they differ from what is
already there. The stick is how the tool reaches a tablet in the first place, so a stick
carrying current designs alongside a months-old app is a trap: whoever runs it in the field
gets whatever version travelled with it.

The root is the right place for them because `SyncDataCollector.cmd` resolves its own folder
with `%~dp0`, and the app reads `config.json` and writes its log next to itself. So the stick
ends up self-contained: app at the root, data under `Trimble Data\`, double-click and go.

This PC's `config.json` is **deliberately not copied**. It holds this site's network paths and
collector serials, and a tablet needs its own anyway — its design source is the stick, not `S:`.
Copying ours would both hand out the site layout and point the tablet at drives it cannot reach.
A tablet config is generated in its place (see *The stick is a self-contained kit* above).

This applies to USB targets only. MTP controllers do not run this app, so nothing is copied to
them. A **Check** reports what would be updated without writing, and a stick that is full or
write-protected logs a warning rather than failing the run — design files matter more.

### Trimble Connect as a collector (cloud)

> **Tested against a live project (2026-11-26)** in a scratch folder: silent session renewal,
> folder paging, re-upload creating a new version (not a duplicate), same-size edits being
> picked up, and prune removing only design-type files. As with any new collector, read the
> **Check** before the first **Sync** — it lists every file it would delete.

A Trimble Connect project can be a collector too (`type: "connect"`), so designs reach crews
who pick them up from the cloud instead of a cable. It shows up as `<name> [Cloud]` with a
blue **Cloud** badge beside **Detect** (and a blue banner), and is always available — there is
nothing to plug in. **Plugged-in collectors always take priority over Connect by default:**
as soon as a controller or USB stick is connected, the app locks onto it automatically rather
than staying on Connect. Use **Detect** whenever you want to switch to Connect while a physical
collector is plugged in. Uploads go straight to Connect's storage (files up to 5 GB), with the
same size check after upload as the other targets.

**Sign-in.** The first sync opens a browser for a normal Trimble ID sign-in (OAuth 2.0 with
PKCE — no client secret is stored anywhere). The session is kept **encrypted for the current
Windows user** (DPAPI) in `%LOCALAPPDATA%\SyncDataCollector\`, never in `config.json`, and is
renewed silently after that. If it can't be renewed, the next sync asks you to sign in again;
a run with nobody at the screen stops with "sign-in needed" rather than waiting on a browser.

**Setting it up.** Detect cannot find a cloud project, so a Connect collector is the one entry
written by hand in `config.json` (see the example in `config.example.json`):

1. Register an application in the Trimble Developer Console with redirect URI
   `http://localhost:8765/callback` (or your `redirectPort`), and note its **client ID**.
2. Find the Connect **project ID** and the ID of the **folder** the tool should write under
   (`rootFolderId`); `designSubPath` and any extra design folders are created beneath it.
3. Pick a `serial` that is unique among your collectors (e.g. `TC-<project>`); it is how this
   PC remembers when the project was last synced.

Set `pushOnly: true` when Connect should only *receive* designs. Without it the export legs
also run, pulling field files from the project's export folder back to the office.

**What prune may delete on Connect.** A Connect project is shared: people put scans and survey
jobs there that may exist nowhere else. So on a Connect target the design mirror deletes only
files of the **design types** (`designExtensions`) that the office source no longer has, and it
**never deletes a folder** — a Connect folder delete takes everything inside it. Anything else
the source cannot account for is left in place and logged. Tidy does not run on Connect targets.

### Everyday mode, and the Advanced tick-box

Almost every run is the same three facts: which project, which collector is plugged in, and
*go*. That is all the window shows by default — nobody renaming a device or retyping a network
path is doing the normal thing, and settings that are visible are settings that get changed by
accident.

**Advanced** reveals the rest: project New/Rename/Delete and Save, the collector Rename button,
the project paths, and the per-collector settings. It starts off, and each machine remembers
its own choice in the registry alongside `LastProject`. **Detect** stays visible in both modes,
because "which controller is this?" is an everyday question and an unrecognised serial has to
be set up from somewhere.

Nothing is hidden from a sync: the collapsed window runs exactly the same two legs with exactly
the same settings.

### Defaults

Every collector is set up the same way in practice, so the settings live once in `config.json`
under `defaults` rather than being retyped per unit:

- A newly detected collector is **seeded from the defaults**, so setting up a fourth controller
  is a name and nothing else.
- **Reset to defaults** puts a collector back on the baseline, dropping anything set just for
  it. It shows what it is about to apply and asks first, and touches that collector only —
  not the other collectors, not the project paths, and not the defaults.
- The panel says which of the two you are looking at — *Matches the defaults* or *Customised —
  differs from defaults* — updated as you type, so a one-off tweak made months ago stays
  visible instead of quietly becoming the house style.

**There is deliberately no button that writes the baseline.** The GUI can edit one collector;
it cannot make those edits everyone's default. Changing the baseline means opening `config.json`
and editing the `defaults` block — a small speed bump that is the whole point, because the
person tweaking a setting to get one controller working is rarely the person deciding site
policy. Note the limit of that: `config.json` is a plain file, usually on a shared drive, so
this stops an accidental click, not someone determined with Notepad. If you need it genuinely
locked down, put the app folder somewhere users have read-only NTFS rights.

Changing the defaults does **not** disturb collectors already set up — they keep what they
have, and adopt the new baseline when you press Reset on them.

Project paths are per-project by nature and are deliberately **not** part of the defaults.

If `config.json` has no `defaults` block, the built-in values are used and written on the next
save. A partial block is fine — stated keys win, the rest fall back — and a stated empty list
(`"excludeFolders": []`) is honoured as a real choice rather than refilled.

### Keeping exports from different collectors apart

Every collector exports into the *same* dated folder, so files must say where they came from.
**Export naming** controls how:

| Mode | Result |
|---|---|
| `prefix` (default) | `TSC5-01_2100-25-346.csv` — one flat month folder, provenance in the name. |
| `deviceSubfolder` | `TSC5-01\2100-25-346.csv` — a folder per collector. |
| `overwrite` | No separation. Only sensible with a single collector. |

`prefix` prefixes the **first path segment**, not the filename — for a flat export folder those
are the same thing.

> **`prefix` is not safe for scans.** A `.jxl` records its companion folder name **explicitly
> inside the file** — e.g. `2100-25-CONTROL Files/AR-01.JPG`. Renaming that folder to
> `TSC5-02_2100-25-CONTROL Files` breaks the link: the point cloud and photos are on disk, but
> the job can no longer find them, and nothing about the copy looks wrong. Prefixing the `.jxl`
> itself is harmless, since the stored path is relative to whatever folder the `.jxl` sits in —
> it is the **folder** that must keep its name.
>
> Use `deviceSubfolder` on any collector that exports scans. It separates crews by folder and
> leaves every name untouched, which is why it is the default. A run that combines `prefix`
> with `.jxl` in the export types logs a warning.

**Scan data that stayed with the job.** Exporting a `.jxl` writes only the `.jxl`: Trimble
Access leaves the scan's `<job name> Files` folder wherever the job keeps its media, which on
newer setups is the **project folder**, not `Exports`. When an exported `.jxl` has no
`<name> Files` beside it, the export leg looks for the folder the `.jxl` names — the
`jobName` in its header, so a renamed export still finds `26-292-… Files` — first beside the
`.jxl`, then in the project folder, and files it **beside the `.jxl` at the destination**,
dated with it, exactly as if it had been exported. It is read where it is: nothing on the
collector is moved, because the job itself still needs that folder. The log says where each
scan's data came from and how big it is. A `.jxl` that refers to scan data that is in neither
place is copied without it, with a warning.

The folder name is read from inside the `.jxl` only when the `.jxl` is readable as a file (a
tablet, a stick). Over MTP the `.jxl` is not downloaded just to ask, so its filename stands in —
which is right unless the export was renamed. An aggregate "dumpall" export that references
several jobs' folders still only brings the one its header names.

### Export routes: filing different file types in different places

Not everything a collector holds belongs in the same folder. A `.job` is datalogger state —
useful to have a copy of, meaningless to anyone else. A `.csv` or a scan is something the
surveyor deliberately exported, and belongs with the rest of the QC data where people look
for it.

Leave `exportRoutes` empty and everything lands under `exportRoot`, exactly as before. Set
routes and each one becomes **its own pull leg**, with its own file types, destination and
naming:

```json
"exportRoutes": [
  { "name": "QC survey data",  "from": "export", "extensions": [".csv", ".jxl"],
    "root": "S:\\Field\\{year}\\{month}",   "collision": "overwrite" },
  { "name": "Linework backup", "from": "export", "extensions": [".dxf"],
    "root": "S:\\Backup\\{year}\\{month}", "collision": "prefix" },
  { "name": "Job files",       "from": "root",   "extensions": [".job"],
    "root": "S:\\Backup\\{year}\\{month}", "collision": "prefix" },
  { "name": "Surfaces",        "from": "root",   "extensions": [".ttm"],
    "root": "S:\\Backup\\{year}\\{month}", "collision": "prefix" }
]
```

`from` says where on the device to read:

- **`export`** — the collector's `exportSubPath` (`03-Export`, `Exports`, whatever that unit
  uses). This is where a surveyor's exports go.
- **`root`** — the project folder on the device itself. Trimble Access keeps `.job` files
  here, not in the export folder, so a job backup has to read the root. A surface the
  surveyor creates on the device (`.ttm`) is saved here too.

A `root` route reads **only the files sitting in the project folder itself**, never its
subfolders (a `.jxl` at that level still brings its `<name> Files` folder). The subfolders
hold what the office pushed (`Design`, `Control`) and whatever was copied onto
the device by hand; pulling those would file the office's own designs, `.ttm` surfaces
included, as field data. A `.ttm` the surveyor *exports* into `Exports` is not picked up by
a `root` route — add `.ttm` to an `export` route if crews do that.

Two things follow from `collision` that are worth stating plainly:

- **`overwrite` is the right choice for a deliverables folder.** It means "don't disambiguate
  by device" — files keep the name the surveyor gave them, matching a folder that people
  already name by hand. It still never destroys anything: a genuine clash lands beside the
  original as `name (2).ext`.
- **Never use `prefix` on a route carrying `.jxl`.** Prefixing renames the scan's
  `<name> Files` folder, and the `.jxl` records that folder name inside itself, so the job
  silently loses its point cloud and photos. The app warns if you do it anyway.

On a **USB stick**, the stick's own `exportCollision` wins over each route's. What comes off a
stick was already named by the tablet that exported it, so a route set to `prefix` would
otherwise name the stick as well: `USB-01_T110-A_26-245.job`.

Each route shows as its own group in the compare view, so one Check tells you what is going
where.

#### Filing by when the work was done, not when you pulled it

A collector accumulates months of exports before anyone plugs it in. Dating the destination
folder from the *run* would file a year and a half of survey work under whichever month it
happens to be today. Set `"dateFrom": "file"` on a route and each file is filed by **its own**
date instead:

1. **The julian date in the filename**, if there is one — `26-219-ABC.csv` is day 219 of 2026,
   so it goes to `2026\08-AUG`. This wins, because it is what the surveyor called the day's
   work; a timestamp only records whatever last touched the file.
2. **The file's modified time**, otherwise.

The match is deliberately strict — exactly two digits, a dash, exactly three digits, with no
digit either side — so these are all correctly **not** read as dates:

| filename | why not |
|---|---|
| `2100-26-06-ABC.csv` | two-digit day, not a julian |
| `11182025.csv` | `MMDDYYYY` |
| `260112-SCA-ALL-POINTS.csv` | `YYMMDD` |
| `2221-02579-00 Extra Laydown.csv` | five-digit block |
| `2100-25-CONTROL.job` | a word, not a day number |

Anything it isn't sure about falls back to the timestamp rather than guessing. Each leg logs
the split so you can see how much is guesswork:

```
Filed by date: 40 from the julian in the filename, 14 from the file timestamp.
```

`dateFrom` defaults to `run` — the original behaviour — so nothing changes for a config that
doesn't ask for it. It only applies to pulls, and only to a destination that actually has
`{year}` / `{month}` / `{julian}` / `{date}` in it.

## Tidying old work off the collector

A collector fills up with jobs and exports. **Tidy** clears the old ones, and it runs
**automatically after every Sync** — so clearing the controller is part of the one routine,
not a step somebody has to remember. It always shows its list and asks before anything goes,
and the **Tidy…** button runs it on its own too. Sync itself never deletes anything on the
collector; only Tidy does.

It covers what the export routes carry: `.job` files in the project folder, and everything in
`Exports` — a scan's `.jxl` together with its `<name> Files` folder.

Something is removed only when **both** of these are true:

1. **It is proven to be in OneDrive.** Same name and same byte count, found under the OneDrive
   folder its export route files it into. A copy on a USB stick does not count — a stick is a
   courier, and can be lost before the office imports it. The filename is matched under
   **either** naming era: `TSC5-01_26-219-ABC.job` as `prefix` writes it today, or a bare
   `26-219-ABC.job` as an older `deviceSubfolder` run left it. The size has to match either
   way, and that is what makes a name match mean anything.
2. **The date in its name is older than the window.** `26-219-ABC.job` is day 219's work. The
   file's timestamp is not used: opening an old job in Trimble Access rewrites it, which says
   nothing about whether the work in it is current. **No date in the name, no removal** —
   `2100-25-CONTROL.job` is a job the crew reopens, and `CORE HOLE WITH BOOTLEG.csv` stays until
   someone removes it by hand.

A scan is one unit: the `.jxl` and its scan folder go together, and only when **every** file in
the folder is proven too. A job opened since it was backed up has a new size, so it is not
proven until the next sync carries the new version — erring, as everything here does, on the
side of keeping data.

`jobRetentionDays` sets the window, default **7**. A zero or negative value falls back to the
default rather than being read as "delete everything backed up".

Before anything happens you get the full list — what would go, *and* what is being kept with
the reason for each, so you can see the rules working:

```
Remove 2 item(s) from TSC5-02 ?

Each one is dated (in its name) more than 7 day(s) ago AND is confirmed in OneDrive.

   26-100-ABC.job
        dated 60 day(s) ago, in OneDrive  ->  2026\08-AUG\TSC5-02_26-100-ABC.job
   26-210-WALL SCAN.jxl (+ 141 file(s) in its scan folder)
        dated 69 day(s) ago, in OneDrive  ->  2026\07-JUL\26-210-WALL SCAN.jxl

Keeping 4:
   2100-25-CONTROL.job   - no date in the name
   26-130-XYZ.job        - not confirmed in OneDrive yet
   26-211-LLO SCAN.jxl   - 3 file(s) in its scan folder not confirmed in OneDrive yet
   26-276-DEF.job        - dated 3 day(s) ago - inside the 7-day window
```

After a Sync, a tidy that finds nothing to remove just says so on the status line.

Every OneDrive copy is **re-checked at the moment of deletion**, not just when the plan was
drawn — the dialog may have sat on screen a while, and a copy that has moved or changed size
keeps that item rather than stopping the run. A scan folder is removed only once it is empty,
so a file that appeared in it after the plan was drawn keeps the folder. A collector that is
connected but locked is refused outright rather than read as empty.

### The same result on every collector: the OneDrive receipt

Where the proof comes from depends on who can see OneDrive:

| Collector | Tidy runs on | Proof read from |
|---|---|---|
| Android controller (MTP) | office PC | OneDrive, directly |
| USB stick | office PC | OneDrive, directly — this is what clears the stick |
| Windows tablet | the tablet | **`_OneDriveReceipt.json` on the stick**, written by the office |

A tablet never signs in to anything, so it cannot look. Instead, every time the office syncs a
stick into OneDrive it records on the stick each file there that it can now see in OneDrive,
by name and size. The tablet's Tidy trusts that receipt and nothing else. So a full round trip
looks like:

1. **Tablet — Sync**, then Tidy: copies to the stick; clears what the receipt proves is in
   OneDrive and dated older than the window.
2. **Office — Sync the stick**, then Tidy: files the stick into OneDrive and updates the
   receipt; clears from the stick what is proven in OneDrive and old.

Entries outlive the files: the office clears the stick, but the tablet still holds its own
copies and needs the entry on its next visit. They expire after about a year. The receipt holds
names and sizes only — no OneDrive paths — so nothing about the office's storage layout travels.
And when the office has already cleared a file off the stick, the tablet's Sync does not copy it
back: the compare view reads `already in OneDrive (office receipt)`, and Tidy takes it off the
tablet instead.

The safety nets: no receipt on the stick yet means a tablet removes nothing; an unreadable
receipt stops Tidy outright; and a route whose destination is on a removable drive never counts
as proof, so a tablet still running a config from before receipts existed cannot mistake the
stick for OneDrive.

### The one folder mirroring must never be pointed at

Prune deletes by **path, not by file type** — anything the source cannot account for goes,
whatever its extension. Inside a folder the tool owns, that is the point. One level up it is
a disaster: the collector's *project* folder is where Trimble Access keeps the crew's `.job`
files, so mirroring onto it would delete every job on the controller, including today's.

The only thing separating the two is the **Design subfolder** field. Blank it, and the
destination collapses from `…\Projects\<job>\Design` to `…\Projects\<job>`.

So a mirrored design leg whose destination resolves to the project folder itself is refused
outright, before anything is read or written:

```
Refusing to mirror onto '...\Projects\2100 - EXAMPLE SITE': that is the project folder on the
collector itself, not a subfolder this tool owns. Everything there the design source does not
account for would be DELETED, including the crew's .job files. Set a design subfolder
(e.g. Design), or turn mirror/prune off for this collector.
```

Turning mirror off is still allowed on any folder — the refusal is specifically about
*deleting* in a folder that isn't ours.

### Exports are never destroyed

Field data cannot be re-collected, so a pull will not overwrite. If a name is taken by a
*different* file, the new one lands beside it as **`name (ORIG).ext`** — the collector's
original, kept next to the copy the office has since edited. In practice that copy is the
same survey with the check shots deleted during review, so both are worth having and neither
should clobber the other. A third version would be `name (ORIG 2).ext`.

Re-running does not spawn more of them — the next pull recognises its own earlier copy and
skips. Prune is refused outright on a pull, and logs the refusal.

#### The exception: files that are still being worked in

That rule is right for an *export* — a finished artefact, where two files sharing a name are
two different surveys. It is wrong for a **backup of a live file**. A `.job` is a database the
crew adds to all day: sync at noon and again at five and the afternoon's version is not a
clash, it is the same job with more in it. Keeping both would add one more copy on every
single sync, for as long as the job stays open.

Set `"supersede": true` on a route and a newer copy of the same file **replaces** the backup
instead of landing beside it:

```
without supersede          with supersede
  26-245-TOPO.job            26-245-TOPO.job     <- always the latest
  26-245-TOPO (ORIG).job
  26-245-TOPO (ORIG 2).job
  26-245-TOPO (ORIG 3).job
```

It defaults to **off**, so nothing changes for a route that does not ask for it. Turn it on
only for routes carrying working files — `.job` — and never for exports.

> The trade-off, stated plainly: the backup tracks the collector, so if someone deletes points
> from a job, the next sync's backup no longer has them. That is the right behaviour for a
> backup whose purpose is letting you clear the controller, but it is not version history.

This is **not** the same thing as `collision: "overwrite"`, which only decides whether the
filename carries the collector's name and never destroys anything.

### Recognising a file the office has since moved

Matching only the exact target path is not enough once people file things. A month's folder
is usually split by company (`OURCO`, `SUBA`, `SUBB`, …), and a file gets moved into one of them
after it lands — so the tool's own copy is no longer where the tool would put it, and every
sync from then on pulls it again.

So before pulling, a dated route also looks for the **same filename and the same byte count
anywhere under that month's folder**. Found, and it counts as already pulled:

```
skip  2100-26-026-PV.csv   already filed at 2026\01-JAN\ABC\2100-26-026-PV.csv
```

The scope is deliberately narrow — one month, and the size must match too. Two files sharing
a name in one month, with identical byte counts, really are the same file. Where they differ
they are treated as different files and both are kept, which matters more than it sounds:

```
2100-26-012.csv   on the collector 85,378 B
                  already in QC     1,080 B  (2026\01-JAN\SUBC\)
```

Same name, different survey. Matching on name alone would have silently thrown away 85 KB of
field data.

---

## Keeping superseded designs off the collector

Design folders usually keep a `SUPERSEDED` subfolder of drawings that have been replaced.
Those must not reach a collector — staking out from an obsolete design is exactly the
mistake this prevents.

**Skip folders** (`excludeFolders`) is a list of folder *names*, matched **at any depth**
and **case-insensitively**, so one entry covers every copy of it in the tree:

```
Skip folders:  SUPERSEDED
```

```
S:\Design\Area-A\SUPERSEDED\TC-1.dxf          <- skipped
S:\Design\Area-B\superseded\26-001 FDN.dxf <- skipped (case ignored)
S:\Design\Area-A\2100 - TC PLATES.dxf         <- synced
```

Names may contain spaces (`OLD DRAWINGS`), so the list splits on **commas/semicolons only**,
never on whitespace. An empty list excludes nothing. Exclusions beat everything else,
including `.jxl` companion folders. Each run logs which folders are excluded and how many
files that skipped, so it is never silent:

```
Excluding folder(s): SUPERSEDED
Found 151 matching file(s) (excluded 10 in excluded folder(s)).
```

> **Upgrading:** a profile saved before this feature existed has no `excludeFolders` field.
> That's read as "never chose" and defaults to `SUPERSEDED` rather than inheriting the old
> behaviour — the safe default matters more here than strict backwards compatibility. Set it
> to `[]` if you really do want superseded files pushed.

On its own, an exclusion only stops *future* syncs from copying those files — anything already
on a collector stays there. Turn on **prune** below to have the tool clear it out.

---

## Mirror mode: letting the tool own the destination folder

By default nothing at the destination is ever deleted. Tick **Mirror: DELETE files at the
destination that are not in the source** (`prune`) and the destination becomes an exact mirror
of the filtered source: after the copy pass, anything the source does not account for is
removed, and folders left empty go with it.

This is the one irreversible thing the tool does, so:

- **Off by default**, per profile, and never enabled by an upgrade.
- **Push only.** On a pull the destination accumulates field data from several collectors and
  earlier days that no source can account for — pruning it would destroy exactly the work you
  just collected. A pull profile with `prune` set logs a warning and ignores it.
- **The marker is never pruned.** Deleting it would strip the collector of its identity.
- **Excluded folders count as "not claimed"**, so `excludeFolders` + `prune` together is what
  actually clears superseded designs off a collector that already has them.
- **Check previews it** — press **Check** and the exact delete list is printed, with nothing
  removed:
  ```
  Up to date - 151 file(s) checked on TSC5 [6a03f199], none out of date.
  10 extra file(s) on the device would be DELETED by a sync.
  ```
- **Every deletion is logged by name** to `sync-log.txt`, and the run banner warns up front:
  ```
  Prune ON - files at the destination that the source does not account for will be DELETED.
  DELETED        Area-A\SUPERSEDED\TC-1.dxf
  DELETED FOLDER Area-A\SUPERSEDED
  ----- Done. Copied 0, deleted 10, skipped 151, failed 0 (of 151). -----
  ```

There is deliberately **no extra confirmation dialog** on each sync: the option is opt-in, red
in the UI, off by default, and previewable with **Check**. A prompt on every run would train
you to click through it.

---

## Knowing when a collector is out of date

The question "has anyone changed the design files since I last loaded collector X?" gets
asked with the collector on the bench *and* with it out in the field, so **Check** answers
it both ways. It never writes anything — not a file, not a folder, not a marker.

**Collector connected** → the exact answer. Check runs the same comparison a sync runs
(size, then modified-time) against what is really on the device, and lists what differs:

```
OUT OF DATE (source newer)  GENERAL ARRANGEMENT\260109-RSSSC-LINEWORK.dxf
OUT OF DATE (new)           UTILITIES\260319TEST_.xml
----- NEEDS SYNC - 2 of 159 file(s) out of date on TSC5. -----
```

**Collector not connected** → the useful answer. The app scans the source once and scores
**every collector it has ever synced under that profile**, so it names which units are behind:

```
  TSC5 [6a03f199] - NEEDS SYNC (last sync 2026-08-24 13:07 : 3 changed)
  TSC5 [a41b0e77] - up to date as of 2026-08-24 13:09
----- NEEDS SYNC - 1 of 2 tracked collector(s) behind:
      TSC5 [6a03f199] (last sync 2026-08-24 13:07: 3 changed). -----
```

This is a strong hint, not a guarantee — it describes the *source*, and can't know whether
someone deleted files on the collector in the meantime. It says "Probably up to date …
Connect it to be sure" rather than claiming certainty. Changes made within ~2 seconds of a
sync fall inside the timestamp tolerance and aren't flagged.

The collector banner at the top of the window shows the same thing at a glance the moment a
controller is plugged in (`TSC5-02 (JAJ000000002) - last synced 2026-08-24 14:35`), read from
the local record, so it appears instantly — no scanning.

### The compare view

Check and Sync both fill the **Compare** tab: one row per file, this PC on the left, the
collector on the right, and the arrow between them showing which way it is about to move.
Folder and filename are separate columns, because a truncated cell loses its tail and the
tail of a path is the filename -- split, and the clipping lands on the folder instead.

```
This PC                                              TSC5-01 (JAJ000000001)
Folder          File            Size   Modified        Folder      File          What happens
  Design  PC -> collector (mirrored)    S:\Design  ->  \2100 - EXAMPLE SITE\Design
Building-A 26-010 BLDG.dxf   240 KB 08-31 17:22 ->                            Copy (new)
6.0 UTILITIES   Pull Boxes.dxf   85 KB 08-31 17:22 ->  6.0 UTIL..  Pull Boxes    Copy (source newer)
5.0 BRIDGE...   Boundary.dxf    1.4 MB 08-31 17:22  =  5.0 BRI..   Boundary.dxf  In sync
                                                    X  Building..  26-002 BLDG.dxf Delete from collector
  Export  collector -> OneDrive (additive)    ...\Backup\2026\08  <-  \...\Exports
                                                   <-  Exports     2100-25-346   Copy (new)
```

Both legs share the one grid, grouped by leg, because they run in opposite directions:
design files travel out to the collector (`->`) and field data comes back (`<-`).

**Names are always shown; size and date are not.** A file that isn't on a side yet still
shows the folder and filename it *will* have there — on a pull that is the whole point, since
the dated and company folders make the destination genuinely different from the collector's
own path. What stays blank is **Size** and **Modified**, and that blank is what reads as "not
on this side yet". Hover any row for both paths in full.

**The columns follow the window.** Size, Modified and the arrow are content-sized and never
move; the two folder/file pairs and *What happens* share whatever is left, re-divided as you
resize. The filename gets the larger share of the slack — a clipped folder still shows where
it starts, while a clipped filename is the thing you were trying to read — and both the
folder and *What happens* are capped, so a wide monitor spends its extra width on names
rather than on padding. Squeeze the window below its minimum and the columns stop shrinking
and the grid scrolls sideways instead, because past a point narrower cells stop telling you
anything.

The export rows repay a second look. The collector holds `2100-25-346.csv`, but it lands on
the PC as `TSC5-01_2100-25-346.csv`. Each side is shown under the name it actually has, so
[collision naming](#keeping-exports-from-different-collectors-apart) is something you can
see rather than something you work out afterwards.

Files already in sync are hidden by default -- tick **Show files already in sync** to see
them. The summary line under the grid counts them either way.

**Rows tick over as the sync reaches them.** A file that has been written turns green with a
check mark and reads `Copied`; a pruned one reads `Deleted`; a failure turns red and carries
the reason. On a 150-file push over MTP that is the difference between watching progress and
watching nothing. Run Check first and Sync ticks off the rows already on screen rather than
building a second list underneath them.

### Check is required before Sync

**Sync stays greyed out until a Check has been run.** The design leg is mirrored, so a sync
deletes; the compare view is the only place that plan can be read before it happens, and it
costs one click. The hint under the grid says so, and so does the Sync button's tooltip.

A check only vouches for the plan it actually ran, so the gate closes again whenever that
plan stops being true — a different collector, a different project, an edited path, file
type, skip list, naming mode or mirror setting, and after a sync completes. Marking a row to
[keep](#keeping-a-file-the-collector-has-and-the-design-folder-doesnt) does *not* close it:
that row updates in place, so what is on screen is still exactly what will happen.

Tick **Advanced** to lift the gate. Someone who has opened the settings panel is not the
person this is protecting.

The grid is otherwise a report rather than a picker: **Sync this collector** always runs the
whole plan, and you cannot pick and choose which files get copied. What it does guarantee is
that the preview and the run agree, because both are built from the same comparison pass
rather than from two passes that could drift apart.

The one exception is a deletion, because that is the only row that destroys something.

### Keeping a file the collector has and the design folder doesn't

[Prune](#mirror-mode-letting-the-tool-own-the-destination-folder) deletes anything on the
collector the design folder cannot account for. That is what makes superseded drawings
actually go away, so it needs to stay on — but every so often the file it flags is a good
one. Someone copied an alignment onto the controller by hand, and now the only way to get a
clean sync is to delete real work.

**Click the `X`** — on the arrow cell or on the *What happens* cell — and it becomes a `←`:

```
                                                    X  Building..  26-002 BLDG.dxf  Delete from collector  (click to keep)
                                                    <-  Building..  26-002 BLDG.dxf  KEEP - copy into the design folder
```

The next Sync copies that file **into the design folder** instead of deleting it, and leaves
it on the collector. Click again to change your mind. The summary line under the grid counts
what is marked, and the log names every file before anything happens:

```
Keeping 1 file(s) the collector has that the design folder does not: Building-A\26-002 BLDG.dxf
KEPT           Building-A\26-002 BLDG.dxf  ->  S:\Design\Building-A\26-002 BLDG.dxf
```

Copying it back is the point, not a side effect: prune only ever removes what the source
cannot account for, so once the file is in the design folder it is safe on every future run,
on every collector — and everyone else gets it on their next sync. A one-click keep is
therefore also how a hand-copied file rejoins the project properly.

Details worth knowing:

- **Design leg only.** The export leg never prunes, so nothing there is ever at risk.
- **A folder holding a kept file is spared too.** Folder pruning is recursive, so without
  this the run would delete the folder out from under the file it had just kept.
- **The mark is cleared once it has been honoured**, so superseding that file later works
  normally. Marks are also dropped when you switch collectors, since the paths are that
  device's own.
- **Check is still safe.** It shows the `←` and reports what would happen, and writes nothing.

The **Log** tab keeps the full commentary -- every `COPIED`, `DELETED` and `FAILED` line with
its reason -- and still writes to `sync-log.txt` next to the app.

### Several collectors, one device name

MTP reports a **model** name, so every TSC5 in the yard shows up as `TSC5`. The name alone
cannot tell two units apart — which matters the moment you own more than one.

**The hardware serial does.** Windows puts the USB device descriptor in the Shell path the
tool already walks, and the serial is right there:

```
::{20D04FE0-...}\\\?\usb#vid_099e&pid_0261#jaj000000001#{6ac27878-...}
                                           ^^^^^^^^^^^^  -> JAJ000000001
```

No WMI, no extra dependency, still pure Shell. The serial beats a generated id on every count:
it identifies a unit **before it has ever been synced**, it **survives the device being wiped**,
and it matches the sticker on the machine.

Records are kept **per profile per serial**, so one profile drives a whole fleet and every
collector carries its own last-sync record.

**Naming your units.** `TSC5 (JAJ000000001)` is unambiguous but not memorable, so give each
serial a friendly name — press **Detect…** and it offers to name any unit it doesn't know:

```json
"devices": { "JAJ000000001": "Crew A", "JAJ000000002": "TSC5-02" }
```

That lives in `config.json` (shared), so every machine calls the same collector the same thing,
and it shows up everywhere: `Crew A (JAJ000000001)`.

**Two of the same model connected at once.** The tool resolves the device *item* it was given
rather than looking one up by name, so it can never drift onto the wrong unit mid-sync. If two
collectors share the profile's name, it **stops and asks which** — it will not guess:

```
More than one 'TSC5' is connected (JAJ000000001, JAJ000000002).
Disconnect all but one, or choose which to use.
```

**Upgrading.** A collector already carrying a GUID-based marker is promoted to its serial on
the next sync, and the stale record is retired so one unit never appears twice:

```
Device identity upgraded to serial JAJ000000001 (was 6a03f199-36e3-49eb-94db-7a1273d4da8e).
```

**Where there is no hardware serial:** a `folder` collector has none to read, so it is recorded
under the id it is configured by — a USB stick's volume serial (`VOL-1A2B3C4D`), or the id
generated into a tablet's config — on push and pull alike. That is the id the collector banner
looks records up by, so a stick synced a minute ago reads "last synced …", not "never synced".
Records left under an older generated GUID are retired on the next sync, as above. Only a
`folder` profile outside the collector model still falls back to a generated GUID, shown
truncated (`STICK (ee3d7fa8)`).

### What gets written, and where

| File | Where | Purpose |
|---|---|---|
| `_SyncDataCollector.json` | destination root, i.e. **on the collector / USB stick** | Identity marker: a stable `deviceId` plus a note of the last sync written to it. |
| `sync-state.json` | next to the app (git-ignored) | What *this install* last synced, **one record per profile per collector**: when, file counts, newest source timestamp. |

The `deviceId` is the collector's serial — hardware, volume, or configured — so a USB stick is
still recognisable after Windows gives it a different drive letter. The marker is **never
itself synced** — copying it onward would hand a second device the same identity — so it is
skipped even if you add `.json` to a profile's file types.

Both records are best-effort: if the marker can't be written (a read-only or full device),
the sync still succeeds and logs a warning, and offline checks fall back to the local record.
A cancelled sync deliberately leaves the previous records alone, since it doesn't describe
what's on the target.

---

## The `S:` drive maps itself

Every path in `config.json` calls the team folder `S:`. That letter is not a real disk — it is a
`subst` onto the OneDrive-synced team folder, which is exactly what keeps the shared config free
of anybody's `C:\Users\<name>\…`. But a `subst` lives and dies with the **logon session**: after
a reboot `S:` is simply gone, every run fails with `Source folder not found: 'S:\Design'`, and
somebody has to remember to double-click a per-user `.bat` first.

So the app maps it itself, from `driveMap`:

```json
"driveMap": [
  {
    "letter": "S",
    "targets": [
      "%OneDriveCommercial%\\Teams - Surveying",
      "%USERPROFILE%\\OneDrive - Company\\Teams - Surveying"
    ]
  }
]
```

- **Targets are tried in order and `%ENVVAR%` is expanded**, so one entry covers the whole crew:
  `%OneDriveCommercial%` is *that* user's OneDrive root on *that* machine. If none of them exist,
  the app looks for the same folder **name** under every OneDrive root in the profile — which
  covers a tenant folder spelled differently on somebody's PC.
- It runs **at startup**, and again **before any leg** whose path needs the letter, so a drive
  that disappears mid-session is back by the next **Sync**.

What it will not do:

- **touch a letter that already resolves**, whatever it points at — map `S:` somewhere on
  purpose and it stays mapped there;
- **take over a letter held by a real disk or a network drive**, even one that is not ready;
- **guess** — if no target folder exists it says so in the log and maps nothing.

Only a *stale* `subst` — still mapped, but its folder is gone — is dropped, and only to re-point
it at a folder that does exist.

One wrinkle worth knowing: `subst` is per logon session **and per elevation level**. A drive
mapped by a normal process is invisible to an elevated one and vice versa, which is why every run
re-checks the letter instead of assuming an earlier run set it up (and why mapping `S:` from an
admin prompt will not help this app). Paths in `config.json` expand `%ENVVAR%` too, so an export
root can be written `%OneDriveCommercial%\…` where a drive letter is not wanted at all.

---

## Configuration reference

`config.json` (see `config.example.json`):

| Field | Meaning |
|---|---|
| `activeProject` | Which project is currently selected. |
| `projects[].name` | Display name in the dropdown. |
| `projects[].designSource` | Where the drawings live on the PC, e.g. `S:\Design`. Supports the same tokens as `exportRoot`. |
| `projects[].exportRoot` | Where pulled field data is filed when no routes are set. Supports `{year}` `{month}` `{julian}` `{date}` `{apphome}`, and `%ENVVAR%`. `{apphome}` is the folder the app is running from — use it when the app runs off a USB stick, so no drive letter is baked in. `{month}` is zero-padded (`08-AUG`) so a year's folders sort in calendar order. |
| `projects[].exportRoutes` | Optional list. Empty means "everything under `exportRoot`". Each route is one pull leg: `name`, `from` (`export` = the collector's `exportSubPath`, `root` = the project folder on the device), `extensions`, `root` (same tokens as `exportRoot`), `collision` (`prefix` / `deviceSubfolder` / `overwrite`) and `dateFrom`. |
| `collectors[].jobRetentionDays` | Days of recent work **Tidy** never touches (default 7). It only removes a job or export whose filename date is older than this *and* that is confirmed in OneDrive. A value below 1 falls back to the default. |
| `collectors[].proofReceipt` | Generated for tablets only: where Tidy reads its proof that a file is in OneDrive (`{apphome}\_OneDriveReceipt.json`, on the stick). Empty on every office collector, which checks OneDrive directly. |
| `projects[].exportRoutes[].supersede` | `false` (default) keeps a differing same-named file beside the original as `name (ORIG).ext`. `true` lets a newer copy replace the backup — for routes carrying files still being worked in, such as `.job`. Never set it on a route carrying exports. |
| `projects[].exportRoutes[].dateFrom` | `run` (default) dates the destination folder from when the sync runs. `file` dates it from the julian in each filename, falling back to that file's modified time — so exports pulled months later still land in the month they were surveyed. |
| `projects[].deviceProjectPath` | The project folder **on the collector**. For MTP the first segment is the device storage. For a `"folder"` collector that first segment is replaced by wherever the volume is currently mounted, so one project path serves both kinds. |
| `projects[].tabletProjectPath` | Optional. The project folder's full path **on a Windows tablet**, for when it is named differently there than on the controllers (e.g. `C:\ProgramData\Trimble\Trimble Data\Projects\2100 - Example Site Upgrade`). Only goes into the generated tablet config; the stick keeps the controllers' layout. Empty = `tabletDataRoot` + the controllers' path. |
| `projects[].extraDesign` | Optional list of more office folders pushed to the devices, each mirrored into its own folder: `name`, `source` (e.g. `S:\Control`), `subPath` (its folder under the project on the device, e.g. `Control`; must not be empty or overlap the design/export folders or another extra source) and `extensions`. Carried through the stick to tablets too. |
| `tabletDataRoot` | Optional, top level. The folder that **contains** `Trimble Data` on the tablets. Default `C:\ProgramData\Trimble`, where Trimble Access for Windows keeps it. |
| `driveMap[].letter` | A drive letter the app creates with `subst` when it is missing, e.g. `S`. Leave `driveMap` out entirely and it never maps anything. |
| `driveMap[].targets` | Folders that letter may point at, **best first**. `%ENVVAR%` is expanded — prefer `%OneDriveCommercial%\…` to `C:\Users\<name>\…`, or the config only works for whoever wrote it. |
| `defaults.*` | The baseline new collectors are seeded from, and what **Reset to defaults** applies. Same seven fields as `collectors[]` below, minus the identity ones (`serial`, `name`, `model`, `type`). **Edit here only** — the GUI never writes this. Omit it and the built-in values are used; a partial block falls back key by key. |
| `collectors[].serial` | Hardware serial — the key. Read from the USB descriptor; never guessed. For a `"folder"` USB target it is `VOL-<volume serial>` (e.g. `VOL-00000000`), read from the volume itself. |
| `collectors[].name` | Short name you assign. **Becomes the export filename prefix**, so settle it before the first export. |
| `collectors[].model` | MTP model name as shown under "This PC" (e.g. `TSC5`). Several units share this, which is why `serial` is the key. For a USB target it is the volume label. |
| `collectors[].type` | `"mtp"` (over USB), `"folder"` for a plain filesystem target — a USB stick, or a Windows tablet running this app locally — or `"connect"` for a Trimble Connect project (see *Trimble Connect as a collector*). |
| `collectors[].pushOnly` | Optional, default `false`. `true` runs only the design legs (nothing is pulled back) and turns Tidy off. Typical for a Connect target. |
| `collectors[].connect.clientId` | Connect only. Client ID of the application registered in the Trimble Developer Console. Not a secret. |
| `collectors[].connect.projectId` | Connect only. The Trimble Connect project ID. |
| `collectors[].connect.rootFolderId` | Connect only. ID of the Connect folder everything is written under; `designSubPath` and extra design folders are created beneath it. |
| `collectors[].connect.region` | Connect only. `us` (default), `eu`, `eu-gb`/`uk`, `ap-sg`/`asia`, `ap-au`/`australia`, or a full API base URL. |
| `collectors[].connect.redirectPort` | Connect only. Local port for the sign-in callback (default `8765`); must match the redirect URI registered with Trimble. |
| `collectors[].connect.scope` | Connect only. OAuth scope, default `openid connect`; use whatever your registered application requires. |
| `collectors[].connect.extraDesignPaths` | Connect only, optional. Maps an extra design source's `name` to a different folder on Connect, e.g. `{ "Survey control": "Control" }`. |
| `collectors[].designSubPath` | Design subfolder under `deviceProjectPath`, e.g. `Design`. |
| `collectors[].exportSubPath` | Export subfolder under `deviceProjectPath`, e.g. `Exports`. |
| `collectors[].designExtensions` | Types pushed. `.xml` is content-checked and only sent when it is LandXML. |
| `collectors[].exportExtensions` | Types pulled. Include `.jxl` to bring scans with their `<name> Files` folder. |
| `collectors[].excludeFolders` | Folder **names** skipped at any depth, case-insensitive. Defaults `[ "SUPERSEDED" ]`; `[]` excludes nothing. |
| `collectors[].prune` | Design leg only. `true` makes the collector's design folder an exact mirror, deleting what the source lacks. Defaults `true`. On a Connect target only design file types are deleted and folders never are. |
| `collectors[].exportCollision` | `"prefix"` (default), `"deviceSubfolder"`, or `"overwrite"`. Routes carry their own `collision`, which wins — except on a USB stick, where this wins, and should be `"overwrite"` because the tablets have already named their files. |
| `mtp.retries` | Extra attempts per file after the first (default 2). |
| `mtp.verifyAfterUpload` | Re-read the on-device size and confirm it matches (default true). |
| `autoUpdate` | Optional, top level. `false` stops a git clone of the app updating itself at startup. Default on. `SDC_NOUPDATE=1` in the environment does the same for one machine. |

Values under `collectors[]` **override** `defaults` for that collector; they are written out in
full rather than left blank, so the file always says exactly what a given unit will do.

Per-machine settings (not in `config.json`) live in `HKCU\Software\SyncDataCollector` —
`LastProject` and `Advanced`, so a shared copy on OneDrive doesn't fight over either.

> **Upgrading from the old profile-based config:** on first load, `profiles` are read once to
> derive a project (design source, on-device project folder, export root) and the file gains
> `projects` / `collectors`. The old `profiles` array is **left in place, ignored** — delete it
> by hand once you're happy. Collectors are not invented: plug each one in and press **Detect**.

---

## Updates

Install the app on the office PC as a **git clone** of this repository, not a downloaded copy.
At each start it then runs `git fetch`, and if `main` on GitHub is ahead it fast-forwards and
restarts itself on the new version. The log's first lines say so:
`Updated from 4f46f77 to 7b65ddf Keep scans whole… (1 commit(s)).`

Everything else follows from that one clone. Every sync to a USB stick copies the app onto it,
and the tablet runs the app from the stick. So the field gets the new version through the stick,
and no tablet ever needs git or a GitHub login.

It only ever **fast-forwards a clean clone on `main`**, and otherwise leaves it alone and logs
why:

| Log line | Meaning |
|---|---|
| `…files here have uncommitted changes.` | Someone has edited the app in this clone. Commit or discard the edit, and the next start updates. |
| `…has N commit(s) GitHub does not…` | Local commits not pushed. Push them, or pull by hand. |
| `…on branch 'x', not main.` | The clone is on another branch. |
| `…could not reach GitHub…` | Offline, or GitHub did not answer within 20 s. The app starts on the version it has. |

`config.json`, `sync-log.txt` and `sync-state.json` are not tracked by git, so an update never
touches them. Git does the downloading, the same as a manual `git pull`; the app never downloads
anything and runs it. Turn updates off with `"autoUpdate": false` in `config.json`, or
`SDC_NOUPDATE=1` in the environment.

---

## Troubleshooting

- **"MTP device not found"** — connect the collector, unlock it, and set the USB mode to
  **File transfer (MTP)**. Then click **Detect…**; the name may differ from what you typed.
  (It's fine if the device is also open in a File Explorer window — the tool coexists with it.)
- **Nothing happens when I double-click the .cmd / "running scripts is disabled"** — the
  launcher already passes `-ExecutionPolicy Bypass`. On a locked-down device (AppLocker /
  AllSigned), IT may need to allow the script's location or sign it.
- **"Source folder not found: `S:\Design`"** — `S:` is not mapped and the app could not map
  it either. The log line above says why: no `driveMap` entry for `S`, none of its `targets`
  exist on this machine (has OneDrive finished setting this profile up?), or the letter is held
  by something else. Stopgap, in a **normal** (non-admin) prompt — an admin one maps a drive
  this app cannot see: `subst S: "%OneDriveCommercial%\Teams - …"`.
- **The device briefly disappears from "This PC"** — MTP devices occasionally drop off for a
  moment; just run **Sync now** again.
- **Cloud-backed source (OneDrive/SharePoint "Files On-Demand")** — the first sync may be
  slow while files hydrate from the cloud; this is transparent.
- **"Sync Data Collector is already open"** — another copy is running; the message says from
  which folder, and that window is brought to the front. Use it, or close it first. If it names
  a folder you did not expect, that is the copy you have been running.
- **The app was open while `config.json` was edited by hand** — it read the file at startup
  and does not see the change. Close and reopen it. Pressing **Save settings** in the old window
  would write its in-memory copy back over the edit.

**On a tablet:**

- **"Cannot map S:", the design leg fails on `S:\Design`, and every export leg checks 0
  files** — this is the *office* config running on the tablet, i.e. a copy of the app
  other than the one at the stick's root. Run `SyncDataCollector.cmd` from the stick's root, and
  delete the stray copy.
- **Every design file shows as new, and "Nothing to prune"** — the tablet has nothing at the
  project path it was given. Check the `Comparing against destination:` line in the log against
  where the project really is on the tablet, and set `tabletDataRoot` or the project's
  `tabletProjectPath` on the office PC. Then sync the stick from the office (look for "Tablet
  config written to the stick") before trying the tablet again.
- **"Collector folder not found: …\Exports"** — the tablet's project has no `Exports` folder yet.
  A Sync on the tablet creates it; exports saved anywhere else in the project are not collected.

---

## Roadmap

- **Scheduling / watch-folder** — auto-sync on a timer or when the source changes.
- **Killable background worker** — run the transfer in a separate process the GUI can hard-kill,
  for a mid-file cancel/timeout on flaky MTP.

---

## License

Released under the **MIT License** — see [LICENSE](LICENSE). Uses only built-in Windows
APIs (Shell namespace + `IFileOperation`); no bundled third-party binaries.
