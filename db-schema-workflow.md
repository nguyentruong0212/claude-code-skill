# 🗄️ Database Schema Update Workflow Skill

This skill defines the process for updating the database schema using SQLModel and Alembic within the Docker environment.

## 1. Workflow Steps

### Step 1: Update SQLModel Definitions
Modify the relevant SQLModel Python files in `master-flyers-backend/backend/app/models.py`.
- Ensure corresponding `Create`, `Update`, and `Public` schemas are also adjusted.

### Step 2: Build and Restart Backend
Apply code changes by rebuilding the backend service:
```bash
docker compose up -d --build --force-recreate backend
```

### Step 3: Create Migration
Generate an Alembic migration script from the **repository root** (`master-flyers-backend/`):
```bash
docker compose exec backend alembic revision --autogenerate -m "Descriptive message"
```

### Step 4: Handle PostgreSQL ENUMs (Important)
Alembic autogenerate often misses new Enum values.
1. Review the generated file in `backend/app/alembic/versions/`.
2. If missing Enum values, add raw SQL using `op.execute(text(...))`.
3. Use `ALTER TYPE quiztype ADD VALUE 'NEW_VALUE';` inside a `DO $$ BEGIN ... END $$;` block.

### Step 5: Sync Migration File to Host
If the migration was generated inside the container, ensure it is persisted to your local host:
```bash
docker cp <CONTAINER_ID>:/app/app/alembic/versions/<FILE>.py backend/app/alembic/versions/
```

### Step 6: Apply Migration
```bash
docker compose exec backend alembic upgrade head
```

## 2. Verification
Verify the schema directly in the database:
```bash
docker compose exec -T db psql -U <USER> -d <DB> -c "\d <TABLE_NAME>"
```

---
*Refer to the full guide in master-flyers-backend/skills/fill_update_db_schema_skill.md for detailed code examples.*
