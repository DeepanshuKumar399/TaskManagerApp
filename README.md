# Task Manager Application

A full-stack task management web application with CRUD operations.

## Features

- Create, Read, Update, Delete tasks
- Task fields: Title, Description, Status (pending/in-progress/completed)
- Responsive UI
- REST API with Express.js
- MongoDB database for persistent storage

## Tech Stack

**Frontend:** HTML, CSS, JavaScript  
**Backend:** Node.js, Express.js  
**Database:** MongoDB

## Setup Instructions

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment (optional):
   - Edit `.env` file to change PORT or MONGODB_URI
   - Default: `mongodb://localhost:27017/taskmanager`

4. Start MongoDB (if using local):
```bash
mongod
```

5. Start the server:
```bash
npm start
```

Server runs on `http://localhost:5000`

### Frontend Setup

1. Open `frontend/index.html` in a browser
   - Or use a local server:
```bash
cd frontend
npx serve
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get task by ID |
| POST | /api/tasks | Create new task |
| PUT | /api/tasks/:id | Update task |
| DELETE | /api/tasks/:id | Delete task |

## Project Structure

```
TaskManagerApp/
├── backend/
│   ├── server.js          # Express server & API routes
│   ├── package.json       # Dependencies
│   └── .env              # Environment variables
├── frontend/
│   └── index.html        # UI with CSS & JavaScript
└── README.md
```

## Usage

1. Start backend server
2. Open frontend in browser
3. Add tasks using the form
4. View tasks in card layout
5. Edit or delete tasks using action buttons

## Development

Run backend in dev mode with auto-reload:
```bash
npm run dev
```

## Database Schema

```javascript
{
  title: String (required),
  description: String (required),
  status: String (enum: ['pending', 'in-progress', 'completed']),
  timestamps: true
}
```
