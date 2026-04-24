# Task App Backend

Node.js + Express + MongoDB REST API for a productivity task mobile app.

---

## Setup

```bash
# 1. Install dependencies
npm install

# 2. Create your .env file
cp .env.example .env
# Then edit .env with your MongoDB URI and JWT secret

# 3. Start dev server (with auto-reload)
npm run dev

# 4. Start production server
npm start
```

---

## Environment Variables

| Variable | Description | Example |
|---|---|---|
| `PORT` | Server port | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/taskapp` |
| `JWT_SECRET` | Secret key for signing JWT tokens | `somethingverysecret` |
| `JWT_EXPIRES_IN` | Token expiry duration | `7d` |

---

## Project Structure

```
task-app-backend/
├── config/
│   └── db.js               # MongoDB connection
├── controllers/
│   ├── authController.js   # Register, login, profile
│   └── taskController.js   # CRUD + toggle complete
├── middleware/
│   └── authMiddleware.js   # JWT protect middleware
├── models/
│   ├── User.js             # User schema
│   └── Task.js             # Task schema
├── routes/
│   ├── authRoutes.js       # /api/auth
│   └── taskRoutes.js       # /api/tasks
├── .env.example
├── server.js               # App entry point
└── package.json
```

---

## API Reference

### Auth

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register new user |
| POST | `/api/auth/login` | Public | Login, get JWT |
| GET | `/api/auth/me` | Private | Get current user |

**Register** `POST /api/auth/register`
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Login** `POST /api/auth/login`
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response (both)**
```json
{
  "success": true,
  "data": {
    "_id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "token": "<JWT_TOKEN>"
  }
}
```

> All private routes require: `Authorization: Bearer <token>`

---

### Tasks

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/tasks` | Private | Get all tasks |
| POST | `/api/tasks` | Private | Create a task |
| GET | `/api/tasks/:id` | Private | Get single task |
| PUT | `/api/tasks/:id` | Private | Update a task |
| PATCH | `/api/tasks/:id/complete` | Private | Toggle complete |
| DELETE | `/api/tasks/:id` | Private | Delete a task |

**Create Task** `POST /api/tasks`
```json
{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "dueDate": "2025-06-01T00:00:00.000Z"
}
```

**Get All Tasks — Query Params**
```
GET /api/tasks?completed=false&sortBy=dueDate
```
- `completed` — `true` or `false` to filter
- `sortBy` — `newest` | `oldest` | `dueDate`

**Task Object**
```json
{
  "_id": "...",
  "user": "...",
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "dueDate": "2025-06-01T00:00:00.000Z",
  "completed": false,
  "completedAt": null,
  "createdAt": "...",
  "updatedAt": "..."
}
```
