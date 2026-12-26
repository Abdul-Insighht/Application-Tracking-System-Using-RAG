# Application Tracking System (ATS) — Multimodal Resume & JD Matcher

Streamlit web application (`app.py`) using **Google Gemini (`gemini-2.0-flash-lite`)** and **PDF-to-Image conversion (`pdf2image`)** to evaluate resumes visually and textually against target job descriptions.

## Key Features & What Makes It Different
- **Multimodal Layout-Aware Resume Screening**: Unlike text-only PDF parsers that break on multi-column or graphic CVs, `app.py` converts PDF resumes into images via `pdf2image` and passes them directly to Gemini Vision alongside the job description.
- **Dual Recruiter Modes**: Supports both **HR Resume Evaluation** (strengths/weaknesses against JD) and **Percentage Match + Missing Keywords** analysis.

## Project Structure
```
Application-Tracking-System-Using-RAG/
├── app.py              # Streamlit UI, pdf2image conversion & Gemini evaluation prompts
├── test.py             # Quick test script
├── requirements.txt    # streamlit, google-generativeai, python-dotenv, pdf2image
└── .env                # Local env file (see Security Note)
```

## Tech Stack
Python · Streamlit · Google Generative AI (`gemini-2.0-flash-lite`) · `pdf2image` · Pillow · `python-dotenv`

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Application-Tracking-System-Using-RAG.git
cd Application-Tracking-System-Using-RAG
pip install -r requirements.txt
# Ensure Poppler is installed for pdf2image and set GOOGLE_API_KEY in a local .env
streamlit run app.py
```

## Security Note
- A `.env` file is currently committed in the repository; rotate any exposed `GOOGLE_API_KEY` and remove `.env` from Git tracking (`git rm --cached .env`).

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
