# CoolCamp

Find cold, **drivable** places to sleep tonight. Built for hot-weather vehicle
camping: pick your location, set a search radius and a "max temp at 10 pm"
threshold, and get a map of road-accessible points ranked by how cold they'll
be when you're trying to fall asleep.

Single file, no build, no API keys, no backend.

## How it works

1. **Location** — browser geolocation, an explicit "Pick on map" placement
   mode (tap to place a tentative pin, a pulsing "✓ Choose this location"
   confirms — stray map taps outside that mode do nothing), or
   `?lat=..&lon=..` URL params. The app *starts* in placement mode since the
   first move is always setting a location. Page-level double-tap zoom is
   disabled (`touch-action: manipulation` + viewport meta) so only the map
   zooms, like a native app.
2. **Temperature shading** — the moment a location is set, one coarse
   Open-Meteo grid (~100 points over the search area) renders as color
   shading so you can see *which direction* is cooler before searching.
   The tiles multiply-blend into the map (roads/labels stay readable under
   them) and the base map desaturates while shading is on, so temperature
   owns the hue space even with the land overlay active. Result dots scale
   down at wide zooms so they don't blanket the shading. Always on at load
   and re-shown whenever a location is set; the toggle hides it for the
   current session only.
3. **Drivable candidates** — queries the Overpass API (OpenStreetMap) for road
   geometry within the search area (`primary` through `track`), samples a
   point every ~800 m along each road, dedupes onto a ~1.3 km grid, capped at
   450 points. Cached in `localStorage` for 7 days per (location, radius).
4. **Weather** — batches all candidates to Open-Meteo (100 locations/request,
   free, no key) for hourly temps. Extracts **temp at 10 pm** (primary signal —
   what it feels like when you're setting up camp) and **overnight low**
   (22:00–08:00 min). Elevation comes back in the same response.
5. **Drive times for every candidate** — chunked OSRM table requests (free
   demo server, ~6 calls per search). OSRM assigns very slow speeds to
   `track` ways, so dirt-road times run conservative — treat "5h" as "long
   slow dirt road," not gospel.
6. **Unpaved-approach distance** — a way is unpaved if OSM's `surface` says
   so, or by default when it's a `track`. A multi-source Dijkstra over the
   unpaved road graph (seeded at every pavement junction, computed client-side
   from the Overpass data) gives each spot its **miles of dirt back to
   pavement** — the difference between "1 mi dirt" and "14 mi dirt".
7. **Target answer** — the slider sets a *target temp*, and the 🎯 card
   answers "what's the shortest drive that hits it?" (within 10 min of the
   fastest option, less dirt then colder wins the tie). When the area can't
   hit the target, the card says so and shows the coldest available instead.
8. **Quick picks** — for each drive-time bucket (15 min / 30 min / 1 h / 2 h /
   4 h), the coldest reachable spot (ties broken by less dirt); a bucket only
   shows if it beats the previous one by ≥2°. Tapping a bucket filters both
   the list and the map to that drive time (temp target intentionally ignored
   while drilling in — you're asking "what are my options within 30 min"),
   and re-frames the map to the reachable set. Tap again to clear.
9. **Full list** — spots meeting the target coldest-first (or everything in
   the tapped bucket) with elevation, drive time, dirt distance, Δ vs your
   location, and Google Maps directions links.
10. **Public land overlay** — toggleable BLM Surface Management Agency tile
   layer (BLM yellow, USFS green, NPS purple…) at full opacity under a
   multiply blend, over a **fully grayscale** base map: any color you see IS
   an agency color. Legend is built from the service's own swatches and can
   be hidden (✕) / reshown ("Legend" chip). Private land stays untinted.
   State persists. Leaflet's tile fade animation is disabled — it can stall
   mid-fade and leave overlay tiles stuck ~15% opacity, which made
   boundaries look randomly washed out.
11. **Pinned spots** — 📌 Pin from any spot's popup. Pins live in
   localStorage (max 12) and render on every page load with a fresh
   forecast and drive time from your current location — no search needed
   for the "should I go back to my spot tonight?" check. Pins draw as the
   same temp-colored bubbles as results (shared color scale) with a dark
   ring instead of white — they compete for attention by color like
   everything else, which is the mechanism: a pin fades 72 hours after it
   was last *viewed* (opening its popup renews the clock), so a pin that
   never earns another look expires on schedule.

## Reliability notes

- Overpass (roads) is the slow, rate-limited link: four public mirrors are
  tried in order, the query timeout is 150 s, and results cache for 7 days —
  but a first search at 50–60 mi can take minutes and occasionally fail
  outright. The search button spins with per-phase labels and the status
  line ticks elapsed seconds; the radius slider warns at ≥35 mi. On failure,
  wait a minute and retry.

## UI

- **Filters / List** segmented views in the panel header; the panel collapses
  to a slim summary bar (auto-collapses on phones after a search so the map
  gets the screen). Tapping a quick pick or list row zooms the map to that
  spot and pops its marker. Dots use a canvas renderer with 10px tap
  tolerance for fat fingers, and taps on them never fall through to the map.

## Running it

Open `index.html` in any browser — that's it. For phone use, either:

- serve it locally: `python3 -m http.server 8742` and open `http://<laptop-ip>:8742`
- or host the single file anywhere static (GitHub Pages, Netlify drop) and
  bookmark it. Geolocation requires https or localhost.

## Design notes / caveats

- **10 pm temp is the primary filter, not the overnight low** — cold air pools
  in valley floors overnight (inversions), so a valley bottom can post a lower
  0500 low than a bench that's far more comfortable at bedtime. The forecast
  model handles this; a naive lapse-rate calculation wouldn't.
- Forecasts are ~1 km model output — a specific canyon or north slope can
  differ. Treat dots as "go scout here," not gospel.
- Overpass public mirrors can be slow or rate-limit under load (two mirrors
  are tried). Road cache means repeat searches in the same area don't re-hit it.
- A dot on a road is not a legal campsite. v2 idea: overlay PAD-US public-land
  boundaries and USFS MVUM dispersed-camping road designations.

## v2 ideas

- USFS MVUM layer for dispersed-camping legality (the SMA overlay shows the
  manager, not whether dispersed camping is allowed on that road)
- Wind + precip in the popup (same Open-Meteo call, extra hourly variables)
- "Tomorrow night" toggle for planning a day ahead
- Max-dirt filter ("paved only" / "≤5 mi dirt")
- Shading tile-size normalization: shrinking the radius fetches smaller tiles
  that supersede only the area they cover, leaving a ring of larger stale
  tiles from the previous radius — valid data, odd look (cosmetic)
