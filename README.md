# 🧭 Wanderer — Travel Animator

A single-file, no-backend travel animation web app. Plan a route, animate a vehicle along it, add stops with notes, export a video — all from one HTML file with zero dependencies to install.

---

## 🚀 Quick Start

```bash
# Clone or download
git clone <your-repo>

# Open with VS Code Live Server (recommended)
# Right-click travel-animator.html → "Open with Live Server"

# OR serve with any static server
npx serve .
python3 -m http.server 8080
```

> **Requires a live server** (not `file://`). Nominatim geocoding and OSRM routing use external APIs that need HTTP/HTTPS.

---

## 📁 File Structure

```
travel-animator.html   ← entire app (single file, ~77KB)
README.md
```

No build step. No npm. No backend.

---

## ✨ Features

### 🗺️ Route Planning
- **Search any place on Earth** — powered by Nominatim (OpenStreetMap) with Photon as fallback
- **Click-to-pin** — click directly on the map to set start or destination
- **Multiple stops** — add unlimited waypoints between start and end
- **Stop details** — each stop can have a custom note and emoji
- **Swap** start ↔ destination with one click
- **My Location** — uses browser GPS to set start point

### 🚗 Travel Modes

| Mode | Icon | Speed | Routing |
|------|------|-------|---------|
| Drive | 🚗 | 80 km/h | OSRM road network |
| Walk | 🚶 | 5 km/h | OSRM foot paths |
| Cycle | 🚴 | 20 km/h | OSRM cycling paths |
| Flight | ✈️ | 800 km/h | OSRM road network (user-configured) |
| Train | 🚆 | 120 km/h | OSRM road network |
| Bus | 🚌 | 60 km/h | OSRM road network |

Routing is fetched **leg by leg** (start→stop1, stop1→stop2, …, stopN→end) and stitched together — avoids OSRM waypoint truncation on long multi-stop routes.

### 🎞️ Animation
- Smooth interpolated movement along the route (Turf.js `along()`, 180m step resolution)
- **Vehicle follows road** — marker moves precisely along fetched route geometry
- Map **auto-pans** to keep vehicle centered every 4 frames
- **Trail effect** — route lights up behind the vehicle as it moves (same weight/color as the base route)
- **Speed control** — 1×, 2×, 5×, 10× (default: 2×)
- **Playback controls** — Play/Pause, Restart, Skip to End
- **Story popups** — flag emoji + place name appears above each waypoint as vehicle passes through
- **Zoom-in on play** — map zooms to start city (zoom 9) before animation begins

### 🎨 Route Color
- **8 preset swatches**: Red, Blue, Green, Amber, Purple, Cyan, Pink, Black
- **Custom color picker** — any hex color
- Color updates live — changes route line, trail, stop pin borders, city name labels, and story popups instantly, even during animation

### 📍 Map
- **Light mode** (default): OpenStreetMap standard tiles — cream terrain, green forests, blue water
- **Dark mode**: CartoDB dark tiles
- Toggle with 🌙/☀️ button (top-right)
- Map controls: Zoom In/Out, Fit Route to Screen, Theme Toggle
- **City labels on map**: country flag emoji + italic place name rendered above each pin
- **Start pin**: white circle with colored border (26px)
- **End pin**: same style as start
- **Stop pins**: slightly smaller (20px), same style
- **Vehicle marker**: large emoji (70px) with gentle floating animation

### 🎥 Video Export
1. Click **Export Video** in the Journey tab
2. Choose playback speed (1×, 2×, 5×, 10×)
3. Browser shows **"Share a tab"** dialog → select this tab
4. Route fits to screen, animation restarts and records automatically
5. When animation finishes → `.webm` file downloads

**What gets recorded**: only the map area (sidebar and UI are hidden during recording).

**Quality**: 20 Mbps bitrate, 60 fps, canvas resolution scaled by `devicePixelRatio` for sharp output on HiDPI/Retina screens.

> Works in Chrome and Edge on `localhost` or `https://`. Firefox does not support `getDisplayMedia` tab capture.

### 💾 Persistence
- **Auto-save on close** — last trip (route, stops, animation progress) saved to `localStorage`, restored on next load
- **Manual save** — name a trip and save it; accessible under the Saved tab
- **Share URL** — encodes trip (start, end, stops, mode, color) into a URL query parameter; paste to share with anyone

### 🛑 Stops Panel
- **Hide/Show panel** — collapse the stops list with "Hide ▲" button
- **Hide on map** — 👁 toggle hides stop pin markers from the map without affecting the route; story popups are also suppressed when hidden
- Stop list shows place name + optional note; empty state shows placeholder text

---

## 🧰 Tech Stack

| Layer | Library / Service |
|-------|------------------|
| Map rendering | [Leaflet.js](https://leafletjs.com/) 1.9.4 |
| Route geometry | [OSRM](https://project-osrm.org/) public API |
| Path interpolation | [Turf.js](https://turfjs.org/) 6.5.0 |
| Geocoding (primary) | [Nominatim](https://nominatim.openstreetmap.org/) (OpenStreetMap) |
| Geocoding (fallback) | [Photon](https://photon.komoot.io/) (Komoot) |
| Map tiles (light) | [OpenStreetMap](https://www.openstreetmap.org/) standard |
| Map tiles (dark) | [CartoDB Dark Matter](https://carto.com/basemaps/) |
| Video recording | Browser `MediaRecorder` API + `getDisplayMedia` |
| Fonts | Google Fonts — Playfair Display, DM Sans, DM Mono |

No frameworks. No bundler. Vanilla JS (ES5-compatible).

---

## 🔧 How It Works

### Geocoding Flow
```
User types ≥2 chars
  → Nominatim search (350ms debounce)
  → If no results → Photon fallback
  → Results cached in-memory for session
  → Dropdown shows primary name + secondary context (city, country)
```

### Routing Flow
```
Plan Route clicked
  → Split route into legs: [start → stop1], [stop1 → stop2], …, [stopN → end]
  → Fetch each leg from OSRM sequentially
  → Stitch coordinates (drop duplicate junction points)
  → Interpolate stitched polyline at 180m resolution (Turf.along)
  → Draw route: white halo (16px) + colored line (9px)
```

### Animation Loop
```
togglePlay()
  → Zoom map to start city
  → tick() → setTimeout(animFrame, 50ms) loop
  → animFrame():
      - Advance animIdx by speed × base_steps_per_frame
      - Move vehicle marker to new position
      - Pan map (every 4 frames)
      - Redraw trail (white halo + colored line up to current position)
      - Update progress bar + map HUD pills
      - Check proximity to waypoints → trigger story popup
      - If animIdx reaches end → showDone() + confetti
```

### Video Export Flow
```
startExport()
  → Speed picker modal
  → getDisplayMedia({ video: { frameRate: 60 } })  ← browser tab capture
  → Create cropCanvas (W×H × devicePixelRatio)
  → tabVideo receives stream
  → rAF loop: crop map region from tabVideo → cropCanvas
  → MediaRecorder records cropCanvas.captureStream(60)
  → Hide sidebar, map controls, mode indicator
  → fitRoute() → restartJourney() → setSpeed(chosen) → tick()
  → Poll animIdx every 150ms
  → On animation end: requestData() → stop() after 600ms
  → onstop: restore UI → Blob → URL.createObjectURL → auto-download
```

---

## ⚙️ Configuration & Customisation

### Change default route color
In the JS state object:
```js
var S = {
  ...
  routeColor: '#e8001c',  // ← change this
  ...
};
```

### Change default speed
```js
var S = {
  ...
  speed: 2,   // 1 | 2 | 5 | 10
  ...
};
```

### Change animation smoothness
```js
function interpolate(coords, stepM) {
  // stepM = meters between interpolated points (default: 180)
  // Lower = smoother but more CPU
}
```

### Add a travel mode
```js
var MODES = {
  ...
  motorcycle: { icon: '🏍️', label: 'Moto', speed: 100, osrm: 'driving' },
};
```
Then add a button in the HTML mode grid.

### Change OSRM endpoint
Replace the URL in `planRoute()`:
```js
var url = 'https://router.project-osrm.org/route/v1/' + cfg.osrm + '/...';
// Replace with your own OSRM instance:
var url = 'https://your-osrm.example.com/route/v1/' + cfg.osrm + '/...';
```

---

## 🌐 External API Usage

| API | Usage | Rate Limit | Key Required |
|-----|-------|-----------|--------------|
| OSRM (project-osrm.org) | Route geometry | Fair use | No |
| Nominatim (openstreetmap.org) | Geocoding search | 1 req/sec | No |
| Photon (komoot.io) | Geocoding fallback | Fair use | No |
| OpenStreetMap tiles | Map tiles (light) | Fair use | No |
| CartoDB tiles | Map tiles (dark) | Fair use | No |

All APIs are free and require no registration. Please respect their fair-use policies for production use — self-host OSRM and Nominatim for high-traffic deployments.

---

## 🐛 Known Limitations

- **Video export** requires Chrome or Edge (Firefox lacks tab `getDisplayMedia`)
- **OSRM public API** may be slow on very long multi-stop routes (sequential leg fetching)
- **Tile cross-origin restriction** means map tiles appear as solid color in canvas-based screen captures — the `getDisplayMedia` approach was chosen specifically to avoid this
- Flight mode uses OSRM driving routes (road network) by default per user configuration — not actual flight paths

---

## 📄 License

MIT — free to use, modify, and distribute.

---

*Built as part of the 30 Apps in 30 Days challenge — shipped fast, works great.*