# MichiganWaterAPI

The API behind CoastCast. Pulls alerts from the National Weather Service, buoy readings from NDBC, and E. coli water quality results for 54 Michigan beaches, combines them, and serves them to the frontend. Built with FastAPI and deployed on Render.

[View Frontend on GitHub](https://github.com/jaidenhenley/CoastCast-iOS)

## Stack

Python, FastAPI, HTTPX, asyncio, Render

## Endpoints

- `GET /beaches/{id}/details` returns buoy readings, active alerts, water quality, and a holiday flag for a single beach
- `GET /beaches/{id}/alerts` returns active alerts and water quality for a single beach
- `GET /nps/visitation` returns visitation for the Michigan national park units
- `GET /nps/visitation/{park_code}` returns visitation for one park

## Architecture

I built this as the backend of CoastCast.

**Data flow.** Each beach maps to a lake and a nearby NDBC buoy station. When `/beaches/{id}/details` gets called, the service uses `asyncio.gather` to pull active alerts and buoy readings at the same time, then adds water quality. Everything comes back and gets stitched into a single response so the frontend only has to make one call.

**NWS service.** Handles alerts. Each lake maps to a set of NWS marine zones, and the service fetches active alerts for those zones and keeps the ones that matter at a beach, like rip currents and high surf. Forecasts come from WeatherKit in the app.

**NDBC service.** Pulls buoy data for wave height, water temperature, and wind readings from the nearest station mapped to each beach.

**Water quality.** E. coli results come from the Water Quality Portal and are cached in memory for 24 hours.

**No database.** Nothing is stored beyond the in-memory water quality cache. Responses are assembled from the upstream APIs. The app is a passthrough that does the work of combining multiple sources so the frontend doesn't have to.

## Setup

```bash
git clone https://github.com/jaidenhenley/Python-MichiganWaterAPI.git
cd Python-MichiganWaterAPI
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`. Hit `/docs` for the auto-generated Swagger UI.

## Deployment

Deployed on Render. Ran into some issues during deployment like missing dependencies, uvicorn misconfiguration, a committed `.venv`, and a macOS case-sensitivity git issue with the `app/` folder. Worked through all of them.

## Developers

Jaiden Henley | [Portfolio](https://jaidenhenley.com) | [LinkedIn](https://www.linkedin.com/in/jaiden-henley) | [jaidenhenleydev@gmail.com](mailto:jaidenhenleydev@gmail.com)

George Clinkscales | [Portfolio](https://geoclink.github.io/portfolio/) | [LinkedIn](https://www.linkedin.com/in/george-clinkscales/) | [1lclink2@att.net](mailto:1lclink2@att.net)
