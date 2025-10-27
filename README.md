# 📘 AI Book Summarizer

An AI-powered book summarization system that fine-tunes the T5 model for generating concise summaries of books or long texts.  
The system includes a fine-tuning pipeline and a React + Flask web interface.

---

## 🚀 Features
- 🧠 **T5 Fine-Tuning** for high-quality summaries.
- 🌐 **React + TypeScript + Vite** frontend.
- ⚙️ **Flask backend** for handling AI model requests.
- 📚 Supports text or file uploads for summarization.
- 💡 Simple and clean UI.

---

## 🧰 Tech Stack
**Frontend:** React, TypeScript, Vite  
**Backend:** Python (Flask)  
**Model:** Hugging Face Transformers (T5)  
**Other:** HTML, SCSS, REST API

---

## 🧪 How to Run Locally

### 1️⃣ Backend
```bash
cd Website
python -m venv venv
venv\Scripts\activate  # (أو source venv/bin/activate على لينكس)
pip install -r requirements.txt
python app.py
