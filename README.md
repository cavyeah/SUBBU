<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22223B,45:4A4E69,75:9A8C98,100:C9ADA7&height=180&section=header&text=AICounsel&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=An%20AI-powered%20mental%20wellness%20companion&descSize=18&descAlignY=58" alt="banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI-Counseling%20Chatbot-4A4E69?style=flat-square" alt="Chatbot" />
  <img src="https://img.shields.io/badge/Feature-Mood%20Assessment-9A8C98?style=flat-square" alt="Assessment" />
  <img src="https://img.shields.io/badge/Feature-Feed%20Analyzer-C9ADA7?style=flat-square" alt="Feed analyzer" />
  <img src="https://img.shields.io/badge/Community-Blog-22223B?style=flat-square" alt="Blog" />
</p>

---

## Overview

AICounsel is a web platform that offers a safe space to talk through everyday stress and emotions. An empathetic AI counsellor listens, reflects feelings and suggests coping strategies, while the platform tracks mood over time, analyses the mental-health impact of social media content and connects users through a community blog.

> [!IMPORTANT]
> AICounsel is a supportive tool, not a replacement for professional care. The assistant is instructed to recommend professional help and emergency resources when a user may be at risk.

## Features

| Feature | Description |
| :--- | :--- |
| **AI Counsellor** | Empathetic chatbot built on Google Gemini with counselling-style guidelines (active listening, no diagnoses) |
| **Mental Health Assessment** | Analyses recent conversations to produce a wellbeing summary and mood score |
| **Mood Tracking** | Stores mood scores per conversation to show trends on the profile page |
| **Feed Analyzer** | Upload a short video; Google Video Intelligence extracts content labels and Gemini rates its mental-health impact from 1 to 10 with healthy-use tips |
| **Community Blog** | Users write posts and comment on each other's experiences |
| **Accounts and Privacy** | Sign up / login with hashed passwords and an option to erase chat history |

## Architecture

```mermaid
flowchart LR
    U[User] --> W[Flask web app<br/>Jinja templates]
    U --> N[Next.js chat UI<br/>streaming]
    W --> G[Google Gemini<br/>chat, assessment, analysis]
    N --> G
    W --> V[Google Video<br/>Intelligence API]
    W --> S[(Supabase<br/>users, conversations,<br/>assessments, posts)]

    classDef user fill:#22223B,stroke:#000000,color:#ffffff
    classDef app fill:#4A4E69,stroke:#22223B,color:#ffffff
    classDef ai fill:#9A8C98,stroke:#4A4E69,color:#ffffff
    classDef db fill:#C9ADA7,stroke:#9A8C98,color:#22223B
    class U user
    class W,N app
    class G,V ai
    class S db
```

---

## Repository Structure

```
aicounsel/
├── ai_counseling/            # Flask application
│   ├── main.py               # routes: auth, chat, assess, blog, feed analyzer
│   ├── config.py             # reads keys from .env
│   ├── models/               # chatbot, assessment, video analyzer, user
│   ├── database/             # Supabase client
│   ├── templates/            # Jinja HTML pages
│   └── static/
├── app/                      # Next.js chat interface
│   └── api/chat/route.ts     # streaming Gemini endpoint
└── components/               # shadcn/ui components
```

## Getting Started

**Flask app**

```bash
cd aicounsel/ai_counseling
pip install -r requirements.txt google-cloud-videointelligence
```

Create a `.env` file:

```env
GEMINI_API_KEY=your-gemini-key
SUPABASE_URL=your-supabase-url
SUPABASE_KEY=your-supabase-key
FLASK_SECRET_KEY=a-long-random-string
GOOGLE_APPLICATION_CREDENTIALS=path/to/service-account.json
```

```bash
python main.py          # http://127.0.0.1:5000
```

**Next.js chat UI**

```bash
cd aicounsel
npm install
GOOGLE_GENERATIVE_AI_API_KEY=your-key npm run dev   # http://localhost:3000
```

Required Supabase tables: `users`, `conversations`, `mental_health_assessments`, `blog_posts` (with comments).

---

## Future Work

- [ ] Merge the two front ends into one application
- [ ] Mood trend charts on the profile page
- [ ] Crisis-keyword detection with region-specific helplines
- [ ] Voice input and multilingual support
- [ ] Deployment with Supabase Row Level Security

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:C9ADA7,25:9A8C98,55:4A4E69,100:22223B&height=100&section=footer" alt="footer" />
</p>
