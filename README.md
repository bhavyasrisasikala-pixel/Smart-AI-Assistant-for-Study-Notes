# 🎓 Smart AI Assistant for Study Notes

An AI-powered web application that helps students **analyze, summarize, and interact with study materials** (PDFs or text files) using advanced language models.

---

## 🚀 Features

✨ Upload PDF or Text Files
🤖 AI Chatbot for contextual conversations
💬 Question & Answer from notes
📝 Automatic Summarization
📚 Short Notes Generator
🔑 Key Points Extraction
🧠 Mind Map Creation
🃏 Interactive Flashcards (Flip Cards UI)

---

## 🛠️ Tech Stack

* **Python**
* **Gradio** – UI Framework
* **PyMuPDF (fitz)** – PDF Text Extraction
* **OpenAI API (via custom endpoint)** – AI Processing

---

## 📂 Project Structure

```
├── app.py              # Main application file
├── requirements.txt    # Dependencies
└── README.md           # Project documentation
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/smart-ai-assistant.git
cd smart-ai-assistant
```

### 2️⃣ Install Dependencies

```bash
pip install -q groq gradio PyMuPDF openai
```

### 3️⃣ Add API Key

Replace your API key inside the code:

```python
client = OpenAI(
    api_key="YOUR_API_KEY",
    base_url="https://apidev.navigatelabsai.com/v1"
)
```

⚠️ **Important:** Never expose your API key publicly.

---

## ▶️ Run the Application

```bash
python app.py
```

The app will launch in your browser via Gradio.

---

## 🧑‍💻 How It Works

1. Upload a PDF or text file
2. The system extracts text using PyMuPDF
3. AI processes the content for:

   * Answers
   * Summaries
   * Notes
   * Flashcards
4. Results are displayed interactively

---

## 🖥️ UI Overview

### Tabs Included:

* 🤖 Chatbot
* 💬 Q&A
* 📝 Summary
* 🃏 Flashcards
* 🧠 Auto Notes

---

## 🔥 Key Functionalities

### 📄 Document Processing

* Extracts text from PDFs
* Supports large documents (chunking applied)

### 🤖 AI Interaction

* Context-based responses
* Multi-turn conversation support

### 🧠 Study Tools

* Converts notes into:

  * Summaries
  * Key points
  * Mind maps
  * Flashcards

---
**🖼️ Screenshots**

**📄 Upload & Processing**
<img width="1891" height="601" alt="Screenshot 2026-04-01 140048" src="https://github.com/user-attachments/assets/9b8e8b5f-0ebf-44d5-88a0-31f081b5ff6a" />

**🤖 Chatbot Interface**
<img width="1840" height="826" alt="Screenshot 2026-04-01 140152" src="https://github.com/user-attachments/assets/45abf180-44c2-49e8-bb57-d1d063c0778a" />

**🃏 Flashcards UI**
<img width="1842" height="405" alt="Screenshot 2026-04-01 140322" src="https://github.com/user-attachments/assets/4e09483c-e6b0-4d31-a657-45003423167d" />
*** 💬 Q&A**
<img width="1200" height="402" alt="Screenshot 2026-04-01 140215" src="https://github.com/user-attachments/assets/2c917ac3-afe2-4c70-96dd-48ce763ffe87" />

*** 📝 Summary**
<img width="1842" height="427" alt="Screenshot 2026-04-01 140229" src="https://github.com/user-attachments/assets/24017b30-ba8b-4290-aa7b-03fc7855e403" />
*** Key points**
<img width="1884" height="563" alt="Screenshot 2026-04-01 140404" src="https://github.com/user-attachments/assets/0dec2b83-21e4-4e96-b828-a906b30a5ce9" />
 *** Mind maps**
 <img width="1670" height="687" alt="Screenshot 2026-04-01 140445" src="https://github.com/user-attachments/assets/8eccd4c7-3dcc-4386-ad0a-26265641cd5a" />

## ⚠️ Limitations

* Processes only first ~4000 characters for context
* API response depends on model accuracy
* Requires internet connection

---

## 📌 Future Improvements

* Full document processing (chunk merging)
* Voice-based interaction 🎤
* Export notes as PDF
* Multi-language support 🌍
* Better flashcard UI

## 📜 License

This project is open-source and available under the **MIT License**.

---

## 💡 Author

**Bhavyasri N**
B.Tech CSE (Big Data Analytics) Student


