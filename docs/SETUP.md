# Setup and reproducibility

Use Python 3.12 and Node.js 22 (the CI target); the original Windows setup accepts Node 20 or newer. Git, pip and npm are required. No GPU, database server or Docker is required. Initial installation needs internet access. Run all commands from the repository root unless noted.

## Windows (PowerShell)

```powershell
git clone https://github.com/ritikyadav9818/RailMentes.git
cd RailMentes
.\scripts\dev_setup.ps1
.\start_all.bat
```

Use `-SkipData` for a faster first setup with persistence predictions, or `-RunChecks` to run tests, lint and build. If PowerShell blocks scripts, run `Set-ExecutionPolicy -Scope Process Bypass` in that terminal only. The setup installs packages, creates `.env` if missing, generates data and trains the model. It uses `npm ci` to honor the committed frontend lockfile.

## macOS / Linux (two terminals)

```bash
git clone https://github.com/ritikyadav9818/RailMentes.git
cd RailMentes
python3.12 -m venv backend/.venv
backend/.venv/bin/python -m pip install --upgrade pip
backend/.venv/bin/python -m pip install -e './backend[dev]'
(cd frontend && npm ci)
cp -n .env.example .env
backend/.venv/bin/python scripts/generate_data.py
backend/.venv/bin/python scripts/train_model.py
```

Start the backend in terminal 1:

```bash
cd backend
.venv/bin/python -m uvicorn app.api.main:app --host 127.0.0.1 --port 8000
```

From the repo root in terminal 2:

```bash
cd frontend
npm run dev
```

Open [dashboard](http://localhost:5173) and [API docs](http://127.0.0.1:8000/docs). On macOS LightGBM may require the OpenMP runtime (for Homebrew users, `brew install libomp`). Cross-platform commands are provided for convenience; they need verification on the target machine.

## Dependency reproducibility

- Frontend: `package-lock.json` is authoritative; use `npm ci` instead of `npm install` for a clean installation. Do not delete or regenerate the lockfile without a deliberate dependency update.
- Backend: `pyproject.toml` declares minimum direct dependency versions. The optional [constraints-reference.txt](../backend/constraints-reference.txt) records exact direct versions observed in the supplied Windows environment; it does **not** pin transitive packages or guarantee wheel availability across platforms. CI uses these reference constraints and Python 3.12 to expose compatibility problems early.
- To reproduce direct versions manually: from `backend/`, with the intended virtual environment active, run `python -m pip install -c constraints-reference.txt -e ".[dev]"` and `python -m pip check`. If a platform cannot install the reference versions, report the failure rather than silently substituting packages; the ordinary unconstrained install remains available.
- Keep `.venv`, `node_modules`, `.env`, generated datasets and trained model files local. The scripts regenerate datasets and weights; the committed sample and evaluation evidence remain in the repo.

## Checks

From `backend/` with the virtual environment active:

```bash
python -m pytest -q
python -m ruff check app tests
```

From `frontend/`:

```bash
npm ci
npm run lint
npm test
npm run build
```

The [CI workflow](../.github/workflows/ci.yml) independently validates the backend and frontend on Linux. The verified security maintenance update passed all 318 backend tests, 212 frontend tests, lint checks, TypeScript compilation and production build checks. Main branch protection requires the configured CI checks to pass before merging changes.

## Reproduce evaluation

From the root, with the backend virtual environment active, use `python scripts/generate_data.py` then `python scripts/train_model.py`. Run `python scripts/run_benchmark.py` for the ML-in-the-loop benchmark or `python scripts/run_benchmark.py --no-model` for the persistence comparison. See [RESULTS.md](RESULTS.md) for protocols, seeds, charts and caveats. Re-running training can overwrite saved metrics and plots; use a clean working branch if preserving the published results.

## Troubleshooting

- If ports 8000 or 5173 are occupied, stop the old process. For a different backend port, update `frontend/.env.local` (`VITE_API_URL`) and restart the frontend.
- If the frontend runs without a backend, it displays a static sample snapshot, not a live simulation. Start the API and it should reconnect.
- If the trained model is absent, the server uses persistence predictions until the model is generated and the server restarted.
- Compare tab KPI computations run in background processes after startup and reset; they may take minutes. Set `PRECOMPUTE_KPIS=false` in `.env` if needed for local debugging.
- Never expose the development backend directly to the internet; it has no authentication. See [offline preview](OFFLINE_PREVIEW.md).
