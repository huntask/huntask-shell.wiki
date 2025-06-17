## Overview

A modern .NET microservices starter template. This solution demonstrates best practices for building, running, and maintaining distributed services with .NET 9, Docker, and GitHub Actions.

### Key Technologies

- **.NET 9** (Minimal API)
- **NuGet Package** (shared utilities)
- **PostgreSQL** (database)
- **Entity Framework** (ORM)
- **Docker & Docker Compose** (containerization)
- **GitHub Actions** (CI/CD)
- **PgAdmin** (database management)

### Services

- **Identity.Service** – User authentication and management
- **TodoList.Service** – Todo management API
- **PostgreSQL** – Main database
- **PgAdmin** – Database GUI (development only)

All services run in isolated Docker containers. Start the full stack with Docker Compose.

The `Service.Utils` package (local NuGet source) provides shared utilities for Minimal APIs.