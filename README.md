# 🚀 ATS Resume Scorer

> **An AI-powered Applicant Tracking System (ATS) Resume Scorer that evaluates resumes against job descriptions using Natural Language Processing (NLP), Semantic Similarity Models, and Large Language Models (LLMs).**

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-red)
![Supabase](https://img.shields.io/badge/Supabase-Authentication-3ECF8E)

---

# 📖 Overview

Recruiters receive hundreds of resumes for a single job opening, making manual screening both time-consuming and inconsistent. Most organizations use an **Applicant Tracking System (ATS)** to automatically evaluate resumes before they reach a recruiter.

**ATS Resume Scorer** is an AI-powered web application that simulates this screening process. It compares a candidate's resume with a job description using Natural Language Processing (NLP), semantic similarity models, and Large Language Models (LLMs) to generate an ATS compatibility score and actionable improvement suggestions.

The application extracts text from resumes, analyzes skills, identifies missing keywords, calculates semantic similarity, and provides personalized AI-generated recommendations to help candidates optimize their resumes.

This project was developed as a **personal project** to explore AI, NLP, backend development, authentication, and modern web application architecture.

---

# ✨ Features

* 🔐 Secure user authentication with Supabase
* 📄 PDF resume upload
* 📝 Job description upload
* 🤖 AI-powered resume analysis
* 📊 ATS compatibility score calculation
* 🎯 Skills matching and analysis
* 🔍 Missing keyword detection
* 📈 Semantic similarity evaluation
* 💡 AI-generated resume improvement suggestions
* 📋 Interactive analytics dashboard
* ⚡ FastAPI REST API backend
* 🎨 Streamlit frontend interface

---

# 🛠️ Tech Stack

### Frontend

* Streamlit

### Backend

* FastAPI
* Uvicorn

### AI & NLP

* Sentence Transformers
* spaCy
* Groq LLM

### Authentication & Database

* Supabase Authentication
* Supabase PostgreSQL

### Python Libraries

* PyPDF2
* pdfplumber
* pandas
* NumPy
* scikit-learn
* python-dotenv

---

# 🏗️ System Architecture

```text
                        User
                          │
                          ▼
                 Streamlit Frontend
                          │
                          ▼
                   FastAPI Backend
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
 Resume Parser      NLP Processing      Supabase
        │                 │         Authentication & DB
        ▼                 ▼
Sentence Embeddings   Skill Extraction
        │                 │
        └──────────┬──────┘
                   ▼
          Semantic Similarity
                   │
                   ▼
             Groq LLM Analysis
                   │
                   ▼
          ATS Score & Suggestions
                   │
                   ▼
             Interactive Dashboard
```

---

# ⚙️ Workflow

1. User signs in securely.
2. Uploads a resume in PDF format.
3. Uploads a job description.
4. Resume and job description text are extracted.
5. NLP preprocessing is performed.
6. Sentence embeddings are generated.
7. Semantic similarity between the resume and job description is calculated.
8. Skills and important keywords are extracted.
9. Missing keywords are identified.
10. ATS compatibility score is calculated.
11. Groq LLM generates personalized improvement suggestions.
12. Results are displayed in an interactive dashboard.

---

# 📂 Project Structure

```text
ats-resume-scorer/
│
├── backend/
│   ├── api/
│   ├── auth/
│   ├── core/
│   ├── models/
│   ├── services/
│   ├── utils/
│   └── main.py
│
├── frontend/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   └── app.py
│
├── requirements.txt
├── .env.example
├── README.md
└── .gitignore
```

---

# 🚀 Installation

## Clone the Repository

```bash
git clone https://github.com/ShivamBharti-29/ats-resume-scorer.git

cd ats-resume-scorer
```

---

## Create a Virtual Environment

### Windows

```bash
python -m venv .venv

.venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv .venv

source .venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key

SUPABASE_URL=your_supabase_url

SUPABASE_ANON_KEY=your_supabase_anon_key

SUPABASE_KEY=your_supabase_service_role_key
```

---

# ▶️ Running the Application

## Start the Backend

```bash
uvicorn backend.main:app --reload
```

Backend URL

```text
http://127.0.0.1:8000
```

---

## Start the Frontend

```bash
streamlit run frontend/app.py
```

---

# 🧠 AI Processing Pipeline

```text
Resume PDF
     │
     ▼
Text Extraction
     │
     ▼
NLP Preprocessing
     │
     ▼
Sentence Embedding Generation
     │
     ▼
Semantic Similarity Analysis
     │
     ▼
Skill & Keyword Extraction
     │
     ▼
ATS Score Calculation
     │
     ▼
Groq LLM Suggestions
     │
     ▼
Interactive Dashboard
```

---

# 📸 Screenshots

Add screenshots of:

* Login Page
* Home Dashboard
* Resume Upload
* Job Description Upload
* ATS Score Analysis
* Missing Keywords
* AI Suggestions
* Final Results Dashboard

---

# 🎥 Demo

### 🌐 Live Frontend

https://appapppy-kdmsdsdygbsaecgbv4xnzk.streamlit.app/

### 🎬 Full Project Demonstration

**comming soon**

---

# 🚀 Deployment

### Frontend

The frontend is deployed and publicly accessible, allowing users to explore the application's interface.

### Backend

The backend performs AI inference using NLP and semantic similarity models that require approximately **2.5 GB of memory** during execution.

Due to the memory limitations of most free hosting platforms, the backend is currently intended to run locally. The complete end-to-end functionality of the application is demonstrated in the project video.

---

# 👨‍💻 Author

**Shivam Bharti**

* **GitHub:** https://github.com/ShivamBharti-29
* **LinkedIn:** https://www.linkedin.com/in/shivam-kumar-bharti/
