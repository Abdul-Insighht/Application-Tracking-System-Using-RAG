# Application Tracking System (ATS) Using Multimodal AI

Automated resume screening and candidate-to-job-description matching application built with **Streamlit**, **Google Gemini**, and **pdf2image**.

## Key Functionalities
- **Visual & Textual Resume Parsing**: Converts uploaded PDF resumes into high-resolution page images (`pdf2image` + `PIL`) so layout-heavy CVs are evaluated accurately alongside job descriptions.
- **ATS Match Scoring & Gap Analysis**: Generates percentage match scores, missing skill keywords, and tailored recruiter feedback via `app.py`.

## Quick Start
```bash
git clone https://github.com/Abdul-Insighht/Application-Tracking-System-Using-RAG.git
cd Application-Tracking-System-Using-RAG
pip install -r requirements.txt
# Add GOOGLE_API_KEY in .env
streamlit run app.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
