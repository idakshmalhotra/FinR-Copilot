# AI Financial Risk Copilot

Production-ready full-stack agentic AI system for financial risk analysis from uploaded PDF/CSV files.

## Features
- FastAPI backend with modular architecture (`main.py`, `rag.py`, `agent.py`, `tools.py`)
- Document ingestion for PDF and CSV
- Intelligent chunking and embeddings into Chroma vector store
- RAG pipeline for context-aware reasoning
- Tool-based agentic workflow with multi-step analysis
- Structured JSON output:
  - `summary`
  - `risks`
  - `severity_score`
  - `recommendations`
  - `confidence_score` (bonus)
- React + Tailwind frontend with file upload and chat analysis interface
- Session memory for conversation context
- Logging and Docker support

## Folder Structure
```text
project 4-4/
  backend/
    app/
      __init__.py
      config.py
      schemas.py
      rag.py
      tools.py
      agent.py
      main.py
    data/
      uploads/
      vectorstore/
    requirements.txt
    .env.example
    Dockerfile
  frontend/
    src/
      components/
        UploadPanel.jsx
        ChatPanel.jsx
      App.jsx
      index.css
      main.jsx
    package.json
    index.html
    tailwind.config.js
    postcss.config.js
    vite.config.js
    .env.example
  docker-compose.yml
  .gitignore
```

## Backend Setup
1. Create virtual environment and install dependencies:
   ```bash
   cd backend
   python -m venv .venv
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
2. Configure environment variables:
   ```bash
   copy .env.example .env
   ```
   Configure provider settings in `backend/.env`.
   - For Gemini:
     - `LLM_PROVIDER=gemini`
     - `GOOGLE_API_KEY=...`
     - `MODEL_NAME=models/gemini-2.5-flash`
     - Embeddings are local/offline for ingestion in Gemini mode.
   - For OpenAI:
     - `LLM_PROVIDER=openai`
     - `OPENAI_API_KEY=...`
     - `MODEL_NAME=gpt-4o-mini`
     - `EMBEDDING_MODEL=text-embedding-3-small`
3. Run API:
   ```bash
   python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
   ```

## Frontend Setup
1. Install dependencies and run app:
   ```bash
   cd frontend
   npm install
   copy .env.example .env
   npm run dev
   ```
2. Open `http://127.0.0.1:5173`.

## API Endpoints
- `GET /health` -> health check
- `POST /upload` -> upload and index `PDF`/`CSV`
- `POST /analyze` -> run agent analysis on query

### Example Analyze Request
```json
{
  "query": "Identify top liquidity and solvency risks from uploaded reports.",
  "session_id": "team-alpha"
}
```

## Docker Run (Optional)
1. Create `backend/.env` from `.env.example` and configure either Gemini or OpenAI keys.
2. Run:
   ```bash
   docker compose up --build
   ```
3. Access:
   - Frontend: `http://127.0.0.1:5173`
   - Backend: `http://127.0.0.1:8000`

## Deploy Backend On Render
1. Push this repository to GitHub.
2. In Render, create a new `Blueprint` service from the repository.
3. Render will detect `render.yaml` and create the backend web service using `backend/` as root.
4. In Render dashboard, set required environment variables:
  - `LLM_PROVIDER` = `gemini` or `openai`
  - `GOOGLE_API_KEY` when using Gemini
  - `OPENAI_API_KEY` when using OpenAI
  - `MODEL_NAME` (example for Gemini: `models/gemini-2.5-flash`, example for OpenAI: `gpt-4o-mini`)
  - `EMBEDDING_MODEL` (required for OpenAI mode)
  - `CHROMA_COLLECTION` (optional, default `financial_docs`)
  - `CORS_ORIGINS` (set this to your Vercel frontend URL after frontend deploy)
5. Deploy and verify health endpoint at `/health`.

Notes:
- Render free instances sleep when idle.
- Uploaded files and vectorstore in `backend/data` are ephemeral unless you attach a persistent disk.

## Deploy Frontend On Vercel
1. In Vercel, import the same GitHub repository.
2. Set `Root Directory` to `frontend`.
3. Vercel will use `frontend/vercel.json` for build settings.
4. Add environment variable in Vercel project:
  - `VITE_API_BASE_URL` = your Render backend URL, for example `https://your-service.onrender.com`
5. Deploy frontend and copy the generated Vercel domain.
6. Go back to Render and set `CORS_ORIGINS` to that Vercel domain, then redeploy backend.

## Deployment Order
1. Deploy backend on Render first.
2. Deploy frontend on Vercel with the Render URL.
3. Update backend `CORS_ORIGINS` with Vercel URL and redeploy.

## Notes for Production Hardening
- Restrict CORS origins
- Add authentication and rate limits
- Add persistent conversation store (Redis/Postgres)
- Add async task queue for large document ingestion
- Add model fallback and retry policy

Daksh Malhotra Bharat Kumar