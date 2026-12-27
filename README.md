
# Java Multi-Container Application with Docker Compose

Academic project demonstrating the deployment of three Java HTTP API instances and a PostgreSQL 16 database using Docker Compose.

## Technologies

- Java (JDK HTTP Server)
- Docker
- Docker Compose
- PostgreSQL 16
- SQL
- Git and GitHub

## Architecture

The application consists of four containerized services:

| Service | Host port |
|---|---|
| Java API - Instance 1 | 3001 |
| Java API - Instance 2 | 3002 |
| Java API - Instance 3 | 3003 |
| PostgreSQL 16 | 5432 |

All containers communicate through a Docker bridge network. PostgreSQL uses a named volume for data persistence and a bind mount for database initialization.

## Project structure

```text
lab02-docker-compose/
├── api/
│   ├── Dockerfile
│   └── src/Main.java
├── db-init/
│   └── init.sql
├── screenshots/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Sebastrome64/lab02-docker-compose.git
cd lab02-docker-compose
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the database credentials in the `.env` file before starting the services.

### 3. Build and start the containers

```bash
docker compose up -d --build
```

### 4. Verify running services

```bash
docker compose ps
```

### 5. Test the API instances

```bash
curl http://localhost:3001
curl http://localhost:3002
curl http://localhost:3003
```

### 6. Stop the application

```bash
docker compose down
```

## Deployment evidence

### Running containers

![Docker Compose services](./screenshots/docker-compose-ps.png)

### API instance responses

![API responses](./screenshots/curl-instancias.png)

## Key learning outcomes

- Containerization of Java applications.
- Multi-container orchestration with Docker Compose.
- Database configuration and initialization.
- Docker networking and persistent storage.
- Environment variable management.

## Author

**Sebastián José Salazar Aguilar**

Systems Engineering and Artificial Intelligence student at UPAO, Peru.

[LinkedIn](https://www.linkedin.com/in/sebastian-salazar-70a93533a/)
