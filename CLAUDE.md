# MasterFlyers Master Instructions

Welcome to the MasterFlyers project. This file provides immediate context and rules for Claude Code to operate effectively across the entire repository.

## 🧠 Project Architecture
Refer to [claude-code-skill/README.md](claude-code-skill/README.md) for a detailed map of the stack.
- **Frontend Student**: `master-flyers-app/` (React, Tailwind, Port 3000)
- **Frontend Admin**: `master-flyers-backend/frontend/` (React, Chakra UI, TanStack, Port 5173)
- **Backend API**: `master-flyers-backend/backend/` (FastAPI, SQLModel, Port 8002)

## 🛠️ Specialized Workflows
Always follow these guidelines when performing tasks:
- [🚀 General Development Workflow](claude-code-skill/dev-workflow.md)
- [🗄️ Database Schema Update](claude-code-skill/db-schema-workflow.md)
- [🤖 Quiz Generation (AI & Strategy Pattern)](claude-code-skill/quiz-gen-workflow.md)
- [🛠️ Admin UI Development (Chakra & API Client)](claude-code-skill/admin-ui-workflow.md)

## 📜 Core Rules
1. **Language**: User-facing UI and messages must be in **Vietnamese**.
2. **Admin UI**: Use Chakra UI v3. Never write manual fetch calls; use `yarn generate-client`.
3. **Quiz Logic**: Follow the Strategy pattern in `backend/app/quiz_gen/`.
4. **Environment**: Use the ports specified in the development workflow.
5. **Tone**: Educational and child-friendly for the student app; professional for the admin dashboard.

---
*This file is read automatically by Claude Code to ensure consistency and prevent redundant questions.*
