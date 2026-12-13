# AI Resume Analyzer & Resume Parser 🤖

An AI-powered resume screening and parsing system built using Python and Groq LLM API. The application extracts structured information from resumes, analyzes job descriptions, evaluates candidate-job compatibility, and ranks candidates based on their matching scores.

## 🚀 Project Overview

The AI Resume Analyzer & Resume Parser automates important parts of the recruitment and resume screening process.

It uses Large Language Models (LLMs) to understand unstructured resume content, extract candidate information, identify required job skills, and compare candidate profiles against job descriptions.

The system processes multiple resumes and generates matching scores to help identify the most relevant candidates.

## ✨ Key Features

- **Resume Parsing:** Extract candidate information from PDF and DOCX resumes.
- **Job Description Analysis:** Extract job roles, required skills, preferred skills, education requirements, experience requirements, and responsibilities.
- **AI-Powered Information Extraction:** Use Groq LLM API for intelligent resume understanding.
- **Candidate Information Extraction:** Identify names, email addresses, phone numbers, education, skills, projects, certifications, and work experience.
- **Resume-Job Matching:** Compare candidate profiles against job requirements.
- **Matching Score Generation:** Generate a compatibility score between 0 and 100.
- **Missing Skills Identification:** Identify important skills missing from candidate profiles.
- **Candidate Ranking:** Sort candidates based on their matching scores.
- **Top and Lowest Candidate Selection:** Display the top two and lowest two matching candidates.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Groq API | LLM integration |
| GPT-OSS-120B | Language model used for analysis |
| Pydantic | Structured data validation |
| PyPDF | PDF text extraction |
| Python-docx | DOCX text extraction |
| JSON | Structured LLM responses |
| python-dotenv | Environment variable management |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

The project follows an AI-powered document processing and analysis workflow.

```text
             Job Description
                    |
                    v
             Groq LLM API
                    |
                    v
          Structured Job Requirements
                    |
                    |
Resume PDF / DOCX   |
        |           |
        v           |
   Text Extraction  |
        |           |
        v           |
    Resume Parsing  |
        |           |
        v           |
      Groq LLM API  |
        |           |
        v           |
 Structured Candidate Data
        |
        v
 Resume-Job Comparison
        |
        v
  Matching Score & Analysis
        |
        v
   Candidate Ranking
        |
        v
 Top 2 and Lowest 2 Candidates
```

## ⚙️ How It Works

### 1. Job Description Processing
The system sends the job description to the Groq API and extracts structured information using a Pydantic-defined schema.

### 2. Resume Text Extraction
The application reads resumes from the `resumes` directory and extracts text from:
- PDF files using PyPDF.
- DOCX files using Python-docx.

### 3. Resume Parsing
The extracted text is sent to the LLM, which identifies candidate information and returns structured JSON data.

### 4. Resume Matching
The parsed candidate profile is compared with the structured job requirements.

### 5. Score Generation
The LLM evaluates the candidate's skills, experience, education, and other relevant information and generates a matching score with supporting details.

### 6. Candidate Ranking
The application sorts candidates according to their matching scores and displays the top two and lowest two candidates.

## 📁 Project Structure

```text
Resume_analyzer/
│
├── resumes/
│   └── candidate_resume.pdf
│
├── src/
│   └── resumeparser/
│       └── __init__.py
│
├── hello_llm.py
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Resume_analyzer
```

### Step 2: Install Dependencies

```bash
pip install groq python-dotenv pydantic pypdf python-docx
```

### Step 3: Configure API Key

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private and never commit your `.env` file to GitHub.

### Step 4: Add Resumes

Create a folder named `resumes` in the project root and place candidate resumes inside it.

Supported formats:
- PDF
- DOCX

### Step 5: Run the Application

```bash
python hello_llm.py
```

## 🎯 Project Objectives

- Automate resume parsing and candidate screening.
- Explore real-world applications of Large Language Models.
- Integrate external LLM APIs into Python applications.
- Convert unstructured documents into structured information.
- Improve the efficiency of job description and resume comparison.
- Understand AI-based candidate evaluation and ranking.

## 🔮 Future Enhancements

- Develop an interactive web-based frontend.
- Build a dedicated backend API.
- Add job description upload functionality.
- Implement ATS compatibility analysis.
- Generate personalized resume improvement suggestions.
- Support additional resume formats.
- Add downloadable candidate evaluation reports.

## 👨‍💻 Author

**Raghav Sharma**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: [raghav-sharma-01](https://github.com/raghav-sharma-01)

LinkedIn: [Raghav Sharma](https://www.linkedin.com/in/raghav-sharma--/)

---

⭐ Developed as a mini project exploring Python, LLM integration, resume parsing, and AI-powered recruitment automation.
