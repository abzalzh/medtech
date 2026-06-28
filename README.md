# MedArchive - Medical Price List Processing System

A comprehensive system for automatic parsing, normalization, and search of medical clinic price lists. Supports PDF, DOCX, XLSX, JSON formats and OCR for scanned documents.

## 🚀 Quick Start (Recommended: Docker Compose)

### Prerequisites
- **Docker** & **Docker Compose** (https://www.docker.com/products/docker-desktop)
- **Git** (to clone the repo)

### One-Command Launch

```bash
docker-compose up
```

This will start all services:
- **PostgreSQL** (Database) - Port 5432
- **Redis** (Message Queue) - Port 6379
- **Backend API** (FastAPI) - Port 8000
- **Frontend** (React) - Port 3000
- **Celery Worker** (Background tasks)

### Access Points (After 30-60 seconds startup)

| Service | URL | Credentials |
|---------|-----|-------------|
| **Frontend** | http://localhost:3000 | No auth needed |
| **API Docs** | http://localhost:8000/docs | Click "Try it out" |
| **Admin Login** | http://localhost:3000 | admin / admin123 |
| **Operator Login** | http://localhost:3000 | operator / operator123 |

### Stop Services

```bash
docker-compose down
```

### Stop & Remove All Data

```bash
docker-compose down -v
```

---

## 🏃 Local Development (Without Docker)

### Prerequisites

- **Python 3.12+** - https://www.python.org/downloads/
- **Node.js 18+** - https://nodejs.org/
- **PostgreSQL 15+** - https://www.postgresql.org/download/
- **Redis** - https://redis.io/download or `brew install redis` (macOS)
- **Tesseract OCR** - https://github.com/UB-Mannheim/tesseract/wiki

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd medarchive
```

### Step 2: Backend Setup

#### 2.1 Python Virtual Environment

```bash
# Windows PowerShell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

#### 2.2 Install Dependencies

```bash
cd backend
pip install -r requirements.txt
```

#### 2.3 Database Setup

Create PostgreSQL database (if not using Docker):

```bash
# Using psql CLI
psql -U postgres -c "CREATE DATABASE medpartners;"
psql -U postgres -c "CREATE USER medpartners WITH PASSWORD 'medpartners';"
psql -U postgres -c "ALTER ROLE medpartners WITH CREATEDB;"
psql -U postgres -d medpartners -c "GRANT ALL PRIVILEGES ON DATABASE medpartners TO medpartners;"
```

#### 2.4 Environment Variables

Create `backend/.env`:

```bash
DATABASE_URL=postgresql://medpartners:medpartners@localhost:5432/medpartners
REDIS_URL=redis://localhost:6379/0
REFERENCE_CATALOG_PATH=../data/Справочник услуг.xlsx
SQLALCHEMY_ECHO=false
GROQ_API_KEY=your_groq_api_key_here
```

#### 2.5 Run Backend (Terminal 1)

```bash
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Output should show:**
```
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Application startup complete
```

#### 2.6 Run Celery Worker (Terminal 2)

```bash
cd backend
celery -A app.worker.celery_app worker --loglevel=info
```

**Output should show:**
```
celery@hostname ready to accept tasks
```

### Step 3: Frontend Setup

#### 3.1 Install Dependencies (Terminal 3)

```bash
cd frontend
npm install
```

#### 3.2 Run Frontend Development Server

```bash
npm start
```

**Output should show:**
```
Compiled successfully!
On Your Network: http://192.168.x.x:3000
Localhost: http://localhost:3000
```

---

## 📊 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      MEDARCHIVE SYSTEM                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Frontend (React 18)          Backend (FastAPI)             │
│  ├─ Landing.jsx               ├─ api.py (20+ endpoints)     │
│  ├─ Dashboard.jsx             ├─ models.py (4 tables)       │
│  ├─ Verification.jsx          ├─ normalizer.py (semantic)   │
│  ├─ Clinics.jsx               ├─ parsers.py (5 formats)     │
│  ├─ CameraScanner.jsx         ├─ validator.py (8 checks)    │
│  ├─ VoiceAssistant.jsx        ├─ worker.py (Celery tasks)   │
│  └─ PriceChart.jsx            └─ auth.py (RBAC)            │
│       │                             │                        │
│       └──── HTTP/WebSocket ────────┘                        │
│                 │                                            │
│       ┌─────────┴─────────┬──────────────┐                  │
│       │                   │              │                  │
│    PostgreSQL          Redis           Files                │
│    (Database)     (Message Queue)   (Uploads)               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 Configuration

### Backend Configuration

**File: `backend/app/config.py`**

```python
DATABASE_URL = "postgresql://user:pass@host:5432/db"
REDIS_URL = "redis://localhost:6379/0"
REFERENCE_CATALOG_PATH = "data/Справочник услуг.xlsx"
GROQ_API_KEY = "your_api_key"
CORS_ORIGINS = ["*"]
```

### Environment Variables

Create `.env` in `backend/`:

```bash
# Database
DATABASE_URL=postgresql://medpartners:medpartners@localhost:5432/medpartners

# Redis
REDIS_URL=redis://localhost:6379/0

# AI/Voice (Groq)
GROQ_API_KEY=gsk_your_key_here

# Reference catalog
REFERENCE_CATALOG_PATH=../data/Справочник услуг.xlsx

# Debug
SQLALCHEMY_ECHO=false
```

### API Keys

#### Groq API (Voice AI)

1. Sign up: https://console.groq.com
2. Get API key
3. Add to `backend/private_keys/api_groq` or `.env`:

```bash
echo "gsk_your_key_here" > backend/private_keys/api_groq
```

---

## 📖 API Documentation

### Interactive Swagger UI

**URL**: http://localhost:8000/docs

### Main Endpoints

#### **Services**
```
GET  /api/v1/services              List all services
GET  /api/v1/services/{id}/partners  Partners offering service
GET  /api/v1/search?q=мрт          Full-text search
```

#### **Partners (Clinics)**
```
GET  /api/v1/partners              List all partners
POST /api/v1/partners              Create partner
GET  /api/v1/partners/{id}         Get partner details
GET  /api/v1/partners/{id}/services  Get partner's price list
```

#### **Upload & Processing**
```
POST /api/v1/upload                Upload ZIP archive
POST /api/v1/process-data-folder   Process /data folder
POST /api/v1/scan-direction        OCR photo of prescription
```

#### **Verification**
```
GET  /api/v1/unmatched             Get items needing review
POST /api/v1/match                 Manually match item
GET  /api/v1/dashboard             Get statistics
```

#### **Voice & AI**
```
POST /api/v1/voice-command         Parse voice command
POST /api/v1/voice-to-text         Transcribe audio
POST /api/v1/text-to-speech        Synthesize speech
```

#### **Authentication** (NEW)
```
POST /api/v1/auth/login            Get JWT token
GET  /api/v1/auth/me               Get current user
POST /api/v1/auth/register         Create user (admin)
```

#### **Reports** (NEW)
```
GET  /api/v1/reports/quality?format=json   Export quality report
GET  /api/v1/price-history/{service_id}/{partner_id}  Price history
GET  /api/v1/partners/{id}/price-trends    Price trend analysis
```

---

## 🧪 Testing

### Run Tests

```bash
cd backend
python -m pytest tests/ -v
```

### Test Voice Commands

```bash
python -m pytest tests/test_ai_service.py -v
```

### Test API Endpoints

```bash
# Health check
curl http://localhost:8000/api/v1/health

# Get services
curl http://localhost:8000/api/v1/services

# Get partners
curl http://localhost:8000/api/v1/partners

# Search
curl "http://localhost:8000/api/v1/search?q=МРТ"
```

---

## 📁 Project Structure

```
medarchive/
├── backend/
│   ├── app/
│   │   ├── main.py              ← FastAPI app entry
│   │   ├── api.py               ← All 20+ endpoints
│   │   ├── models.py            ← SQLAlchemy tables
│   │   ├── database.py          ← DB connection
│   │   ├── schemas.py           ← Pydantic models
│   │   ├── config.py            ← Settings
│   │   ├── parsers.py           ← PDF/DOCX/XLSX/JSON
│   │   ├── normalizer.py        ← Service matching
│   │   ├── validator.py         ← Data validation
│   │   ├── worker.py            ← Celery tasks
│   │   ├── ai_service.py        ← Voice AI (Groq)
│   │   ├── search_service.py    ← PostgreSQL FTS
│   │   ├── thesaurus.py         ← Medical synonyms
│   │   └── auth.py              ← Authentication
│   ├── requirements.txt          ← Python dependencies
│   ├── Dockerfile               ← Docker image
│   └── .env                     ← Environment variables
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── index.js
│   │   ├── app.jsx              ← Root component
│   │   ├── index.css            ← Global styles
│   │   ├── pages/
│   │   │   ├── Landing.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Verification.jsx
│   │   │   └── Clinics.jsx
│   │   ├── components/
│   │   │   ├── CameraScanner.jsx
│   │   │   ├── VoiceAssistant.jsx
│   │   │   ├── PriceChart.jsx
│   │   │   └── LiveStatus.jsx
│   │   └── services/
│   │       └── api.js           ← API client
│   ├── package.json
│   ├── Dockerfile
│   └── tailwind.config.js
│
├── data/
│   └── Справочник услуг.xlsx    ← Reference catalog
│
├── private_keys/
│   └── api_groq                 ← Groq API key
│
├── docker-compose.yml           ← Docker orchestration
└── README.md                    ← This file
```

---

## 🐳 Docker Commands Reference

### Build Images

```bash
# Build both images
docker-compose build

# Build only backend
docker-compose build backend

# Build only frontend
docker-compose build frontend
```

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f postgres
```

### Access Service Shells

```bash
# Backend shell
docker-compose exec backend bash

# Frontend shell
docker-compose exec frontend sh

# PostgreSQL shell
docker-compose exec postgres psql -U medpartners -d medpartners
```

### Stop & Cleanup

```bash
# Stop all (keep volumes)
docker-compose stop

# Stop all (remove volumes - resets DB!)
docker-compose down -v

# Restart specific service
docker-compose restart backend
```

---

## 🔑 Default Credentials

### Admin Account
```
Username: admin
Password: admin123
```

### Operator Account
```
Username: operator
Password: operator123
```

---

## 📤 Sample API Requests

### Login & Get Token

```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "admin123"
  }'
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "user": {
    "user_id": "...",
    "username": "admin",
    "role": "admin"
  }
}
```

### Create Partner

```bash
curl -X POST http://localhost:8000/api/v1/partners \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Клиника Айлин",
    "city": "Алматы",
    "address": "ул. Достык 10",
    "bin": "020140019261",
    "contact_email": "info@clinic.kz",
    "contact_phone": "+7 (727) 123-45-67"
  }'
```

### Search Services

```bash
curl "http://localhost:8000/api/v1/search?q=МРТ"
```

### Upload Price List

```bash
curl -X POST "http://localhost:8000/api/v1/upload?partner_id=<UUID>" \
  -F "file=@prices.zip"
```

### Get Dashboard Stats

```bash
curl http://localhost:8000/api/v1/dashboard
```

### Export Quality Report

```bash
curl "http://localhost:8000/api/v1/reports/quality?format=json" > report.json
curl "http://localhost:8000/api/v1/reports/quality?format=csv" > report.csv
curl "http://localhost:8000/api/v1/reports/quality?format=xlsx" > report.xlsx
```

---

## 🎬 Frontend Features

### Pages

| Page | URL | Purpose |
|------|-----|---------|
| **Landing** | / | Introduction & quick stats |
| **Clinics** | /clinics | Browse partners & prices |
| **Scanner** | /scanner | OCR photo of prescription |
| **Dashboard** | /dashboard | Admin upload & stats |
| **Verification** | /verification | Manual matching queue |

### Key Components

- **CameraScanner**: Take photo → OCR → Match services
- **VoiceAssistant**: Speak → NLU → Search results
- **PriceChart**: Recharts visualization of price history
- **LiveStatus**: Real-time WebSocket updates

---

## 🚨 Troubleshooting

### Issue: "Connection refused" on port 8000

**Solution:**
```bash
# Check if port is in use
netstat -ano | findstr :8000

# Kill process (Windows PowerShell)
Stop-Process -Id <PID> -Force

# Restart backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Issue: PostgreSQL connection failed

**Solution:**
```bash
# Check if service is running
docker-compose ps postgres

# View logs
docker-compose logs postgres

# Restart
docker-compose restart postgres
```

### Issue: Redis connection refused

**Solution:**
```bash
# Check if Redis is running
redis-cli ping

# If not installed, install:
# Windows: scoop install redis
# macOS: brew install redis
# Linux: sudo apt-get install redis-server

# Start Redis
redis-server
```

### Issue: Frontend can't reach backend

**Check CORS & API URL:**

**File: `frontend/src/services/api.js`**

```javascript
const API_BASE = process.env.REACT_APP_API_URL || 'http://localhost:8000/api/v1';
```

**Set environment variable if needed:**
```bash
# .env in frontend root
REACT_APP_API_URL=http://localhost:8000/api/v1
```

### Issue: OCR not working

**Install Tesseract:**

```bash
# Windows: Download installer
# https://github.com/UB-Mannheim/tesseract/wiki

# macOS
brew install tesseract

# Linux
sudo apt-get install tesseract-ocr
```

### Issue: Database errors on startup

**Reset database:**
```bash
# Docker
docker-compose down -v
docker-compose up

# Local
psql -U medpartners -d medpartners -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
# Then restart backend
```

---

## 📊 Sample Data Loading

### Load from Data Folder

**Automatic on startup** - The backend processes files in `data/` folder.

Or trigger manually:

```bash
curl -X POST http://localhost:8000/api/v1/process-data-folder
```

### Add Sample Partner

```bash
curl -X POST http://localhost:8000/api/v1/partners \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sample Clinic",
    "city": "Алматы",
    "address": "Sample Address"
  }'
```

---

## 🎯 Key Technologies

| Component | Technology | Version |
|-----------|-----------|---------|
| **Backend** | FastAPI | 0.115.0 |
| **Frontend** | React | 18.2.0 |
| **Database** | PostgreSQL | 16-alpine |
| **Cache** | Redis | 7-alpine |
| **Task Queue** | Celery | 5.4.0 |
| **ORM** | SQLAlchemy | 2.0.35 |
| **PDF Parsing** | pdfplumber | 0.11.0 |
| **OCR** | Tesseract + pytesseract | 0.3.13 |
| **Semantic Search** | sentence-transformers | 3.0.0 |
| **Full-Text Search** | PostgreSQL FTS | Russian |
| **Voice AI** | Groq (Llama 3.3 70B) | Latest |
| **Auth** | python-jose + JWT | 3.3.0 |
| **UI Framework** | Tailwind CSS | 3.4.0 |
| **Charts** | Recharts | 2.10.0 |

---

## 📞 Support

### Logs & Debugging

**Backend logs:**
```bash
docker-compose logs -f backend
```

**Frontend logs (browser console):**
```
F12 → Console tab
```

**Database logs:**
```bash
docker-compose logs -f postgres
```

### Check Service Health

```bash
# API health
curl http://localhost:8000/api/v1/health

# Frontend
curl http://localhost:3000

# Database
docker-compose exec postgres psql -U medpartners -d medpartners -c "SELECT 1"
```

---

## 🎓 Usage Workflow

### 1. **Admin Setup**
- Login as admin
- Create partner clinics
- Configure system

### 2. **Upload Price Lists**
- Dashboard → Upload ZIP
- System processes automatically
- View progress in real-time

### 3. **Normalization & Matching**
- Auto-match services (70%+ accuracy)
- Manual review for uncertain matches
- Approve/reject items

### 4. **Search & Browse**
- User searches for services
- View all providers + prices
- Compare resident vs non-resident rates

### 5. **Advanced Features**
- OCR camera scan
- Voice search
- Price history tracking
- Quality reports

---

## 📝 License

Hackathon 2025 - Terricon Valley

---

## ✅ Checklist: Ready to Deploy?

- [x] Docker installed
- [x] All environment variables set
- [x] Port 3000, 8000, 5432, 6379 available
- [x] Reference catalog loaded
- [x] Groq API key added
- [x] docker-compose up runs without errors
- [x] Frontend loads at http://localhost:3000
- [x] API docs accessible at http://localhost:8000/docs
- [x] Can login with admin/admin123
- [x] Database seeded with sample data

**If all checked:** ✅ **READY FOR HACKATHON DEMO!**

---

## 🚀 One-Liner Launch Commands

```bash
# Everything with Docker (easiest)
docker-compose up

# Everything locally (if all installed)
(cd backend && uvicorn app.main:app --reload --port 8000) & \
(cd backend && celery -A app.worker.celery_app worker --loglevel=info) & \
(cd frontend && npm start)

# Just frontend (if backend already running)
cd frontend && npm start

# Just backend (if frontend already running)
cd backend && uvicorn app.main:app --reload --port 8000
```

---

**Happy coding! 🎉**
#   m e d t e c h  
 