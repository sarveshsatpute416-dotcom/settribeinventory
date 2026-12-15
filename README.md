# SETTribe Inventory Management System

Starter repository for the SETTribe intern assessment. The project is organized into a React frontend, a Spring Boot backend, and a MySQL database.

## Requirements

- Java 17 or newer
- Node.js and npm
- Docker Desktop, or a local MySQL 8.4 server

## First-time setup

1. Copy `.env.example` to `.env` and replace both sample passwords with local values. Do not commit `.env`.
2. Install and start Docker Desktop (or install MySQL 8.4 locally). Start MySQL with `docker compose up -d mysql`. The first startup creates the database and tables from `database/schema.sql`.
3. Install frontend dependencies: `cd frontend` then `npm install`.
4. Start the backend from the repository root: `.\scripts\start-backend.ps1`.
5. Start React in another terminal: `cd frontend` then `npm run dev`.

The backend listens on `http://localhost:8080`; Vite prints the frontend URL when it starts. The database is `settribe_inventory` on port `3306`.

If you use a local MySQL installation instead of Docker, create the `settribe_inventory` database, run `database/schema.sql`, and set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` to match your local connection.

## Current project layout

- `frontend/` - React + Vite app, with React Router installed
- `backend/` - Spring Boot REST API with Web MVC, Spring Data JPA, validation, MySQL Connector/J, and Maven Wrapper
- `database/schema.sql` - initial MySQL schema
- `docker-compose.yml` - local MySQL service

The assessment features (authentication, inventory APIs, and dashboard screens) are the next implementation steps.
