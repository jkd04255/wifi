# Wiplan Claude handoff (2026-12-27)

## Canonical code and release safety
- Repository: https://github.com/jkd04255/wifi
- Draft PR #6: https://github.com/jkd04255/wifi/pull/6
- Verified application commit: `bb02b41960f98c0b7462ed2880812b9c9b5aa41c`
- Canonical single-file HTML: `preview/stage4_offline.html` (bundled JavaScript/CSS, browser/file:// compatible; not the obsolete root index).
- GitHub Pages hosting branch `gh-pages` now contains an identical `index.html` (same Git blob SHA). **The Pages publishing-source setting has not yet been changed**, so `https://jkd04255.github.io/wifi/` can still serve legacy v1.6. Switch Settings > Pages > Deploy from a branch > gh-pages > / (root) > Save; verify the visible UI before claiming completion.
- **Do not merge into main or overwrite `legacy/WiFi_Placement_Studio_v1.6_offline.html` without explicit approval.**
- Railway site was reported inaccessible by the user; cause not diagnosed. Prefer local single-file HTML + GitHub Pages.

## Team responsibility
- 4-person project: (1) floor plan and heatmap UI; (2) RSSI model; (3) smartphone measurement/calibration; (4) AP optimization/Python backend. Read `AGENTS.md`, `docs/PLAN.md`, `docs/HANDOFF.md` first; coordinate cross-owner changes.

## What the tested standalone app actually does
- Four-step wizard: floor plan X/Z -> router frequency and mount -> independently adjustable router/receiver Y -> signal analysis.
- Floorplan drawing, concrete walls, partial eraser, rectilinear cleanup, importance brush, doors, router, independent point-only signal pins, JSON import/export and undo.
- Map editor expansion and 75-250% zoom preserve physical X/Z coordinates and area.
- RSSI to score: `Q = clamp((RSSI+90)/55*100,0,100)`.
- Per-pin minimum levels 4/3/2/1/0 bars = 64/42/27/9/0 points. These are simulated coverage scores, not bandwidth measurements.
- 2.4 GHz CAMPUSRSSI profiles: OPEN (n=1.6538, concrete=6.28 dB), GENERAL (n=2.0011, concrete=6.8491 dB), DENSE (n=2.3784, concrete=7.21 dB). GENERAL heatmap; all 3 profiles must satisfy each pin under robust maximin optimizer. 5 GHz uses the separate uncalibrated legacy model.
- Wooden doors 0.90 m default, 0.4-2.0 m configurable. A closed door adds 4 dB at 2.4 GHz / 6 dB at 5 GHz; open door 0 dB. Parent concrete segment is cut by `effectiveWalls` to avoid double-counting.
- Automatic standard recompute; explicit best-position optimization; 3 recommendation choices, compare/apply; collapsible details including left/right/up/down wall distances.
- Map toggle: continuous score vs **everyday Wi-Fi activity map**. Proposed UX tiers (not validated app QoS): [0-26, 27-34, 35-41, 42-44, 45-54, 55-63, 64-100] = unavailable / chats / browsing / 1080p / calls / 4K & gaming / competitive gaming.
- Standalone HTML uses embedded JS for **both simulation and optimization**. It does **not** call the separate Python optimization API, and does **not** enforce LAN/cable-length or physical ceiling/height constraints. Weight brush affects optimization preference, not physical RSSI.

## Separate Python API
- `backend/optimizer/` is a distinct GATE 2 research backend with LAN/cable candidate constraints; its forecast RSSI inputs may be supplied by other team roles. It must not be described as live-connected to the offline HTML.
- Existing technical docs: `docs/OFFLINE_PACKAGE.md`, `docs/CAMPUSRSSI_CALIBRATED_BUILD.md`, `docs/WOOD_DOOR_RSSI_MODEL.md`, `docs/BEGINNER_WIZARD_WALL_MOUNT.md`.

## Run and verify
```bash
git switch feat/point-pin-heightless-offline-exe
python -m pip install -r backend/requirements.txt playwright==1.57.0
python -m playwright install chromium
python -m unittest discover -s backend/tests -v
python -m unittest discover -s backend/tests_browser -p 'test_stage4_offline.py' -v
```
- Open `preview/stage4_offline.html` directly with Chrome/Edge; no Railway, Node or Python server needed for normal use.
- Windows EXE/HTML ZIP is produced by `.github/workflows/build-windows-offline.yml` on pushes to this feature branch.
- Older successful CI references: Actions runs 44718091189 and 44718100737. Re-run tests after any change; distinguish CI success from real RSSI accuracy and hands-on Windows QA.

## First tasks for Claude
1. Inspect current GitHub commit/branch/diff, the docs listed above, and existing browser tests.
2. Validate latest HTML opened using file:// and over GitHub Pages, test 4 steps, zoom, wooden doors, independent pins, automatic recompute, robust Top 3, collapse/expand UI, score/activity map, JSON and narrow/mobile layouts.
3. Verify GitHub Pages publish source. Do not claim latest is public until title and activity map are visible at the live URL.
4. Separate measured performance from model predictions, especially the activity labels.
5. Keep all changes in a feature branch; report commit, reproducible tests, remaining risks and exact preview/download URL.
