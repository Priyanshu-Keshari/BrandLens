<div align="center">

# 🔍 BrandLens

**AI-Powered Product & Brand Review Intelligence**

Collect public product reviews and brand mentions across Reddit, Google News, Hacker News, and Flipkart datasets — analyze sentiment, aspects, and feedback categories automatically, and explore insights in a clean interactive dashboard.

![Node.js](https://img.shields.io/badge/Node.js-Express%20%2B%20Mongoose-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask%20%2B%20Gemini%20AI-3776AB?style=flat-square&logo=python&logoColor=white)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20%2F%20CSS%20%2F%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

---

## ✨ What BrandLens Does

BrandLens turns scattered online product discussions into structured, actionable intelligence:

- **Multi-Source Review Collection:** Fetches public posts from **Reddit**, **Google News RSS**, **Hacker News**, and a bundled **Flipkart reviews dataset** (`src/data/flipkart_reviews.csv`) — or uses static mock posts (`USE_MOCK=true`) for offline testing.
- **AI & NLP Analysis:** Classifies each mention for:
  - **Relevance** (filters out noise/unrelated posts)
  - **Sentiment** (`Positive`, `Neutral`, `Negative`, score, and `1–5` derived rating)
  - **Category** (`Praise`, `Bug / Issue`, `Feature Request`, `Competitor Comparison`, `General`)
  - **Aspect Extraction** (separates `praisedAspects` vs `complainedAspects` such as battery, camera, price, UI, delivery, quality, comfort)
- **Competitor Benchmarking:** Track both your `own_product` and `competitor_product` entries and compare ratings & sentiment side by side.
- **Interactive Dashboard UI:** Responsive web UI (`frontend/`) with Warm Light & Winter Night themes, charts, review filtering, report history, and built-in demo mock data when no backend URL is connected.

---

## 🏗️ How It Works

```text
┌──────────────────────┐        ┌──────────────────────────┐        ┌────────────────────────┐
│   Frontend UI        │        │   Node.js Backend        │        │   Python AI Service    │
│   frontend/          │        │   src/server.js (:5000)  │───────▶│   python_ai/app.py     │
│   (:3000)            │        │                          │  POST  │   (:8000)              │
│                      │        │  • Fetchers (Reddit,     │/analyze│  • Gemini API batch    │
│  • Charts & Reports  │        │    News, HN, Flipkart)   │        │  • VADER + Aspect NLP  │
└──────────────────────┘        │  • REST API (/api/*)     │        └────────────────────────┘
                                └─────────────┬────────────┘
                                              │
                                              ▼
                                ┌──────────────────────────┐
                                │        MongoDB           │
                                │  ProductTracker & Review │
                                └──────────────────────────┘
```

---

## 🧰 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Vanilla HTML, CSS, JavaScript (`frontend/index.html`, `app.js`, `charts.js`, `mockData.js`) |
| **Backend API** | Node.js, Express, Mongoose, `rss-parser`, `dotenv`, `cors` |
| **AI / NLP Service** | Python 3, Flask, `google-genai`, `vaderSentiment`, `scikit-learn`, `pandas` |
| **Database** | MongoDB (via `MONGO_URI`) |

---

## 📁 Project Structure

```text
BrandLens/
├── frontend/                  # Interactive dashboard UI (works standalone with mock data too)
│   ├── index.html
│   ├── app.js
│   ├── charts.js
│   ├── mockData.js
│   └── styles.css
├── python_ai/                 # Flask AI & NLP microservice
│   ├── app.py                 # Entrypoint (GET /health, POST /analyze)
│   ├── requirements.txt
│   ├── ai/
│   │   ├── gemini_analyzer.py # Batch & single-post analysis via Gemini API
│   │   └── summarizer.py      # Feedback categorization & suggestions
│   └── nlp/
│       ├── aspects.py         # Aspect extraction
│       ├── relevance.py       # Brand/keyword relevance filter
│       └── sentiment.py       # VADER sentiment & rating derivation
└── src/                       # Node.js Express + MongoDB backend
    ├── server.js              # Express app entrypoint
    ├── config/db.js           # MongoDB connection
    ├── models/
    │   ├── ProductTracker.js  # Tracked brands/products schema
    │   └── Review.js          # Analyzed reviews schema
    ├── routes/
    │   ├── analyzeRoutes.js   # POST /api/analyze (one-call create + scan + report)
    │   ├── trackerRoutes.js   # CRUD for product trackers
    │   ├── scanRoutes.js      # POST /api/scan
    │   ├── reportRoutes.js    # Summary, filtered reviews, comparison, frontend payload
    │   └── devRoutes.js       # DELETE /api/dev/reset
    ├── services/
    │   ├── fetcher.js         # Reddit, Google News RSS, Hacker News, Mock posts
    │   ├── flipkartDataset.js # Balanced sampler for Flipkart CSV dataset
    │   └── analyzer.js        # Calls Python AI service (with optional local fallback)
    └── data/
        ├── flipkart_reviews.csv
        └── mockPosts.js
```

---

## 🚀 Quick Start (Easy Mode)

### 1. Prerequisites
Make sure you have:
- **Node.js** (v18+ recommended)
- **Python** (3.10+ recommended)
- **MongoDB** connection string (local MongoDB or [MongoDB Atlas](https://www.mongodb.com/atlas))
- **Gemini API Key** *(optional — needed for Gemini-powered analysis in `python_ai/`; otherwise set `USE_NLP_FALLBACK=true`)*

---

### 2. Install Dependencies

**Backend (Node.js):**
```bash
npm install
```

**AI Microservice (Python):**
```bash
pip install -r python_ai/requirements.txt
```

---

### 3. Configure `.env`

Create a `.env` file in the root folder (`BrandLens/.env`):

```env
# Server
PORT=5000
PYTHON_PORT=8000

# Database (Required for Node.js backend)
MONGO_URI=mongodb://127.0.0.1:27017/brandlens

# Python AI Microservice
NLP_SERVICE_URL=http://127.0.0.1:8000/analyze
GEMINI_API_KEY=your_gemini_api_key_here

# Modes
USE_MOCK=false
USE_NLP_FALLBACK=true
```

---

### 4. Run Everything

Open **3 terminals** from the `BrandLens/` root directory:

**Terminal 1 — Python AI Service (`:8000`)**
```bash
python python_ai/app.py
```

**Terminal 2 — Node.js Backend (`:5000`)**
```bash
npm start
# or for auto-reload during development:
npm run dev
```

**Terminal 3 — Frontend Dashboard (`:3000`)**
```bash
python -m http.server 3000 -d frontend
```

Now open **`http://localhost:3000`** in your browser!

> **Tip:** Want to preview only the UI without setting up MongoDB or API keys? Just run Terminal 3 (`python -m http.server 3000 -d frontend`) and open `http://localhost:3000` — the frontend includes built-in demo data automatically.

---

## 🔌 API Reference

### Node.js Backend (`http://localhost:5000`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check & `mockMode` status |
| `POST` | `/api/analyze` | **All-in-one:** finds/creates tracker, runs scan, returns summary + reviews |
| `POST` | `/api/trackers` | Create a new product tracker (`own_product` or `competitor_product`) |
| `GET` | `/api/trackers` | List all tracked products |
| `DELETE` | `/api/trackers/:id` | Delete a tracker and its saved reviews |
| `POST` | `/api/scan` | Scan all trackers (or `?trackerId=<id>`) and store analyzed reviews |
| `GET` | `/api/reports/summary/:trackerId` | Aggregated rating, sentiment breakdown, praised/complained aspects |
| `GET` | `/api/reports/reviews/:trackerId` | Filtered reviews (`?sentiment=`, `?category=`, `?aspect=`) |
| `GET` | `/api/reports/compare` | Compare `own_product` vs `competitor_product` trackers |
| `GET` | `/api/reports/frontend/:trackerId` | Frontend-formatted report JSON |
| `DELETE` | `/api/dev/reset` | Clear all trackers and reviews from the database |

#### Example: One-Call Analysis (`POST /api/analyze`)
```bash
curl -X POST http://localhost:5000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "companyName": "Nothing",
    "productKeyword": "Phone 3",
    "type": "own_product"
  }'
```

---

### Python AI Service (`http://localhost:8000`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Liveness probe (`{"status": "ok"}`) |
| `POST` | `/analyze` | Supports 3 modes: batch posts (`posts`), single post (`title`/`content`), or full NLP report (`brand` + `mentions`) |

---

## ⚙️ Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `5000` | Port for the Node.js Express backend |
| `PYTHON_PORT` | `8000` | Port for the Python Flask AI service |
| `MONGO_URI` | *(required)* | MongoDB connection URI used by Mongoose |
| `NLP_SERVICE_URL` | *(optional)* | URL of Python `/analyze` endpoint (e.g. `http://127.0.0.1:8000/analyze`) |
| `GEMINI_API_KEY` | *(optional)* | Google Gemini API key for `gemini_analyzer.py` |
| `USE_MOCK` | `false` | Set `true` to use `src/data/mockPosts.js` instead of live web scraping |
| `USE_NLP_FALLBACK` | `false` | Set `true` to fall back to Node's built-in keyword analyzer if Python AI is offline |

---

<div align="center">
Made for fast, structured brand & product review intelligence.
</div>
