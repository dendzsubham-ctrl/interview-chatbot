# 🤖 AI Interview Chatbot

An AI-powered mock interview application built with **Streamlit** and **OpenAI GPT-4o**. The application simulates a real HR interview based on the candidate's profile and provides personalized feedback after the interview.

## Features

- Interactive AI-powered interview
- Personalized interview based on:
  - Candidate name
  - Experience
  - Skills
  - Job level
  - Position
  - Company
- Real-time streaming AI responses
- Conversation memory throughout the interview
- Automated interview evaluation
- Overall interview score and detailed feedback
- Simple and responsive Streamlit interface

---

## Tech Stack

- Python
- Streamlit
- OpenAI API (GPT-4o)
- streamlit-js-eval

---

## Project Structure

```
.
├── app.py
├── requirements.txt
├── .gitignore
└── .streamlit/
    └── secrets.toml
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/interview-chatbot.git
cd interview-chatbot
```

### Create a virtual environment

```bash
python -m venv venv
```

Windows

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## Configure API Key

Create the following file:

```
.streamlit/secrets.toml
```

Add your OpenAI API key:

```toml
OPENAI_API_KEY = "your_api_key_here"
```

---

## Run the application

```bash
streamlit run app.py
```

---

## How It Works

1. Enter your personal information.
2. Select your target company, role, and experience level.
3. Start the interview.
4. Answer AI-generated interview questions.
5. Receive an overall score and detailed feedback at the end of the interview.

---

## Future Improvements

- Voice-based interviews (Speech-to-Text & Text-to-Speech)
- Technical coding interview mode
- Resume upload
- Company-specific interview styles
- Conversation history persistence
- Downloadable interview report
- Multi-round interview support

---

## Screenshot
<img width="1920" height="1015" alt="Screenshot (685)" src="https://github.com/user-attachments/assets/f3c3d7d2-0b77-4b87-aec3-725214c13c44" />



## License

This project is intended for educational and portfolio purposes.
