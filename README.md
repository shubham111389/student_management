# Student Management System

Complete full-stack Student Management System built with Node.js, Express.js, PostgreSQL, React.js, Bootstrap, Axios, and SweetAlert2.

## Features

- Normalized PostgreSQL schema with `students` and `marks` tables
- REST API CRUD operations for students
- Multiple marks records per student
- Paginated student list with metadata
- Centralized backend error handling
- Service-controller-route backend structure
- React Bootstrap UI
- Create/update form with multiple subject marks
- SweetAlert2 success, error, and delete confirmation dialogs
- Postman collection for API testing

## Project Structure

```text
student-management-system/
├── backend/
│   ├── package.json
│   ├── server.js
│   ├── .env.example
│   ├── config/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   ├── utils/
│   ├── database/schema.sql
│   └── postman/Student_Management_API.postman_collection.json
└── frontend/
    ├── package.json
    ├── index.html
    ├── .env.example
    ├── vite.config.js
    └── src/
```

## Database Setup

Create the PostgreSQL database:

```sql
CREATE DATABASE student_management;
```

Run the schema script:

```bash
psql -U postgres -d student_management -f backend/database/schema.sql
```

## Backend Setup

```bash
cd backend
npm install
copy .env.example .env
npm run dev
```

Update `.env` with your PostgreSQL credentials before starting the backend.

Backend runs at:

```text
http://localhost:5000
```

API base URL:

```text
http://localhost:5000/api/students
```

## Frontend Setup

```bash
cd frontend
npm install
copy .env.example .env
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/students` | Create a student with marks |
| GET | `/api/students?page=1&limit=5` | Get paginated students |
| GET | `/api/students/:id` | Get one student with marks |
| PUT | `/api/students/:id` | Update student and marks |
| DELETE | `/api/students/:id` | Delete student |

## Sample Create Body

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "age": 22,
  "marks": [
    {
      "subject": "Math",
      "marks": 85
    },
    {
      "subject": "Science",
      "marks": 90
    }
  ]
}
```

## Postman

Import this file into Postman:

```text
backend/postman/Student_Management_API.postman_collection.json
```

Set the `baseUrl` collection variable to:

```text
http://localhost:5000/api
```
