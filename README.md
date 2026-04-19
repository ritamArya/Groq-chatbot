# Groq Chatbot (Streamlit)

A simple chatbot web app using Groq LLMs and Streamlit.

## Features

* Chat interface
* Conversation memory
* Fast responses (Groq)

## Live Demo

Try the app here:
https://groq-chatbot-s2xbmvzxqpnsac3qe3kxw8.streamlit.app/

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/groq-chatbot.git
cd groq-chatbot
```

### 2. Create and activate virtual environment

**Windows (PowerShell)**

```bash
python -m venv venv
venv\Scripts\Activate.ps1
```

**Windows (CMD)**

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add API key

Create a `.env` file in the root folder:

```env
GROQ_API_KEY=your_api_key_here
```

### 5. Run the app

```bash
streamlit run app.py
```

Open browser at:

```
http://localhost:8501
```

## Tech Stack

* Python
* Streamlit
* Groq API

## Notes

* Do not commit `.env`
* Keep your API key private
