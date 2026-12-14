# Student Management REST API

A Student Management REST API developed using Node.js, Express.js, and MySQL.

This project provides CRUD operations to register, retrieve, update, and delete student records.

## Technologies Used

- Node.js
- Express.js
- MySQL
- MySQL2
- JavaScript
- Postman
- Nodemon

## Features

- Register new students
- Retrieve all students
- Retrieve a student by ID
- Update student details
- Delete student records
- Search students
- Validate incoming data
- Prevent duplicate student IDs and email addresses
- MySQL database integration
- Centralized error handling

## Project Structure

```text
src/
├── config/
│   └── db.js
├── controllers/
│   └── studentController.js
├── routes/
│   └── studentRoutes.js
├── models/
│   └── studentModel.js
└── server.js
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Navindi-Thisara/student-management-api.git
```

Navigate into the project:

```bash
cd student-management-api
```

Install dependencies:

```bash
npm install
```

## Database Configuration

Create a MySQL database named:

```sql
CREATE DATABASE student_management;
```

Create the `students` table using the SQL script in the project setup instructions.

Create a `.env` file in the root directory:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_management
DB_PORT=3306
```

Update the database credentials according to your local MySQL configuration.

## Run the Application

Development mode:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

The API will run at:

http://localhost:5000

## API Endpoints

| Method | Endpoint          | Description            |
|--------|-------------------|------------------------|
| GET    | /api/students     | Retrieve all students  |
| GET    | /api/students/:id | Retrieve student by ID |
| POST   | /api/students     | Register a student     |
| PUT    | /api/students/:id | Update student details |
| DELETE | /api/students/:id | Delete a student       |

## Search Students

You can search using a query parameter:

```text
GET /api/students?search=Navindi
```

Search checks student ID, full name, email, and course.

## Testing

Use Postman to test all API endpoints and verify database operations.

## Author

Navindi Thisara

## Internship

Codomax Full Stack Developer Internship - Week 3
