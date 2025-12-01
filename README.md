# 🦜 LangChain SQL Chatbot (Groq + Streamlit + SQLite/MySQL)

This project is an AI-powered SQL Agent that allows you to **chat with your database** using natural language.
You can connect to:

* **SQLite (student.db)**
* **MySQL database**

The system uses **Groq’s LLaMA3-8B model** for fast reasoning and **LangChain SQL Toolkit** to translate user queries into SQL automatically.

---

## 🚀 Features

* 🔍 Query any SQL database using natural language
* ⚡ Super-fast LLaMA3 inference with Groq
* 🧠 Uses LangChain SQL Agent (ReAct)
* 💾 Supports both SQLite & MySQL
* 🖥️ Clean Streamlit chat UI
* 🧠 Maintains conversation history
* 📡 Streams agent thoughts using StreamlitCallbackHandler
* 🔒 SQLite opened in read-only mode (safe)

---

## 📂 Project Structure

```
sql-chatbot/
│── app.py
│── sqlite.py
│── student.db
│── requirements.txt
│── README.md
│── .env
```

---

## 🔑 Environment Variables

Create `.env` file:

```
GROQ_API_KEY=your_groq_key_here
```

Get your key here:
👉 [https://console.groq.com](https://console.groq.com)

---

## 🛠️ Installation

### 1. Install Python packages

```
pip install -r requirements.txt
```

### 2. Generate SQLite database

(Optional, only if you want fresh DB)

```
python sqlite_setup.py
```

### 3. Run the Streamlit app

```
streamlit run app.py
```

---

## 🗄️ Database Options

### ✔ SQLite (default)

The app automatically loads:

```
student.db
```

### ✔ MySQL

Enter the following in sidebar:

* Host
* Username
* Password
* Database name

Then the agent automatically connects.

---

## 🤖 How It Works

1. User asks a question
2. LangChain SQL Agent converts it into SQL
3. Executes SQL on chosen database
4. Groq LLaMA3 explains the result in natural language
5. Streamlit displays both result & agent reasoning steps

---

## 📌 Example Queries

Try:

* "Show all students in Data Science class"
* "Who scored the highest marks?"
* "List all students with marks above 80"
* "Count how many students are in section A"

---

