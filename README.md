🎓 Student Management System

A full-stack Student Management System built using React + Node.js + Express + Firebase, following separate backend and frontend architecture.

📌 Project Overview

This project is a web-based Student Management System that allows users to:

🔐 User Authentication

➕ Add Student Records

📋 View Student List

✏️ Update Student Details

❌ Delete Student Records

🗄️ Database storage using Firebase Firestore

📂 Project Structure
student-system-separate/
│
├── backend/                 # Node.js + Express Backend
│   ├── config/
│   ├── middleware/
│   ├── routes/
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── frontend/                # React + Vite Frontend
    ├── src/
    ├── public/
    ├── package.json
    └── .env
🛠 Tech Stack
Backend

Node.js

Express.js

Firebase Admin SDK

JWT Authentication

REST API Architecture

Frontend

React 18

Vite

Tailwind CSS

Firebase Client SDK

✨ Features

✅ User Registration & Login
✅ Protected Routes
✅ Student CRUD Operations
✅ Firestore Database Integration
✅ Responsive Modern UI
✅ Separate Backend and Frontend Servers

⚙️ Installation & Setup
🔹 Clone Repository
git clone https://github.com/your-username/student-management-system.git
cd student-management-system
🚀 Backend Setup
Navigate to backend folder
cd backend
Install dependencies
npm install
Start backend server
npm start

Backend runs on:

http://localhost:5000
🎨 Frontend Setup
Navigate to frontend folder
cd frontend
Install dependencies
npm install
Start frontend server
npm run dev

Frontend runs on:

http://localhost:3000
🔑 Environment Variables
Backend .env

Backend credentials are already configured.

Required variables include:

PORT=5000
Frontend .env

Create .env file inside frontend folder.

Add Firebase Web Configuration:

VITE_FIREBASE_API_KEY=xxxx
VITE_FIREBASE_AUTH_DOMAIN=xxxx
VITE_FIREBASE_PROJECT_ID=xxxx
VITE_FIREBASE_STORAGE_BUCKET=xxxx
VITE_FIREBASE_MESSAGING_SENDER_ID=xxxx
VITE_FIREBASE_APP_ID=xxxx

VITE_API_URL=http://localhost:5000/api
🧪 Running Both Servers

Open two terminals:

Terminal 1
cd backend
npm start
Terminal 2
cd frontend
npm run dev

Then open:

http://localhost:3000
🌐 Deployment
Backend Deployment

Push code to GitHub

Deploy backend using Render / similar platforms

Add environment variables

Frontend Deployment

Deploy frontend using Vercel / Netlify

Configure environment variables

🔧 Troubleshooting
Port Already in Use

Change backend port:

backend/.env
PORT=5001
CORS Error

Backend CORS is already enabled.

👨‍💻 Author

Keshani Amanda
HNDIT – Rathnapura ATI

❤️ Project Status

✅ Completed
✅ Production Ready Architecture