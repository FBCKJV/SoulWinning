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

## Keeping token use down
- **Never read `index.html` whole.** Grep for the banner, then read only that section's line range. The same goes for `generic/` and the zip: they're build output, so read `tools/make_generic.py` instead.
- **Read exact text yourself before editing.** Don't edit from a subagent's summary; summaries drop the detail an edit needs. Delegate only broad searches where the conclusion is enough.
- **One task per chat.** When the work turns to something unrelated, suggest Chris start fresh with `/clear`; mid-task, `/compact` is fine. Project knowledge belongs here in CLAUDE.md, not in a long chat.
- **Screenshots only you look at:** take them at `deviceScaleFactor: 1` and only of the part you need.
- **No token-saving add-ons** (hooks, plugins, keep-warm pings, model routers) without rule 8's review: they see everything Claude reads, including visit data.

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

## Chris's standing rules
1. **Never make me splice code.** In Claude Code, edit the files in place yourself. When I have to paste code somewhere by hand (the Apps Script editor, a chat answer), give me the complete updated file. No snippets, no "find X and replace with Y". Hand-splicing causes syntax errors.
2. **HTML lessons and decks are delivered as a single downloadable `.html` file**, not a hosted link.
3. **KJV only.** Scripture text is always the King James Version, verbatim. Never paraphrase it, modernize it, or substitute another translation, and never "correct" its spelling or archaic forms.
4. **No paid services or subscriptions** unless I ask for them. Prefer free tiers: GitHub Pages, Firebase free tier, Cloudflare R2, Google Apps Script.
5. **Ask before anything destructive or public**: force pushes, deleting files or branches, overwriting a Firebase database, or changing a live domain.
6. **Smallest change that fully solves it.** Don't refactor, rename, or restyle code I didn't ask about.
7. **Never commit secrets.** API keys, service-account JSON, and tokens go in local, untracked config.
8. **Ask before installing any skill or plugin.** When find-skills (or anything else) turns up a skill, show me its source, install count, and what its SKILL.md and any scripts do, then wait for my yes. Never install with `-y` on your own.
