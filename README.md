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

## Attribution

Speed-zone data © Transport for NSW, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
ZoneBeep is not affiliated with or endorsed by Transport for NSW.

These packs are for reference only. Always obey the speed limit shown on road signs.
