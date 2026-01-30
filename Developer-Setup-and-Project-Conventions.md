This page describes how developers will set up and work with the project
repository. Detailed instructions will be added once implementation begins.

## Repository Structure
The repository will be organized to clearly separate frontend, backend,
and infrastructure-related code. The final structure will be documented during
Sprint 1.

## Prerequisites
- Git
- Node.js and npm (for React frontend development)
- Python (for backend development)
- Additional dependencies will be listed as they are introduced

## Setup Steps (Template)
1. Clone the repository
2. Install frontend dependencies using npm
3. Install backend dependencies using Python tooling
4. Configure environment variables as needed
5. Run development servers
6. Verify setup using a basic test or demo

## Running the Project (New: Jan. 29)
### Frontend
1. Open a new terminal
2. Change directory to frontend app with `cd frontend/frontend_app`
3. Install frontend dependencies with `npm install`
4. Run development server on local machine with `npm run dev`
5. Verify setup using a basic test or demo

### Backend
#### Launch the back-end server
1. Go to the directory by typing 'cd /var/www/roguelite-backend'
2. Enter Python virtual environment by typing 'source venv/bin/activate'
3. Run server for development by typing 'python manage.py runserver 0.0.0.0:8000'

#### Close the back-end server
1. In the console, use CTRL+C to exit.
2. Type 'deactivate'

## Project Conventions
- Clear separation between frontend and backend code
- Consistent naming conventions across files and directories
- Modular organization to support parallel development
- Documentation updated alongside significant changes

## Notes
This page will be expanded with concrete commands, scripts, and examples
as they are finalized.