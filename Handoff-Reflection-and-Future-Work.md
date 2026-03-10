# Handoff, Reflection, and Future Work

This page documents known limitations of the current Alpha build, 
key lessons learned, and recommended next steps for future development.

## Current Limitations (Alpha Release — March 2026)

- **Start Run is local only** — the Start Run button in the hosted editor only works if Django is running on your local machine. It does not trigger the PyGame viewer from the browser.
- **No custom image uploads** — asset images are fixed to the pre-loaded set on the server. Users cannot upload their own images.
- **Single shared session per browser** — there is no login or authentication system. Sessions are isolated by a UUID stored in localStorage, but there is no account system.
- **Many card effects are defined but unused** — the editor supports a wide range of effect types (scaling, triggers, moves, etc.), but the PyGame viewer does not yet consume all of them during gameplay.
- **PyGame viewer not web-hosted** — the interactive map/combat viewer is a standalone Python/pygame application and must be run locally. It is not accessible from the browser.

## If We Had Two More Weeks

- **Connect the hosted editor to the PyGame viewer via the browser** — the biggest missing piece is being able to click Start Run from the hosted editor and have it launch or stream the viewer without needing a local Django instance.
- **Add user authentication and persistent saved projects** — replace the UUID session system with real user accounts so multiple projects can be saved and managed per user.
- **Implement remaining card effects in the game engine** — many effects defined in the editor (scaling, triggers, complex moves) are not yet handled by the PyGame viewer's combat logic.
- **Add custom image upload support** — allow users to upload their own card, relic, potion, and enemy images rather than being limited to the pre-loaded asset set.
- **Web-based viewer** — replace or supplement the local pygame viewer with a browser-based alternative so the full Create → Configure → Play loop works entirely in the browser.

## Tips for the Next Team / Future Contributors

- **Read `JSON_STRUCTURE.txt` first** — this file in the root of the repo documents the full schema for `run_config.json`. It is the contract between the editor and the viewer. Understand it before touching either side.
- **The editor auto-saves** — every change syncs to the Django backend within one second via `POST /api/state/`. You will not lose work by closing the tab.
- **Export before running the viewer** — if running the PyGame viewer locally, always use the Export button in the editor to download `run_config.json` first, then drop it into `roguelite_map_generator/` and run `python main.py`.
- **Frontend and backend are decoupled** — the React frontend talks to the Django backend only through the `/api/` endpoints. You can develop either side independently as long as the API contract is maintained.
- **The inspector uses a shared section system** — each asset type defines its own inspector sections using a shared component file. If you add a new asset type, follow the same pattern.
- **Deployment** — the frontend is hosted at `http://216.173.116.115/` and the backend API runs on a separate VPS. Both need to be running for the hosted editor to work fully.