# ai-newsroom-crew-ai
AI-powered newsroom using CrewAI multi-agent workflows to research topics, fact-check information, and write professional news articles with Python, OpenAI, and Gradio.
# AI Newsroom — Multi-Agent News Writer

A GitHub-ready AI newsroom application built with **CrewAI**, **OpenAI**, **DuckDuckGo search**, and **Gradio**.

The application runs three agents in a sequential pipeline:

1. **Researcher** — searches for relevant information and records source URLs.
2. **Fact-Checker** — audits claims, identifies contradictions, and flags unsupported information.
3. **Editor** — creates a balanced Markdown news draft using the research and fact-check outputs.

> **Important:** This is an AI-assisted drafting tool, not an autonomous fact-certification system. Search results can be incomplete and language models can make mistakes. A human must review every claim and source before publication.

## Features

- Three specialized CrewAI agents.
- Sequential task execution: Research → Fact-check → Edit.
- DuckDuckGo web search integration through `crewai-tools`.
- OpenAI model configuration through environment variables.
- Gradio web interface with topic, tone, and length controls.
- Markdown article output saved under `output/`.
- Basic input validation and unit tests.
- API keys kept outside source control.

## Project structure

```text
ai-newsroom-crewai/
├── app.py                  # Gradio application
├── newsroom/
│   ├── __init__.py
│   ├── crew.py              # Agents, tasks, and sequential Crew
│   └── utils.py             # Validation and article saving
├── tests/
│   └── test_utils.py
├── output/                  # Generated articles (git-ignored)
├── .env.example             # Environment variable template
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10–3.13
- An OpenAI API key with access to the selected model
- Internet access for DuckDuckGo search

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-newsroom-crewai.git
cd ai-newsroom-crewai
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the API key

Copy `.env.example` to `.env` and add your own OpenAI API key.

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Edit `.env`:

```env
OPENAI_API_KEY=your_real_api_key
OPENAI_MODEL=openai/gpt-4o-mini
```

Never commit `.env` or paste API keys into source files.

### 5. Launch the app

```bash
python app.py
```

The application loads `.env` automatically at startup using `python-dotenv`.

Open the local Gradio URL printed in your terminal (usually `http://127.0.0.1:7860`).

## Run tests

```bash
pytest -q
```

## How the pipeline works

```text
User topic
   |
   v
Researcher Agent ---- DuckDuckGo search
   |
   v
Fact-Checker Agent -- claim review and corroboration
   |
   v
Editor Agent -------- balanced Markdown article
   |
   v
Gradio output + output/*.md
```

CrewAI's `Process.sequential` executes the tasks in order. Each later task receives the earlier task output as context.

## Configuration

| Variable | Required | Description |
|---|---:|---|
| `OPENAI_API_KEY` | Yes | OpenAI API key |
| `OPENAI_MODEL` | No | Model identifier; defaults to `openai/gpt-4o-mini` |

You can change the default model in `.env` to another model supported by your CrewAI/LiteLLM setup.

## Troubleshooting

- **Missing API key:** confirm `.env` exists and `OPENAI_API_KEY` is set.
- **Model/provider error:** check that the model identifier is supported and your API account can access it.
- **Search failure:** check your internet connection; DuckDuckGo search availability can vary.
- **Dependency conflicts:** use a fresh virtual environment and reinstall `requirements.txt`.

## Responsible use

- Verify source URLs and publication dates manually.
- Do not publish AI-generated claims without editorial review.
- Do not treat a claim as verified merely because multiple sites repeat it.
- Respect website terms and copyright when quoting or republishing material.
- This project is for educational and research purposes.

## License

MIT — see `LICENSE`.
