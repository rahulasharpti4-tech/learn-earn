# 🚀 Skillzen — Quickstart

Get the **Learn & Earn** platform running locally in under 5 minutes.

---

## 📋 Prerequisites

- **Node.js** 20+ → https://nodejs.org
- **Docker Desktop** → https://www.docker.com/products/docker-desktop  *(easiest path — runs Postgres & Redis automatically)*
- **Git** (optional, for version control)

---

## ⚡ Option 1 — Full stack with Docker (recommended)

```bash
# 1. Set up backend env
cd backend
copy .env.example .env          # Windows
# cp .env.example .env          # macOS / Linux

# 2. Boot Postgres + Redis + Backend (auto-runs schema.sql on first start)
cd ..
docker-compose up -d

# 3. Start the frontend
cd frontend
copy .env.local.example .env.local
npm install
npm run dev
```

Open **http://localhost:3000** 🎉

API runs at **http://localhost:5000/api**

---

## ⚡ Option 2 — Manual (no Docker)

### Step 1 — Install Postgres 16 + Redis 7 locally
- Postgres: https://www.postgresql.org/download/
- Redis: https://redis.io/download (or use WSL/Memurai on Windows)

Create the database:
```bash
createdb skillzen
psql skillzen -f docs/schema.sql
```

### Step 2 — Backend
```bash
cd backend
copy .env.example .env       # then edit DATABASE_URL & REDIS_URL
npm install
npm run dev                  # → http://localhost:5000
```

### Step 3 — Frontend
```bash
cd frontend
copy .env.local.example .env.local
npm install
npm run dev                  # → http://localhost:3000
```

---

## 📂 What's Inside

```
learn-earn-platform/
├── README.md            # ⭐ Master documentation (start here)
├── QUICKSTART.md        # This file
├── docker-compose.yml   # One-command stack
├── frontend/            # Next.js 14 app
├── backend/             # Express + TypeORM API
└── docs/
    ├── schema.sql       # PostgreSQL schema
    ├── STRUCTURE.md     # Project layout reference
    └── deployment-guide.md
```

---

## 🧪 First API Test

After `docker-compose up -d`, hit:

```bash
curl -X POST http://localhost:5000/api/auth/register ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Rahul\",\"email\":\"rahul@test.com\",\"password\":\"password123\"}"
```

You should get back `{ user, accessToken, refreshToken }` ✅

---

## 🆘 Troubleshooting

| Issue | Fix |
|-------|-----|
| `Port 5432 in use` | Stop local Postgres or change port in `docker-compose.yml` |
| `Cannot find module` (backend) | Run `npm install` inside `backend/` |
| `next: command not found` | Run `npm install` inside `frontend/` |
| Khalti/eSewa errors | Add real keys to `backend/.env` (test keys work for dev) |

---

## 📚 Next Steps

1. Read **[README.md](README.md)** — full architecture, code walkthrough, deployment.
2. Add a real course via `POST /api/courses` (admin role required).
3. Deploy to **Vercel** (frontend) + **AWS App Runner** (backend) — see [docs/deployment-guide.md](docs/deployment-guide.md).
