# TaskFlow Pro — Backend API

A secure, RESTful task management backend built with **Python, FastAPI, PostgreSQL, and SQLAlchemy**.

TaskFlow Pro provides user authentication, authorization, task management, database persistence, and API functionality through a well-structured backend architecture.

# TaskFlow Pro

[![Python](https://img.shields.io/badge/Python-3.14+-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker)](https://www.docker.com/)

**Live Backend:** [TaskFlow Pro API](https://taskflow-proo-01ee7.containers.snapdeploy.app)

**API Documentation:** [Swagger UI](https://taskflow-proo-01ee7.containers.snapdeploy.app/docs)

**Repository:** https://github.com/ahmed0-17/TaskFlow_Pro

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database Setup](#database-setup)
- [Run the Application](#run-the-application)
- [Running with Docker](#running-with-docker)
- [API Documentation](#api-documentation)
- [API Endpoints](#api-endpoints)
- [Running Tests](#running-tests)
- [Database Migrations](#database-migrations)
- [Production Deployment](#production-deployment)
- [Security Practices](#security-practices)
- [Contributing](#contributing)
- [Author](#author)

---

## Overview

TaskFlow Pro is a backend application designed to support a task management platform.

It provides a structured REST API through which authenticated users can manage their tasks securely.

The backend handles:

- User registration and authentication.
- JWT-based authorization.
- Secure password hashing.
- Task creation and management.
- User-specific task ownership.
- Database operations and relationships.
- Pagination, searching, sorting, and filtering.
- Request validation and error handling.

The project follows modular backend development practices and uses PostgreSQL for persistent data storage.

## Features

### Authentication & Authorization
- User registration and login.
- JWT-based authentication.
- Secure password hashing using Argon2.
- Protected API endpoints.
- User-specific authorization and task ownership.

### Task Management
- Create, retrieve, update, and delete tasks.
- Retrieve tasks belonging to the authenticated user.
- Pagination for task collections.
- Search tasks.
- Sort and filter task results.

### Backend Engineering
- RESTful API architecture.
- FastAPI request handling.
- Pydantic validation.
- SQLAlchemy ORM.
- Alembic database migrations.
- Structured error handling.
- CORS configuration.
- API rate limiting.

### Infrastructure & Testing
- Docker containerization.
- Docker Compose for local development.
- PostgreSQL database integration.
- Environment-based configuration.
- Automated tests using Pytest.
- Hosted PostgreSQL using Neon.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Data Validation | Pydantic |
| Authentication | JWT |
| Password Hashing | Argon2 |
| Rate Limiting | SlowAPI |
| Testing | Pytest |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| Production Database | Neon PostgreSQL |
| Deployment | SnapDeploy |

## Project Architecture

The project follows a modular structure to separate API handling, business logic, database operations, and application configuration.

```text
TaskFlow_Pro/
│
├── app/
│   ├── api/
│   │   └── v1/
│   │       └── endpoints/
│   │           ├── auth.py
│   │           └── tasks.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── exceptions.py
│   │   ├── limiter.py
│   │   ├── security.py
│   │   └── token_utils.py
│   │
│   ├── dependencies/
│   │   └── auth.py
│   │
│   ├── models/
│   │   ├── task.py
│   │   └── users.py
│   │
│   ├── repositories/
│   │   ├── task_repository.py
│   │   └── user_repository.py
│   │
│   ├── schemas/
│   │   ├── task.py
│   │   ├── token.py
│   │   └── user.py
│   │
│   ├── services/
│   │   ├── task_service.py
│   │   └── user_service.py
│   │
│   └── main.py
│
├── alembic/
│   ├── versions/
│   └── env.py
│
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_db.py
│   ├── test_models.py
│   ├── test_schemas.py
│   └── test_tasks.py
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── alembic.ini
├── .dockerignore
├── .gitignore
└── README.md
```

*Note: This is a conceptual overview. Refer to the repository for the exact current file structure.*

---

# Getting Started

Follow these instructions to run TaskFlow Pro on your local machine.

## Prerequisites

Before starting, make sure you have installed:

| Software | Purpose |
|---|---|
| Python 3.14+ | Run the backend |
| PostgreSQL | Store application data |
| Git | Clone the repository |
| Docker Desktop | Optional containerized setup |

Useful installation resources:

- [Install Python](https://www.python.org/downloads/)
- [Install PostgreSQL](https://www.postgresql.org/download/)
- [Install Git](https://git-scm.com/downloads)
- [Install Docker Desktop](https://www.docker.com/products/docker-desktop/)

## 1. Clone the Repository

Open your terminal or PowerShell and run:

```bash
git clone https://github.com/ahmed0-17/TaskFlow_Pro.git
```

Navigate into the project directory:

```bash
cd TaskFlow_Pro
```

## 2. Create a Virtual Environment

A virtual environment isolates project dependencies from other Python projects.

Create one:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

After activation, your terminal should display `(.venv)`.

## 3. Install Dependencies

Install all required Python packages:

```bash
python -m pip install -r requirements.txt
```

This installs FastAPI, SQLAlchemy, Pydantic, database drivers, authentication libraries, and other project dependencies.

## Environment Variables

The application uses environment variables to manage sensitive configuration.

Create a file named `.env` in the project root.

Your `.env` file should contain:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/taskflow_db

SECRET_KEY=your_secure_random_secret_key
```

### Environment Variable Explanation

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `SECRET_KEY` | Secret used for JWT signing |

**Important Security Notes:**

- Replace the database credentials with your own.
- Generate a strong, random `SECRET_KEY`.
- Never commit `.env` to GitHub.
- Never share production credentials publicly.
- Keep `.env.example` free of real secrets.

## Database Setup

TaskFlow Pro uses PostgreSQL as its relational database.

### Option A: Local PostgreSQL

If PostgreSQL is installed locally:

**Step 1:** Open PostgreSQL using pgAdmin or `psql`.

**Step 2:** Create a database:

```sql
CREATE DATABASE taskflow_db;
```

**Step 3:** Update your `.env` file:

```env
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/taskflow_db
```

Replace `postgres` and `your_password` with your own PostgreSQL username and password.

**Step 4:** Make sure the PostgreSQL service is running.

### Option B: Hosted PostgreSQL

You can also use a hosted PostgreSQL provider such as [Neon](https://neon.tech/).

1. Create a PostgreSQL project.
2. Obtain its connection string.
3. Add the connection string to your `.env` file.
4. Keep the connection string private.

```env
DATABASE_URL=your_hosted_postgresql_connection_string
```

Use only one database configuration at a time.

## Database Migrations

TaskFlow Pro uses Alembic to manage database schema changes.

After configuring the database, apply migrations:

```bash
python -m alembic upgrade head
```

This creates or updates the required database tables.

To check the current migration:

```bash
python -m alembic current
```

---

## Run the Application

Once dependencies, environment variables, and database migrations are configured, start the development server:

```bash
python -m uvicorn app.main:app --reload
```

The backend should now be running locally.

**Local API URL:**

```text
http://127.0.0.1:8000
```

**Interactive API Documentation:**

```text
http://127.0.0.1:8000/docs
```

**Alternative Documentation:**

```text
http://127.0.0.1:8000/redoc
```

To stop the development server, press `CTRL + C`.

---

## Running with Docker

TaskFlow Pro also supports Docker for containerized development.

Docker Compose manages the API and PostgreSQL services together.

### Prerequisites

- Docker Desktop installed.
- Docker Desktop running.

### 1. Configure Environment Variables

Create the required `.env` file in the project root before starting the containers.

### 2. Build and Start Containers

```bash
docker compose up --build -d
```

This builds the API image and starts the configured services.

### 3. Check Running Containers

```bash
docker compose ps
```

### 4. View API Logs

```bash
docker compose logs -f api
```

### 5. Stop Containers

```bash
docker compose down
```

To stop containers without deleting the database volume, use the command above.

**Note:** Do not use `docker compose down -v` unless you intentionally want to remove the associated volumes and their stored database data.

---

## API Documentation

TaskFlow Pro uses FastAPI's automatic API documentation.

Once the server is running, open:

| Documentation | URL |
|---|---|
| Swagger UI | `/docs` |
| ReDoc | `/redoc` |

Swagger UI allows developers to:

- Explore available API endpoints.
- View request and response schemas.
- Test API requests.
- Authenticate using JWT when supported by the configured security scheme.
- Inspect HTTP responses and status codes.

## API Endpoints

The backend exposes versioned REST API routes.

### Authentication

Base route:

```text
/api/v1/auth
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Register a new user |
| POST | `/api/v1/auth/login` | Authenticate a user |
| GET | `/api/v1/auth/me` | Retrieve authenticated user information |

### Tasks

Base route:

```text
/api/v1/tasks
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/tasks/` | Create a task |
| GET | `/api/v1/tasks/` | Retrieve tasks |
| GET | `/api/v1/tasks/{task_id}` | Retrieve a specific task |
| PUT/PATCH | `/api/v1/tasks/{task_id}` | Update a task |
| DELETE | `/api/v1/tasks/{task_id}` | Delete a task |

Protected endpoints require appropriate authentication.

For exact request schemas, response structures, query parameters, and supported HTTP methods, refer to the live Swagger documentation.

---

## Running Tests

TaskFlow Pro uses Pytest for automated testing.

Run the complete test suite:

```bash
python -m pytest
```

Run tests with detailed output:

```bash
python -m pytest -v
```

Run tests with short tracebacks:

```bash
python -m pytest -q
```

Make sure your test environment and database configuration are properly set up before running tests.

---

## Database Migrations

Alembic manages database schema versions.

### Apply Existing Migrations

```bash
python -m alembic upgrade head
```

### Check Current Migration

```bash
python -m alembic current
```

### View Migration History

```bash
python -m alembic history
```

### Generate a New Migration

After modifying SQLAlchemy models:

```bash
python -m alembic revision --autogenerate -m "describe your changes"
```

Review the generated migration before applying it.

---

## Production Deployment

TaskFlow Pro is deployed using SnapDeploy, with Neon PostgreSQL providing the hosted database.

Production environment variables must be configured through the hosting platform:

```env
DATABASE_URL=your_neon_connection_string
SECRET_KEY=your_production_secret_key
```

Never use local development credentials in production.

### Production Considerations

- Configure secure environment variables.
- Use a hosted PostgreSQL database.
- Apply database migrations before relying on schema updates.
- Keep secrets out of source control.
- Use HTTPS for public API access.
- Monitor deployment logs for application errors.

**Live Backend:** `https://taskflow-proo-01ee7.containers.snapdeploy.app`

**Live API Documentation:** `https://taskflow-proo-01ee7.containers.snapdeploy.app/docs`

---

## Security Practices

The project incorporates several backend security practices:

- Password hashing using Argon2.
- JWT-based authentication.
- User-level resource authorization.
- Environment-based secret management.
- Request validation using Pydantic.
- Rate limiting.
- CORS configuration.
- Protected database operations.

Security-sensitive values should never be hardcoded or committed to the repository.

## Contributing

Contributions, suggestions, and improvements are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Run the test suite.
5. Commit your changes.
6. Open a Pull Request.

Example:

```bash
git checkout -b feature/your-feature
```

```bash
git add .
git commit -m "Add: your feature description"
git push origin feature/your-feature
```

Please ensure that your changes do not introduce exposed secrets or break existing functionality.

## Future Improvements

Potential areas for future development include:

- Refresh token rotation.
- Role-based access control.
- Background job processing.
- Redis caching.
- Advanced task analytics.
- CI/CD automation.
- Application monitoring and observability.

## Author

**Ahmed Ali Malik**

Software Engineering Student | Backend & AI Engineering

- GitHub: [@ahmed0-17](https://github.com/ahmed0-17)
- Portfolio: [ahmedalimalik.dev](https://ahmedalimalik.dev)

---

If you find this project useful, consider giving the repository a star.

**Built with Python, FastAPI, and PostgreSQL.**
