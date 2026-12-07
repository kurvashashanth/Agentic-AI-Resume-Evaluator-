 # 🤖 AI-Powered Resume Screening & Candidate Selection System

### An Agentic AI Project using Python, LangGraph, Groq LLM and Streamlit

## 📌 Project Overview

The **AI-Powered Resume Screening and Candidate Selection System** is an Agentic AI application designed to analyze candidate resumes against predefined job requirements.

The system uses multiple specialized AI agents that work in parallel to evaluate technical skills, practical experience and educational qualifications. LangGraph coordinates the workflow, combines assessment scores and routes candidates into appropriate human-review categories.

The application supports PDF resume uploads, evidence-based evaluation, candidate comparison and CSV report downloads.

## 🎯 Project Objectives

- Automate the initial resume analysis process.
- Evaluate technical skills and practical experience.
- Analyze educational qualifications.
- Identify relevant evidence from candidate resumes.
- Generate structured candidate assessment results.
- Compare multiple candidates.
- Support recruiters with data-driven insights.

## 🧠 Agentic AI Architecture

The system uses three specialized agents operating in parallel.

### 1. Technical Skills Agent
Evaluates candidates against required technical skills:
- SQL
- Python
- Excel
- Power BI

### 2. Experience Agent
Analyzes practical experience and project-related evidence:
- Data cleaning
- Data analysis
- Dashboard development
- Reporting

### 3. Education Agent
Evaluates relevant educational qualifications:
- Computer Science
- Statistics
- Mathematics
- Data Science
- Information Technology

### 4. Scoring Agent

Combines the three assessment scores using weighted scoring.

| Evaluation | Weight |
|---|---:|
| Technical Skills | 50% |
| Experience | 35% |
| Education | 15% |

### 5. Conditional Routing

Based on the overall score, candidates are directed to one of three review categories:

| Overall Score | Review Category |
|---|---|
| 80–100 | Shortlist for human review |
| 50–79 | Further review required |
| Below 50 | Low-match review |

All recommendations require human verification.

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| LangGraph | Agent orchestration and workflows |
| Groq LLM | Language model integration |
| Pydantic | Structured output validation |
| Streamlit | Interactive web application |
| Pandas | Data processing and comparison |
| Matplotlib | Score visualization |
| PyPDF | PDF resume text extraction |
| Google Colab | Development and experimentation |

## 🔄 Workflow

1. Upload one or multiple PDF resumes.
2. Extract text from uploaded resumes.
3. Execute Technical, Experience and Education agents in parallel.
4. Generate structured assessments using Pydantic.
5. Combine scores through the scoring agent.
6. Apply conditional routing.
7. Display evidence and candidate results.
8. Compare candidates using an interactive dashboard.
9. Export screening results as a CSV file.

## 📊 Application Features

- Multiple PDF resume uploads.
- Parallel multi-agent evaluation.
- Evidence-based assessment.
- Structured AI-generated results.
- Weighted candidate scoring.
- Conditional review routing.
- Candidate comparison dashboard.
- Agent-wise score visualization.
- CSV export functionality.

## 📁 Project Structure

```text
Agentic-AI-Resume-Evaluator/
│
├── notebooks/
│   └── Agentic_AI_Resume_Evaluator.ipynb
│
├── core.py
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
│
├── architecture/
├── screenshots/
└── documentation/
```

## 🚀 Installation and Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/kurvashashanth/Agentic-AI-Resume-Evaluator.git

cd Agentic-AI-Resume-Evaluator
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure Groq API Key

Create an API key through the Groq developer platform.

Set it as an environment variable.

**Windows PowerShell:**

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

Never upload your actual API key to GitHub.

### Step 4: Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## 📈 Expected Output

The application provides:

- Technical assessment score.
- Experience assessment score.
- Education assessment score.
- Overall weighted score.
- Evidence quotations.
- Missing criteria.
- Human-review recommendation.
- Candidate comparison table.
- Downloadable CSV report.

## ⚠️ Limitations and Responsible Use

- The current configuration is designed for a Junior Data Analyst demonstration role.
- Scanned image-only PDFs may require OCR for text extraction.
- AI-generated assessments may contain errors.
- Evidence quotations and scores must be verified by a human recruiter.
- The scoring weights and thresholds are illustrative and are not validated hiring predictors.
- The system must not automatically reject candidates or make final hiring decisions.
- Protected or sensitive personal characteristics must not be used in candidate evaluation.

## 🔮 Future Enhancements

- Support multiple job descriptions.
- Add OCR for scanned resumes.
- Improve resume parsing and skill matching.
- Add recruiter authentication.
- Introduce explainable AI reporting.
- Deploy the application to a cloud platform.

## 👨‍💻 Author

**Kurva Shashanth Kumar**


- GitHub: [kurvashashanth](https://github.com/kurvashashanth)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/kurva-shashanth-kumar-7155973b0/)

---

### ⭐ If you find this project interesting, consider giving the repository a star!

*Developed as an Agentic AI course project using Python, LangGraph, Groq LLM and Streamlit.*

