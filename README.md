# AI Resume Matcher 🚀

An AI-powered resume screening application that analyzes resumes against job descriptions, calculates matching scores, identifies relevant skills, and highlights skill gaps to help candidates understand how well their profiles align with job opportunities.

## 🌐 Live Demo

https://ai-resume-matcher-topaz-two.vercel.app/

## 📌 Project Overview

AI Resume Matcher combines Natural Language Processing (NLP), machine learning techniques, and Large Language Models (LLMs) to evaluate resumes against job descriptions.

The application extracts relevant information, compares skills, evaluates semantic similarity, and generates insights to help users identify areas for improvement.

## ✨ Key Features

- **Resume Analysis:** Upload and analyze resumes against specific job descriptions.
- **Skill Extraction:** Extract relevant technical skills from resumes and job descriptions.
- **Semantic Matching:** Uses Sentence Transformers to understand contextual similarity.
- **Similarity Scoring:** Implements TF-IDF and Cosine Similarity for text comparison.
- **Skill Gap Analysis:** Identifies missing skills and areas for improvement.
- **LLM Integration:** Uses Ollama with a locally hosted Qwen model for AI-powered analysis.
- **Interactive Interface:** React-based frontend for submitting resumes and viewing results.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Python, FastAPI |
| NLP | TF-IDF, Cosine Similarity |
| Semantic Analysis | Sentence Transformers |
| LLM | Ollama, Qwen |
| API Communication | REST APIs |

## 🏗️ System Architecture

1. **Input:** User uploads a resume and provides a job description.
2. **Text Processing:** Resume and job description text are processed for analysis.
3. **Skill Extraction:** Relevant skills are identified from both inputs.
4. **Similarity Analysis:** TF-IDF, Cosine Similarity, and Sentence Transformers are used to compare content.
5. **LLM Analysis:** A locally hosted Qwen model generates additional insights.
6. **Results:** The application displays matching scores, extracted skills, and skill gaps.

## ⚙️ Matching Methodology

The application combines multiple approaches to evaluate resume relevance:

- TF-IDF-based text similarity.
- Cosine Similarity for measuring document similarity.
- Sentence Transformer embeddings for semantic comparison.
- Skill extraction and comparison for identifying relevant and missing skills.
- LLM-powered analysis for additional insights.

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Ollama (for local LLM integration)

### Clone the Repository

```bash
git clone https://github.com/MannemSumanaSri/ai-resume-matcher.git
cd ai-resume-matcher
```

### Backend Setup

Navigate to the backend directory and install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server using your project's configured entry point:

```bash
uvicorn main:app --reload
```

### Frontend Setup

Navigate to the frontend directory:

```bash
npm install
npm run dev
```

Configure the frontend API URL to point to your running backend.

### Ollama Setup

Install Ollama and pull the model used by the application:

```bash
ollama pull qwen3.5:0.8b
```

Ensure the Ollama service is running before using LLM-powered features.

## 📊 Project Highlights

- Developed a full-stack AI application integrating NLP and LLM capabilities.
- Combined traditional text similarity techniques with transformer-based semantic analysis.
- Built backend APIs using FastAPI and integrated them with a React frontend.
- Experimented with locally hosted LLMs to generate AI-powered resume insights.

## 🔮 Future Enhancements

- Integrate additional LLM providers and models.
- Explore Retrieval-Augmented Generation (RAG).
- Improve skill extraction and matching accuracy.
- Add support for multiple resume formats and batch processing.
- Enhance evaluation using real-world resume and job-description datasets.

## 👩‍💻 Author

**M. Sumana Sri**

- GitHub: [MannemSumanaSri](https://github.com/MannemSumanaSri)
- Portfolio: [My Portfolio](https://sumanasriportfolio.netlify.app/)

---

⭐ If you find this project useful, consider starring the repository!
