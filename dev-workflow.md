# 🚀 Development Workflow Skill

This skill defines how to correctly set up and run the MasterFlyers ecosystem.

## 1. Environment Check
Before starting, ensure the following ports are available:
- **3000**: Main Frontend (`master-flyers-app`)
- **8002**: Backend API (`master-flyers-backend/backend`)
- **5173**: Admin Dashboard (`master-flyers-backend/frontend`)

## 2. Execution Commands
Always execute commands from their respective sub-directories:

### Backend (FastAPI)
- Path: `master-flyers-backend/backend/`
- Command: `uv sync && fastapi dev app/main.py`
- DB Migrations: `alembic upgrade head`

### Admin Dashboard (Vite + Chakra)
- Path: `master-flyers-backend/frontend/`
- Command: `yarn dev`
- Generate API Client: `yarn generate-client` (Run this after backend changes)

### Main App (React + Tailwind)
- Path: `master-flyers-app/`
- Command: `yarn start`

## 3. Core Guidelines
- **Language**: All user-facing UI (Student and Admin) must be in **Vietnamese**.
- **Styles**: 
    - Main App: Use Tailwind with `hupath` prefix.
    - Admin: Use Chakra UI v3 components.
- **Tone**: Friendly, educational, and suitable for children (Cambridge YLE Flyers level).
