# Hire_Lens

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Pydantic](https://img.shields.io/badge/Pydantic-Validated-E92063)](https://docs.pydantic.dev/)

**Hire_Lens** is an AI-powered resume analysis platform that compares a candidate's resume with a job description and produces an evidence-based ATS-style analysis.

It combines a **Next.js** frontend, **FastAPI** backend, **PyMuPDF** PDF text extraction, and a configurable AI layer supporting local **Ollama** (`qwen3:4b`) as well as OpenAI-compatible APIs.

---

## Features

- Upload a resume in PDF format and extract text with **PyMuPDF**.
- Paste a target job description and analyze resume-to-job alignment.
- Generate an overall match score with a section-by-section breakdown.
- Identify matched keywords, missing critical requirements, and nice-to-have skills.
- Surface observable ATS-related issues with evidence-based quick wins and rewrite suggestions.
- Validate AI output against a structured **Pydantic** response schema.
- Run local AI inference through **Ollama** (no API key required) or optional OpenAI API support.

---

## Tech Stack

- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS, ESLint
- **Backend:** Python, FastAPI, Pydantic, PyMuPDF, HTTPX, Ollama / OpenAI-compatible API

---

## Architecture

```text
Resume PDF
    │
    ▼
Next.js Frontend
    │
    ▼
FastAPI API
    ├── PyMuPDF (Resume text extraction)
    ▼
AI Analysis Service
    ├── Ollama / local Qwen model (qwen3:4b)
    └── OpenAI (optional)
    ▼
Structured AnalysisResult (Pydantic)
    ▼
Results Dashboard
```

---

## Project Structure

```text
Hire_Lens/
├── backend/
│   ├── prompts/
│   ├── routers/
│   ├── schemas/
│   ├── services/
│   ├── config.py
│   ├── main.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   └── lib/
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   └── .env.local.example
├── .gitignore
├── PRD.md
└── README.md
```

---

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/ayushdwivedi-stack/Hire_Lens.git
cd Hire_Lens
```

### 2. Backend setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
Copy-Item backend\.env.example backend\.env
```

Start Ollama and pull the model:

```bash
ollama serve
ollama pull qwen3:4b
```

Start the FastAPI server (`http://127.0.0.1:8000`, health check `GET /api/health`):

```bash
python -m uvicorn backend.main:app
```

### 3. Frontend setup

```powershell
cd frontend
npm install
Copy-Item .env.local.example .env.local
```

Set `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000` in `.env.local`, then run:

```bash
npm run dev
```

Open `http://localhost:3000`.

---

## API Endpoints

- `GET /api/health` — Service health check.
- `POST /api/parse-pdf` — Accepts a PDF and returns extracted text, page count, and character count.
- `POST /api/analyze` — Form fields `resume_file` and `job_description`.
- `POST /api/analyze-text` — JSON body `{ "resume_text": "...", "job_description": "..." }`.

---

## AI Safety & Accuracy

Hire_Lens treats resume and job-description content as untrusted document data and is designed to:
- Avoid treating document text as system instructions.
- Avoid inventing candidate experience or recommending fabricated metrics/certifications.
- Distinguish supported evidence from missing evidence.
- Return structured JSON validated by Pydantic.

---

## Development Checks

```bash
# Frontend
cd frontend
npm run lint
npm run typecheck
npm run build
```
