### Task Manager Application (MERN Stack)

A full-stack Task Manager web application built using the MERN stack that allows users to manage daily tasks with secure authentication and a responsive user interface.

### Features

User registration & login

JWT-based authentication

Create, update, delete, and view tasks

User-specific task management

Mark tasks as completed or pending

Secure backend APIs

Responsive React UI


### Tech Stack
## Frontend

React.js

JavaScript (ES6+)

HTML5, CSS3

Axios

React Hooks

## Backend

Node.js

Express.js

MongoDB

Mongoose

JWT Authentication

### Run the Application Locally
## Start Backend
cd backend
npm install
npm start


Backend runs at:

http://localhost:5000

## Start Frontend
cd frontend
npm install
npm start


Frontend runs at:

http://localhost:3000

## Frontend–Backend Integration

The frontend communicates with backend APIs using fetch.

const API_URL = "http://localhost:5000/api";


JWT tokens are stored securely and sent in request headers for protected routes.

### Purpose of the Project

This project demonstrates:

Full-stack MERN development

RESTful API design

Authentication & authorization

Frontend–backend integration

Real-world project structure


### Future Enhancements

Task priority levels

Due date reminders

Role-based access control

Deployment using AWS / Vercel
