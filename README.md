🚀 Full Stack AI SaaS Platform

A modern Full Stack AI SaaS web application that provides multiple AI-powered services such as content generation, image generation, background removal, and resume review — all in one platform.

🛠 Tech Stack

Frontend

React.js

Tailwind CSS

Backend

Node.js

Express.js

Database

PostgreSQL

AI Integration

Gemini API

Authentication

JWT (JSON Web Token)

✨ Features

🔐 Secure user authentication and authorization using JWT

🧠 AI-powered content generation

🖼️ Image generation using AI

✂️ Background removal from images

📄 AI-based resume review and feedback

⚡ Real-time AI responses using Gemini API

🎨 Fully responsive and interactive UI with Tailwind CSS

🔒 Protected routes with role-based access control

🧩 Project Architecture

Frontend handles user interaction and UI

Backend exposes RESTful APIs

Gemini API processes AI requests

PostgreSQL stores user and application data

JWT secures APIs and routes

📂 Folder Structure (Overview)
/client        → React frontend
/server        → Node.js & Express backend
/controllers   → API logic
/routes        → REST API routes
/middlewares   → Auth & security
/configs       → Database & API configs

⚙️ Installation & Setup
1️⃣ Clone the Repository

git clone https://github.com/your-username/your-repo-name.git

2️⃣ Install Dependencies

Frontend

cd client
npm install
npm run dev


Backend

cd server
npm install
npm start

🔐 Environment Variables

Create a .env file in the backend folder and add:

PORT=5000
DATABASE_URL=your_postgresql_url
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key

📡 API Endpoints (Sample)

POST /auth/register – User Registration

POST /auth/login – User Login

POST /ai/generate-content – AI Content Generation

POST /ai/generate-image – AI Image Generation

POST /ai/remove-background – Image Background Removal

POST /ai/resume-review – Resume Review

🚀 Future Enhancements

Subscription-based plans

Usage limits per user

Admin dashboard

Payment gateway integration

AI chat history and downloads
