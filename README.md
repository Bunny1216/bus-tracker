# City Bus Tracker (EEE 4518, Team 504)

Live city bus tracking. A bus unit (ESP32 + 4G modem + GPS) posts its position to a Django server, and a phone-friendly web map shows the bus moving along its route.

This repo holds the backend (Django API), the web map, the fake bus simulator and the route data.

## Folders

| Folder | What is in it |
|---|---|
| `backend/` | Django project: models, API, admin, tests |
| `web/` | The map page (Leaflet + OpenStreetMap), served by the backend at `/` |
| `data/` | `route.json` (route points) and `stops.json` (stops) |
| `tools/` | `fake_bus.py` simulator, `gpx_converter.html` |
| `docs/api.md` | API contract (what the bus unit must send) |

## Run it on your own computer (Windows)

You need Python 3.11 or newer.

```
cd backend
python -m venv venv
venv\Scripts\activate
python -m pip install -r ..\requirements.txt requests
copy .env.example .env
python manage.py migrate
python manage.py seed_data --show-key
python manage.py createsuperuser
python manage.py runserver
```

- `seed_data` loads the route and stops and creates `BUS-01`. It prints the bus API key.
- Open `http://127.0.0.1:8000/` for the map and `http://127.0.0.1:8000/admin` for the admin.
- In a second window (activate the venv again), start the simulated bus:

```
python ..\tools\fake_bus.py --key YOUR_BUS_API_KEY
```

The marker should start moving along the route.

## Tests

```
python manage.py test
```

Five tests check that a good post is stored, a wrong key is rejected (401), bad coordinates are rejected (400), speeds above 120 km/h are rejected, and positions far from the route are rejected.

## API in one minute

Full details are in `docs/api.md`.

- `POST /api/ingest/` with header `X-API-Key` and JSON `bus_id, lat, lng, speed, heading, fix_time`. Returns 201 when stored.
- `GET /api/buses/` returns the latest position of each bus, with `seconds_ago` and `delay_seconds`.
- `GET /api/routes/<id>/` returns the route path and the ordered stops.

`delay_seconds` is the server receive time minus the GPS `fix_time`. This is how end-to-end delay is measured.

## Settings

Settings come from environment variables (or `backend/.env` on your own computer). See `backend/.env.example`.

| Variable | Meaning |
|---|---|
| `DEBUG` | `1` for local development, `0` online |
| `SECRET_KEY` | Required when `DEBUG` is off. Keep it secret. |
| `ALLOWED_HOSTS` | Comma-separated host names |
| `DATABASE_URL` | PostgreSQL address online. Local runs use SQLite. |

Never commit `.env`, `db.sqlite3` or the `venv` folder. They are listed in `.gitignore`.

## Deploying online (Render)

The repo contains `build.sh` (build command) and `Procfile` (start command). Set `SECRET_KEY`, `DEBUG=0` and `DATABASE_URL` on the host. The build runs `seed_data`, which prints the bus API key in the build log.

## Team and credits

Team 504: Rafi Al Ahmed, Raiyan Samin, Fahad Turjo, Tahsin Rahat. Built following the EEE 4518 Bus Tracker Project Pack.
