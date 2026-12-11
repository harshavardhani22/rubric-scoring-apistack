# Rubric Scoring Studio

**A Full-Stack Rubric-Based Assessment and Scoring Platform**

Rubric Scoring Studio is a web-based assessment application built using FastAPI, Python, SQLite, and vanilla JavaScript. It enables evaluators to assess submissions using predefined scoring criteria, automatically calculate scores, validate inputs, and store evaluation results for future retrieval.

The application combines a responsive frontend with a REST API backend to provide a simple and consistent evaluation workflow.

## ✨ Features

- **Interactive Dashboard:** Clean and responsive interface for evaluating submissions.
- **Rubric-Based Evaluation:** Score submissions across four predefined assessment criteria.
- **Automated Score Calculation:** Calculates total scores and percentages automatically.
- **Input Validation:** Enforces score limits and validates required assessment fields.
- **Persistent Storage:** Saves evaluation records in an SQLite database.
- **Result Retrieval:** Retrieve previously saved evaluations using their submission ID.
- **REST API:** Provides structured endpoints for assessment operations.
- **API Documentation:** Interactive API documentation through Swagger UI.
- **Automated Testing:** Test coverage for API functionality and validation scenarios.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Data Validation | Pydantic |
| Database | SQLite |
| Frontend | HTML5, CSS3, JavaScript |
| API Documentation | Swagger / OpenAPI |
| Testing | Pytest, HTTPX |
| Deployment Configuration | Render |

## 🏗️ System Architecture

The application follows a simple client-server architecture.

1. The evaluator enters submission details and rubric scores through the frontend.
2. JavaScript sends the evaluation data to the FastAPI backend.
3. Pydantic validates the incoming request.
4. The scoring module calculates the total score and percentage.
5. SQLite stores the successful evaluation.
6. The API returns the evaluation result to the frontend.
7. The frontend displays the score breakdown and overall result.

## 📊 Assessment Criteria

The prototype uses four illustrative scoring criteria.

| Criterion | Maximum Score |
|---|---:|
| Technical Skills | 25 |
| Communication | 25 |
| Problem Solving | 25 |
| Presentation | 25 |
| **Total** | **100** |

Each criterion accepts an integer score between 0 and 25.

*Note: These are prototype rubric categories and can be modified according to the assigned assessment requirements.*

## 📁 Project Structure

```text
rubric-scoring-api/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── scoring.py
│   ├── schemas.py
│   ├── database.py
│   │
│   └── static/
│       ├── index.html
│       ├── styles.css
│       └── app.js
│
├── tests/
│   └── test_api.py
│
├── data/
│
├── requirements.txt
├── render.yaml
├── Procfile
├── .env.example
├── .gitignore
├── IMPLEMENTATION_NOTES.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/harshavardhani22/rubric-scoring-apistack.git
```

### 2. Navigate to the project directory

```bash
cd rubric-scoring-apistack
```

### 3. Create a virtual environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
uvicorn app.main:app --reload
```

### 6. Access the application

| Service | URL |
|---|---|
| Web Application | http://127.0.0.1:8000/ |
| Swagger API Docs | http://127.0.0.1:8000/docs |
| Health Check | http://127.0.0.1:8000/health |

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API availability |
| GET | `/api/v1/rubric` | Retrieve assessment criteria |
| POST | `/api/v1/submissions` | Create and evaluate a submission |
| GET | `/api/v1/submissions/{submission_id}` | Retrieve a saved evaluation |

### Example API Request

**POST** `/api/v1/submissions`

```json
{
  "student_name": "Sample Student",
  "scores": {
    "technical": 25,
    "communication": 20,
    "problem_solving": 23,
    "presentation": 22
  }
}
```

### Example API Response

```json
{
  "id": 1,
  "student_name": "Sample Student",
  "scores": {
    "technical": 25,
    "communication": 20,
    "problem_solving": 23,
    "presentation": 22
  },
  "total_score": 90,
  "max_score": 100,
  "percentage": 90.0,
  "status": "success",
  "created_at": "2026-12-11T10:00:00+00:00"
}
```

*The timestamp and submission ID above are illustrative.*

## ✅ Validation and Error Handling

The backend enforces the following validation rules:

- All four assessment criteria must be provided.
- Scores must be integers between 0 and 25.
- Negative scores and scores above the maximum are rejected.
- Unknown assessment criteria are not accepted.
- Student names cannot be empty or exceed 100 characters.
- Additional unexpected request fields are rejected.
- Invalid requests return HTTP 422 with structured error details.
- Requests for nonexistent submission IDs return HTTP 404.

## 🧪 Running Tests

Run the automated test suite using:

```bash
pytest -v
```

The tests cover:

- API health checks.
- Rubric retrieval.
- Successful submission creation.
- Total score and percentage calculation.
- Invalid score boundaries.
- Missing and unknown criteria.
- Submission retrieval.
- Nonexistent submission handling.
- Frontend and static asset availability.

## ☁️ Deployment

The repository includes a `render.yaml` Blueprint configuration for deploying the FastAPI application on Render.

Deployment steps:

1. Push the project to GitHub.
2. Open Render and select **New → Blueprint**.
3. Connect the GitHub repository.
4. Allow Render to detect the `render.yaml` configuration.
5. Create and deploy the web service.
6. Open the generated public application URL.
7. Verify the frontend, API health endpoint, and Swagger documentation.

The included configuration mounts a persistent disk for SQLite database storage. Ensure persistent storage is configured when deploying so that evaluation records are not lost after service restarts.

**Live Application:** Add your deployed public URL here after successful deployment.

## 🔒 Security and Limitations

- Uses sample assessment data for demonstration.
- No external AI service or API key is required.
- SQLite is used for lightweight persistence.
- This is a prototype assessment application, not a production-grade grading or academic records system.

## 🎯 Project Objective

The objective of this project is to demonstrate how a structured rubric-based assessment workflow can be implemented using REST APIs, backend validation, automated scoring, database persistence, and an interactive web interface.

---

**Developed by Harshavardhani Balusu**

[GitHub](https://github.com/harshavardhani22)
