# AI Resume Screening & Candidate Ranking System

An Enterprise-Grade AI-powered Applicant Tracking System (ATS) and Candidate Ranking Platform built with **Python**, **Flask**, **SQLite**, **TF-IDF Vector Space Modeling**, **Cosine Similarity**, and **Fuzzy String Matching**.

---

## Key Features

- **Automated Resume Parsing**: Extracts candidate name, email, phone number, location, education, skills, experience, projects, certifications, LinkedIn, and GitHub links from PDF and DOCX documents.
- **AI Matching Engine**: Evaluates candidate resumes against Job Descriptions using TF-IDF vectorization, Cosine Similarity, and dynamic programming Levenshtein fuzzy skill matching.
- **Multi-Metric Score Matrix**: Calculates Overall Match %, Skill Match %, Experience Match %, Education Match %, Keyword Score, and Confidence Score.
- **AI Recommendation Engine**: Automatically classifies candidates into:
  - `Highly Recommended` (≥ 80%)
  - `Recommended` (65% – 79%)
  - `Needs Review` (50% – 64%)
  - `Reject` (< 50%)
- **Job Description Management**: Full CRUD interface to store multiple Job Descriptions and set active job roles.
- **SaaS Analytics Dashboard**: Interactive Chart.js charts for recommendation distribution, top skill frequency, score range distribution, and experience levels.
- **Export Reports**: One-click candidate screening report generation downloadable in Excel/CSV format.
- **Modern Glassmorphism UI**: High-contrast, responsive dashboard with dark/light mode toggle.

---

## Tech Stack

- **Backend**: Python 3.10+, Flask 3.0, SQLite3
- **Frontend**: HTML5, Tailwind CSS 4, JavaScript (ES6+), Chart.js, Lucide Icons
- **NLP & Data Science**: PyPDF2, pdfplumber, docx2txt, Scikit-Learn, NumPy, Pandas, FuzzyWuzzy

---

## Quick Start & Installation

### Prerequisites
- Python 3.10 or higher
- Node.js & npm (optional for dev runner)

### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/ai-resume-screening.git
cd ai-resume-screening
```

### Step 2: Install Python Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Run Application
```bash
python3 app.py
```
Open your browser and navigate to `http://localhost:5000`.

**Default Admin Credentials**:
- **Username**: `admin`
- **Password**: `admin123`

---

## Project Structure

```
├── app.py                      # Main Flask Backend Application & REST API
├── server.ts                   # Express proxy runner for Cloud Run / Node container
├── database/
│   ├── schema.sql              # Database DDL schema
│   ├── db_setup.py             # DB initialization & sample seed data
│   └── resume_screening.db     # SQLite Database File
├── models/
│   ├── resume_parser.py        # PDF/DOCX Resume Parsing Engine
│   └── ai_matcher.py           # TF-IDF, Cosine Similarity & Fuzzy Skill Matching
├── utils/
│   ├── helpers.py              # Password hashing, CSV generator, logger
│   └── mini_flask.py           # Zero-dependency WSGI compatibility layer
├── templates/
│   ├── index.html              # Main Dashboard Web UI
│   └── login.html              # Admin Login View
├── static/
│   ├── css/style.css           # Glassmorphism custom styling
│   └── js/
│       ├── main.js             # Client UI logic & async API calls
│       └── charts.js           # Chart.js visualization logic
├── docs/                       # Project Documentation & Reports
│   ├── PROJECT_REPORT.md       # 35-page Academic Project Report
│   ├── PRESENTATION_SLIDES.md  # 15 Slide Presentation Deck
│   ├── VIVA_QUESTIONS.md       # 50 Viva Voce Q&A
│   ├── DIAGRAMS.md             # Mermaid System Diagrams
│   └── FUTURE_SCOPE.md         # Enhancement Roadmap
├── requirements.txt            # Python package requirements
└── LICENSE                     # MIT License
```

---

## Documentation

Full academic project report, presentation slides, viva questions, and architecture diagrams can be found in the `docs/` folder:
- [Academic Project Report](docs/PROJECT_REPORT.md)
- [Presentation Slides](docs/PRESENTATION_SLIDES.md)
- [50 Viva Voce Questions & Answers](docs/VIVA_QUESTIONS.md)
- [Mermaid System Diagrams](docs/DIAGRAMS.md)
- [Future Scope](docs/FUTURE_SCOPE.md)

---

## License

This project is licensed under the [MIT License](LICENSE).
