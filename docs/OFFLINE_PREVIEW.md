# Optional static portfolio preview

**Status: proposed, not deployed.** RailMentes already has a browser-side fallback snapshot and network data. A static preview could let recruiters inspect the interface without a Python server. It is not a replacement for the full application.

## What works and what does not

The static map, sample alerts and bundled train explanation can be inspected. Start, Apply, Guided demo and Replay are disabled offline. Live KPIs, live strategy comparisons and API-served benchmark summaries require the backend. The sample is a single frame, not a moving simulation. The README's saved screenshot walkthrough and benchmark plots are separate evidence.

## Build and preview locally (before publishing)

From `frontend/`, install with `npm ci`. Set the backend URL to the reserved, non-resolving `example.invalid` hostname, rather than making a public preview attempt to connect to a visitor's localhost. Vite builds with relative asset paths for project-subdirectory hosting.

macOS/Linux:

```bash
VITE_API_URL=https://example.invalid npm run build -- --base=./
npm run preview -- --host 127.0.0.1
```

Windows PowerShell:

```powershell
$env:VITE_API_URL = 'https://example.invalid'
npm run build -- --base=./
Remove-Item Env:VITE_API_URL
npm run preview -- --host 127.0.0.1
```

Open the address printed by Vite. Verify that the offline badge appears, no live actions are available, navigation and sample explanations work, and all assets load from a subdirectory. Network errors for the deliberately unavailable API are expected. These deployment commands have not been end-to-end tested in the current environment.

## Publishing option: GitHub Pages

After local verification and explicit owner approval, configure repository Pages to use GitHub Actions, build `frontend/dist` with the settings above, upload the built directory as a Pages artifact and deploy through a manual workflow. Keep the normal development setup unchanged. Do not publish `.env`, generated data, model files, or the unauthenticated Python server. Label any public link **Static dashboard preview — sample data only**. Do not add a live-demo badge before the deployed site is independently verified.
