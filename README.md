# EduRisk Analytics Backend API

## Description

EduRisk Analytics is a FastAPI backend for student risk
monitoring and academic support.

Lab 09 extends Lab 08 by adding Pydantic schemas,
request body validation, and a POST risk-check endpoint.

## Technologies

- Python
- FastAPI
- Pydantic
- Uvicorn
- Swagger UI

## Installation

```bash
pip install -r requirements.txt
```

## Run the Backend

```bash
uvicorn main:app --reload --port 8001
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API information |
| GET | `/students` | Get all students |
| GET | `/summary` | Get student summary |
| GET | `/students/{student_id}` | Get student by ID |
| GET | `/courses/{course_name}` | Get students by course |
| GET | `/filter-students` | Filter students |
| POST | `/risk-check` | Validate input and check student risk |

## Request Body Example

```json
{
    "student_name": "Sok Dara",
    "course": "Web App",
    "score": 85,
    "attendance": 90,
    "study_hours": 12,
    "notes": "Optional note"
}
```

## Validation Rules

| Field | Type | Rule |
|---|---|---|
| student_name | string | Required, not empty |
| course | string | Required, not empty |
| score | integer | 0 to 100 |
| attendance | integer | 0 to 100 |
| study_hours | integer | 0 or greater |
| notes | string or null | Optional |

Invalid input returns HTTP 422.

## Risk Rules

- High Risk: score < 60 OR attendance < 70
- Medium Risk: score < 75 OR attendance < 80
- Low Risk: otherwise

## Local API

http://127.0.0.1:8001

## Swagger Documentation

http://127.0.0.1:8001/docs