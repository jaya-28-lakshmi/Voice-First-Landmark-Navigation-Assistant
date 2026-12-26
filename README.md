# Landmark Voice – Voice-First Landmark Navigation Assistant (PROTOTYPE)

Find destinations in India by **speaking** the way people actually give directions — *"hospital near the railway station"*, *"Take me to Gandhipuram bus stand"* — with voice guidance in **English, Tamil, Hindi and Malayalam**. No API keys, no paid services.

> **Prototype notice:** not a certified navigation product. Do not rely on it as your only guide and never use the screen while driving.

## Run it (one command)
Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/).
```bash
docker compose up --build
```
Open **http://localhost:3000**. (`localhost` is a secure origin, so microphone and GPS prompts work.)

### Without Docker
```bash
npm install
npm run dev      # http://localhost:3000
```

## How to use
1. Allow location when asked (or continue with the labelled **demo location** in Coimbatore).
2. Tap the **mic**, say a destination (or type it), or tap a quick card.
3. Pick a result → compare **Fastest / Alternative / Simple route** → **Start navigation**.
4. Use **Next / Repeat / Stop**, or the voice-command button (say *next, repeat, stop, missed turn*).
5. Try **I missed my turn** for the rerouting demo.
6. Open ⚙ **Settings**: language, large text, high contrast, reduced animation, voice guidance, minimal-touch mode, wheelchair preference.

## What is real and what is simulated
| Feature | Status |
|---|---|
| Map tiles, geocoding (Nominatim), landmark search ("X near Y") | Real, free OpenStreetMap services |
| Routes, distance, duration, alternatives | Real via the **OSRM public demo server**; if it fails: **DEMO ESTIMATES** (straight-line based, dashed line, tagged) |
| Turn instructions | Generated from real OSRM steps when available; otherwise **SIMULATED** and labelled |
| Moving to the next instruction | Manual (buttons/voice). No live GPS tracking along the route |
| Rerouting | Missed turn is **simulated**; new route recalculated by OSRM when online, else demo |
| Wheelchair accessibility | **Preference only.** Routes are NOT verified accessible |
| Voice input | Browser Web Speech API (Chrome/Edge, needs internet). Text input always available |
| Voice output | Browser SpeechSynthesis. Tamil/Hindi/Malayalam need an installed device voice, otherwise text-only with a notice |
| Translations | UI + instructions translated; road/place names stay as in OpenStreetMap |

Public Nominatim/OSRM servers are rate-limited: fine for a demo, not for production.

## Structure
```
src/components/  Header, LocationCard, SearchPanel, QuickCards, PlaceList, RoutePanel, NavPanel, SettingsPanel, MapView
src/services/    geo.js (search + routing + fallbacks), speech.js (recognition + TTS)
src/hooks/       geolocation, online status, persisted settings
src/data/        i18n.js (4 languages), places.js (demo data)
src/styles/      app.css
```

## Hackathon checklist
- [x] Working prototype, >300 lines, Docker Compose, README
- [ ] Push to a **public GitHub repo**: `git init && git add . && git commit -m "Landmark Voice" && git remote add origin <url> && git push -u origin main`
- [ ] Record a **YouTube demo (<3 min)**
- [ ] Prepare the **pitch deck** (outline below)

## Demo video script (≈2:30)
0:00 Problem → 0:20 Say "Hospital near the railway station" → 0:50 Map + three route options, LIVE/DEMO labels → 1:20 Start navigation, spoken step, switch to Tamil → 1:50 "I missed my turn" → 2:05 Accessibility settings → 2:25 Safety disclaimer + roadmap.

## Pitch deck outline
1. **Problem** – incomplete addresses, landmark-based wayfinding, typing while riding is unsafe, language barriers.
2. **Solution** – speak a landmark, get a route and voice guidance in your language.
3. **Users** – delivery riders, auto/cab drivers, tourists, elderly, rural users, people with disabilities.
4. **Market / reach** – very large smartphone base in India, gig delivery and ride-hailing workforce; start with Tamil, Hindi, Malayalam.
5. **Technology** – React + Vite, Leaflet/OSM, Nominatim, OSRM, Web Speech + SpeechSynthesis, Docker.
6. **Dependencies & risks** – free public APIs (rate limits), browser speech support, device voices.
7. **Costs** – ₹0 for the prototype; production needs self-hosted OSRM/Nominatim or a paid provider.
8. **Fallbacks** – text input, demo places, DEMO ESTIMATE routes, demo location, offline notices.
9. **Launch plan** – pilot with riders/autos in one city → live GPS tracking, offline maps, community landmarks → more languages.
10. **Impact** – fewer wrong turns, safer hands-free use, inclusion for low-literacy and disabled users.

## Credits
Map data © OpenStreetMap contributors. Geocoding: Nominatim. Routing: OSRM demo server. Maps: Leaflet.

## v2 additions
- **A / B points:** the Start (A) and End (B) are always shown; tap *Change* to search a different start, or *Use my location*.
- **Location prompt:** asks for precise location when blocked or only approximate (e.g. ±200 km on desktops).
- **Travel modes:** Car, Two-wheeler, Bus, Train, Walk. Car and walk use the free FOSSGIS/OSRM routers; two-wheeler time is *estimated* from car routing.
- **Bus:** bus numbers, board/get-off stops and street names come from OpenStreetMap route data via Overpass. Direction of travel is checked, but data is volunteer-mapped and may be incomplete. Times are estimates.
- **Train:** nearest stations to start and destination, rough ride estimate, links to IRCTC/NTES.
- **Search by photo:** uses the photo's GPS tag if present, otherwise reads signboard text (English + Tamil) in the browser. It does not recognise landmarks from pictures alone.
- **Not available without paid/official feeds:** live bus/train availability, seat availability, real timetables.
