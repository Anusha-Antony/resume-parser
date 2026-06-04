# 📄 Resume Parser — PDF to JSON

A Google Colab app that uploads a PDF resume and extracts structured JSON data using Groq's LLaMA 3.3-70B model with a clean Gradio interface.

---


## ✨ Features

- 📁 Upload any PDF resume directly in the browser
- 🤖 LLaMA 3.3-70B extracts information intelligently
- 📋 Returns clean structured JSON with all key fields
- 🎨 Simple Gradio UI — no coding knowledge needed
- ⚡ Runs entirely in Google Colab — zero local setup

---

## 📦 Tech Stack

| Tool | Purpose |
|------|---------|
| Google Colab | Runtime environment |
| Groq API | LLM inference (LLaMA 3.3-70B) |
| LangChain | LLM interface |
| PyPDF2 | PDF text extraction |
| Gradio | Web UI |

---

## 🛠️ Setup & Run

### Step 1 — Get Groq API Key
1. Go to [console.groq.com](https://console.groq.com)
2. Login → click **API Keys** → **Create Key**
3. Copy the key (starts with `gsk_...`)

### Step 2 — Add Key to Colab Secrets
1. Open the notebook in Google Colab
2. Click 🔑 **Secrets** in the left sidebar
3. Click **Add new secret**
4. Name: `GROQ_API_KEY` → paste your key
5. Toggle **Notebook access** to ON

### Step 3 — Run the Notebook
1. Open `resume_parser.ipynb` in Google Colab
2. Click **Runtime → Run all** (`Ctrl+F9`)
3. Open the `gradio.live` URL that appears
4. Upload your PDF → Click **Parse Resume**

---

## 📊 Output Format

```json
{
    "name": "John Doe",
    "email": "john@email.com",
    "phone": "+91 9876543210",
    "skills": [
        "Python",
        "Machine Learning",
        "React",
        "SQL"
    ],
    "education": [
        {
            "degree": "B.Tech Computer Science",
            "institution": "Kerala University",
            "year": "2023"
        }
    ],
    "experience": [
        {
            "title": "Software Engineer",
            "company": "Tech Corp",
            "duration": "2023 - Present",
            "description": "Built REST APIs using FastAPI"
        }
    ],
    "projects": [
        {
            "name": "Resume Parser",
            "description": "PDF to JSON using LLM",
            "technologies": ["Python", "Groq", "Gradio"]
        }
    ]
}
```

---

## 📁 Project Structure
resume-parser/
│
├── resume_parser.ipynb    # Main Colab notebook
├── README.md              # This file
└── sample/
└── sample_resume.pdf  # Optional sample resume
## ⚠️ Important Notes

- Never hardcode your API key — always use Colab Secrets
- The Gradio public URL expires after **72 hours**
- Works best with text-based PDFs — scanned image PDFs may not extract well
- Free Groq API has rate limits — avoid rapid repeated calls

---

## 🙌 Acknowledgements

- [Groq](https://groq.com) — blazing fast LLM inference
- [LangChain](https://langchain.com) — LLM framework
- [Gradio](https://gradio.app) — easy ML interfaces
- [PyPDF2](https://pypdf2.readthedocs.io) — PDF text extraction

---

## 📜 License

MIT License — free to use, modify, and distribute.

---
*Built as part of the Agentic AI Workshop — Centre of Excellence*
