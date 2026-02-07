# Autora – Dockerized Full-Stack MERN Application

This repository contains the Docker setup for running the Autora full-stack MERN application using Docker Compose.

The application consists of:
- Frontend (React + Vite)
- Backend (Node.js + Express)
- MongoDB (Atlas – Cloud)

---

##  Architecture Overview

- Multi-container setup using Docker Compose
- Frontend and Backend run in separate containers
- Environment-based configuration
- CORS handled for cross-origin communication
- Backend connected to MongoDB Atlas

---

##  Prerequisites

Make sure you have installed:

- Docker Desktop
- Git

---

##  Setup Instructions

1. Clone the backend repository:

   git clone https://github.com/kartikgupta2003/Autora-Backend-.git

2. Clone the frontend repository:

   git clone https://github.com/kartikgupta2003/Autora-Frontend.git

3. Place both folders inside the same directory as this repository:

   Example structure:

   docker-autora/
      docker-compose.yml
      Backend/
      Frontend/

4. Create a `.env` file inside the Backend folder with:

   PORT=8000
   CLERK_SECRET_KEY
   MONGO_URI
   ARCJET_KEY
   ARCJET_ENV
   GEMINI_API_KEY
   CLOUDINARY_CLOUD_NAME
   CLOUDINARY_API_KEY
   CLOUDINARY_API_SECRET

5. Run the application:

   docker compose up --build

---

## Access the Application

Frontend:
http://localhost:3000

Backend:
http://localhost:8000

---

##  Key Concepts Implemented

- Dockerfile for both frontend and backend
- Docker Compose multi-service orchestration
- Build-time environment variables (Vite)
- Runtime environment variables (Node.js)
- Internal container networking
- CORS configuration

---

##  Author

Kartik Gupta
