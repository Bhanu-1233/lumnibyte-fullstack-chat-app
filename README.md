# Lumibyte Chat — Fullstack (Backend + Frontend)

A ready-to-run mock Chat SPA with:
- 🧠 Backend: Node + Express mock API
- 💬 Frontend: React + Tailwind (SPA, Sidebar + Chat + Tables + Dark mode)

## Prerequisites
- Node **20.x LTS** recommended (CRA 5 is most stable on Node 20).
  - If you use nvm (Windows): `nvm install 20.18.0 && nvm use 20.18.0`

## Setup (one-time)
```bash
# from the project root (lumibyte-fullstack)
npm install                 # installs 'concurrently' at root
(cd backend && npm install) # backend deps
(cd frontend && npm install) # frontend deps
```

## Run both servers together
```bash
npm run dev
```
- Backend: http://127.0.0.1:4000
- Frontend: http://localhost:3000

> If port 4000 is taken, set `PORT=5001` before starting backend (Windows PowerShell: `$env:PORT=5001`).
> The frontend uses `REACT_APP_API_BASE` from `frontend/.env` (defaults to http://127.0.0.1:4000).

## Build frontend
```bash
cd frontend
npm run build
```

## API Endpoints
- `GET /api/sessions` — list session summaries
- `GET /api/new-chat` — create new session → `{ sessionId }`
- `GET /api/session/:id` — full conversation
- `POST /api/chat/:id` — body `{ question: string }` → structured answer
```json
{
  "answerText": "Here’s a small mock sales report:",
  "table": {
    "columns": ["Region","Orders","AOV ($)","Revenue ($)"],
    "rows": [["North",120,45,5400], ["South",90,42,3780], ["West",60,50,3000]]
  },
  "sessionId": "sess-..."
}
```
