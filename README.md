# Simple Interest Calculator

A full-stack simple interest calculator project with:
- Spring Boot backend
- React + Vite frontend

## Project Structure

- `backend/` - Spring Boot API and static page
- `frontend/` - React application

## Features

- Calculate simple interest using:
  - Principal
  - Rate
  - Time
- Backend endpoint for calculation
- Frontend UI for user input

## Tech Stack

- Java 17
- Spring Boot 3
- Maven
- React
- Vite
- Node.js / npm

## Run Locally

### 1) Start Backend

```bash
cd backend
./mvnw spring-boot:run
```

Backend runs at:
- http://localhost:8080
- Calculator page: http://localhost:8080/si.html

### 2) Start Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:
- http://localhost:5173

## Backend API

Simple interest endpoint:

```http
GET /si?principal=1000&rate=5&time=2
```

Example:

```text
Simple Interest = 100.0
```

## GitHub

Repository:
- https://github.com/revurimanoj/Simple_interest
