# Mesh Cache for WADAMESH

[![WADAMESH SDK](https://img.shields.io/badge/WADAMESH-Lua%20SDK%20v1-4f9df7)](https://wadamesh.com/sdk.html)
[![Lua](https://img.shields.io/badge/Lua-5.4-2c2d72)](https://www.lua.org/)
[![Size](https://img.shields.io/badge/size-62.8%20KiB%20%2F%2064%20KiB-53c06b)](#quick-specs)
[![Protocol](https://img.shields.io/badge/LoRa-MGC%3A%20protocol-39d0d8)](#wire-protocol)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

All-in-one **offline GPX/LOC/CSV geocaching, radar compass, offline map, field-notes logger, LoRa Mesh-Cache sharing, GPS-locked virtual dead drops, and RF foxhunt signal meter** for the **LilyGO T-Deck Plus** (`320×240`) and other [WADAMESH](https://github.com/ALLFATHER-BV/wadamesh) Lua-capable radios.

![Mesh Cache UI Preview](preview.png)

> *Simulated `320×240` T-Deck Plus screens. All radar compass, sparkline, and schematic-map graphics are rendered procedurally inside `meshcache.lua` — no extra image files are required on your device.*

---

## Features & Tabs

Switch tabs using keyboard keys **`1`–`5`**, **`[` / `]`**, tapping the tab bar, or swiping left/right (on non-map tabs).

| Tab | What it does |
| --- | --- |
| **1. List** | Colour-coded cache roster sorted nearest-first (`[ ]` Trad, `[F]` green Found, `[X]` red DNF, `[M]` cyan Mesh-Cache, `[V]` purple Virtual Dead-Drop). Filter pills (`All` / `Todo` / `Found` / `Mesh`), **`+Add`**, chunked streaming **`Import`** (`.gpx`, `.loc`, or `.csv` parsed in 3 KB chunks across timer ticks so large files stay safely under the 100k opcode budget), **`Paste`** (`MGC:` catch-up), and **`Load 3 Demo Caches Nearby`** placed around your live GPS (or fallback ref indoors). |
| **2. Hunt** | Live **Compass Radar** with range rings, hot/cold outer proximity arc (`250 m → 5 m`), rotated `N/E/S/W` ring (`MAG` on boards with `wada.sys.compass()`, `COG` while walking `>= 1.5 km/h`, or `N-UP` when stationary), nearby cache blips, directional chevron, and pulsing **`GZ!`** rings inside `6 m`. Displays distance, true bearing/cardinal, GPS satellites + altitude, accelerating **`Beep:ON/OFF`** proximity tone (`< 40 m` / `18 m` / `8 m`), **`Hint`**, **`Log`**, and multi-cache stage cycling (`Stg`). |
| **3. Map** | Offline OSM/PMTiles map (`wada.map`) with live vector line, colour-coded cache pins, and linked multi-cache stage pins — plus an automatic **schematic radar fallback** when no map tiles are cached or on boards without `wada.map`. Toggle **`Tap:Pick`** (select nearest cache), **`Tap:+New`** (drop a pin to hide a cache), or **`Tap:Ref`** (move indoor reference pin). `Fit` (`f`), `+`/`-` (`i`/`o`), swipe/arrows pan. |
| **4. Info** | Cache code, type, status + `[OK]` badge, D/T/size, exact **DDM** coordinates (`lat_e6` / `lon_e6` 32-bit integer micro-degrees with `0.11 m` short-range precision, immune to single-precision float loss), word-wrapped description, **`ROT13`** hint toggle (`[square brackets]` stay literal per Geocaching spec), **Virtual GPS-Lock Dead Drop** automatic unlock inside radius, offline **`Verify`** salted codeword hash (`SHA-256` 12-hex or `FNV-1a` 8-hex), **`Log`** (appends Geocaching.com **`geocache_visits.txt`** + optional `FND`/`DNF` DM back to creator), **`Share`** (channel by name or DM), `+ Stage`, `Edit`, `Delete`. |
| **5. Tools** | **GPS Coordinate Averaging** (delta-accumulated exact micro-degree mean + `±m` spread up to 120 samples → save as cache), **Waypoint Projection** (`bearing` + `dist` → add stage or new cache), **Coord Parser (`DDM` / `DMS` / `DD`) & ROT13 Scratchpad**, **RF Foxhunt** (`on_packet` / `on_ping` RSSI/SNR meter bar + 32-bar colour-coded rolling sparkline + `Ping`), **Import GPX/LOC/CSV**, **Field Notes (`visits.txt`) viewer**, `Units` (`m/km` ↔ `ft/mi`), `Awake` (`keep_awake`), `Paste MGC:`, `Load Demo`, `Perms Help`. |

---

## Importing Geocaches & Exporting Field Notes

* **Import (`.gpx`, `.loc`, `.csv`):** Upload Groundspeak GPX exports (including CDATA, HTML entities, `<groundspeak:encoded_hints>`, and found `<sym>`), Geocaching.com `.loc` files, or `.csv` files into the app’s SD data folder via **[files.wadamesh.com](https://files.wadamesh.com/)** or a microSD reader, then tap **`Import`** inside the app.
* **Export Field Notes:** Every logged find/DNF appends a standard Geocaching.com CSV line to **`geocache_visits.txt`** in the app’s SD data folder (e.g. `MC4F2B,2026-12-05T14:22Z,Found it,"TFTC! Dry under moss."`), ready to upload to Geocaching.com Drafts / Field Notes.
* **Hardware note (T-Deck Plus):** The T-Deck Plus has **no magnetometer**, so heading switches automatically to **GPS Course-Over-Ground (`COG`)** while walking (`>= 1.5 km/h`) and cleanly falls back to **`N-UP`** when standing still. On boards with a hardware compass (`CAP_COMPASS`, e.g. ThinkNode M9), `MAG` is used automatically.

---

## Wire Protocol

All `MGC:` packets fit inside WADAMESH’s **180-character** limit (typically ~106 bytes for `ADD`):

| Message | Example | Meaning |
| --- | --- | --- |
| `MGC:<id>:ADD:<la6>,<lo6>:<type>:<D>/<T>:<sz>:<name>\|<hint>\|<hash>` | `MGC:MC4F2B:ADD:50715081,-1876735:L:25/30:R:Pine Ridge\|Ubyybj...\|a1ce08adb1a5` | Share cache (exact micro-degrees, ROT13 hint, optional salted codeword hash) |
| `MGC:<id>:VR:<la6>,<lo6>:<radm>:<name>\|<rot13_secret>` | `MGC:MC8R1G:VR:50721800,-1883200:25:West Cliff\|Frperg...` | Share Virtual GPS-Lock Dead Drop (unlocks within `<radm>` m) |
| `MGC:<id>:FND:<proof>:<note>` | `MGC:MC4F2B:FND:a1ce08adb1a5:FTF dry log!` | Claim find (`[OK]` if proof matches codeword hash, else `-`) |
| `MGC:<id>:DNF:<note>` | `MGC:MC4F2B:DNF:Searched stump 10m` | Report a Did Not Find |

Codeword hashes are salted as `"MGC:" .. id:lower() .. ":" .. word:upper()` using 12-hex SHA-256 (`wada.crypto`) or 8-hex 32-bit FNV-1a fallback.

---

## Permissions

* **Offline hunting, GPX/LOC/CSV import, map, field notes, GPS averaging & projection:** **None.**
* **LoRa `Share`, DM find logs, and Foxhunt `Ping`:** WADAMESH prompts for channel / DM permissions on first send (includes an in-app **`Perms Help`** screen pointing to **Settings → App permissions**).

---

## Installation (Side-Load on T-Deck Plus)

### Option A — Over USB-C (easiest, no SD card removal)
1. Connect your T-Deck Plus to a computer running **Chrome or Edge**.
2. Open **[files.wadamesh.com](https://files.wadamesh.com/)** *(requires WADAMESH `beta_96` or newer)*.
3. Navigate to **`/meshcomod/apps/`** on your SD card *(use `/apps/` only on boards without an SD card)*.
4. Upload **`meshcache.lua`** and **`meshcache.json`**. *(Do not copy `preview.png`, `README.md`, or `LICENSE` to the device.)*
5. Open the **App Drawer** on your T-Deck Plus — **Mesh Cache** appears immediately.

### Option B — MicroSD card reader
Copy **`meshcache.lua`** and **`meshcache.json`** directly into **`/meshcomod/apps/`** on your FAT32 microSD card *(not a bare `/apps/` folder at the root of the card)*.

---

## Quick Specs

| Property | Value |
| --- | --- |
| App ID / Version | `meshcache` · `v1.0` |
| Manifest Icon | `map` |
| Source Size | `64,356 B` (`meshcache.lua`) + `196 B` (`meshcache.json`) — fits under `65,536 B` `kMaxSrc` (`1,180 B` headroom) |
| Persistence | Up to 120 caches in `wada.fs` (`caches.txt`, 1.1 s debounce) + `geocache_visits.txt`; `wada.store` fallback (`mc1`–`mc6`, `< 192 B`/line) |
| Peak Lua Opcodes | `~9,500 / 100,000` per callback (verified streaming 17.9 KB / 20-cache GPX under Lua 5.4) |
| Target Displays | T-Deck Plus `320×240`, Heltec V4 `240×280`, T-Display P4 `800×480` (`ui.canvas` strictly `1..480`) & e-paper |

---

## Repository Layout

```text
wadamesh-meshcache/
├── meshcache.lua     # Single-file WADAMESH Lua 5.4 app (copy to device)
├── meshcache.json    # One-line WADAMESH manifest (copy to device)
├── preview.png       # Simulated UI contact sheet (docs only)
├── README.md
└── LICENSE           # GNU GPL v3.0
```

---

## Submitting to the Official WADAMESH App Store

1. Fork [`ALLFATHER-BV/wadamesh`](https://github.com/ALLFATHER-BV/wadamesh).
2. Copy `meshcache.lua` and `meshcache.json` to `deploy/apps/meshcache/1.0/`.
3. Add the entry to `deploy/apps/apps.json` and open a pull request:

```json
{"id":"meshcache","name":"Mesh Cache","ver":"1.0","desc":"Offline GPX/LOC geocaching with radar compass, offline map, field notes, LoRa Mesh-Cache sharing, dead drops, and foxhunt.","icon":"map"}
```

---

## License

Released under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
