# React + FastAPI + PostgreSQL (pgAdmin) — Login Example

This bundle gives you:
- A **FastAPI** backend with JWT auth, PostgreSQL storage, and CORS enabled.
- A **React (Vite)** frontend with a simple login page that calls the backend.

## How to run

### 1) Backend
See: `backend/README.md`

Quick start:
```bash
cd backend
python -m venv .venv
# activate venv...
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your Postgres details (you can use pgAdmin to create DB/user)
python -m uvicorn app.main:app --reload
```

### 2) Frontend
```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

### 3) Register a user and log in
- POST `http://localhost:8000/auth/register` with JSON body: `{"email":"you@example.com","password":"secret"}`
- Then use the login page at http://localhost:5173
