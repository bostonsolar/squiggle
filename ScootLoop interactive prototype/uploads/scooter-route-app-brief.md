# Scooter Route Generator — Project Brief

## Concept
A personal web app (installable on iPhone as a PWA) that generates a different scooter route every time, built only from verified bike lanes, multi-use paths, and safe residential streets in the Greater Boston area. You pick a route style, it generates a route on the map, you can reroll for a different one, save the ones you like, and add stops along the way.

## Scope
- **Coverage area:** Greater Boston (Boston + surrounding towns — Newton, Brighton, Cambridge, Somerville, Brookline, etc.)
- **Audience:** just you, for now — no accounts, no multi-user considerations, no public exposure needed
- **Platform:** PWA (manifest + service worker so it installs to your home screen and runs full-screen like a native app)
- **Hosting:** Docker container(s) on Tower, reached over Tailscale — same pattern as Actual Budget

## Data Sources
| Source | What it gives you | Role |
|---|---|---|
| **MAPC LandLine** | Regional bike/trail network for the whole Metro Boston area, already combined from city/town data, DCR, MassDOT, and OSM | Primary source — the backbone of the route graph |
| **MassGIS Data Hub / MassDOT Bicycle Facility Inventory** | State's official bike facility inventory | Cross-check what's "officially" a bike lane |
| **Analyze Boston — Existing Bike Network** | City of Boston's own bike lane dataset | Supplement only — Boston's own docs say it's for information purposes, not routing, so don't rely on it alone |
| **OpenStreetMap** | Surface tags (paved/gravel/dirt), gap-filling where the official layers are thin | Powers the "flat, not too gravelly" filter, and covers streets the official datasets don't tag |
| **MassGIS elevation (DEM)** | Ground elevation grid | Optional — lets styles penalize hills for riders who want flat |

Plan: import these once into a local database on Tower rather than hitting live APIs for map data on every route request. Only the stop lookup needs a live call.

## App Flow — Screen by Screen

### 1. Home screen
- Large "Generate Route" button, front and center
- Style selector: horizontal row of style cards (icon + name), currently selected one highlighted
- Small map preview centered on your current location
- "Starting from: Current Location" field — tappable to override with a custom address/pin if you're not starting from where you are
- Distance chips (Short / Medium / Long) that nudge the style's default range without fully overriding it
- Corner icons for Saved Routes and Settings

### 2. Generating state
- Tap "Generate Route" → short loading state (roughly 1–3 seconds) while it runs the weighted pathfinding
- Simple progress animation, nothing fancy needed

### 3. Route result screen
- Full-screen map (Leaflet + OSM tiles), route drawn as a line, start point pinned
- Overlay card: distance, estimated ride time, style badge, rough surface breakdown (% bike lane / path / residential street)
- Bottom action bar, thumb-reachable:
  - **Reroll** — generate a different route, same style and starting point
  - **Save/Favorite**
  - **Add Stop** — opens the business search
  - **Start Ride** — switches into a "follow me" tracking view of your position on the route (turn-by-turn is a nice-to-have, not required for v1)
  - **Not this one** — small thumbs-down that tells the generator to avoid these specific segments next time

### 4. Add Stop flow
- Search bar (Google Places Autocomplete) — type a name or category ("coffee", "bagels")
- Results list, each showing distance off-route
- Tap a result → it's inserted into the route; map recalculates and redraws around it
- Multiple stops allowed; drag to reorder, or auto-optimize order (see mechanics below)
- Swipe or tap X to remove a stop

### 5. Saved Routes screen
- List (or map toggle) of saved routes — name, style badge, distance, date saved
- Tap → loads the *exact same path* (not a new draw)
- "Regenerate similar" option — same style/start, new random draw, for "another one like this"
- Delete/unfavorite

### 6. Settings screen
- Default start location, if you don't always want live GPS
- Acceptable surface types (paved only vs. paved + hardpack)
- Units (mi/km)
- Default distance ranges per style, if you want to retune them after riding a few
- Average speed assumption (used to estimate ride time)
- Clear saved routes / reset preferences

## Route Generation — Detailed Mechanics
1. **Start point** — live GPS, or a manually set override.
2. **Shape** — determined by style: loop (different path out and back), out-and-back (same path reversed), or multi-stop (errand crawl).
3. **Target distance** — pulled from the style's default range, narrowed by any Home-screen override.
4. **Pick a random bearing** — for a loop/out-and-back, the generator needs a "far point" roughly half the target distance away, in a randomly chosen direction from the start. This is where the actual randomness lives — different bearing, different route, even with identical style and distance.
5. **Weighted pathfinding to that point** — a Dijkstra/A*-style search over the imported network, where each edge's cost is its real distance × a penalty multiplier based on style fit (a waterfront-tagged segment might get a 0.5x multiplier for Waterfront Wander; a busy arterial with no bike lane might get 5x, so it's avoided unless there's no other way through).
6. **Loops need a different way back** — after reaching the far point, the return path re-runs the search with the outbound edges heavily penalized, forcing a different route home instead of a simple retrace.
7. **Out-and-back** skips that step — same path, reversed. Fine for styles where doubling back doesn't matter.
8. **Multi-stop (Errand Crawl)** — with only 2–4 stops, it's cheap to brute-force every stop ordering and pick the lowest total weighted distance, rather than needing a real solver.
9. **Snap to real geometry** — the final route follows actual path/street shapes, not straight lines between points.
10. **Package the result** — total distance, estimated time (distance ÷ your set average speed), and the line to draw.
11. **Reroll** — same process, new random bearing, with the just-shown route's edges given a temporary penalty so you don't get a near-duplicate.
12. **"Not this one" feedback** — flagged edges get a lasting penalty in your local preferences, so the generator learns to avoid stretches you didn't like without needing any account or server-side model.

## Route Styles
| Style | Shape | Distance target | Weighting rules |
|---|---|---|---|
| **Waterfront Wander** | Loop or out-and-back | 3–7 mi | Boost segments near rivers/harbor (Charles River Esplanade, Muddy River, Harborwalk); prefer multi-use paths over painted lanes |
| **Neighborhood Loop** | Loop | 2–5 mi | Boost quiet residential streets; minimize arterial crossings; avoid stroads |
| **Path & Trail** | Loop or out-and-back | 2–6 mi | Exclude anything not tagged paved/hardpack; boost dedicated multi-use paths and rail trails; penalize grade if elevation data is in use |
| **Errand/Coffee Crawl** | Point-to-point or loop | Varies with stops | Visits added stops in an efficient order while still preferring bike lanes between them |
| **Long Cruiser** | Loop or out-and-back | 8–15 mi | Scenic priority over shortest path; boosts parks, waterfront, low-traffic roads even if longer |
| **Quick Loop** | Loop | 1–3 mi | Small radius from start, minimal complexity — good for a short break |

## Additional Ideas Worth Considering
- **Elevation-awareness** — MassGIS publishes elevation data; tagging edges with grade lets "Path & Trail" genuinely avoid hills rather than just avoiding unpaved surfaces.
- **Local learning from feedback** — the "Not this one" flag downweights specific segments over time, all stored locally, no account needed.
- **Offline tile caching** — cache map tiles for a generated route so it still works if you lose signal mid-ride.
- **GPX export** — export a saved route as a GPX file in case you ever want it in another app or device.
- **"Follow me" tracking** — live position shown moving along the route while riding — a later-phase nice-to-have, not required for v1.

## Tech Stack
- **Frontend:** PWA — Leaflet for map rendering over OSM tiles (free, no API cost, pairs naturally with OSM-sourced data)
- **Backend:** small service in a Docker container on Tower, holds the imported bike network and handles route generation
- **Database:** PostGIS (Postgres + geo extensions) — natural fit for network/geometry data
- **Routing engine:** self-hosted OSRM/GraphHopper doing shortest-path over your weighted graph, or a simpler custom weighted-graph approach for v1
- **External API:** Google Places, used only for the stop lookup feature
- **Access:** Tailscale, matching your existing homelab setup

## Build Phasing
1. **Phase 1:** Import Greater Boston bike network data into PostGIS; basic generator with 2–3 styles (Neighborhood Loop, Path & Trail, Waterfront Wander); simple PWA that requests and displays a route on a map. No stops, no favorites yet.
2. **Phase 2:** Save/favorite routes; Saved Routes screen.
3. **Phase 3:** Stops via Google Places; multi-stop ordering.
4. **Phase 4:** Remaining styles; "Not this one" feedback loop; Settings screen; elevation-awareness.
5. **Phase 5 (later):** Offline caching, GPX export, live "follow me" tracking.

## Open Questions
- Turn-by-turn navigation, or just a "follow me" dot on the line — which matters more to you for v1?
- Any preference between Leaflet and another map renderer?
- Should routes avoid specific river crossings/bridges, or is that not a real concern in your area?
- Default average speed assumption for time estimates — what's realistic for your scooter?
- Any default distance tweaks per style once you've tried a few rides?
