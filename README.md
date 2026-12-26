# EduRisk Analytics Backend

A FastAPI backend for student academic risk analysis.

## Lab 10: Database Integration

Lab 10 adds a local SQLite database using SQLAlchemy. The database file is
`edurisk.db`. The application creates the students table automatically and
inserts five sample records if the table is empty.

## Setup (Ubuntu/Linux)

Run these commands from the project folder. If you already have a virtual
environment from Lab 09, activate it and skip the creation command.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Open http://127.0.0.1:8000/docs for Swagger UI.

If port 8000 is in use, run:

```bash
uvicorn main:app --reload --port 8001
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | API information |
| GET | /students | Original sample students |
| GET | /summary | Original sample summary |
| GET | /students/{student_id} | Find an original sample student |
| GET | /courses/{course_name} | Find original students by course |
| GET | /filter-students | Filter original sample students |
| POST | /risk-check | Calculate academic risk |
| GET | /db/students | Read all database students |
| GET | /db/students/{student_id} | Read a database student |
| POST | /db/students | Create a database student |

The original Lab 09 endpoints still use the original sample list, while
`/db/students` endpoints use SQLite. The risk-check endpoint does not save data.

## New Student Request Body

```json
{
  "student_id": "S006",
  "student_name": "Srey Neang",
  "course": "Web App",
  "score": 78,
  "attendance": 82,
  "study_hours": 9,
  "risk_level": "Low Risk"
}
```

## Validation Rules

| Field | Type | Rule |
|---|---|---|
| student_id | string | Required, nonempty, unique |
| student_name | string | Required, nonempty |
| course | string | Required, nonempty |
| score | integer | 0 to 100 |
| attendance | integer | 0 to 100 |
| study_hours | integer | 0 or greater |
| risk_level | string | Required, nonempty |

## Test Database Persistence

1. Open GET /db/students and confirm the five original students exist on a fresh database.
2. Open GET /db/students/S001.
3. Use POST /db/students to create S006 using the example above.
4. Check GET /db/students/S006.
5. Stop the server (Ctrl+C) and restart it.
6. Check GET /db/students/S006 again.
7. Try creating S006 again. The API should reject the duplicate.
8. Try creating S007 with score 150. The API should return HTTP 422.

## Required Screenshots

Save your own screenshots in the screenshots folder:

- lab10_db_students.png
- lab10_db_student_s001.png
- lab10_create_student.png
- lab10_student_persist_after_restart.png
- lab10_swagger_db_endpoints.png
- lab10_edurisk_db_file.png

## Submission

Include main.py, requirements.txt, README.md, .gitignore, edurisk.db and the
screenshots folder. Do not include the virtual environment or cache files.
Name the submission studentid_name_lab10.zip and submit the GitHub repository URL.