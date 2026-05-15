# ScrapeGraphAI UI

A full-stack dashboard that wraps the local `ScrapeGraphAI` repository in a browser-first workflow.

This build was created against the cloned upstream repo at [ScrapeGraphAI/Scrapegraph-ai](https://github.com/ScrapeGraphAI/Scrapegraph-ai), not a separate guessed API. The backend installs the local clone in editable mode through `backend/requirements.txt`, so your UI runs directly against the checked-out source.

## What this app includes

- FastAPI backend that wraps the planned 8 ScrapeGraphAI flows.
- React + Vite + Tailwind frontend with local key storage, model selection, schema editing, and result export.
- Support for Smart Scraper, Multi Scraper, Search Graph, Script Creator, Omni Scraper, Omni Search, Speech Graph, and Lite Scraper.
- JSON export, CSV export, copy-to-clipboard, and audio playback for speech results.
- A settings page for key management, default model selection, and telemetry preference.

## Important repo notes

- Your original plan said Python 3.10+, but the current upstream `pyproject.toml` declares `>=3.12,<4.0`. Use Python 3.12+ for the smoothest setup.
- `OmniScraperGraph` and `OmniSearchGraph` use OpenAI-style image understanding in the current repo, so this UI limits those screens to OpenAI models.
- `SpeechGraph` uses OpenAI TTS in the current repo, so the speech screen is also limited to OpenAI models.
- The upstream repo contains more capabilities than the 8 screens in this UI, including `DepthSearchGraph`, document/json/xml/csv scrapers, multi-lite variants, and code-generation utilities. This app intentionally wraps the 8 flows defined in your project plan.

## Prerequisites

- Python 3.12+
- Node.js 18+
- npm 9+

## Quick Start

### Windows

```bat
cd scrapegraph-ui
run.bat
```

### Mac / Linux

```bash
cd scrapegraph-ui
chmod +x run.sh
./run.sh
```

Then open `http://localhost:5173`.

## Manual Setup

### Backend

```bash
cd scrapegraph-ui/backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
uvicorn main:app --reload --port 8000
```

On Windows PowerShell:

```powershell
cd scrapegraph-ui\backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m playwright install chromium
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd scrapegraph-ui/frontend
npm install
npm run dev
```

## Supported LLM Providers

- OpenAI
- Groq
- Google Gemini via `google_genai`
- Ollama

## All 8 Scraper Types

- `Smart Scraper`: single-page extraction with optional schema control.
- `Multi Scraper`: run one prompt across many URLs.
- `Web Search`: search the web and scrape top results.
- `Script Creator`: generate a Python scraper for a target page.
- `Omni Scraper`: combine page text and image understanding.
- `Omni Search`: search + image-aware extraction.
- `Speech`: scrape a page and generate spoken audio output.
- `Lite Scraper`: fast lightweight content extraction.

## Exporting Data

- Use `Export JSON` to download the raw response.
- Use `Export CSV` on structured JSON outputs.
- Use `Copy` to copy the current result into your clipboard.
- Speech results also include an in-page audio player.

## Configuration

The backend includes `backend/.env.example`:

```env
DEFAULT_LLM_API_KEY=
SCRAPEGRAPHAI_TELEMETRY_ENABLED=false
PORT=8000
```

The frontend stores:

- API key in browser `localStorage`
- Selected default model in browser `localStorage`
- Telemetry preference in browser `localStorage`

## Troubleshooting

- `Backend not reachable`: make sure `uvicorn main:app --reload --port 8000` is running.
- `playwright install` issues: rerun `python -m playwright install chromium`.
- `No module named scrapegraphai`: install backend dependencies from `scrapegraph-ui/backend` so `-e ../..` resolves to the local repo.
- `Ollama validation failed`: confirm Ollama is running at `http://localhost:11434` and the selected model has been pulled.
- `Speech or Omni errors with non-OpenAI models`: switch those screens to an OpenAI model. This matches the current upstream implementation.
- `Python version conflict`: use Python 3.12+ because the cloned ScrapeGraphAI repo currently targets that range.

## Project Structure

```text
scrapegraph-ui/
├── backend/
├── frontend/
├── run.bat
├── run.sh
└── README.md
```
