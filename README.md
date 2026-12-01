<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f1117,50:7C3AED,100:00ffe0&height=200&section=header&text=Zanaks%20AI&fontSize=52&fontColor=ffffff&fontAlignY=40&desc=Next-Gen%20Full-Stack%20AI%20Coding%20Studio%20(React%20%2B%20Python)&descAlignY=60&descSize=18&animation=fadeIn" alt="Zanaks AI banner"/>

<br/>

![React 18](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0%2B-000000?style=for-the-badge&logo=flask&logoColor=white)
![Supabase](https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Local%20Dev-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20AI-FF6F00?style=for-the-badge&logo=ollama&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.0%2B-010101?style=for-the-badge&logo=socket.io&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

**⚡ 28 World-First AI Features · Modern React 18 Frontend · Clean Modular Backend · Zero-Cost Local AI**

</div>

---

## 🏛️ Project Architecture

Zanaks AI is split into two tiers:

- **React 18 Frontend** with a cybernetic aerospace design system.
- **Modular Python Backend** powering the 28 World-First AI capabilities, WebSocket collaboration rooms, and zero-cost local LLM execution.

```text
Zanaks AI/
├── backend/                         # 🐍 Python API & AI services
│   ├── app.py                       # Main Flask & SocketIO server
│   ├── run_backend.bat              # Windows launcher for backend
│   ├── requirements.txt             # Dependencies (Flask, Flask-CORS, Bcrypt)
│   ├── gunicorn.conf.py             # Production Gunicorn WSGI config
│   ├── Procfile                     # Cloud deployment config
│   ├── generate_patent_pdf.py       # Patent feasibility matrix report generator
│   ├── appcore/                     # Database engine & connection pooling
│   │   ├── __init__.py
│   │   └── db.py                    # Transparent SQLite / PostgreSQL switcher
│   └── voice_profiles/              # Voice clone & TTS model cache
│
├── frontend/                        # ⚛️ React 18 & Vite studio
│   ├── package.json                 # React 18, Vite, Lucide dependencies
│   ├── vite.config.js               # Dev server + API proxy (port 3000)
│   ├── index.html                   # HTML shell & Google Fonts
│   ├── standalone.html              # Zero-install browser React preview
│   ├── public/                      # Static assets, favicons, manifests
│   │   └── favicon.svg              # 3D beveled aerospace vector icon
│   └── src/
│       ├── main.jsx                 # React DOM entrypoint
│       ├── App.jsx                  # App & routing coordinator
│       ├── index.css                # Design tokens, animations, scrollbars
│       ├── context/
│       │   ├── AuthContext.jsx      # Auth state, guest login, streaks, karma
│       │   └── ThemeContext.jsx     # Plasma Void (dark) / Cyberpunk (light)
│       ├── services/
│       │   └── api.js               # API client for chat, code runner, AI features
│       └── components/
│           ├── Navbar.jsx           # Navigation, model selector, streak, karma badge
│           ├── Sidebar.jsx          # History, pin/rename/delete, workspace tabs
│           ├── ChatView.jsx         # AI chat, Thought Replay drawer, code copy & run
│           ├── CodeRunnerView.jsx   # Multi-language editor (15+ langs) & Big-O
│           ├── WorldFirstSuite.jsx  # Showcase of all 28 World-First capabilities
│           ├── CollabView.jsx       # Real-time coding room & WebSocket chat
│           ├── LeaderboardView.jsx  # Global rankings & daily streak cards
│           ├── AuthModal.jsx        # Sign in / Sign up / Guest modal
│           ├── SettingsModal.jsx    # Persona tuning & custom system memory
│           └── VoiceModal.jsx       # Hands-free speech-to-speech coding loop
│
├── run.bat                          # 🚀 Interactive master launcher
├── run_all.bat                      # 🚀 One-click full stack (backend + frontend)
├── run_backend.bat                  # 🚀 Backend on port 5000
├── run_frontend.bat                 # 🚀 Frontend on port 3000
└── codebuddy.db                     # 💾 SQLite DB (users, chats, karma, stats)
```

---

## 🚀 Quickstart

### 1. One-click launch

Double-click **`run.bat`**, or run:

```cmd
run.bat
```

Menu options:

| Option | Action |
|--------|--------|
| `[1]` | Start full stack (backend + React frontend) |
| `[2]` | Start Python backend (port 5000) |
| `[3]` | Start React frontend dev server (port 3000) |
| `[4]` | Open React 18 standalone preview in browser |

### 2. Manual commands

**Backend**

```bash
cd backend
pip install -r requirements.txt
python app.py
```

Runs at `http://127.0.0.1:5000` (health check: `http://127.0.0.1:5000/api/health`).

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

Runs at `http://localhost:3000`.

---

## ✨ World-First AI Capabilities

Features designed for modern software engineers:

1. **Error Autopsy (#26)** – Probabilistic root-cause ranking and a visual diagnosis tree before fixing code.
2. **Pair Naming Assistant (#27)** – Name-quality scoring plus a reverse body check: does the name match the implementation?
3. **Focus Zone Detector (#28)** – Session timestamp analytics showing when you code with the highest flow and lowest error rate.
4. **Bug Prophecy Engine (#20)** – Predicts runtime crashes, null pointer exceptions, and race conditions before you compile.
5. **Code DNA Fingerprinting (#19)** – Identifies your coding style vector and formats AI output to match.
6. **Dead Code Archaeologist (#18)** – AST parser that pinpoints uncalled methods, orphaned variables, and dead branches.
7. **Cognitive Load Scorer (#22)** – Rates mental complexity and nested-branch fatigue for human readability.
8. **Thought Replay Debugger (#11)** – Streams the AI's step-by-step reasoning tree into an animated timeline.
9. **Voice-to-Voice Coding Loop (#12)** – Speak your problem, hear the diagnosed fix spoken back.
10. **Rubber Duck+ Mode (#23)** – Socratic mentor that refuses direct solutions and guides you with questions.
11. **Code Mood Engine (#17)** – Detects frustration and adapts empathy, patience, and restorative tips.
12. **Live Code Battle Arena (#13)** – Real-time 1v1 coding challenges with automated AI judging.
13. **Code Karma System (#14)** – Peer review points, contribution badges, and rank progression.
14. **Personal Changelog (#24)** – Auto-generated daily learning diary from your sessions.
15. **Confidence Calibrator (#25)** – Validates AI suggestions against test cases and known edge risks.
16. **Blind Code Review (#16)** – Anonymous code posting queue for objective peer grading.
17. **Time Machine (#21)** – Revert and inspect chronological revisions of any snippet.
18. **Roadmap Generator** – Structured career and skill learning paths on demand.

---

## 🎨 Design & Tech Stack

- **Palette:** Plasma Void `#020408`, Deep Navy `#060d1a`, Plasma Cyan `#00ffe0`, Nova Purple `#a855f7`, Fire Orange `#ff6b2b`, Gold `#fbbf24`
- **Typography:** `IBM Plex Mono` for code, metrics, and memory tokens; `Inter` for the UI
- **Micro-animations:** Pulse glow accents, glassmorphic cards, custom scrollbars
- **Zero-cost engine:** Runs offline with local Ollama models (`qwen2.5-coder:7b`, `llama3.2:3b`), with free cloud fallbacks to Groq and OpenRouter

---

## 📄 License

MIT License. Copyright © 2026 Dharanidharan M. All rights reserved.
