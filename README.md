# MoveLog — Fitness Tracker PWA

## Included
- `index.html`: responsive phone-first tracker
- `manifest.webmanifest`: installable app metadata
- `service-worker.js`: basic offline app shell caching
- `sample-plan.json`: the starter weekly plan

## Run locally
Open `index.html` in a browser. Browser file-URL storage behavior varies; for reliable persistence and installability, serve it from HTTPS.

## Publish free (no backend)
1. Create a GitHub repository.
2. Upload all four files to the repository root.
3. In repository Settings → Pages, publish from the `main` branch / root.
4. Open the generated HTTPS website on your Android phone.
5. In Chrome, use the browser menu → Add to Home screen / Install app.

A static HTTPS host is enough. The app saves records in the browser's localStorage. Data stays in that browser on that device; clearing browser data or switching browsers can remove it. Export JSON regularly as a backup.

## JSON workflow
- Import: use Import JSON and select a plan JSON file.
- Track: mark exercises done and enter actual reps/time and notes.
- Export: Export report creates a JSON file you can upload to ChatGPT.
- Template: JSON template downloads a minimal plan structure.

## Important
This prototype has no account, cloud sync, or server database. Do not treat it as a secure backup. Keep exported JSON files somewhere safe.
