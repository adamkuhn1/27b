# 27B

[![CI](https://github.com/adamkuhn1/27b/actions/workflows/ci.yml/badge.svg)](https://github.com/adamkuhn1/27b/actions/workflows/ci.yml)

![Looking north from 432 Park Avenue, rendered by 27B with the camera about 270 m above the street: Central Park and the Upper East Side in Google Photorealistic 3D Tiles](docs/27b-hero.jpg)

*Requested as floor 85 of 432 Park Avenue. The camera is about 270 m up, but the
real floor 85 is near 390 m, so this is closer to the view from floor 59. See
[Limitations](#limitations).*

Pick one of five New York buildings and a floor, and 27B renders four
photogrammetric views of roughly what you'd see from that floor, one from each
side of the building.

## What it does

- Geocodes the address, looks up the building's footprint and height from
  NYC Open Data, and estimates how high a given floor is.
- Aims four cameras along the building's own facades (not compass points) and
  places them just outside the wall in each direction.
- Renders those four vantages with **Google Photorealistic 3D Tiles** —
  real photogrammetry of the real city, no generative or synthetic imagery.
- Supports five buildings: the Empire State Building, 432 Park Avenue, the San
  Remo, 1 Central Park West and the Brooklyn Tower, each for a range of upper
  floors. Any other address gets a plain "not supported yet".

## How it works

```
React / TypeScript / Cesium frontend
        ↓  POST /api/view-plan
Python / FastAPI planning API
        ↓
NYC GeoSearch + Open Data footprints, camera geometry
        ↓
Google Photorealistic 3D Tiles (rendered by the frontend)
```

The frontend handles the form, the Google Maps key, and the Cesium renderer.
The FastAPI backend (`backend/`) does everything upstream of a real camera
position: geocoding, address verification, the curated-building gate,
footprint lookup, and the geometry math. It never touches Google's imagery.
Every outcome of a well-formed request — success or a specific failure
reason — comes back as a typed Pydantic model (`backend/models.py`) with
status 200, not as an HTTP error code. Only a malformed request (bad JSON, an
address over 200 characters, a floor outside 1 to 130) gets FastAPI's
standard 422.

Locally the backend runs alongside the frontend dev server (see "Run
locally"). For deployment, `vercel.json` builds both into one Vercel project:
the Vite build is served statically and `api/index.py` serves the same
FastAPI app as a Python function at `/api/*`, so the frontend needs no API
host or CORS configuration.

## Technical highlights

- **Vertical-datum correction.** NYC's building-footprint elevations are
  NAVD88 orthometric heights; Cesium needs WGS84 ellipsoidal heights. The
  difference is about 32 m (ten floors) in NYC. `backend/geometry.py` applies
  a baked GEOID18 interpolation lattice to correct for it.
- **Facade-aligned cameras, not compass points.** A building's dominant wall
  orientation is recovered from its footprint edges (length-weighted
  `exp(4iθ)`, which is invariant to 90° rotation) — Manhattan's grid is ~29°
  off true north, and the four cameras aim along the building's own walls,
  not N/E/S/W. Footprints with no dominant orientation fall back to compass
  bearings, and the UI says so.
- **Address verification, not just geocoding.** NYC's GeoSearch API
  (Pelias) reports high confidence even on a fuzzy fallback match to a
  *different* building. The backend cross-checks the geocoder's own parsed
  query against the returned address (house number and street, before
  locality) and refuses anything that doesn't line up.
- **Curated coverage.** Google's mesh only looks photographic at long sight
  lines; an ordinary mid-block facade a few meters from the camera renders
  as melted texture. Rather than promise "any address," 27B ships five
  buildings and floor ranges that were rendered and visually checked in all
  four directions before being listed. That check was about image quality. It
  didn't catch the floor-height error described under Limitations.

## Run locally

Two processes — backend and frontend — run independently.

```sh
# Backend
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
pytest                        # unit tests, no live network

# Frontend (separate terminal)
npm install
cp .env.example .env.local    # optional — see below
npm run dev                   # http://localhost:5174, proxies /api to the backend
npm run build
npm test
npm run typecheck
```

`VITE_GOOGLE_MAPS_KEY` (a Google Maps Platform key with the Map Tiles API
enabled) gates only the final render. Everything else — geocoding, the
building lookup, the geometry, the full UI — works with no key; without one
the app shows an honest "imagery source not configured" state. Billing is
per render session (~$6/1,000 after a ~1,000/month free tier); the curated
building list keeps ordinary use well inside the free tier, and imagery is
never cached (Google's terms prohibit it, so a repeat lookup is a new render).

## Limitations

- **Mesh resolution ceiling.** Anything within ~50 m of the camera renders
  poorly — the provider's limit, not a tuning problem, and the reason the
  building list is curated rather than open-ended.
- **Cameras are too low, by a lot in the towers.** Every floor is assumed to be
  3.2 m high, with the eye 1.5 m above it. Real floors in these buildings are
  taller, and the error adds up with every floor:

  | Building and floor | 27B's camera | Better estimate | Too low by |
  |---|---|---|---|
  | 432 Park Avenue, floor 85 | 270 m | 394 m | 123 m |
  | The Brooklyn Tower, floor 73 | 232 m | 282 m | 50 m |
  | Empire State Building, floor 102 | 325 m | 375 m | 50 m |
  | 1 Central Park West, floor 44 | 139 m | 169 m | 30 m |
  | The San Remo, floor 27 | 85 m | 90 m | 6 m |

  Heights are above the street. The better estimate spaces the floors evenly
  below a known height near the top: the highest occupied floor for
  [432 Park](https://www.skyscrapercenter.com/building/432-park-avenue/13227),
  the [Brooklyn Tower](https://www.skyscrapercenter.com/building/the-brooklyn-tower/20684)
  and the [Empire State Building](https://www.skyscrapercenter.com/building/empire-state-building/261),
  the city's roof height and
  [floor count](https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-PLUTO-/64uk-42ks)
  for 1 Central Park West, and the tower roof in USGS lidar for the San Remo.
  One floor can be checked directly. The Empire State Building's
  [86th-floor observatory](https://www.esbnyc.com/sites/default/files/esb_fact_sheet_final.pdf)
  is 320 m up. 27B's camera for floor 86 is at 274 m, and the better estimate
  is 315 m.
- **Height-only framing.** The camera sits outside the facade at the
  estimated eye height; there's no per-floor lateral parallax.
- **Dataset quirks.** NYC Open Data roof heights are occasionally wrong
  (one record is off by nearly 3x), which is why candidates are verified
  by rendering, not by arithmetic alone.
- **No production deploy yet.** The Vercel configuration above is in place,
  but nothing is deployed, so both processes need to be run locally.
