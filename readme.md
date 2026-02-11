# GoService

GoService is a production-ready backend service written in Go.  
It follows a clean, modular architecture and includes database migrations, environment configuration, and Docker-based deployment.

The project is structured to support scalable API development with PostgreSQL integration.

---

## Features

- Clean project architecture (`cmd/` + `internal/`)
- PostgreSQL integration
- Database migrations support
- Environment-based configuration
- Docker and Docker Compose setup
- Makefile for common development tasks

---

## Project Structure

- `cmd/` – Application entry point(s)
- `internal/` – Core business logic and service layers
- `migrations/` – Database migration files
- `docker-compose.yml` – Local development environment
- `env.example` – Environment configuration template
- `Makefile` – Common build and run commands

---

## Requirements

- Go 1.20+
- Docker & Docker Compose
- PostgreSQL (if running without Docker)

---

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/GoService.git
cd GoService
```

### 2. Configure Environment

Copy the example environment file:

```bash
cp env.example .env
```

Edit `.env` with your database and application settings.

---

## Running with Docker

Start the full development stack (including PostgreSQL):

```bash
docker-compose up --build
```

---

## Running Locally

Install dependencies:

```bash
go mod download
```

Run the application:

```bash
go run ./cmd
```

---

## Database Migrations

Run migrations using your preferred migration tool (as configured in the project).

Example:

```bash
make migrate-up
```

---

## Development

Build the service:

```bash
go build ./cmd
```

Run tests:

```bash
go test ./...
```

---
