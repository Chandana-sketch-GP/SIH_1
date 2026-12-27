# Sammathi – AICTE Approval Workflow Automation System

A Smart India Hackathon (SIH) project designed to streamline AICTE institution approval, document screening, committee inspection, and final authority decision workflows.

## Project Structure

```text
SIH_1/
├── AICTE_Approval/       # Python Flask backend
│   ├── app.py
│   ├── models.py
│   ├── document_ai.py
│   ├── document_integrity.py
│   ├── requirements.txt
│   └── .env.example
├── sih-aicte/            # React + Vite frontend
│   ├── src/
│   ├── package.json
│   └── .env.example
├── DOCUMENT_SCREENING_GUIDE.md
├── FEATURE_CHECKLIST.md
├── TEST_REPORT.md
└── render.yaml
```

## Technology Stack

- **Backend:** Python, Flask, Flask-SQLAlchemy, SQLite, PyMuPDF, Pillow, pytesseract
- **Frontend:** React, Vite, Lucide React

## Key Features

- Role-based access for institutions, AICTE officers, EVC committee members, and authorities.
- Application submission and approval workflow tracking.
- OCR-assisted document screening and document-integrity checks.
- In-app notifications and optional SMTP email alerts.
- Dashboard views for application status, document verification, and deadlines.

## Local Setup (Windows)

### 1. Backend

Open PowerShell or Command Prompt:

```powershell
cd AICTE_Approval
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python app.py
```

The Flask backend runs at `http://127.0.0.1:5002`.

### 2. Create role-based users

With the backend virtual environment activated, run:

```powershell
python create_user.py institution
python create_user.py officer
python create_user.py committee
python create_user.py authority
```

Follow the prompts to configure each account. Use a strong password.

### 3. Frontend

Open a second terminal:

```powershell
cd sih-aicte
npm install
copy .env.example .env
npm run dev
```

The frontend runs at `http://localhost:5173`.

For local development, ensure the frontend `.env` contains:

```env
VITE_API_BASE_URL=http://127.0.0.1:5002
```

The frontend uses the hosted Render API URL as a fallback when this variable is not set.

## Environment Configuration

Copy each `.env.example` file to `.env` for local development. Keep real credentials and secrets out of version control. The example files contain placeholders only.

## Documentation

Refer to `DOCUMENT_SCREENING_GUIDE.md`, `FEATURE_CHECKLIST.md`, and `TEST_REPORT.md` for additional project guidance and verification details.
