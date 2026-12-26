# ✝ Soul Winner — Door-to-Door Evangelism Map PWA

A free, open-source Progressive Web App for church soul-winning teams.
Track door-to-door visits on a live map, sync across all team devices in real time,
and see at a glance where your teams have been.

<p align="center">
  <a href="docs/demo/soulwinner-demo.mp4">
    <img src="docs/demo/demo-preview.gif" width="300" alt="Soul Winner in use: tapping visit pins, then logging a salvation at the door">
  </a>
</p>

<p align="center">
  <b><a href="docs/demo/soulwinner-demo.mp4">▶ Watch the full demo video (75 sec)</a></b><br>
  <sub>A mock Saturday trip: 3 teams, 100 doors, 10 salvations. More screenshots in <a href="docs/demo/">docs/demo</a>.</sub>
</p>

> **Setting this up for your church?** Download **[soul-winner-generic.zip](soul-winner-generic.zip)** (click it, then the download button). It includes a `CLAUDE.md` guide: give it to Claude and it will walk you through the whole setup. Or follow the [Quick Setup](#quick-setup-15-minutes) below yourself.
> Don't use the `index.html` / `report.html` in the top folder of this repo: they're connected to our church's database.

---

## Features

- 📍 **One-tap visit logging** at your GPS location
- 🗺️ **Real-time map** showing all team visits across all devices
- 🌡️ **Heatmap layer** revealing coverage density at a glance
- 👥 **Multi-team support** with color-coded markers per team
- 📍 **"You are here" dot** — an always-on local GPS marker (with accuracy ring) so you can see where you stand relative to the houses around you
- 📡 **Live team location** — broadcast where you are in real time as your team letter (A, B, C…) so teams can find each other at a glance
- 🙌 **Born-again believer marker** — flag homes of existing believers with a distinct teal cross so they stand out from visit dots
- 🔍 **Filter by team** using the chip bar on the map
- 📊 **Stats bar** — total visits, today's count, per-team breakdown
- 📴 **Full offline mode** — visits are queued and auto-synced when back online
- 📤 **JSON export/import** for backup and cross-device data
- 🗺️ **OpenStreetMap basemap** — free, no API key, and stays crisp down to house level
- 📲 **Installable PWA** — add to home screen, works like a native app

---

## Quick Setup (15 minutes)

### Step 1 — Get the Files

Download **[soul-winner-generic.zip](soul-winner-generic.zip)** (click it, then the download button) and unzip it. You'll get a `soul-winner` folder with everything you need:

```
soul-winner/
├── CLAUDE.md       ← setup guide: hand this to Claude
├── index.html      ← the app
├── report.html     ← reports & follow-up lists
├── sw.js           ← offline support
├── manifest.json   ← lets phones install it
└── icon-*.png, apple-touch-icon.png
```

> 🤖 **Easiest way: let Claude walk you through it.** Open the `soul-winner` folder in [Claude Code](https://claude.com/claude-code) and say *"help me set this up"*, or attach `CLAUDE.md` to a chat at [claude.ai](https://claude.ai). Claude takes you through Firebase, your church's settings and putting the app online, one step at a time. The steps below are the same process if you'd rather do it yourself.

The same files are also in the [`generic/`](generic/) folder of this repo.

> ⚠️ Use the **generic** files, not the `index.html` / `report.html` in the top folder of this repo. Those are wired to our church's Firebase database, and your visits would end up there.

---

### Step 2 — Create a Firebase Project (free)

1. Go to **https://console.firebase.google.com**
2. Click **"Add project"** → name it (e.g. `grace-soulwinner`) → Create
3. Disable Google Analytics when asked (not needed)

---

### Step 3 — Enable Realtime Database

1. In the left sidebar → **Build → Realtime Database**
2. Click **"Create Database"**
3. Choose your nearest region
4. Start in **"Test mode"** (we'll secure it in Step 5)
5. Copy the database URL — it looks like:
   `https://YOUR-PROJECT-default-rtdb.firebaseio.com`

---

### Step 4 — Enable Anonymous Authentication

1. Sidebar → **Build → Authentication → Get started**
2. Click **"Sign-in method"** tab
3. Enable **Anonymous** → Save

This lets each phone/device get a unique ID without any login form.

---

### Step 5 — Set Security Rules

In Realtime Database → **Rules** tab, replace everything with the contents of [`database.rules.json`](database.rules.json) (the same rules are shown here):

```json
{
  "rules": {
    "visits": {
      ".read": "auth != null",
      "$visitId": {
        ".write": "auth != null",
        ".validate": "newData.hasChildren(['id', 'lat', 'lng', 'timestamp']) && newData.child('id').val() === $visitId",
        "id":        { ".validate": "newData.isString() && newData.val().matches(/^[A-Za-z0-9_-]{1,64}$/)" },
        "lat":       { ".validate": "newData.isNumber() && newData.val() >= -90 && newData.val() <= 90" },
        "lng":       { ".validate": "newData.isNumber() && newData.val() >= -180 && newData.val() <= 180" },
        "timestamp": { ".validate": "newData.isNumber()" },
        "notes":     { ".validate": "newData.isString() && newData.val().length <= 2000" },
        "team":      { ".validate": "newData.isString() && newData.val().matches(/^[A-Za-z0-9 _-]{1,32}$/)" },
        "userId":    { ".validate": "newData.isString() && newData.val().length <= 128" }
      }
    },
    "beacons": {
      ".read": "auth != null",
      "$teamId": {
        ".write": "auth != null",
        ".validate": "newData.hasChildren(['team', 'lat', 'lng', 'timestamp']) && newData.child('team').val() === $teamId",
        "team":      { ".validate": "newData.isString() && newData.val().matches(/^[A-Za-z0-9 _-]{1,32}$/)" },
        "lat":       { ".validate": "newData.isNumber() && newData.val() >= -90 && newData.val() <= 90" },
        "lng":       { ".validate": "newData.isNumber() && newData.val() >= -180 && newData.val() <= 180" },
        "timestamp": { ".validate": "newData.isNumber()" },
        "userId":    { ".validate": "newData.isString() && newData.val().length <= 128" }
      }
    },
    "live": {
      ".read": "auth != null",
      "$uid": {
        ".write": "auth != null && auth.uid === $uid",
        ".validate": "newData.hasChildren(['lat', 'lng', 'timestamp', 'userId']) && newData.child('userId').val() === $uid",
        "team":      { ".validate": "newData.isString() && newData.val().matches(/^[A-Za-z0-9 _-]{1,32}$/)" },
        "lat":       { ".validate": "newData.isNumber() && newData.val() >= -90 && newData.val() <= 90" },
        "lng":       { ".validate": "newData.isNumber() && newData.val() >= -180 && newData.val() <= 180" },
        "timestamp": { ".validate": "newData.isNumber()" },
        "userId":    { ".validate": "newData.isString()" }
      }
    },
    "congregation": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

Click **Publish**.

What these rules do:
- Only devices signed in through the app (anonymous sign-in counts) can read or write.
- Each visit, beacon and live location must have the right shape: numeric coordinates, a plain team id, notes under 2,000 characters. This stops junk or harmful data from reaching other phones.
- Nobody can delete or overwrite a whole node (all visits at once) from the app or anywhere else. Visits are written and deleted one at a time.
- A phone can only write or remove its **own** live location.

What they don't do: anonymous sign-in is open to anyone who has your app's public Firebase config, so someone determined could still sign in and **read** the visits. Keep notes brief and respectful, as if they could be seen.

---

### Step 6 — Get Your Firebase Config

1. Click the ⚙️ gear icon → **Project settings**
2. Scroll to **"Your apps"** section → click **"</>"** to add a web app
3. App nickname: `soul-winner-web` → **Register app**
4. You'll see a `firebaseConfig` object — copy the values

---

### Step 7 — Add Your Config to the App

**Option A — Edit the HTML file directly** (best for permanent deployment):

Open `index.html` and find `FIREBASE_CONFIG_DEFAULT` (search for it). Replace the empty strings with your values:

```javascript
const FIREBASE_CONFIG_DEFAULT = {
  apiKey:      "AIzaSyABC...",
  authDomain:  "grace-soulwinner.firebaseapp.com",
  databaseURL: "https://grace-soulwinner-default-rtdb.firebaseio.com",
  projectId:   "grace-soulwinner",
  appId:       "1:123456789:web:abc123def456",
};
```

Then do the same in `report.html`: search for `Fallback` and fill in the same five values. (The report page also picks up the config from the main app on the same phone, but filling it in here makes it work everywhere.)

**Option B — Use the in-app config editor** (no code editing):

Open the app → tap ☰ → **Firebase Setup** → paste your values → Save & Connect.
Config is stored in the browser's localStorage. Good for testing, but Option A is preferred for permanent installs.

---

### Step 8 — Customize for Your Church

Open `index.html` and search for these config sections:

**`CHURCH_CONFIG`** — Set your map starting location:
```javascript
const CHURCH_CONFIG = {
  defaultCenter: [41.7958, -71.5301], // ← Your church's lat/lng
  defaultZoom: 13,
  defaultName: 'Grace Baptist',       // ← Your church name
};
```

Find your lat/lng at: https://www.latlong.net/

**`TEAMS`** — Add/rename/remove teams:
```javascript
const TEAMS = [
  { id: 'team-a', label: 'Team A', color: '#f59e0b' },
  { id: 'team-b', label: 'Team B', color: '#3b82f6' },
  // Add as many as you need!
  { id: 'pastor', label: 'Pastor\'s Team', color: '#22c55e' },
];
```

**`OUTCOMES`** — Customize the quick-select visit outcomes:
```javascript
const OUTCOMES = [
  { id: 'gospel',  emoji: '✝️', label: 'Gospel shared' },
  // Add any outcome types relevant to your ministry
];
```

---

### Step 9 — Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `church-soulwinner`)
2. Upload everything from the `soul-winner` folder: `index.html`, `report.html`, `sw.js`, `manifest.json` and the icon images
3. Go to **Settings → Pages**
4. Source: **"Deploy from a branch"** → Branch: `main` → Folder: `/ (root)`
5. Click Save — your app will be live at:
   **`https://YOURUSERNAME.github.io/church-soulwinner/`**

Share that URL with your soul-winning teams. Each person:
1. Opens the URL in their browser
2. Taps **"Add to Home Screen"** (iOS: Share → Add to Home Screen; Android: browser menu → Install)
3. The app installs like a native app — works offline too

---

## How It Works for Teams

Each team member:
1. Opens the app on their phone
2. Selects their team from the dropdown
3. Walks to a door, knocks
4. After visiting, taps the **amber 📍 button**
5. Chooses an outcome (Gospel shared, Left tract, Not home, etc.)
6. Optionally adds a note → **Save Visit**

The visit appears instantly on everyone's map. Teams can see where others have been and avoid doubling up streets.

---

## Sharing with Another Church

Each church needs their own Firebase project (Steps 2–6 above). The free Firebase Spark plan supports:
- 1 GB stored data (plenty for years of visits)
- 10 GB/month data transfer
- 100 simultaneous connections

Steps for another church:
1. Create their own Firebase project
2. Download [soul-winner-generic.zip](soul-winner-generic.zip) (not the top-level files, which hold our config)
3. Add their own Firebase config (Step 7, Option A or B)
4. Change `CHURCH_CONFIG.defaultCenter` to their town
5. Deploy to their own GitHub Pages or any static host

Their data stays completely separate from yours.

---

## File Structure

```
SoulWinning/
├── index.html                ← The live app for our church (has our Firebase config)
├── report.html               ← Reports page for our church (has our Firebase config)
├── sw.js                     ← Service worker (offline + tile caching)
├── manifest.json             ← PWA install manifest
├── generic/                  ← Same app with the Firebase config blanked: start here
├── soul-winner-generic.zip   ← generic/ zipped for one-click download
├── tools/make_generic.py     ← Rebuilds generic/ and the zip
├── tools/generic-CLAUDE.md   ← Source of the CLAUDE.md setup guide in the download
├── docs/demo/                ← Demo video and screenshots
└── README.md                 ← This file
```

**For maintainers:** after changing `index.html` or `report.html`, run `python3 tools/make_generic.py` and commit the updated `generic/` folder and zip, so the download stays current. The script stops with an error if a real Firebase key or database URL would end up in the generic copy.

---

## Data Structure (Firebase)

```json
{
  "visits": {
    "VISIT_ID": {
      "id":        "abc123",
      "lat":       41.7958,
      "lng":       -71.5301,
      "timestamp": 1719158400000,
      "notes":     "Gospel shared · Family asked for follow-up",
      "team":      "team-a",
      "userId":    "firebase-anon-uid"
    }
  }
}
```

---

## Privacy Notes

- No email, name, or personal information is ever collected
- Anonymous Firebase authentication assigns a random device ID only
- GPS coordinates are only stored at the moment you tap "Log Visit"
- Your Firebase database requires sign-in through the app, and the rules block bulk deletes and malformed data (see Step 5 for what they don't cover)
- All data can be exported and deleted at any time

---

## Troubleshooting

**Map is blank / no tiles**
→ Check your internet connection. If offline, the map shows cached tiles from previous sessions.

**"Firebase auth failed"**
→ Double-check your `databaseURL` and `apiKey` values. Ensure Anonymous Auth is enabled in your Firebase console.

**GPS not working on iPhone**
→ iOS requires HTTPS for location access. GitHub Pages uses HTTPS automatically. If testing locally, use `localhost`.

**Visits not syncing**
→ Check the sync badge (top-right). If it shows "Offline", you have no internet connection. Visits are queued and will sync automatically when you're back online.

**"Storage full" toast**
→ The app auto-trims the oldest 25% of locally cached visits to free space. All data remains in Firebase. Export a backup first if concerned.

---

## License

MIT License — free to use, modify, and share for any ministry purpose.

Built with ❤️ for the local church.
