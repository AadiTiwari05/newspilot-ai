# 📰 NewsPilot AI — Autonomous News Aggregation & Publishing Agent

An AI-powered autonomous news agent that fetches articles from 30+ RSS sources (and optionally NewsAPI), removes semantic duplicates using sentence embeddings, summarizes and classifies stories with Groq LLM, and publishes them to a React web app on an automated schedule.

![NewsPilot AI Preview](https://github.com/user-attachments/assets/07142275-33e9-4698-a167-2d59badd3fa1)

## ✨ Core Features
- **Async Multi-Source Ingestion:** Fetches articles concurrently from configurable RSS feeds (`backend/rss_sources.yaml`) and optional NewsAPI.
- **Semantic Deduplication:** Uses `all-MiniLM-L6-v2` embeddings + cosine similarity to filter redundant stories across outlets.
- **LLM Summarization & Classification:** Uses Groq (`llama-3.3-70b-versatile`) to generate concise summaries and categorize articles.
- **Automated Scheduling + Live Progress:** Runs on startup and refreshes every 6 hours via `APScheduler`, with live stage/progress tracking (`/api/progress`) and manual refresh (`/api/refresh`).
- **SQLite Persistence:** Stores articles, categories, and pipeline state with paginated search and category filtering (`/api/news`).

---

## 🏗 Tech Stack
- **Frontend:** React 19, Vite, Tailwind CSS v4, Lucide Icons
- **Backend:** Flask, Flask-CORS, APScheduler, SQLite
- **AI / NLP:** Groq API (`llama-3.3-70b-versatile`), `sentence-transformers` (`all-MiniLM-L6-v2`)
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

### Backend (Hugging Face Spaces — Docker, 16GB RAM Free, or Railway)
1. Create a new **Hugging Face Space** with the **Docker** SDK (or a **Railway** service).
2. Point it to the `backend/` directory (uses `backend/Dockerfile`, which pre-downloads `all-MiniLM-L6-v2` and listens on `$PORT`, defaulting to `7860`).
3. Add your Secrets / Environment Variables:
   - `GROQ_API_KEY` (required)
   - `NEWSAPI_KEY` (optional)
4. Verify the health endpoint at `https://<your-backend-url>/health`.

### Frontend (Vercel or Netlify)
1. Import the repo into **Vercel** and set the **Root Directory** to `frontend`.
2. Add the environment variable:
   - `VITE_API_URL=https://<your-backend-url>` (no trailing slash)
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
