<p align="center">
  <img src="assets/xebac-hat-banner.svg" alt="XEBAC HAT AI-IDS banner" width="100%">
</p>

# XEBAC HAT AI-IDS

**Defensive Intrusion Detection & Security Monitoring** — Windows-first, FastAPI, SQLite and explainable behavioural detection.

XEBAC HAT AI-IDS is a local-first defensive security monitoring prototype for developers and small teams. It accepts authorized application/host telemetry, correlates activity into sessions, scores suspicious behaviour with explainable rules, and displays incidents in a dark SOC-style dashboard.

> **Status:** prototype / lab-ready starter. It is not a certified enterprise IDS. Do not expose it directly to the public internet.

## Features
- FastAPI event-ingestion API with validation.
- Session reconstruction and event correlation.
- Explainable behavioural heuristics and anomaly scoring.
- SQLite event and incident history.
- Dark crimson SOC dashboard with live polling.
- Synthetic local demo-event generator.
- Optional Windows host/network sensor examples and offline ML experiment.

## Architecture
```text
Authorized application / host telemetry
                |
                v
        FastAPI event API
                |
                v
      Validation + correlation
                |
                v
   Explainable behavioural detector
                |
                v
       SQLite incident store
                |
                v
       Browser SOC dashboard
```

## Quick start (Windows 10/11)
Requirements: Python 3.10+. No Docker or Node.js is required for the basic dashboard.

1. Click **Code → Download ZIP** and extract the repository.
2. Open the extracted project folder.
3. Run `run_windows.bat`.
4. Open http://127.0.0.1:8000.
5. API docs: http://127.0.0.1:8000/docs.

### Manual setup (PowerShell)
```powershell
py -3 -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

If activation is blocked, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in the current PowerShell terminal, then activate again.

## Try the demo
Use **Generate demo activity** in the dashboard, or call `POST http://127.0.0.1:8000/api/demo/generate`. This creates synthetic local events only; it does not scan external systems.

## Send an authorized event
Send JSON to `POST /api/events`. Example:
```json
{
  "event_type": "api_request",
  "timestamp": "2026-11-27T10:30:00Z",
  "user_id": "user-123",
  "session_id": "session-abc",
  "token_fingerprint": "sha256-fingerprint-not-raw-token",
  "device_id": "device-1",
  "client_app": "web",
  "source_ip": "192.0.2.10",
  "destination": "api.example.test",
  "method": "GET",
  "path": "/api/profile",
  "status_code": 200,
  "bytes_in": 120,
  "bytes_out": 900,
  "latency_ms": 42,
  "action": "read",
  "object_id": "profile-1",
  "privilege_change": false
}
```
Use synthetic or explicitly authorized telemetry only. Never submit raw passwords, cookies, bearer tokens, API keys, or session secrets. Use pseudonymous identifiers and one-way token fingerprints.

## Project structure
| Path | Purpose |
|---|---|
| `app/main.py` | FastAPI application and routes |
| `app/auth.py` | Authentication helpers |
| `app/db.py` | SQLite persistence |
| `app/detector.py` | Behavioural detection and scoring |
| `app/static/index.html` | SOC dashboard |
| `agents/` | Optional host/network telemetry examples |
| `ml/` | Offline model-training experiment |
| `data/` | Local runtime database location (not committed) |
| `run_windows.bat` | Windows launcher |
| `requirements.txt` | Python dependencies |

## Security notes and limitations
- Keep the service bound to localhost by default.
- Do not expose the development API directly to the internet.
- Before shared deployment, add TLS, strong authentication, authorization, rate limiting, audit logging, backups, and retention controls.
- Restrict ingestion to trusted agents and networks.
- Review optional sensor scripts before use; monitor only systems/networks you own or are authorized to monitor.
- Detection is heuristic and may produce false positives or miss attacks; it does not guarantee zero-day detection.
- No automated retaliation or destructive response is provided.

See [SECURITY.md](SECURITY.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## License
No license has been declared. Unless a license is added, standard copyright restrictions apply; do not assume the code is open for reuse or redistribution.
