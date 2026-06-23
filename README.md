# Enterprise CRM System

A simple Enterprise Customer Relationship Management (CRM) System developed using the MERN Stack. This project was built as part of my internship at **Codec Technology** to learn full-stack web development, REST APIs, authentication, and database integration.

> **Note**: This project is currently under development. Additional features will be added in future updates.

---

## Features

* User Login Authentication
* JWT Token-based Authentication
* MongoDB Database Integration
* Express.js REST API
* React Frontend
* Secure Password Storage
* Responsive Login Interface

---

## Tech Stack

### Frontend

* React.js
* React Router
* Axios

### Backend

* Node.js
* Express.js

### Database

* MongoDB Atlas
* Mongoose

### Authentication

* JWT (JSON Web Token)
* bcrypt.js

---

## Project Structure

```
Enterprise CRM System
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── crm-system/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   └── server.js
│
├── README.md
└── .gitignore
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/tanujaauike/Enterprise-CRM-System.git
```

### Backend

```bash
cd crm-system
npm install
npm start
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

Create a `.env` file inside the backend folder and add:

```
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key
```

---

## Current Status

Completed:

* Backend setup
* MongoDB Atlas connection
* User login API
* JWT authentication
* React login page
* API integration

Planned Features:

* Dashboard
* Customer Management
* Employee Management
* Lead Management
* Sales Tracking
* Reports
* Role-Based Access Control
* Profile Management

---

## Learning Outcomes

During this project I gained practical experience with:

* Building REST APIs
* Connecting React with Express
* MongoDB CRUD Operations
* JWT Authentication
* API Testing
* Project Structure in MERN Stack
* Git & GitHub Version Control

---

## Author

Tanuja Uike

Internship Project – #CodecTechnology

---

## License

This project is developed for educational and internship purposes.
