# 🎬 Movie Gold - Full Stack Application

Movie Gold is a modern Full-Stack web application designed for browsing a movie database, viewing trailers, and submitting user reviews. This project serves as a demonstration of integrating a Java Spring Boot backend with a React frontend, utilizing MongoDB Atlas as the cloud database provider.

---

## 🚀 Tech Stack

### Backend
- **Java 17** - Core programming language.
- **Spring Boot 3** - Framework for building the REST API (Spring Data MongoDB, Spring Web).
- **MongoDB Atlas** - Cloud-based NoSQL database.
- **Maven** - Dependency management and build tool.

### Frontend
- **React.js** - Functional components and Hooks for a dynamic UI.
- **Axios** - Handling asynchronous HTTP requests to the backend.
- **React Bootstrap** - Responsive UI components and styling.
- **React Player** - Integration for YouTube trailer playback.

---

## ✨ Key Features

- ✅ **Dynamic Movie Carousel:** A visually engaging home page displaying trending movies.
- ✅ **Trailer Integration:** Users can watch official trailers directly within the app via YouTube IDs.
- ✅ **Real-time Review System:** Allows users to submit reviews which are persisted in MongoDB and updated instantly.
- ✅ **CORS Configuration:** Fully configured backend for secure cross-origin communication between the frontend (port 3000) and backend (port 8080).
- ✅ **Clean Monorepo Architecture:** Clearly separated `backend` and `frontend` directories for better maintainability.

---

## 🛠️ Installation and Setup

### 1. Backend (Spring Boot)
1. Navigate to the `backend/` directory.
2. Create a `.env` file (refer to `.env.example`) and enter your MongoDB Atlas credentials.
3. Run the application:
   ```bash
   mvn spring-boot:run
