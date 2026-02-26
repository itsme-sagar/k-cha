# 🤖 K-Cha AI Research Assistant

An intelligent AI-powered research assistant built using **LangChain** and **Groq LLM APIs**.
This project helps users generate structured research outputs using advanced prompt engineering, tool-calling agents, and Pydantic output parsing.

Developed as a **college submission project**, this assistant demonstrates real-world integration of modern LLM frameworks with web search tools and structured data handling.

---

## 🚀 Features

* 🔍 AI-powered research query assistant
* 📑 Structured JSON research output
* 🌐 Wikipedia + web search integration
* 💾 Automatic research result saving to text file
* 🔐 Secure API key handling using environment variables
* 🧠 Prompt templates & tool-calling agent support

---

## 🛠 Tech Stack

* **Python**
* **LangChain**
* **Groq LLM API**
* **Pydantic**
* **DuckDuckGo Search**
* **Wikipedia API**
* **Environment Variables (.env)**

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/itsme-sagar/k-cha.git
cd k-cha
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Add Environment Variable

Create a `.env` file in project root:

```
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Run Project

```bash
python main.py
```

Then enter your research topic when prompted.
The AI will generate structured research output and save results automatically.

---

## 📂 Project Structure

```
K-CHA/
│── main.py
│── tools.py
│── research_output.txt
│── requirements.txt
│── README.md
│── .env (not uploaded)
```

---

## 🔒 Important Notes

* ❌ Never upload `.env` file to GitHub
* ✔ Add `.env` to `.gitignore`

Example `.gitignore`:

```
.env
__pycache__/
venv/
```

---

## 🎓 Academic Use

This project is developed for **college submission** to demonstrate:

* Practical implementation of AI tools
* LLM integration using APIs
* Structured data handling with Pydantic
* Real-world research automation

---

## 👨‍💻 Author

**Sagar Dhakal**
GitHub: https://github.com/itsme-sagar

Computer Science Engineering Student | AI & Web Development Enthusiast

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub and share with friends!
