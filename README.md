

🔐 MERN Advanced Authentication

A full-stack authentication system built using the MERN Stack (MongoDB, Express, React, Node.js).
This project demonstrates a production-style authentication workflow including email verification, password recovery, and secure login using JWT.

It provides a complete authentication solution that can be integrated into modern web applications.

🚀 Features

🔐 Secure JWT-based authentication

👤 User Signup & Login

📧 Email Verification System

✉️ Welcome Email Template

🔑 Forgot Password / Reset Password

🚪 Logout Functionality

✔️ Auth Status Check Endpoint

🛡️ Protected Routes

🖥️ Fully functional Frontend UI

📊 Dashboard Page

⚡ Production-ready architecture

These features simulate how real-world authentication systems work in modern full-stack applications.

🧰 Tech Stack
Frontend

React

Vite

Tailwind CSS

Axios

Backend

Node.js

Express.js

Database

MongoDB

Mongoose

Authentication & Security

JWT (JSON Web Tokens)

bcrypt password hashing

Email Service

Mailtrap API

📁 Project Structure
mern-advanced-auth
│
├── backend
│   ├── controllers
│   ├── routes
│   ├── models
│   ├── middleware
│   └── utils
│
├── frontend
│   ├── src
│   │   ├── pages
│   │   ├── components
│   │   ├── store
│   │   └── utils
│
├── package.json
└── README.md
⚙️ Environment Variables

Create a .env file in the root directory.

MONGO_URI=your_mongo_uri
PORT=5000
JWT_SECRET=your_secret_key
NODE_ENV=development

MAILTRAP_TOKEN=your_mailtrap_token
MAILTRAP_ENDPOINT=https://send.api.mailtrap.io/

CLIENT_URL=http://localhost:5173
🛠️ Installation
1️⃣ Clone the repository
git clone https://github.com/your-username/mern-advanced-auth.git
cd mern-advanced-auth
2️⃣ Install dependencies
npm install
3️⃣ Build the project
npm run build
4️⃣ Start the application
npm run start
🌐 Application Workflow

User registers an account

System sends verification email

User verifies email

User can login securely

JWT token is generated for authenticated sessions

Users can reset passwords via email

Protected routes allow access only to authenticated users

📸 Screens

Signup Page

Login Page

Email Verification Page

Dashboard

Forgot Password

Reset Password

🎯 Learning Objectives

This project helps understand:

Full-stack authentication architecture

Secure password handling

JWT authentication flow

Email verification systems

Protecting frontend routes

Production-ready MERN architecture
