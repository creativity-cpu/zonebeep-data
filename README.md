# ZoneBeep data packs

Speed-limit data packs downloaded by the ZoneBeep app at runtime. These are
**public government datasets** — no user location or personal data is ever
uploaded or stored here.

## Packs

| File | State | Size | Source | Licence | Data as of |
|---|---|---|---|---|---|
| `roads_NSW.bin` | New South Wales | 77.5 MB | Transport for NSW Speed Zones | CC BY 4.0 | 2025-06-25 |

## Format

Binary, little-endian. See `zonebeep-app/scripts/build_road_database.py` in the
main project for the encoder and `src/engine/roadDatabase.ts` for the decoder.

```
Header: 'ZR' + version u8 + stateCode u8 + cellSize f32 + cellCount u32 + segCount u32
Grid:   cellCount × (gridKey i32 + startIdx u32 + count u32)   sorted by gridKey
Segments: segCount × (lon1 i32, lat1 i32, lon2 i32, lat2 i32, speed u8, type u8)
Coordinates in micro-degrees (× 1e6).
```

## Update check (`catalog.json`)

The app checks for state-pack updates **once per app launch** (parallel with
startup, never blocking it; 8 s timeout; offline / missing / malformed catalog
is silently skipped — the app prefers missing a notice over showing a wrong one).

**Requirement:** whenever a new or updated state pack is published, the
**latest release** of this repository must also carry a `catalog.json` asset.
Without it, the app silently skips the check and users never see an update
notice.

File goes here:

```
https://github.com/creativity-cpu/zonebeep-data/releases/latest/download/catalog.json
```

Format (one entry per published state pack, `dataAsOf` must match the pack's
build date exactly as shown in Settings):

```json
{
  "packs": [
    { "stateCode": 1, "dataAsOf": "2025-06-25", "sizeBytes": 81234567 },
    { "stateCode": 2, "dataAsOf": "2026-10", "sizeBytes": 156789012 }
  ]
}
```

- `stateCode` — 1 NSW, 2 VIC, 3 QLD, 4 SA, 5 WA, 6 TAS, 7 NT, 8 ACT.
- `dataAsOf` — same string as the pack's `data as of` shown under each row in
  app Settings. The app prompts only when the remote date is strictly newer
  than the installed one.
- `sizeBytes` — total download size of that state's `.zb` pack; used for the
  estimated update-minutes shown to the user.

**Release checklist (per update):**

1. Build the new state pack(s) and upload `state_N.zb` to a release. Overwrite
   the same-named asset in the **same existing release tag** — do not create a
   new tag; the app has these URLs hard-coded.
2. Regenerate `catalog.json` listing **all** current packs (not just the new one).
3. Upload `catalog.json` to the release that is the **latest** release
   (re-publishing updates the `/releases/latest/download/` URL automatically).
4. Launch the app once and confirm the robot's right-ear green dot appears and
   the settings update row shows the new `dataAsOf`.

## Attribution

Speed-zone data © Transport for NSW, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
ZoneBeep is not affiliated with or endorsed by Transport for NSW.

These packs are for reference only. Always obey the speed limit shown on road signs.
