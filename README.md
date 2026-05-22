# Task Manager API

A simple REST API built with Python and Flask for managing tasks.

## Endpoints

- `GET /tasks` — returns all tasks
- `POST /tasks` — adds a new task (requires JSON body with `title`)
- `DELETE /tasks/<id>` — deletes a task by ID

## Setup

1. Install dependencies: `pip3 install -r requirements.txt`
2. Run the app: `python3 app.py`
3. Visit `http://127.0.0.1:5000`