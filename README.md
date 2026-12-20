# Greenie

Carbon-footprint assistant built on an OpenAI language model (academic group project). Greenie is a chatbot that answers questions about a carbon-footprint platform for citizens, field operators and logistics staff, for example how to carry out a device maintenance task or how to join a campaign.

The backend uses LlamaIndex to answer questions from a document index that you build locally from your own documents, with an OpenAI model (`gpt-3.5-turbo`) generating the answers. The model is used through the OpenAI API; this repository contains no fine-tuning code.

## Features

- Floating chat widget in a React frontend, with chat history kept in the browser's local storage.
- `GET /ask/{question}`: returns an answer generated from the stored document index.
- `GET /day`: returns the current day of the week.
- `POST /upload-file`: saves an uploaded file into an `uploads/` folder on the server.

## Tech stack

- Backend: Python 3.11, FastAPI, Uvicorn, LlamaIndex, LangChain, OpenAI
- Frontend: React 16, `react-chatbot-kit`, Create React App

## Project layout

```
.
├─ backend/
│  ├─ app/
│  │  ├─ main.py          # FastAPI routes
│  │  └─ greenie.py       # index build/load and question answering
│  ├─ data/               # your source documents (not tracked)
│  ├─ storage/            # LlamaIndex index built from data/ (not tracked)
│  └─ requirements.txt
├─ frontend/
│  ├─ src/chatbot/        # chatbot config, message parser, action provider
│  └─ src/setupProxy.js   # forwards /api to the backend in development
└─ Caddyfile              # web server config used by the frontend container
```

## Configuration

The backend needs an OpenAI API key in the `OPENAI_API_KEY` environment variable. Set it in your shell before starting the backend; do not commit it.

## Run locally

Backend (from the `backend` folder):

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
export OPENAI_API_KEY=...          # Windows PowerShell: $env:OPENAI_API_KEY = "..."
# once: put your documents in backend/data/, then build the index into backend/storage/
python -c "from app.greenie import build__index; build__index()"
uvicorn app.main:app --port 8000
```

The repository ships no documents and no index: `GET /ask/{question}` only works after the index has been built.

The pinned dependencies are old (2023 releases), so use a Python 3.11 environment.

Frontend (from the `frontend` folder, in a second terminal):

```bash
npm install
npm start
```

The development server proxies `/api` to `http://127.0.0.1:8000`. Open the URL printed by `npm start` and click the floating button to chat.

## Authors

- Gil Silva
- bitorhugo
- miguel33177
