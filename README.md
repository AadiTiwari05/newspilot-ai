# 📰 NewsPilot AI — Autonomous News Aggregation & Publishing Agent

🌐 **Live Demo:** [newspilot-ai-purplewave.vercel.app](https://newspilot-ai-purplewave.vercel.app/)  
⚙️ **Backend API:** [newspilot-ai-production.up.railway.app/health](https://newspilot-ai-production.up.railway.app/health)

An AI-powered autonomous news agent that fetches articles from 30+ RSS sources (and optionally NewsAPI), removes semantic duplicates using sentence embeddings, summarizes and classifies stories with Groq LLM, and publishes them to a React web app on an automated schedule.

![NewsPilot AI Preview](https://github.com/user-attachments/assets/07142275-33e9-4698-a167-2d59badd3fa1)

## ✨ Core Features
- **Async Multi-Source Ingestion:** Fetches articles concurrently from configurable RSS feeds (`backend/rss_sources.yaml`) and optional NewsAPI.
- **Semantic Deduplication:** Uses `all-MiniLM-L6-v2` embeddings + cosine similarity to filter redundant stories across outlets.
- **LLM Summarization & Classification:** Uses Groq API (with automatic model fallback, configurable via `GROQ_MODEL`) to generate concise summaries and categorize articles.
- **Automated Scheduling + Live Progress:** Runs on startup and refreshes every 6 hours via `APScheduler`, with live stage/progress tracking (`/api/progress`) and manual refresh (`/api/refresh`).
- **SQLite Persistence:** Stores articles, categories, and pipeline state with paginated search and category filtering (`/api/news`).

---

## 🏗 Tech Stack
- **Frontend:** React 19, Vite, Tailwind CSS v4, Lucide Icons
- **Backend:** Flask, Flask-CORS, APScheduler, SQLite
- **AI / NLP:** Groq API (`openai/gpt-oss-20b` / `qwen/qwen3.8-27b` / `allam-2-7b`), `sentence-transformers` (`all-MiniLM-L6-v2`)
- **Ingestion & Scraping:** `feedparser`, `aiohttp`, `beautifulsoup4`, `lxml`

---

## 🛠 Local Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/AadiTiwari05/newspilot-ai.git
cd newspilot-ai
```

### 2️⃣ Configure Environment Variables
Create a `.env` file in the project root from `.env.example`:
```bash
cp .env.example .env
```
Add your keys to `.env`:
```env
GROQ_API_KEY=your_groq_api_key_here
# Optional:
NEWSAPI_KEY=
```
> Get a free Groq API key at [console.groq.com](https://console.groq.com).

### 3️⃣ Start the Flask Backend
```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # macOS/Linux (Windows: venv\Scripts\activate)
pip install -r requirements.txt
python3 server.py
```
The backend starts at `http://127.0.0.1:5000`, initializes `newspilot.db`, and runs the initial news pipeline.

### 4️⃣ Start the React Frontend
In a new terminal:
```bash
cd frontend
npm install
npm run dev
```
The frontend runs at `http://localhost:5173` and proxies `/api/*` requests to the Flask backend.

---

## 🚀 Deployment Guide

Because the backend loads `sentence-transformers` + PyTorch, it needs more than 512MB RAM. The easiest free/low-cost split deployment is:

### Backend (Railway — Docker)
1. Deploy from GitHub on **Railway** and set **Root Directory** to `backend` (uses `backend/Dockerfile`, which pre-downloads `all-MiniLM-L6-v2` and binds to `$PORT`).
2. Add Environment Variables:
   - `GROQ_API_KEY` (required)
   - `GROQ_MODEL` (optional, overrides default model fallback order)
   - `NEWSAPI_KEY` (optional)
3. Verify the health endpoint at `https://newspilot-ai-production.up.railway.app/health`.

### Frontend (Vercel)
1. Import the repo into **Vercel** and set the **Root Directory** to `frontend`.
2. Add the environment variable:
   - `VITE_API_URL=https://newspilot-ai-production.up.railway.app` (no trailing slash)
3. Deploy (`frontend/vercel.json` handles SPA routing).

---

## 📡 API Endpoints
- `GET /health` — Service healthcheck
- `GET /api/news?category=All&search=&page=1&limit=12` — Paginated, filterable, searchable articles
- `GET /api/categories` — Available article categories
- `GET /api/status` — Pipeline readiness and state
- `GET /api/progress` — Live pipeline stage and progress percentage
- `POST /api/refresh` — Trigger an asynchronous pipeline refresh

---

## 📜 License
This project is open-source and available under the **MIT License**.
