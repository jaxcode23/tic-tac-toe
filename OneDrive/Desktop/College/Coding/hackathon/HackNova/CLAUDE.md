# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ReadyMe** is a browser extension that helps users find their correct clothing size by scanning their body and matching measurements to brand size charts. This is a hackathon project with three workstreams:
- **Dev1**: Frontend & Extension UI
- **Dev2**: Backend, AI & Database (this file focuses on Dev2)
- Dev3: Integration, State & Testing

## Project Structure

```
HackNova/
├── ReadyMe/
│   ├── frontend/          # React + Vite extension popup UI
│   ├── backend/           # FastAPI server (body measurement, size prediction)
│   └── extension/         # Browser extension (Plasma-based, see tasks below)
└── CLAUDE.md
```

## Dev2 Tasks (Backend, AI & Database)

### Body Measurement API ✅ COMPLETED
- FastAPI project with routers in `backend/app/`
- `/scan/measure` POST endpoint for body measurements
- `/scan/measure-base64` POST endpoint for base64 encoded images
- MediaPipe body landmark extraction (`app/services/mediapipe_extractor.py`)
- OpenCV preprocessing pipeline (`app/services/preprocessing.py`)
- Body measurements calculation (`app/services/measurement.py`)
- Extracts: height, chest, waist, hips, shoulder width

### Size Prediction Model
- Brand-agnostic size chart schema
- Body-to-chart matching algorithm (`chart_matcher.py`)
- Confidence scoring (0-100%) per size recommendation

### Product Size Chart Extraction API
- `/product/extract` POST endpoint
- DOM parsers for Amazon, Myntra, Flipkart size charts

### Supabase Database
- Auth: email/Google
- Tables: users, body_profiles, scan_history
- Row Level Security (RLS) policies
- Typed Supabase client

### Body Profile CRUD
- POST /profile/save
- GET /profile/get
- PUT /profile/update
- JWT auth middleware

### Virtual Try-On Pipeline
- Integrate open-source try-on model (e.g., IDM-VTON)
- Avatar generation from body measurements
- `/tryon/generate` POST endpoint

## Common Commands

### Backend (FastAPI)
```bash
cd ReadyMe/backend

# Install dependencies (add FastAPI, Supabase, etc. to package.json)
npm install

# Run development server
npx uvicorn main:app --reload

# Run with Python directly
python -m uvicorn main:app --reload
```

### Frontend (React Extension)
```bash
cd ReadyMe/frontend

# Install dependencies
npm install

# Start dev server
npm run dev
```

## Technology Stack (Dev2)

- **Backend Framework**: FastAPI (Python)
- **Database**: Supabase (PostgreSQL + Auth)
- **AI/ML**: MediaPipe (body landmarks), OpenCV (image processing)
- **Virtual Try-On**: IDM-VTON or similar open-source model
- **Authentication**: JWT + Supabase Auth

## Environment Variables

Create `.env` in backend directory:
```
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_anon_key
JWT_SECRET=your_jwt_secret
```

## API Endpoints (Dev2 Scope)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /scan/measure | Body measurement from image |
| POST | /product/extract | Extract size chart from product URL |
| POST | /profile/save | Save user measurements |
| GET | /profile/get | Get user profile |
| PUT | /profile/update | Update measurements |
| POST | /tryon/generate | Generate virtual try-on |

## Notes

- The extension uses Plasmo framework with React + Tailwind
- Frontend currently uses React 19 + Vite 7 + Tailwind CSS 4
- No TypeScript in backend (plain Python FastAPI)
- CORS must be configured for extension origin
- Only Focus on backend and dev2 tasks