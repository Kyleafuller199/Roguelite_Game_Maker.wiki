This page documents the high-level architecture of the Roguelite Game Maker:
main components, how they communicate, data flow, and key assumptions. More
detailed design artifacts will be linked as they are finalized.

# Big Picture Architecture

The system is divided into four subsystems:
1. Frontend UI/UX (React + TailwindCSS)
2. Backend Game Systems & Deterministic RNG (Django)
3. Interactive Viewer Runtime (Python + PyGame)
4. Infrastructure & Deployment (hosting + CI/CD)

# Component Responsibilities

## Frontend UI/UX
- Provides the Create–Test–Play workflow
- Collects user configuration and displays game state
- Renders results but does not contain authoritative game logic

### Editor Structure and State Design
The frontend editor is designed to support a Create–Test–Play workflow through clear separation of editor modes, layouts, and state.

**Editor Modes**
The editor operated in two primary modes:
* Asset Mode: Used to define individual game assets (cards, relics, potions, enemies)
* Project Mode: Used to assemble assets into a playable roguelite project

The editor mode determines which entities can be selected.  
The selected entity determines which inspector sections are rendered.

**Inspector State Design**
The inspector panel dynamically changes based on:
* Current editor mode (Asset vs. Project)
* Selected entity type (card, relic, potion, enemy, character)

Each asset type has a dedicated inspector layout to avoid UI overload and maintain clarity.

**Project Configuration**
In Project Mode, users define:
* The global enemy pool for the project
* Playable characters within the project

Characters act as scoped configurations and define:
* Starting relic
* Starting deck
* Available card pool
* Available relic pool

## Backend Game Systems & RNG
- Authoritative gameplay execution happens on the backend
- Deterministic RNG Manager uses a global seed for reproducibility
- Separate RNG channels isolate randomness across subsystems (e.g., map gen vs loot)
- Core systems (combat, deck/card interactions, enemy behavior, state transitions)
  operate on a central GameState model using a predictable resolution pipeline

## Backend Game Systems & Persistence

### Current (Alpha)
The backend currently serves as the **state persistence layer** for the editor:

- `EditorSnapshot` model stores each browser's editor state as a JSON blob
- Keyed by a UUID session key stored in the browser's localStorage
- State auto-saves 1 second after any change via `POST /api/state/`
- Loads on mount via `GET /api/state/`
- No authentication required — session keys provide isolation

API endpoints (Alpha):
- `GET /api/state/?session=<uuid>` — load saved editor state
- `POST /api/state/?session=<uuid>` — save editor state blob
- `GET /api/assets/list/?folder=<path>` — list images in asset folder
- `GET /api/assets/file/?path=<path>` — serve image file
- `POST /api/start-run/` — write `run_config.json` + launch local viewer

## Interactive Viewer Runtime (PyGame)

The Interactive Viewer is a standalone Python application built using **PyGame** that provides a lightweight runtime environment for playtesting projects created in the editor.

When a user presses **Start Run** in the editor, the backend exports a `run_config.json` file containing the full project configuration. The viewer loads this configuration and renders a playable session without requiring any code changes.

The viewer dynamically loads:

- Character configuration and sprite
- Card definitions and images
- Enemy definitions
- Card pools and starting deck
- Act encounter pools
- Scene backgrounds and monster sprites

### Viewer Systems

**Map Navigation**
- Displays a node-based map representing the progression path of a run
- Nodes represent encounters such as battle, elite, boss, rest, treasure, or event
- Players can only select nodes connected to their current position

**Scene Rendering**
- Selecting a node transitions to a scene view
- Backgrounds are loaded dynamically based on node type
- Fade transitions provide smooth movement between map and scene states

**Player System**
- Initializes the player using the character configuration from the run config
- Builds the player's deck from the starting deck definition
- Fills the deck from the card pool if needed
- Manages card drawing and hand state

**Card Rendering**
- Cards are rendered dynamically based on configuration data
- Each card displays:
  - Energy cost
  - Name
  - Artwork
  - Type and rarity
  - Effect values

Cards can be clicked to simulate being played, allowing designers to verify card assets and behavior.

**Enemy System**
- Combat nodes load enemy definitions from the run configuration
- Monster sprites are selected from the asset pool
- Enemy health values are derived from the enemy configuration

The viewer acts as a **visual playtesting layer**, enabling designers to immediately test projects created in the editor.

## Infrastructure & Deployment
- Manages environments, deployment process, and operational stability
- Hosts services and supports release milestones (details refined later)

# Data Flow (Create–Test–Play)

1. User edits/configures game content in the frontend
2. Frontend saves configuration to the backend via API
3. Backend persists editor state and assets
4. User triggers **Start Run** from the editor
5. Backend exports `run_config.json` and launches the viewer
6. Interactive Viewer loads the configuration and renders a playable run
7. User navigates the map and interacts with cards and encounters

# Key Assumptions
- Backend remains the source of truth for gameplay state and randomness
- A fixed seed must reproduce outcomes for debugging and fair replay
- Subsystems remain modular to allow parallel development
- The viewer loads project data dynamically from exported configuration files

# Related Resources
- [System Design Document (Google Docs)](https://docs.google.com/document/d/1jTSb02YXhQ0teU9HFL84BNUYtAp5648-/edit)
- [Editor Design Document (Google Docs)](https://docs.google.com/document/d/1dK-n8bfvNW_9rh2iCJUGCNgQ6JBHhqhn2WOM-i7WnpA/edit?tab=t.0#heading=h.1hknn7tkjete)