# Soul Winner — maintainer notes

Door-to-door evangelism map for the church's soul-winning teams: log visits on a live map, see where teams have been, find each other, and print follow-up lists.
Lives at `fbckjv.app/SoulWinning/` (GitHub Pages under the FBCKJV org).

**This file is for maintaining our church's copy.** Other churches get `generic/` and `soul-winner-generic.zip`, whose `CLAUDE.md` is a setup guide built from `tools/generic-CLAUDE.md`.

## Layout
| Path | What it is |
|---|---|
| `index.html` | The map app (~3,600 lines) |
| `report.html` | Reports and follow-up lists (summary, timeline, streets, follow-ups) |
| `sw.js` | Offline shell + map-tile cache |
| `manifest.json`, icons | PWA install |
| `generic/`, `soul-winner-generic.zip` | Church-neutral copy with the Firebase config blanked. **Built, never hand-edited** |
| `tools/make_generic.py` | Rebuilds `generic/` and the zip |
| `docs/demo/` | Screenshots, demo GIF and video (sample data only) |

## Finding your way in index.html
- **Lines ~100–2000 are inlined, minified libraries**: Leaflet's CSS, Leaflet 1.9.4, simpleheat + Leaflet.heat, and Firebase 9.22.2 compat (app, auth, database). They're inlined so the app works offline in the field. **Never edit them, and keep grep output short there** (`grep -n … | cut -c1-150`), because single lines run to hundreds of KB.
- The app's own code starts after them. Find sections by banner:
  ```
  grep -n '^/\* ══\|^/\* ──' index.html | cut -c1-80
  ```
  Then read the title on the next line: CHURCH CONFIG, TEAM CONFIG, OUTCOME OPTIONS, OUTCOME COLORS, FIREBASE CONFIG, APP STATE, FIREBASE INITIALIZATION / DATA SUBSCRIPTION, LEAFLET MAP SETUP, MARKERS, TEAM BEACONS, LIVE TEAM LOCATION, HEATMAP, FILTER, STATS, GPS, LOGGING A VISIT, DELETE A VISIT, OFFLINE QUEUE, LOCAL PERSISTENCE, EXPORT / IMPORT, CLEAR ALL DATA, … FIREBASE SETUP (in-app config editor), WELCOME SCREEN, EVENT WIRING, ADDRESS SEARCH (Nominatim), MAP TAP, PIN COLOR MODE.
- Church settings are at the top of the app code: `CHURCH_CONFIG` (map center, zoom, name), `TEAMS`, outcome options and colors, `FIREBASE_CONFIG_DEFAULT`.
- `report.html` loads Leaflet and Firebase from CDNs instead (it's used online), and has its own fallback Firebase config. **A config change goes in both files.**

## Data
- **Firebase Realtime Database** with **anonymous auth**. Nodes: `visits`, `beacons`, `live`, `congregation`. The rules (in the README, Step 5) allow any signed-in device. A new node needs a rules entry, and Chris must publish it in the Firebase console.
- `localStorage` keys start with `sw_`: `sw_visits`, `sw_offline_queue`, `sw_last_team`, `sw_live_share`, `sw_church_name`, `sw_firebase_config`, `sw_welcomed`.
- **Offline first**: visits made without signal go into `sw_offline_queue` and sync when back online. Never drop or overwrite queued visits; a door knocked in a dead zone must still count.
- Live location is shared only while a teammate turns it on. Keep it opt-in.
- Visits hold addresses and notes about real households. Don't add tracking, analytics, or anything that sends visit data anywhere but our own Firebase.

## Map
- OpenStreetMap tiles (free, no key). Respect OSM's tile policy: no bulk pre-fetching.
- Address search uses Nominatim (free). Keep requests user-triggered and light.

## Service worker
- `CACHE_VERSION = 'sw-v1'` has never been raised. **Raise it on every deploy from now on** (`sw-v2`, …) so phones drop old shells. Never rename `TILE_CACHE` (`map-tiles-v1`) casually; it holds the cached map.
- App shell is network-first; tiles are cache-first; Firebase and CDN requests go straight to the network.

## Releases
1. Raise `CACHE_VERSION` in `sw.js`.
2. Change both `index.html` and `report.html` if the shared config or data shape changed.
3. Run `python3 tools/make_generic.py` and commit `generic/` and the zip, so the download stays current. Our Firebase config must never end up in `generic/`.
4. Try it on a phone outdoors-style: GPS on, then airplane mode, log a visit, back online, confirm it synced.
