# Atlas — Enterprise Knowledge Assistant

**Ask a question. See the source.**

Atlas is a personal project by Jagannadh Kommuri. Upload a PDF, TXT, or Markdown file, ask a question, and Atlas finds relevant passages in the documents you can access. For text-based PDFs, each citation includes the page number so you can check it yourself.

The [live demo on Vercel](https://enterprise-knowledge-assistant-coral.vercel.app/) requires a workspace password. It answers with excerpts from your documents. The code also includes an optional Azure OpenAI integration for generated answers. Live Azure calls are still unverified.

## How Atlas works

1. Atlas extracts text from an uploaded file and splits it into overlapping chunks. For PDFs, it records the original page number with each chunk.
2. When you ask a question, FastAPI checks your role and searches only the documents you can access. The live app ranks passages using token-hash vectors, cosine similarity, and keyword overlap.
3. Atlas returns the matching excerpts with citations. If it can’t find enough evidence, it says so.

The interface uses HTML, CSS, and JavaScript. The backend uses Python 3.12, FastAPI, and pypdf. Local development uses SQLite. The Vercel deployment uses Neon PostgreSQL for documents, sessions, rate limits, and usage metrics. PDF and TXT uploads have been verified on the live deployment.

## Run locally

Use Python 3.12. Run these commands from the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run_local.py
```

On Windows, use `python -m venv .venv` and `.\.venv\Scripts\activate` for the first two commands.

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). On first run, Atlas creates an `.env` file with separate admin and reader passwords. Sign in with `ADMIN_PASSWORD` to upload documents. Use `READER_PASSWORD` to check what a reader can access. Keep `.env` out of Git.

### Try it with sample documents

Open **Document library → Load fictional sample library**, then ask one of the questions listed in the [sample document guide](sample_docs/README.md). Click a numbered citation to see the supporting excerpt. The [PDF guide](docs/PDF_CITATIONS.md) explains page numbering and what to expect from scanned files.

### Preview just the interface

```bash
python -m http.server 8080 --directory review-preview --bind 127.0.0.1
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). This preview uses browser storage and simulated roles. Use the FastAPI app to test backend permissions and PDF uploads.

## Optional Azure OpenAI setup

The default `AI_MODE=preview` uses extractive search and runs without an API key. To enable generated answers, add these settings to your local `.env`:

| Setting | Value |
| --- | --- |
| `AI_MODE` | `azure` |
| `AZURE_OPENAI_ENDPOINT` | Azure resource root URL |
| `AZURE_OPENAI_API_KEY` | Azure API key |
| `AZURE_OPENAI_CHAT_DEPLOYMENT` | Chat deployment name |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | Embedding deployment name |

Use a fresh database when switching search modes. For local SQLite, set `DATABASE_PATH=./data/azure.sqlite3` when `DATABASE_URL` is unset. Restart the app and upload the documents again so Atlas can index them with Azure embeddings. Atlas refuses to start in Azure mode if required settings are missing.

Provider tests use simulated Azure responses. Live embedding and chat calls still need an end-to-end test.

## Deploy to Vercel

Deploy from the repository root and configure a managed PostgreSQL database through `DATABASE_URL`. Follow the [deployment guide](docs/DEPLOYMENT.md) to initialize the database, configure environment variables, and run the acceptance checks.

## Run the checks

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
node --check app/static/app.js
node --test tests/review.test.mjs
```

Set `TEST_DATABASE_URL` to a dedicated PostgreSQL test database to run the integration test. The test creates and removes an isolated schema. The dedicated PostgreSQL integration test and physical-device checks on iOS Safari and Android Chrome are still pending.

## Repository layout

| Path | What’s there |
| --- | --- |
| `app/main.py` | API routes, document ingestion, retrieval, role checks, and Azure integration |
| `app/storage.py` | SQLite and PostgreSQL adapters |
| `app/static/` | Web interface and browser API client |
| `server.py` | Vercel ASGI entry point |
| `scripts/init_db.py` | Database initialization |
| `tests/` | Backend, browser-preview, and PostgreSQL tests |
| `sample_docs/` | Fictional documents and sample questions |
| `docs/` | Architecture, deployment, and verification notes |

## Project limits

Atlas supports one shared workspace, two roles, and up to 100 documents. Sessions expire after one hour. Changing a role password invalidates existing sessions for that role. The app uses fixed one-minute rate-limit windows.

PDFs need a text layer. Scanned pages require OCR before upload. Shared role passwords suit this demo, while enterprise SSO and per-user permissions are outside its current scope. When using generated answers, open the cited excerpt to check whether it supports the answer.
