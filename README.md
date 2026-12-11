
# StockRoom

Inventory Management System – Phase 1

## Tech Stack

- Frontend: React 18, TypeScript, Vite
- Backend: Node.js 22, Express, TypeScript
- Database: PostgreSQL 16
- Cache: Redis 7
- Containers: Docker Compose

## Prerequisites

- Node.js 22
- npm
- Docker Desktop
- Git

## Project Structure

```text
stockroom-phase1-team_2/
├── backend/
│   └── src/
│       └── server.ts
├── frontend/
│   └── src/
├── docker-compose.yml
├── .gitignore
├── .nvmrc
└── README.md
```

## Start the Database Services

From the project root:

```bash
docker compose up -d
```

Check the containers:

```bash
docker compose ps
```

## Run the Backend

Open a terminal:

```bash
cd backend
npm install
npm run dev
```

Backend health check:

http://localhost:5000/health

## Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend:

http://localhost:5173

## Database Configuration

PostgreSQL:
- Host: localhost
- Port: 5432
- Database: stockroom
- Username: stockroom
- Password: stockroom_dev

Redis:
- Host: localhost
- Port: 6379

These are local development credentials only.
