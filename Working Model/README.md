# Cloud Server Workload Dashboard

Local React + Vite dashboard and FastAPI service for importing workload measurements from a ZIP of CSV files. Imported datasets are stored in SQLite and are the only source used by the dashboard. AWS and simulated data are not connected.

## Features

- Upload one ZIP archive; all contained CSV files are parsed with Pandas.
- Keep original CSV filenames as trace identifiers unless a CSV contains an explicit server/host/VM/instance ID column.
- Preserve source columns with each imported measurement and retain missing measurements as unavailable.
- Keep imported records and the active dataset selection in SQLite; persist uploaded ZIPs and extracted CSVs on disk. Each upload adds a dataset without replacing earlier imports.
- Browse overview, monitoring, idle detection, local right-sizing estimates, automation history, model-estimated energy/cost analytics, and admin settings.
- Default Energy & Cost date filters to the selected dataset's earliest and latest valid measurement timestamps, in UTC.
- Safe dry-run automation history only; no cloud actions are performed.
- SQLite persistence at `backend/cloud_dashboard.sqlite3` (ignored by Git).
- Persist uploaded archives in `backend/data/uploads/` and safely extracted CSVs in `backend/data/datasets/{dataset_id}/` (both ignored by Git).

Dataset metadata, archive/extraction paths, import status, and active selection are stored in the `datasets` table. Parsed measurement rows remain in SQLite so dashboards restore from the database after browser or service restarts. The active-dataset API checks record counts and reports missing or checksum-mismatched saved archives.

## Dataset format observed

The attached `cloud computing dataset.zip` contains 14 CSV files and 135,873 rows. All files share these columns:

`Timestamp [ms]`, `CPU cores`, `CPU capacity provisioned [MHZ]`, `CPU usage [MHZ]`, `CPU usage [%]`, `Memory capacity provisioned [KB]`, `Memory usage [KB]`, `Disk read throughput [KB/s]`, `Disk write throughput [KB/s]`, `Network received throughput [KB/s]`, and `Network transmitted throughput [KB/s]`.

The timestamp values in this archive parse as Unix seconds (2013-08-12 through 2013-09-11), despite the `[ms]` header label. Samples are approximately five minutes apart. No physical server identifier or verified electrical power measurements are present. Memory utilization is derived from the supplied usage/capacity columns; CPU utilization uses the supplied percentage column. Idle classification uses a 14-day analysis window by default and requires at least seven observed days to classify a trace as IDLE.

Right-sizing figures are local capacity estimates, not AWS instance recommendations. Energy and cost values remain unavailable until a user configures and enables the power model in Admin Settings. The configured model calculates `P = P_idle + (P_max - P_idle) × (CPU utilization % / 100)` from actual CPU samples; idle/max power and tariff are never prefilled. Estimates are labeled model-estimated and are not measured electrical power. Cost is expressed in the currency used for the configured tariff; the app does not assume a currency.

Energy is integrated over the interval from each sample to the next within each trace. Duplicate timestamps are consolidated using the mean of valid CPU readings. Intervals above three times the trace cadence are excluded; cadence is the median positive interval, or the shorter interval when only two are available. Traces with fewer than two positive intervals do not provide enough cadence evidence and their intervals are excluded. Missing or out-of-range CPU readings and invalid intervals are reported and never treated as zero. Energy savings and cost savings remain unavailable until a validated before-and-after right-sizing comparison exists.

## Run locally

## Frontend setup

In Windows PowerShell:

```powershell
Set-Location .\frontend
npm install
Copy-Item .env.example .env.local
npm run dev
```

Vite starts at `http://127.0.0.1:5173`. The frontend API base URL is read from `VITE_API_BASE_URL` in `.env.local`; the example points to `http://127.0.0.1:8000`.

To check the production build:

```powershell
npm run build
npm run preview -- --host 127.0.0.1 --port 4173
```

The production preview serves the installable PWA at `http://127.0.0.1:4173`. Install it using the browser's install control (or the dashboard's **Install app** button when the browser exposes that option). Service-worker registration is disabled in the Vite development server. The first successful production visit precaches the application shell and static build assets; updates are offered for confirmation instead of replacing the current session automatically.

The PWA caches frontend files only. It does not cache API responses or queue uploads/settings/actions. The local FastAPI backend must be running to view imported datasets and perform analytics. If only internet connectivity is lost while the local backend remains reachable, locally stored data continues to work; if the backend itself is unavailable, the cached shell opens and explains that dataset features require the backend. Browser offline indicators reflect the browser's network status, which is not a definitive internet-reachability test.

## Backend setup

In a separate Windows PowerShell terminal:

```powershell
Set-Location .\backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

If PowerShell blocks virtual-environment activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal and activate again. Alternatively, run the environment's Python directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

## Health check

Open `http://127.0.0.1:5173` and upload a `.zip` archive from the dashboard. The backend allows the local Vite development and production-preview origins on ports 5173 and 4173.

## API

- `GET /api/health` — Phase 1 health check.
- `POST /api/datasets/upload` — multipart ZIP upload/import.
- `GET /api/datasets` — imported dataset list.
- `GET /api/datasets/active` and `PUT /api/datasets/active` — read and persist the active dataset.
- `GET /api/overview`, `/api/traces`, `/api/measurements`, `/api/trends`
- `GET /api/detections`, `/api/recommendations`, `/api/analytics`
- `GET /api/analytics/power`, `/api/analytics/energy`, `/api/analytics/cost`, `/api/analytics/savings`
- `GET` and `PUT /api/power-model` — persist and retrieve power model parameters
- `GET` and `PUT /api/settings`
- `GET /api/automation`, `POST /api/automation/simulate`

Measurement and trend routes accept `dataset_id`, `trace_id`, `from`, and `to` filters; raw measurements are paginated with `limit` and `offset`. Analytics routes accept inclusive UTC `from` and `to` timestamps so estimated totals can be recalculated for a selected period.

## Tests

```powershell
Set-Location .\backend
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
Set-Location ..\frontend
npm run build
```

## Troubleshooting

- If Vite reports that port 5173 is occupied, stop the other development server or choose another port and add that frontend origin to the backend CORS configuration in `backend/app/main.py`.
- If `py -3.12` is unavailable, install Python 3.12 or create the virtual environment with another supported Python version.
- If Python packages fail to install, confirm the backend virtual environment is active and rerun `python -m pip install -r requirements.txt`.
- If the frontend cannot reach the backend, check that Uvicorn is running, `.env.local` has the correct `VITE_API_BASE_URL`, and the URL uses one of the configured local CORS origins.
- Local `.env` files, virtual environments, `node_modules`, build output, and SQLite database files are excluded from Git. Do not put credentials in the example environment file.
