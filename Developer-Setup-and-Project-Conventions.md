This page describes how to set up, run, and deploy the Roguelite Game Maker.

## Accessing the Project

The editor is live at **http://216.173.116.115/editor** — no setup required.

To run the full game locally (requires repo clone):
1. Clone the repo: `git clone https://github.com/Kyleafuller199/Roguelite_Game_Maker`
2. Open the hosted editor and build a project
3. Click **Export run_config.json** in the Project inspector
4. Move the file into `roguelite_map_generator/`
5. `cd roguelite_map_generator && python main.py`

## Repository Structure

Roguelite_Game_Maker/
├── frontend/frontend_app/     # React editor (Vite)
├── backend/                   # Django API + state persistence
└── roguelite_map_generator/   # Python/pygame interactive map viewer

## Prerequisites
- Git
- Node.js and npm (React frontend)
- Python 3 (backend + map viewer)

## Running Locally

### Frontend
1. `cd frontend/frontend_app`
2. `npm install`
3. `npm run dev`
4. Opens at `http://localhost:5173`

### Backend
1. `cd backend`
2. `python3 -m venv venv`
3. `source venv/bin/activate`
4. `pip install django`
5. `python manage.py migrate`
6. `export GAME_ASSETS_DIR=../roguelite_map_generator/assets`
7. `python manage.py runserver 0.0.0.0:8000`

To stop: `CTRL+C` then `deactivate`

### Map Viewer (pygame)

The map viewer is a standalone **PyGame runtime used for playtesting exported projects**.

1. Export `run_config.json` from the hosted editor (Project → Export button)
2. Move the file into `roguelite_map_generator/`
3. `cd roguelite_map_generator`
4. `pip install pygame`
5. `python main.py`

The viewer loads the exported configuration and renders a playable run,
including map navigation, encounter scenes, and card interactions.

## Project Conventions
- Clear separation between frontend and backend code
- Consistent naming conventions across files and directories
- Modular organization to support parallel development
- Documentation updated alongside significant changes

## Environment Variables
| Variable | File | Value |
|---|---|---|
| `VITE_API_BASE` | `frontend/.env.production` | `http://104.245.247.16:8000` |
| `GAME_ASSETS_DIR` | Backend VPS shell | `/var/www/roguelite-game/roguelite_map_generator/assets` |

## Project Conventions
- Clear separation between frontend and backend code
- Consistent naming conventions across files and directories
- Modular organization to support parallel development
- Documentation updated alongside significant changes