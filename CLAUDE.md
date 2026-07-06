# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ground Station is an open-source satellite tracking and radio communication platform: a React SPA frontend, a FastAPI + Socket.IO backend, and a set of Python worker processes that do the heavy DSP work (SDR IQ acquisition, FFT, demodulation, decoding). Licensed GPL-3.0; source files carry a GPL license header.

## Commands

### Backend (Python 3.12, run from `backend/`)

```bash
python -m venv venv && source venv/bin/activate
pip install -e ".[dev]"            # or: pip install -r requirements.txt -r requirements-dev.txt

python app.py --host 0.0.0.0 --port 5000   # run the server

pytest                              # all tests (coverage flags are preconfigured in pyproject.toml)
pytest tests/test_foo.py::test_bar  # single test
pytest -m unit                      # markers: unit, integration, slow, asyncio

black .                             # format (line length 100)
isort .                             # imports (black profile)
flake8 --max-line-length=100 --extend-ignore=E203,W503,E501
mypy --config-file=pyproject.toml .
```

Note: `pyproject.toml` requires Python `>=3.12,<3.13` (DEVELOPMENT.md's "3.8+" is outdated).

### Frontend (Node 20, run from `frontend/`)

```bash
npm install
npm run dev                         # Vite dev server on :5173, proxies /api, /socket.io, etc. to backend on :5000
npm run build
npm run lint                        # ESLint
npm test                            # Vitest (watch mode); npx vitest run path/to/file.test.jsx for one file
npm run test:coverage
npm run test:e2e                    # Playwright (requires dev server running); see frontend/TESTING.md
```

### Database migrations (Alembic)

Migrations auto-apply at backend startup (`db/migrations.py` runs `upgrade head`). To run Alembic manually, use the wrapper — plain `alembic` conflicts with the app's argument parser:

```bash
cd backend && python run_alembic.py revision --autogenerate -m "description"
python run_alembic.py upgrade head
```

### Pre-commit

`pre-commit install` then `pre-commit run --all-files`. Hooks run black, isort, flake8, and mypy on `backend/`, and ESLint on `frontend/`. CI (`.github/workflows/tests.yml`) runs backend pytest, frontend lint, and frontend unit tests.

## Architecture

Three layers, communicating over Socket.IO (frontend ↔ backend) and multiprocessing queues (backend ↔ workers). The README has detailed mermaid diagrams.

### Backend (`backend/`)

- **`app.py`** — entry point; boots uvicorn with the FastAPI app from `server/startup.py`.
- **`server/`** — app assembly, startup/shutdown, scheduler (APScheduler), recorders, system info.
- **`handlers/`** — Socket.IO layer. `handlers/socket.py` registers events; `handlers/routing/` implements a command→handler registry (dispatcher pattern); `handlers/entities/` holds per-domain handlers (satellites, sdr, vfo, tracking, scheduler, filebrowser, ...). New Socket.IO commands are added by writing an entity handler and registering it.
- **`db/` + `crud/` + `alembic/`** — async SQLAlchemy over SQLite (`data/db/gs.db` via aiosqlite). All models live in `db/models.py`; per-table query modules in `crud/`. Schema changes require an Alembic migration.
- **`workers/`** — one worker process type per SDR family (RTL-SDR, rtl_tcp, SoapySDR local/remote, UHD, SigMF playback). Workers stream raw IQ samples.
- **`pipeline/`** — signal-processing orchestration:
  - `streaming/iqbroadcaster.py` — pub/sub distributing IQ from an SDR worker to independent subscriber queues (FFT, demodulators, IQ recorder, IQ decoders). Slow consumers drop messages; producers never block.
  - `managers/` — lifecycle managers for demodulators, decoders, recorders, transcription consumers.
  - `registries/` — map decoder/demodulator names to implementations.
  - `orchestration/` — worker process spawn/teardown.
- **`demodulators/`** — FM/AM/SSB demodulators plus decoders (SSTV, FSK, GFSK, GMSK, BPSK, AFSK, LoRa, Morse). Audio-based decoders consume demodulated audio via `audio/audiobroadcaster.py` (same pub/sub pattern as IQ); IQ decoders subscribe to the IQ broadcaster directly. `deframerfactory.py` + `constants/framing.py` centralize framing protocols (AX.25, USP, Geoscan...).
- **`fft/`** — spectrum/waterfall computation feeding the UI.
- **`tracker/`** — the satellite-tracking worker process (rotator + rig control with Doppler correction, IPC messages to backend). `tracking/` holds the pure orbital math (passes, doppler, footprint) used by both tracker and scheduler.
- **`observations/`** — automated observation system: `generator.py` schedules passes for monitored satellites, `executor.py` runs them at AOS/LOS, `tasks/` composes per-observation tasks (IQ/audio recording, decoding, transcription, tracking). Observations run in isolated internal VFO sessions namespaced `internal:<observation_id>`.
- **`session/` + `vfos/`** — per-client session and VFO state; user sessions and internal (observation) sessions are kept independent.
- **`tlesync/` + `tasks/`** — TLE fetching from CelesTrak/SatNOGS and background task registry (TLE sync, SatDump processing, SoapySDR discovery).
- **`telemetry/`** — packet parsers (AX.25, CCSDS, CSP) and payload analyzers.
- **`common/`** — config (`appconfig.py`; data lives under `backend/data/`), logging, auth, shared constants.

### Frontend (`frontend/src/`)

- React 19 + Redux Toolkit + MUI, built with Vite. Path alias `@` → `/src`.
- **Feature-folder layout:** each domain under `src/components/<feature>/` contains its components *and* its Redux slice (e.g. `waterfall/waterfall-slice.jsx`, `hardware/sdr-slice.jsx`). There is no central `store/slices` directory — slices are co-located.
- `src/components/common/socket.jsx` and `store.jsx` hold the shared Socket.IO client and Redux store wiring; `src/services/data-sync.js` syncs backend state into the store.
- Real-time data (spectrum, audio, decoder output, tracking) arrives over Socket.IO, not REST.
- Backend host/port for dev come from `GS_BACKEND_HOST`/`GS_BACKEND_PORT` env vars (default `localhost:5000`, wired in `vite.config.js`).

### Key cross-cutting pattern

The broadcaster pub/sub (IQ Broadcaster and Audio Broadcaster) is the backbone of the DSP pipeline: producers (SDR workers, internal demodulators) publish to independent per-subscriber queues with deep-copied samples and drop-on-slow semantics. When adding a new consumer (decoder, recorder, monitor), subscribe to the relevant broadcaster rather than tapping the source, and register it through the `pipeline/` managers/registries so lifecycle and performance monitoring work.

## Conventions

- Python: black (line length 100), isort black profile, flake8 with E203/W503/E501 ignored, mypy configured in `backend/pyproject.toml`. Async-first: DB access, handlers, and the server are asyncio; DSP runs in separate processes.
- Tests live in `backend/tests/` (`test_*.py`, asyncio mode auto) and next to frontend components in `__tests__/` folders; Playwright E2E specs in `frontend/e2e/`.
- New source files should carry the GPL-3.0 license header used throughout the codebase.
- Runtime data (SQLite DB, recordings, decoded output, transcriptions, configs) lives under `backend/data/` — never commit it.
