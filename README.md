# Enterprise AI Workspace (Aegis AI)

## Vision
A multi-tenant AI workspace where organizations can upload documents, build knowledge bases, create AI agents, automate workflows, chat with enterprise data, and expose AI APIs.

## Architecture
- **Backend:** FastAPI (Python 3.12), SQLAlchemy, PostgreSQL, Redis, Qdrant, Celery
- **Frontend:** Next.js (React), Tailwind CSS
- **AI Framework:** LangGraph, OpenAI/Gemini

## Setup

### Backend
1. Navigate to `backend/`
2. Create virtual environment: `python -m venv venv`
3. Activate it and run: `pip install -r requirements.txt`
4. Start services: `docker-compose up -d`
5. Run server: `uvicorn app.main:app --reload`

### Frontend
1. Navigate to `frontend/`
2. Install dependencies: `npm install`
3. Run dev server: `npm run dev`
