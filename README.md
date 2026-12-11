<div align="center">

# RailMentes

<img src="docs/assets/header.svg" alt="RailMentes — Intelligent railway traffic control" width="100%" />

**AI-powered railway traffic management, simulated end to end.**

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React 18](https://img.shields.io/badge/React-18-087EA4?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Frontend-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![LightGBM](https://img.shields.io/badge/LightGBM-Prediction-438A5E?style=flat-square)](https://lightgbm.readthedocs.io/)
[![OR-Tools](https://img.shields.io/badge/OR--Tools-CP--SAT-5965A8?style=flat-square)](https://developers.google.com/optimization)
[![CI](https://github.com/ritikyadav9818/RailMentes/actions/workflows/ci.yml/badge.svg)](https://github.com/ritikyadav9818/RailMentes/actions/workflows/ci.yml)

[Overview](#overview) · [Demo](#demo) · [Architecture](#architecture) · [Results](#results) · [Getting started](#getting-started)

</div>

## Overview

RailMentes is an interactive controller dashboard for a fictional railway corridor. It combines a tick-based railway simulator, machine learning for delay prediction, conflict detection and constraint optimization for dispatch recommendations. The controller can inspect, apply or ignore proposed actions and compare four strategies on the same simulated day.

> **Research prototype — simulation only.** All data and railway infrastructure are synthetic. No real Indian Railways data was used, and none of the reported results establish real-world performance or operational safety.

<div align="center">

| Prediction | Simulation | Training data | Optimization |
| :---: | :---: | :---: | :---: |
| **0.33 min** | **25 trains** | **37,440 rows** | **4 strategies** |
| Next-station test MAE | 15 stations, 45 blocks | 180 simulated days | Matched-day comparison |

</div>

## Demo

![Saved dashboard walkthrough showing the network map, fog, conflict detection, recommendations, time-distance graph, strategy comparison and replay](docs/assets/dashboard-walkthrough.gif)

*Animated walkthrough assembled from seven existing dashboard screenshots. It is not a live screen recording or an additional experiment.* [Guided demo instructions](docs/DEMO.md) · [Offline preview proposal](docs/OFFLINE_PREVIEW.md)

### Dashboard gallery

| Network control | Explainable prediction |
| :---: | :---: |
| [![Network map](docs/screenshots/slice2-1920x1080-01-map-idle.png)](docs/screenshots/slice2-1920x1080-01-map-idle.png) | [![Fog and train drawer](docs/screenshots/1920x1080-running-fog-drawer.png)](docs/screenshots/1920x1080-running-fog-drawer.png) |
| Inspect the fictional corridor and trains. | Explore disruption effects and SHAP explanations. |
| **Conflict recommendation** | **Time-distance analysis** |
| [![Recommendation](docs/screenshots/slice2-1920x1080-04-demo-recommendation.png)](docs/screenshots/slice2-1920x1080-04-demo-recommendation.png) | [![Time-distance graph](docs/screenshots/slice2-1920x1080-05-time-distance.png)](docs/screenshots/slice2-1920x1080-05-time-distance.png) |
| Review and decide whether to apply an action. | Compare planned, actual and predicted paths. |
| **Strategy comparison** | **Scenario replay** |
| [![Benchmark comparison](docs/screenshots/slice2-1920x1080-15-compare-table.png)](docs/screenshots/slice2-1920x1080-15-compare-table.png) | [![Replay](docs/screenshots/slice2-1920x1080-16-replay.png)](docs/screenshots/slice2-1920x1080-16-replay.png) |
| Evaluate strategies using saved benchmark results. | Re-run the same day with another strategy. |

[Full screenshot gallery](docs/screenshots/)

## Features

| Module | Capabilities |
| --- | --- |
| Railway simulation | One simulated minute per tick; block reservations, single/double lines, a junction branch and seeded scenarios |
| Disruption modelling | Fog, weather slowdown, signal failures, block closures and late departures |
| Delay prediction | LightGBM forecasts for the next three stations; SHAP explains feature contributions in minutes |
| Conflict detection | Single-line meetings, overtaking and block conflicts up to 60 minutes ahead |
| Decision support | No control, FCFS, priority rule and CP-SAT; live recommendations require controller approval |
| Interactive dashboard | Zoomable map, time-distance graph, KPI comparison, replay, guided demo, keyboard shortcuts and reduced-motion support |
| Offline fallback | Bundled static sample snapshot when the backend is unavailable |
| Reproducible evaluation | Seeded synthetic data generation, model training, baseline comparison and multi-seed benchmarks |

## Architecture

![System architecture: React dashboard, FastAPI, SimulationRunner, simulation engine, LightGBM predictor, conflict detector, strategies and evaluation pipeline](docs/assets/architecture.svg)

The **SimulationRunner** coordinates each tick: the engine moves trains according to block rules, features are extracted for the delay model, the conflict detector examines predicted occupancy, and the selected strategy proposes actions. FastAPI provides REST commands and WebSocket snapshots. SHAP explanations are available on request. Headless benchmark runs apply proposals automatically; the live dashboard leaves the decision to the controller.

[Detailed architecture and sequence diagrams](docs/ARCHITECTURE.md) · [API contract](docs/API.md) · [Dataset and features](docs/DATA.md)

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Zustand, D3, Recharts, Radix UI, Framer Motion |
| Backend | Python 3.12, FastAPI, WebSockets, Pydantic, NetworkX |
| Machine learning | LightGBM, SHAP, scikit-learn, NumPy, pandas |
| Optimization | Google OR-Tools CP-SAT |
| Evaluation | matplotlib, seeded simulation and headless benchmark scripts |
| Quality checks | pytest, Ruff, Vitest, ESLint, TypeScript, GitHub Actions |

## Results

All values below are from the existing committed simulated experiments. No results were retrained or changed for this README.

### Delay prediction

Mean absolute error in minutes, evaluated on 28 held-out simulated days (lower is better).

| Model | Next station | 2nd station | 3rd station |
| --- | ---: | ---: | ---: |
| Predict the average | 12.40 | 13.00 | 13.65 |
| Ridge regression | 0.79 | 2.67 | 4.46 |
| Persistence | 1.25 | 3.12 | 4.97 |
| **LightGBM** | **0.33** | **1.78** | **3.13** |

![Delay MAE comparison](docs/results/delay_mae_comparison.png)

LightGBM reduced MAE relative to persistence by 74%, 43% and 37% across the three horizons. Ridge remains a strong baseline and achieves lower RMSE for some disruption and late-train groups. The held-out days share the simulator and timetable used to generate training data and contain very little fog.

### Control strategy benchmark

Mean average delay in minutes over 20 seeds per intensity, with the ML model enabled (lower is better).

| Disruption intensity | No control | FCFS | Priority rule | CP-SAT |
| --- | ---: | ---: | ---: | ---: |
| Low | 9.47 | 9.31 | 8.40 | **7.99** |
| Medium | 13.87 | 14.29 | 13.31 | **12.63** |
| High | 20.75 | 21.04 | 20.02 | **19.54** |

![Mean average delay by control strategy](docs/results/benchmark_avg_delay_min.png)

CP-SAT's improvement over the priority rule is modest (about 0.4–0.7 minutes, or 2–5%). Gains are conditional on the ML predictions; without the model, CP-SAT is not reliably better than the priority rule. High-intensity gains are not statistically reliable for priority-weighted delay or punctuality, and throughput remains unchanged. The conflict detector flagged 98–100% of actual simulated waits in advance, with precision declining from 70–90% at 15 minutes to 58–79% at 60 minutes.

[Full evaluation and statistical caveats](docs/RESULTS.md) · [Prediction metrics](docs/results/delay_metrics.md) · [ML benchmark](docs/results/benchmark_summary.md) · [Persistence benchmark](docs/results/benchmark_persistence_summary.md)

## Project structure

```text
RailMentes/
├── .github/workflows/       # Continuous integration
├── backend/
│   ├── app/
│   │   ├── api/             # FastAPI routes, runner, WebSocket
│   │   ├── ml/              # Dataset, features, prediction, SHAP
│   │   ├── models/          # Network, trains and schemas
│   │   ├── optimizer/       # Conflict detection, strategies, CP-SAT
│   │   └── simulation/      # Engine, blocks, timetable, disruptions
│   ├── tests/               # Backend test suite
│   ├── constraints-reference.txt
│   └── pyproject.toml
├── frontend/
│   ├── src/
│   │   ├── api/             # Typed API client and connection
│   │   ├── components/      # Map, time-distance, compare, UI
│   │   ├── hooks/           # Dashboard behavior
│   │   ├── mocks/           # Bundled offline sample
│   │   ├── store/           # Application state
│   │   └── utils/           # Helpers and colocated tests
│   ├── package.json
│   └── package-lock.json
├── data/sample/             # Committed sample dataset
├── docs/
│   ├── assets/              # Header, diagram and walkthrough
│   ├── results/             # Metrics and benchmark plots
│   ├── screenshots/         # Original dashboard captures
│   ├── ARCHITECTURE.md
│   ├── RESULTS.md
│   └── SETUP.md
├── scripts/                 # Setup, training and benchmarks
├── .env.example
├── .gitignore
├── start_all.bat
└── README.md
```

Generated `models/`, full datasets, local environments and installed dependencies remain outside version control. See the actual directory tree for all files.

## Getting started

**Prerequisites:** Git, Python 3.12, Node.js 22 recommended (20+ accepted by the Windows script), and npm. No GPU or Docker required.

### Windows (PowerShell)

```powershell
git clone https://github.com/ritikyadav9818/RailMentes.git
cd RailMentes
.\scripts\dev_setup.ps1
.\start_all.bat
```

Open [http://localhost:5173](http://localhost:5173). Choose **Guided demo** or **Start**. The setup script installs dependencies, generates the synthetic dataset and trains the model. Add `-SkipData` to run with persistence predictions initially, or `-RunChecks` to run tests and lint.

### macOS / Linux

```bash
git clone https://github.com/ritikyadav9818/RailMentes.git
cd RailMentes
python3.12 -m venv backend/.venv
backend/.venv/bin/python -m pip install -e './backend[dev]'
(cd frontend && npm ci)
backend/.venv/bin/python scripts/generate_data.py
backend/.venv/bin/python scripts/train_model.py
```

Start the backend and frontend in separate terminals:

```bash
# Terminal 1, from the repo root
cd backend
.venv/bin/python -m uvicorn app.api.main:app --host 127.0.0.1 --port 8000
```

```bash
# Terminal 2, from the repo root
cd frontend
npm run dev
```

[Dashboard](http://localhost:5173) · [Interactive API docs](http://127.0.0.1:8000/docs) · [Full setup, dependency constraints and troubleshooting](docs/SETUP.md)

## Testing and reproduction

| Backend (from `backend/`, venv active) | Frontend (from `frontend/`) |
| --- | --- |
| `python -m pytest -q` | `npm test` |
| `python -m ruff check app tests` | `npm run lint` |
| `python -m pip check` | `npm run build` |

The [CI workflow](.github/workflows/ci.yml) runs these checks on Linux. The GitHub Actions workflow has successfully validated 318 backend tests, 212 frontend tests, backend and frontend lint, TypeScript compilation and the production build. Reproduce saved benchmarks with `python scripts/run_benchmark.py` (from the root, backend venv active); use `--no-model` for the persistence comparison. See the [evaluation protocol](docs/RESULTS.md) before overwriting generated results.

### Dependency security

The December 2026 dependency maintenance reduced npm audit findings from 16 to 6, with zero reported vulnerabilities in the production dependency tree. All 318 backend tests and 212 frontend tests passed following the update, alongside lint, TypeScript compilation and production build checks.

The Python dependency audit reported no known vulnerabilities in scanned packages; the local editable application package was excluded. Six development dependency findings remain, and major tooling upgrades are deferred pending compatibility testing. Development services are intended for localhost use.

## Limitations and future work

- Synthetic data, fixed timetable and a simplified tick engine do not capture real railway operations; trains are points, without platform capacity or acceleration/braking constraints.
- Delay predictions partly learn the simulator's own rules; more varied timetables and disruption regimes are needed for broader evaluation.
- The optimizer supports holds and precedence only, with modest gains over simpler rules. Its estimated savings can overstate achieved savings by about 1.4×.
- The guided demo uses a selected seed, not a typical day. Offline mode is a static sample, not a live simulation. The unauthenticated backend is intended for localhost only.

**Possible next steps:** richer train physics and platform constraints; diverse corridors and schedules; evaluation over more seeds and seasons; alternative prediction approaches; and a verified static portfolio preview. These are proposals, not implemented features.

[Complete limitations](docs/LIMITATIONS.md) · [Static preview proposal](docs/OFFLINE_PREVIEW.md)

## Documentation

| Guide | Contents |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Component and sequence diagrams |
| [API](docs/API.md) | REST and WebSocket contracts |
| [Data](docs/DATA.md) | Synthetic data and feature definitions |
| [Results](docs/RESULTS.md) | Model and strategy evaluation |
| [Demo](docs/DEMO.md) | Guided walkthrough and fallback plan |
| [Setup](docs/SETUP.md) | Installation, testing and reproducibility |
| [Limitations](docs/LIMITATIONS.md) | Assumptions and constraints |
| [Offline preview](docs/OFFLINE_PREVIEW.md) | Proposed static hosting approach |

## Author

**Ritik Yadav**

Developed as a project exploring artificial intelligence, explainable machine learning and constraint-based optimization for intelligent railway traffic management.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

Built using open-source technologies, including LightGBM, SHAP, Google OR-Tools, FastAPI and React.
