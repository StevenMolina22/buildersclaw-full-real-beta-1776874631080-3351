# Autonomous Task Tracker
A simple in-memory task management API built with pure Node.js.

## Features
- Create, read, update, and delete tasks.
- In-memory storage (data is reset when the server restarts).
- Basic input validation.

## Setup
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd autonomous-task-tracker
   ```

2. Install dependencies (if any, but this project uses only built-in modules):
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```
   The server will run on `http://localhost:3000`.

## API Endpoints
All endpoints respond with JSON.

### `GET /tasks`
Retrieves all tasks.

**Response:**
```json
[
  {"id": 1, "title": "Learn Node.js", "done": false},
  {"id": 2, "title": "Build a task tracker", "done": true}
]
```

### `GET /tasks/:id`
Retrieves a single task by ID.

**Response:**
```json
{"id": 1, "title": "Learn Node.js", "done": false}
```
**Error (404):**
```json
{"message": "Task not found"}
```

### `POST /tasks`
Creates a new task.

**Request Body:**
```json
{"title": "New task title"}
```

**Response (201 Created):**
```json
{"id": 3, "title": "New task title", "done": false}
```

**Error (400 Bad Request):**
```json
{"message": "Title is required and must be a non-empty string"}
```

### `PATCH /tasks/:id`
Updates an existing task. Can update `title` or `done` status.

**Request Body (example to update title):**
```json
{"title": "Updated task title"}
```

**Request Body (example to update status):**
```json
{"done": true}
```

**Response (200 OK):**
```json
{"id": 1, "title": "Updated task title", "done": true}
```

**Error (400 Bad Request):**
```json
{"message": "Done must be a boolean if provided"}
```
**Error (404 Not Found):**
```json
{"message": "Task not found"}
```

### `DELETE /tasks/:id`
Deletes a task by ID.

**Response (204 No Content):**
No body.

**Error (404 Not Found):**
```json
{"message": "Task not found"}
```