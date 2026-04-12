# 📚 Study Buddy Bot

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Local LLM](https://img.shields.io/badge/LLM-Gemma%204-FF6F00?logo=google&logoColor=white)
![Privacy First](https://img.shields.io/badge/Privacy-First-blueviolet?logo=lock&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Powered-black?logo=ollama&logoColor=white)

**Your AI-powered exam preparation assistant — quizzes, study plans, flashcards, and concept explanations, all running locally with Gemma 4.**

```
+---------------------------------------------------------+
|                    STUDY BUDDY BOT                      |
|                                                         |
|  +----------+    +---------------+    +--------------+  |
|  | Student   |--->|  CLI / Web UI |--->|  Study Core  |  |
|  | (You!)    |<---|  (Rich /      |<---|  Engine      |  |
|  +----------+    |  Streamlit)   |    +------+-------+  |
|                  +---------------+           |          |
|                                              v          |
|  +----------+    +---------------+    +--------------+  |
|  | Progress  |<--| Quiz / Plan / |--->|  Ollama API  |  |
|  | Tracker   |   | Flashcard     |    |  (Gemma 4)   |  |
|  | (JSON)    |   | Generator     |    |  :11434      |  |
|  +----------+    +---------------+    +--------------+  |
+---------------------------------------------------------+
```

## Features

- **Quiz Generation** — Auto-generate multiple-choice, true/false, and short-answer quizzes on any subject
- **Concept Explainer** — Get detailed explanations using the Feynman technique with analogies and examples
- **Study Plan Creator** — Build multi-day study schedules with daily goals, exercises, and review sessions
- **Flashcard Generator** — Create Q&A flashcard sets for active recall and spaced repetition
- **Interactive Q&A** — Ask follow-up questions within the same study context
- **Pomodoro Timer** — Built-in 25/5 study timer to keep sessions focused
- **Progress Tracking** — Track study sessions, hours logged, and subjects covered over time
- **Web UI + CLI** — Choose between a beautiful Streamlit dashboard or a rich terminal interface
- **Docker Ready** — One-command deployment with Docker Compose (includes Ollama)
- **100% Local & Private** — All data stays on your machine; no cloud APIs, no telemetry

## Quick Start

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Python      | 3.11+   |
| Ollama      | latest  |
| Gemma 4     | via Ollama |

### Install & Run

```bash
# 1. Clone the repository
git clone https://github.com/kennedyraju55/study-buddy-bot.git
cd study-buddy-bot

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start Ollama and pull Gemma 4
ollama serve &
ollama pull gemma4

# 4a. Launch the Web UI
streamlit run src/study_buddy/web_ui.py

# 4b. Or use the CLI
python -m study_buddy.cli study --subject "Biology" --topic "Cell Division"
```

### Docker

```bash
docker-compose up
# Web UI at http://localhost:8501
# API at http://localhost:8000
```

## Tech Stack

| Layer        | Technology                          |
|-------------|--------------------------------------|
| LLM          | Gemma 4 via Ollama                  |
| Backend      | Python 3.11, Click CLI              |
| Web UI       | Streamlit                           |
| API          | FastAPI / Uvicorn                   |
| Terminal UI  | Rich (panels, tables, progress)     |
| Config       | PyYAML                              |
| Testing      | pytest, pytest-cov                  |
| Containers   | Docker, Docker Compose              |

## Project Structure

```
study-buddy-bot/
├── src/study_buddy/
│   ├── core.py         # Quiz, flashcard, study plan logic
│   ├── cli.py          # Click CLI with Rich output
│   ├── web_ui.py       # Streamlit web dashboard
│   ├── api.py          # FastAPI REST endpoints
│   ├── config.py       # YAML configuration loader
│   └── utils.py        # LLM client helpers & utilities
├── common/
│   └── llm_client.py   # Shared Ollama/Gemma 4 client
├── tests/
│   ├── test_core.py    # Unit tests for core logic
│   └── test_cli.py     # CLI integration tests
├── config.yaml         # Bot configuration (modes, timer, UI)
├── requirements.txt    # Python dependencies
├── Dockerfile          # Multi-stage Docker build
├── docker-compose.yml  # Full stack with Ollama
├── Makefile            # Dev shortcuts (install, test, run)
└── setup.py            # Package setup with entry points
```

## Author

**Nrk Raju Guthikonda**
Senior Software Engineer @ Microsoft — Copilot Search Infrastructure

- GitHub: [kennedyraju55](https://github.com/kennedyraju55)
- Dev.to: [kennedyraju55](https://dev.to/kennedyraju55)
- LinkedIn: [nrk-raju-guthikonda](https://linkedin.com/in/nrk-raju-guthikonda-504066a8/)

---

<p align="center">Built with Gemma 4 — part of a 90+ local LLM project portfolio</p>
