# 🛠️ Admin Dashboard UI Workflow Skill

This skill defines the coding patterns for the Admin Dashboard.

## 1. Tech Stack Patterns
- **Framework**: React + Vite + TypeScript.
- **Routing**: TanStack Router (File-based). Files are in `src/routes/`.
- **State Management**: TanStack Query (React Query) for all API calls.
- **Forms**: React Hook Form + Zod for validation.
- **UI Components**: Chakra UI v3.

## 2. API Integration
**NEVER** write manual fetch/axios calls for the backend.
- Run `yarn generate-client` in `master-flyers-backend/frontend/`.
- Use the generated hooks/services from `src/client/`.

## 3. UI Consistency
- Use the "Forest Green" (#1E5C2E) and "Amber Gold" (#E8A020) palette.
- All Tables should support pagination and filtering.
- All Forms should have clear Vietnamese labels and error messages.

## 4. Feature Implementation Steps
1. Define the FastAPI endpoint in the backend.
2. Run `yarn generate-client` in the frontend.
3. Create a new route in `src/routes/`.
4. Use the generated service hook to fetch/post data.
