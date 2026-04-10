# 🤖 Quiz Generation Workflow Skill

This skill explains the Strategy Pattern used to generate AI quizzes via Google Gemini.

## 1. Architecture
- **Path**: `master-flyers-backend/backend/app/quiz_gen/`
- **Registry**: `registry.py` maps `exercise_type` to a specific strategy class.
- **Base Class**: `base.py` (`QuizGenStrategy`).

## 2. How to add a new Exercise Type
1. Create a new strategy file in `strategies/` (e.g., `rw_part3.py`).
2. Inherit from `QuizGenStrategy`.
3. Implement `generate_prompt()` and `parse_result()`.
4. Register the new class in `registry.py`.

## 3. AI Generation Flow
1. **Clustering**: Group `Vocabulary`, `Grammar`, and `ExamTraps`.
2. **Prompting**: Use `QuizPromptTemplate` from DB to build the Gemini prompt.
3. **Execution**: Call Gemini AI.
4. **Persistence**: Save to `Quiz` table, link to `QuizGenerationSession`.

## 4. Troubleshooting
- If generation fails, check the `prompt_result` column in the `Quiz` table for raw AI output.
- Ensure the `exercise_type` string matches exactly between the frontend and backend registry.
