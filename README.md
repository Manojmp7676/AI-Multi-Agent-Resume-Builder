# 🚀 AI Multi-Agent Resume Builder

An AI-powered Multi-Agent Resume Builder that intelligently analyzes resumes against job descriptions, identifies skill gaps, and generates ATS-friendly, recruiter-ready resumes using LangGraph and Generative AI.

---

## 📌 Project Overview

Traditional resume builders mainly focus on formatting resumes. This project goes beyond formatting by leveraging a Multi-Agent AI workflow that understands job requirements, evaluates resumes, identifies missing skills, and creates optimized resumes tailored to specific roles.

The application is built using LangGraph, where multiple specialized AI agents collaborate through a shared workflow to provide intelligent resume recommendations.

---

## ✨ Features

✅ Resume Upload (PDF/DOCX)

✅ Automatic Resume Parsing

✅ Job Description Analysis

✅ ATS Keyword Extraction

✅ Resume-to-Job Matching Score

✅ Skill Gap Detection

✅ Missing Technology Identification

✅ Project Recommendations

✅ ATS-Friendly Resume Generation

✅ Downloadable DOCX Resume

✅ Interactive Streamlit Dashboard

✅ Multi-Agent AI Architecture

---

## 🤖 Multi-Agent Workflow

### 📄 Resume Parser
- Extracts content from PDF and DOCX resumes
- Cleans and structures resume information

### 🔍 JD Analysis Agent
- Parses job descriptions
- Extracts required skills and technologies
- Identifies important ATS keywords

### 📊 Resume Evaluation Agent
- Measures resume-job alignment
- Generates scorecards for:
  - Skills Match
  - Experience Relevance
  - Keyword Alignment
  - Project Relevance

### 💡 Gap Analysis Agent
- Detects missing skills and technologies
- Highlights improvement areas
- Suggests projects to strengthen the profile

### 📝 Resume Writer Agent
- Generates recruiter-ready resumes
- Optimizes content for ATS systems
- Preserves factual information
- Provides downloadable DOCX output

---

## 🏗️ System Architecture

Resume Upload
↓
Resume Parser Agent
↓
JD Analysis Agent
↓
Resume Evaluation Agent
↓
Gap Analysis Agent
↓
Resume Writer Agent
↓
ATS-Friendly Resume Generation

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Backend Development |
| LangGraph | Multi-Agent Workflow Orchestration |
| LangChain | LLM Integration |
| Google Gemini | Generative AI |
| Groq | High-Speed Inference |
| Ollama | Local LLM Support |
| Streamlit | Web Application |
| PDFPlumber | PDF Parsing |
| python-docx | DOCX Generation |
| python-dotenv | Environment Management |
| Git & GitHub | Version Control |

---

## 📂 Project Structure

```
AI-Multi-Agent-Resume-Builder/
│
├── agents/
├── app.py
├── requirements.txt
├── README.md
├── screenshots/
├── utils/
└── assets/
```

---

## 📸 Application Screenshots

Add your screenshots here after uploading them to the screenshots folder.

Example:

![Home Page](screenshots/home.png)
![JD Analysis](screenshots/jd_analysis.png)
![Score Card](screenshots/score_card.png)
![Gap Analysis](screenshots/gap_analysis.png)
![Resume Generation](screenshots/resume_generation.png)

---

## 📚 Learning Outcomes

This project strengthened my understanding of:

- Agentic AI Systems
- Multi-Agent Architecture
- LangGraph State Management
- LLM Orchestration
- Prompt Engineering
- Building Production-Style AI Applications
- Streamlit-Based Interactive Dashboards

---

## 👨‍💻 Author

**Manoj M P**

🔗 LinkedIn: https://www.linkedin.com/in/manoj-m-p-gowda-a36b92321/

🔗 GitHub: https://github.com/Manojmp7676

---

## ⭐ If you found this project interesting, consider giving it a star!
