# AGENTS.md

## What this is

A single-page **Streamlit** app (`streamlit_app.py`) that charts World Bank GDP data
from `data/gdp_data.csv`. No database, no backend service, no external credentials.

## Running it here (Base44 dev environment)

```bash
docker compose -f docker-compose.base44.yml up -d --build
```

- One service, `web`, running from the bind-mounted repo at `/app` with Streamlit's
  dev server + file watcher (`--server.runOnSave=true`, `--server.fileWatcherType=poll`).
  Editing `streamlit_app.py` reloads the page in the browser; no rebuild needed.
- Host port **3000** maps to the container's Streamlit port 8501.
- Dependencies come from `requirements.txt` and are installed into the image at
  build time only (`.base44/Dockerfile` copies just `requirements.txt`, never the
  source). Re-run the command above after changing `requirements.txt`.
- Health: `GET /_stcore/health` returns `ok` (Streamlit's built-in endpoint, used by
  the compose healthcheck).

## Quirks worth knowing

- CORS and XSRF protection are turned off in the compose command so the app works
  through the preview proxy's external hostname. This mirrors the repo's own
  `.devcontainer/devcontainer.json`, which already runs Streamlit with
  `--server.enableCORS false --server.enableXsrfProtection false`. The devcontainer's
  port 8501 is intentionally not used: the preview expects the web entry point on 3000.
- The app is a plain Streamlit script: a missing column or country code in the CSV
  surfaces as a runtime error in the browser, not at container startup. Check
  `docker compose -f docker-compose.base44.yml logs web` for the traceback.

## Verifying it works

1. `curl -s http://localhost:3000/_stcore/health` → `ok`
2. Open the preview: the page shows headers "GDP over time" and "GDP in 2022" with a
   line chart and country metric cards.
