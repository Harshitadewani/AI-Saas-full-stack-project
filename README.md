🚀 Full Stack AI SaaS Platform

A modern Full Stack AI SaaS web application that provides multiple AI-powered services such as content generation, image generation, background removal, and resume review — all in one unified platform.

This project is built with a scalable architecture, secure authentication, and real-time AI integrations.

🛠 Tech Stack
Frontend

⚛️ React.js

🎨 Tailwind CSS

Backend

🟢 Node.js

🚂 Express.js

Database

🐘 PostgreSQL

AI Integration

🤖 Gemini API

Authentication & Security
🔐 JWT (JSON Web Token)

🛡️ Protected Routes & Role-Based Access

✨ Key Features

🔐 Secure user authentication & authorization using JWT

🧠 AI-powered content generation

🖼️ AI-based image generation

✂️ Background removal from images

📄 Resume review & feedback using AI

⚡ Real-time AI responses with Gemini API

🎨 Fully responsive & interactive UI using Tailwind CSS

🔒 Role-based protected routes

🧩 Project Architecture:-
Frontend

Handles user interface, routing, and user interactions.

Backend

Provides RESTful APIs and manages business logic.

Gemini API

Processes AI requests and generates intelligent responses.

PostgreSQL

Stores user data, AI usage data, and application records.

JWT

Secures APIs and manages user authentication sessions.

📂 Folder Structure (Overview)
/client        → React frontend

/server        → Node.js & Express backend

/controllers   → API business logic

/routes        → RESTful API routes

/middlewares   → Authentication & security

/configs       → Database & API configurations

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

Create a .env file inside the server folder and add:

PORT=5000
DATABASE_URL=your_postgresql_url
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key

📡 API Endpoints (Sample)
Method	Endpoint	Description

POST	/auth/register	User Registration

POST	/auth/login	User Login

POST	/ai/generate-content	AI Content Generation

POST	/ai/generate-image	AI Image Generation

POST	/ai/remove-background	Background Removal

POST	/ai/resume-review	Resume Review

🚀 Future Enhancements

💳 Subscription-based plans

📊 AI usage limits per user

🧑‍💼 Admin dashboard

💰 Payment gateway integration

🗂️ AI history & downloadable outputs
