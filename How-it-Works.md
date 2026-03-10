# How it Works

The Roguelite Game Maker follows a Create–Test–Play workflow.

Users configure gameplay elements through the frontend UI, which sends
configuration data and a seed to the backend. The backend executes all
authoritative game logic deterministically and returns the updated game state
to the frontend for rendering.

For playtesting, the backend can export a `run_config.json` file and launch the
interactive PyGame viewer, which loads the configuration and allows the user to
navigate the map and preview encounters using the configured assets.

More in-depth "How it Works" once more progress is made.

# API Endpoints (New: Jan. 29)
## Frontend
(TBD)

## Backend
### System routes
- http://104.245.247.16/admin/
- http://104.245.247.16/api/health/

### Cards, list and detailed
- http://104.245.247.16/api/cards/
- http://104.245.247.16/api/cards/*/

### Enemies, list and detailed
- http://104.245.247.16/api/enemies/
- http://104.245.247.16/api/enemies/*/

### Data routes
- http://104.245.247.16/api/maps/
- http://104.245.247.16/api/characters/
- http://104.245.247.16/api/assets/

### Session routes
- http://104.245.247.16/api/games/