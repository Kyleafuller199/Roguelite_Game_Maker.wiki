# Release Notes / Changelog

This page provides human-readable highlights for each project release.
Entries summarize what changed, what was added, and any notable fixes
or limitations. Details will be expanded as releases occur.

## Alpha Release — March 2026

**Highlights:**
- Fully hosted editor at http://216.173.116.115/editor
- Editor state persists to backend DB — survives browser clears, works across devices
- Session-based state isolation — each browser gets its own independent state
- Asset images served from backend VPS
- Export run_config.json button — download config and run locally with `python main.py`
- Live preview fade-in animation when switching assets

**How to Try It (for demo/graders):**
1. Open http://216.173.116.115/editor in any browser
2. Create assets and compose a project
3. Your work auto-saves — come back anytime from any device

**To run the full game (requires repo clone):**
1. Clone the repo: `git clone https://github.com/Kyleafuller199/Roguelite_Game_Maker`
2. Open the hosted editor and build your project
3. Click "Export run_config.json" in the Project inspector
4. Move the downloaded file into `roguelite_map_generator/`
5. Run `cd roguelite_map_generator && python main.py`

**Known Issues:**
- Start Run button only works when Django is running locally (not from a hosted editor)
- Images take ~1 second to load on first visit (preloading improvement pending)
- Site runs on HTTP — HTTPS setup deferred to Beta