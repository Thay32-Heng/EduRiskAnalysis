# EduRisk Analytics Backend API

This is the Lab 09 FastAPI backend for EduRisk Analytics, continued from Lab 08.

## Description

This backend provides API endpoints for student records and dashboard summaries,
plus a validated POST endpoint that returns a rule-based risk result.

## Tools

- Python
- FastAPI
- Uvicorn
- Swagger UI

## How to Run

Activate the virtual environment and install the packages:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start the server:

```bash
uvicorn main:app --reload
```

## Local API URL

```text
http://127.0.0.1:8000
```

## Swagger Documentation

```text
http://127.0.0.1:8000/docs
```

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API home information |
| GET | `/students` | Get all students |
| GET | `/summary` | Get dashboard summary |
| GET | `/students/{student_id}` | Get one student by ID |
| GET | `/courses/{course_name}` | Get students by course |
| GET | `/filter-students` | Filter students using query parameters |
| POST | `/risk-check` | Validate risk-check input and return a risk result |

## Example Query URLs

```text
/filter-students?course=Python
/filter-students?risk_level=High%20Risk
/filter-students?course=Web%20App&risk_level=High%20Risk
```

## Lab 09 Update: Pydantic Schemas and Validation

In Lab 09, this backend was extended with a validated POST endpoint.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/risk-check` | Validate risk-check input and return a risk result |

### Request Body Example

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

### Validation Rules

| Field | Type | Rule |
|---|---|---|
| `student_name` | string | required, 1+ characters, not blank or spaces only |
| `course` | string | required, 1+ characters, not blank or spaces only |
| `score` | integer | 0 to 100, strict integer |
| `attendance` | integer | 0 to 100, strict integer |
| `study_hours` | integer | 0 or greater, strict integer |
| `notes` | string or null | optional, defaults to `null` |

`student_name` and `course` are trimmed before validation, and a value made only of
spaces is rejected with 422 because `min_length` alone counts spaces as characters.

`strict=True` on the integer fields means a quoted number is rejected with 422:

```json
{ "score": "85" }
```

```text
422 int_type: Input should be a valid integer
```

Send integers unquoted:

```json
{ "score": 85, "attendance": 90, "study_hours": 12 }
```

### Risk Rules

```text
High Risk:
score < 60 OR attendance < 70

Medium Risk:
score < 75 OR attendance < 80

Low Risk:
otherwise
```

### Example Response

```json
{
  "status": "success",
  "student_name": "Sok Dara",
  "course": "Web App",
  "score": 85,
  "attendance": 90,
  "study_hours": 12,
  "risk_level": "Low Risk",
  "message": "Student appears on track.",
  "recommendation": "Continue regular monitoring.",
  "notes": null
}
```

### Validation Error Example

A request with `"score": 150` returns HTTP 422 with an error detail stating that
`score` must be less than or equal to 100. A missing `score` field also returns 422.
A `student_name` of `""` or `"   "` returns 422 as well.

### Lab 09 Screenshots

```text
screenshots/lab09_valid_low_risk.png
screenshots/lab09_valid_medium_risk.png
screenshots/lab09_valid_high_risk.png
screenshots/lab09_missing_field_422.png
screenshots/lab09_invalid_score_422.png
screenshots/lab09_swagger_risk_check.png
```

## Course Note

Lab 08 covered GET endpoints, routing, JSON responses, path parameters, query
parameters, and Swagger UI. Lab 09 adds Pydantic schemas, request body validation,
a POST endpoint, and HTTP 422 validation errors.

Database integration, authentication, pytest testing, and ML model serving will be
covered in later labs.
