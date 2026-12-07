# A16 - Student Register Application

## Project Overview
The Student Register Application is a simple web application developed to understand the end-to-end flow between the frontend, backend server, and database.

This project allows users to add student details and view the registered student list.

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

## Project Structure

```text
A16-project/
│
├── backend/
│   ├── models/
│   │   └── Student.js
│   ├── .env
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js
```

## Features
- Add new student details.
- Store student information in MongoDB Atlas.
- View the registered student list.
- Connect frontend with backend using API endpoints.
- Check server and database connection status.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/status` | Check server and database status |
| POST | `/api/students` | Add a new student |
| GET | `/api/students` | Get all students |

## How to Run the Project

1. Open the backend folder in the terminal.
2. Install dependencies:

```bash
npm install
```

3. Configure the MongoDB connection string in the `.env` file.
4. Start the backend server:

```bash
node --env-file=.env server.js
```

5. Open the frontend `index.html` file in a browser.

## Learning Outcomes
- Understanding frontend, backend, and database connections.
- Learning how REST APIs work.
- Connecting Node.js with MongoDB Atlas.
- Understanding how student data is stored and retrieved.
- Learning the basic CRUD workflow.

## Application Flow Diagram

```mermaid
flowchart TD
    A([Start]) --> B[User Opens Student Register]
    B --> C[Enter Student Details]
    C --> D[Click Add Student]
    D --> E[Frontend - HTML CSS JavaScript]
    E --> F[Send POST API Request]
    F --> G[Backend - Node.js Express]
    G --> H[Validate Student Details]
    H --> I[Mongoose Student Model]
    I --> J[(MongoDB Atlas)]
    J --> K[Save Student Data]
    K --> L[Send Response to Backend]
    L --> M[Backend Sends API Response]
    M --> N[Frontend Fetches Student List]
    N --> O[Display Student Details]
    O --> P([End])
```


## Author
**Abinaya Rajakumar**

UKI - AI Full Stack Development
