# AI Career Intelligence Platform (AI-Career-Agent)

An AI-powered Resume Screening, ATS Scoring, and Job Matching system. The platform leverages a multi-agent system (orchestrated via LangChain & Groq) along with semantic search (FAISS & Sentence-Transformers) to bridge the gap between job seekers and their ideal career paths.

---

## 🚀 Key Features

* **AI Resume Parser & Scorer**: Extracts details from PDF/DOCX resumes and generates a comprehensive ATS score card.
* **Semantic Job Matching**: Uses FAISS vector search and sentence embeddings to rank jobs according to a candidate's actual skills and experience rather than simple keyword matching.
* **Multi-Agent Career Copilot**:
  * **Career Agent**: Conducts skill-gap analysis and recommends learning paths.
  * **Strategy Agent**: Formulates application strategies and interview tips.
  * **Resume Optimizer Agent**: Pinpoints edits, missing keywords, and optimizes bullet points.
  * **Explainability Agent**: Explains why a candidate matches a particular job.
* **Dynamic Frontend Dashboard**: Includes interactive score gauges, career roadmaps, job boards, skill gap visualizations, and reasoning panels.

---

## 🛠️ Tech Stack

### Backend
* **Core**: Python, FastAPI
* **Database**: SQLite (via SQLAlchemy & Aiosqlite)
* **LLM & Agents**: LangChain, LangChain-Groq, Groq API
* **NLP & Vector Search**: FAISS, Sentence-Transformers (for semantic embeddings), Spacy
* **Document Processing**: PyPDF2, pdfplumber, python-docx
* **Machine Learning**: NumPy, Pandas, Scikit-learn, XGBoost

### Frontend
* **Core**: React, Vite
* **Styling**: Tailwind CSS
* **Build Tool**: Vite
* **Network Client**: Axios

---

## ⚙️ Project Structure

```text
code/
├── backend/
│   ├── agents/          # Multi-agent system (career, resume optimizer, explainability)
│   ├── ml/              # Embeddings and FAISS search configuration
│   ├── models/          # SQLAlchemy database models (user, resume, job, application)
│   ├── routers/         # FastAPI endpoints (auth, dashboard, resume, jobs, career)
│   ├── services/        # Business logic (ATS scoring, job matching, resume parser)
│   └── main.py          # FastAPI application initialization & server setup
├── frontend/
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # Layout, ATS card, gauges, roadmap, reasoning panel
│   │   ├── context/     # Auth Context for session management
│   │   └── pages/       # Dashboard, Resume Optimize, Jobs, Career, Skill Gap
│   └── package.json     # Node scripts and dependencies
└── README.md            # Project documentation
```

---

## 🏁 Setup Instructions

### Prerequisites
* Python 3.10+
* Node.js 18+
* A Groq API key (for AI Agent functionality)

### Backend Setup

1. **Navigate to the backend directory**:
   ```bash
   cd backend
   ```

2. **Create and activate a virtual environment**:
   ```bash
   python -m venv .venv
   # On Windows (PowerShell)
   .\.venv\Scripts\Activate.ps1
   # On Mac/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Create a `.env` file** in the `backend/` folder and add your configuration details:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   DATABASE_URL=sqlite+aiosqlite:///./career_platform.db
   SECRET_KEY=your_jwt_secret_key_here
   ```

5. **Start the FastAPI backend server**:
   ```bash
   uvicorn main:app --reload
   ```
   *The backend will be running at `http://127.0.0.1:8000`.*

---

### Frontend Setup

1. **Navigate to the frontend directory**:
   ```bash
   cd ../frontend
   ```

2. **Install node packages**:
   ```bash
   npm install
   ```

3. **Run the React development server**:
   ```bash
   npm run dev
   ```
   *The frontend will be running at `http://localhost:5173`.*

---

## 🔒 Security & Best Practices

* Sensitive keys and credentials are configurations inside `.env` which is excluded from repository tracking.
* Virtual environments (`.venv/`) and Node dependencies (`node_modules/`) are ignored globally to maintain a clean codebase.
