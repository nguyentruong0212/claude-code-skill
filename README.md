# MasterFlyers Project Hub

Welcome to the MasterFlyers project. This repository contains both the frontend and backend components of the application.

> [!IMPORTANT]
> **AI Context for Assistants:**
> When working on this project, please note that there are **two** frontend applications and **one** backend application distributed across two main directories. Always check which part of the stack you are modifying.

## 🧠 AI Workflow Skills
These guides help AI assistants follow project-specific patterns:
- [🚀 Development Workflow](dev-workflow.md) - How to run and test the full stack.
- [🤖 Quiz Generation Strategy](quiz-gen-workflow.md) - Strategy pattern for AI-powered quizzes.
- [🗄️ Database Schema Update](db-schema-workflow.md) - SQLModel & Alembic migrations via Docker.
- [🛠️ Admin Dashboard Dev](admin-ui-workflow.md) - Patterns for Chakra UI, TanStack, and API clients.

## 📂 Project Structure

```mermaid
graph TD
    Root[MasterFlyers Root]
    Root --> FE_Main[master-flyers-app]
    Root --> BE_Full[master-flyers-backend]
    
    subgraph "Main Frontend (React)"
        FE_Main
    end
    
    subgraph "Backend & Dashboard (FastAPI + React/Chakra)"
        BE_Full --> BE_API[backend/]
        BE_Full --> FE_Dash[frontend/]
    end
```

### 1. Main Frontend (`master-flyers-app/`)
- **Technology:** React (Create React App structure), Tailwind CSS.
- **Purpose:** The user-facing application.
- **Key Files:**
  - `src/`: Main source code.
  - `.env`: Environment variables (API URL, Media Prefix).
- **Common Commands:**
  - `yarn start`: Run development server (default port 3000).
  - `yarn build`: Build for production.

### 2. Backend & Dashboard (`master-flyers-backend/`)
This is a full-stack project managed via Docker or individual services.
#### Backend API (`backend/`)
- **Technology:** FastAPI, SQLModel, PostgreSQL.
- **Purpose:** Core API for both frontends.
- **Port:** `8002` (defined in `.env`).
- **Commands:**
  - `uv sync`: Sync python dependencies.
  - `fastapi dev app/main.py`: Run API locally (if not using Docker).

#### Dashboard Frontend (`frontend/`)
- **Technology:** React, Vite, Chakra UI, TanStack Router.
- **Purpose:** Admin/Management dashboard.
- **Port:** `5173` (defined in `.env`).
- **Commands:**
  - `yarn dev`: Run dev server.

## 🛰️ Communication & Integration

- **Main Frontend API URL:** `http://localhost:8002/api/v1`
- **CORS Origins:** Configured in `master-flyers-backend/.env`.
- **Media/Uploads:** Usually serves from the backend at `/uploads`.

## 🛠️ Global Development Workflow

To work on the full application simultaneously:
1. Start the **Backend API**: `cd master-flyers-backend/backend && fastapi dev app/main.py` (or via Docker).
2. Start the **Main Frontend**: `cd master-flyers-app && yarn start`.
3. (Optional) Start the **Dashboard**: `cd master-flyers-backend/frontend && yarn dev`.

---
*Created to help AI assistants and developers navigate the MasterFlyers ecosystem.*
# claude-code-skill
