# MelodyMart - Online Music Store

Full-stack Online Music Store web application built with **Spring Boot** (`backend/`) and **React + Vite + TypeScript + HeroUI** (`frontend/`).

## Project Structure

- `backend/` — Spring Boot 3.5.5 REST API (Java 24, PostgreSQL, Spring Security, JWT, JPA, Spring Mail)
- `frontend/` — React 18, Vite 6, TypeScript, HeroUI, Tailwind CSS v4 frontend application

## Getting Started

### 1. Database

Start PostgreSQL using Docker Compose from the `backend/` directory:

```bash
cd backend
docker compose up -d
```

### 2. Backend

Configure email environment variables if you want SMTP receipts enabled:

```bash
export MAIL_USERNAME=your-email@gmail.com
export MAIL_PASSWORD=your-app-password
```

Run the Spring Boot server (starts on `http://localhost:8082`):

```bash
cd backend
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Update `frontend/.env` (`REACT_APP_API_BASE_URL`) if your backend runs on a different host/port.
