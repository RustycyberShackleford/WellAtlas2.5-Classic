# WellAtlas 2.5 Classic

**2.0 visual style** + upgraded features:
- Map is the homepage with a **search bar** (search site name or job #).
- **Add Site via Map** (2.0-style) and **Add Site (form)**.
- Customers → Sites → Jobs, with delete/restore and a Deleted tab.
- **Near Me** button centers on your location.
- **Auto-seed** demo data only when DB is empty (5 presidents × 10 sites each × 4 jobs per site).
- SQLite local DB (`wellatlas.db`).

## Deploy
- Build: `pip install -r requirements.txt`
- Start: `gunicorn app:app` (Procfile already set)
- Python: pinned to 3.12 in `runtime.txt`

Optional env:
- `MAPTILER_KEY` (satellite basemap). If missing, OpenStreetMap is used.
- `FLASK_SECRET_KEY` (any random string).
