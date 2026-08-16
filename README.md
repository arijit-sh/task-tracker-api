# Task Tracker API

🔗 **Live API:** https://task-tracker-dr4r.onrender.com/docs

A REST API built with FastAPI and SQLAlchemy for managing tasks — create, read, update, delete, and mark tasks as complete.

## Features

- Create new tasks
- View all tasks or a single task by ID
- Update a task's title
- Mark a task as complete
- Delete a task
- Data persisted in a SQLite database

## Tech Stack

- **Python**
- **FastAPI** — web framework
- **SQLAlchemy** — database ORM
- **SQLite** — database
- **Uvicorn** — ASGI server

## Endpoints

| Method | Endpoint              | Description              |
|--------|------------------------|---------------------------|
| GET    | `/`                    | Health check              |
| POST   | `/tasks`               | Create a new task         |
| GET    | `/tasks`               | Get all tasks             |
| GET    | `/tasks/{task_id}`     | Get a single task by ID   |
| PUT    | `/tasks/{task_id}`     | Update a task's title     |
| PATCH  | `/tasks/{task_id}/complete` | Mark a task as complete |
| DELETE | `/tasks/{task_id}`     | Delete a task             |

## Running Locally

1. Clone the repo
git clone https://github.com/arijit-sh/task-tracker-api.git
cd task-tracker-api

2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate

3. Install dependencies
pip install fastapi uvicorn sqlalchemy

4. Run the server
uvicorn main:app --reload

5. Open `http://127.0.0.1:8000/docs` to test the API interactively

## What I Learned

Built this project to learn backend development fundamentals — REST API design, database modeling with an ORM, CRUD operations, and Git/GitHub workflow.