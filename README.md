# Road to 99 — V1

English-language offline-first golf tracker for iPhone. No external libraries or accounts in the app. Uses localStorage (not IndexedDB) for this small dataset. The hosting service serves static files only.

## Install on iPhone (GitHub Pages)
1. Unzip the package on a computer. Create a GitHub account if needed and a new public repository named `road-to-99`.
2. Upload all the files inside the extracted folder to the repository root (Add file > Upload files), and commit. Do not upload personal backups or CSVs.
3. Go to Settings > Pages, choose Deploy from a branch, select main and /(root), then Save. Open the published HTTPS address shown by GitHub once deployment is ready.
4. On iPhone, open that HTTPS address in Safari. Tap Share > Add to Home Screen (enable Open as Web App if offered) > Add.
5. Open the new icon while connected. In Data, check that the offline service worker is active (reload/reopen if necessary). Switch on airplane mode and reopen the app to verify it works before taking it on the course.
6. Create a short test round, close and reopen, verify it is saved, then discard the test round.

For desktop testing, run `python -m http.server 8000` in the folder and visit http://localhost:8000. Opening index.html directly is not sufficient for offline installation.

## Use
- Home: start a 9- or 18-hole round. Previous pars are recalled for the same course name and length; verify tees/layout.
- Round: set par, strokes (including penalties) and putts. Use Set buttons to enter exact values or +/- to adjust. Add only meaningful avoidable errors. Each incident has one primary category, optional phase and club, and estimated impact (0–3; default 1). Do not count the same causal incident twice. Save hole, then finish the round after all holes are saved. Draft edits are saved locally as you go.
- Analytics: compare latest, last five or all completed rounds. Counts are normalized to 18 holes; score-to-99 comparisons use completed 18-hole rounds only.
- Coach: suggested 60-minute practice plan based on the largest estimated losses. This is a simple rule-based recommendation, not strokes gained.
- History: view, edit or delete completed rounds. Editing moves a round back into active status until finished again.
- Data: export JSON backups or restore a backup (replaces current data). CSV is one row per incident, or one row per hole without errors: do not sum repeated scores without deduplicating by round ID and hole.

## Limitations
Data is stored per browser/app origin and device; no sync. Keep periodic JSON backups in Files/iCloud Drive if desired. Clearing browser/app data, changing URL or device can cause data loss. No telemetry or external requests in app code. Public GitHub repository exposes app source, not local scores. Offline requires initial HTTPS load and successful caching. Actual Safari/iPhone installation has not been tested here; browser network access in the build environment was blocked, so end-to-end offline testing remains to be done on device. JavaScript syntax and core round/storage/analytics logic were checked locally. When updating deployed assets, increment the service worker cache version.
