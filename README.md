# AI Pet Care Assistant

A beginner-friendly full-stack chatbot for general pet-care education. The React client talks to a Flask JSON API; Flask stores conversations in PostgreSQL and calls the OpenAI Python SDK pointed at Groq's compatible API for each answer.

> **Important:** This is educational guidance, not veterinary diagnosis. For emergencies (trouble breathing, seizures, collapse, severe bleeding, suspected poisoning, or inability to urinate), seek emergency veterinary care now. Conversation history is not private between users in this first version: there is no sign-in or ownership authorization.

## Features

- Responsive, accessible chat UI with suggestion prompts, loading/error states, new chats, and history.
- Attach text-based pet records as PDF, TXT, Markdown, or CSV files (up to 5 MB) for one-turn context.
- Readable assistant answers with short labeled sections; uploaded records are separated from general guidance.
- Flask API with request validation, clear errors, CORS for Vite, and database-backed conversation history.
- PostgreSQL persistence through Flask-SQLAlchemy; schema is initialized with `db.create_all()` only for missing tables and never drops data. For future schema changes, add Flask-Migrate/Alembic migrations.
- Groq-generated answers with a safety-focused system prompt. Model is selected through `OPENAI_MODEL`.
- Backend tests mock the AI service, so tests do not use paid API calls.

## Architecture and request flow

```text
React (Vite) -> Flask /api/chat -> validate conversation + message
                               -> Groq Chat Completions API
                               -> PostgreSQL (user and assistant messages)
React <- JSON response <------- Flask
```

`backend/app/__init__.py` wires configuration and extensions. Routes in `routes/` handle HTTP; `services/ai_service.py` owns the model call; `models/` defines the SQLAlchemy relationship. The frontend API wrapper in `src/services/api.js` keeps HTTP details out of the UI.

## Prerequisites

- Node.js 20+ and npm.
- Python 3.10+ and pip.
- A PostgreSQL database, such as Neon, and its connection string.
- A Groq API key and an account with model access.

## Setup

### 1. Configure PostgreSQL

For Neon, copy the connection string from your project dashboard. The application expects SQLAlchemy's Psycopg 3 URL form, so use the same credentials and options with the prefix `postgresql+psycopg://`. Keep SSL options such as `sslmode=require` in the query string. The app creates missing tables at startup; it does not create or delete the Neon database itself.

For a local PostgreSQL server instead, create a database and dedicated user using `psql` or pgAdmin, then put that connection string into `backend/.env`.

### 2. Configure and start Flask

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env`: set `DATABASE_URL` to your PostgreSQL connection string using the `postgresql+psycopg://` prefix, `GROQ_API_KEY` to your key, and choose an available Groq model in `OPENAI_MODEL`. Keep `.env` private; it is ignored by Git. Then:

```powershell
python run.py
```

The API listens on `http://127.0.0.1:5000`. First startup creates any missing tables. It does not delete/recreate tables. If changing an existing schema later, use a migration rather than relying on `create_all()`.

### 3. Start React

In another terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`). `VITE_API_BASE_URL` defaults to `http://127.0.0.1:5000/api`.

## Environment variables

Backend `.env.example` documents `DATABASE_URL`, `GROQ_API_KEY`, `AI_BASE_URL`, `OPENAI_MODEL`, `OPENAI_TIMEOUT_SECONDS`, `MAX_MESSAGE_LENGTH`, `FRONTEND_ORIGIN`, and `FLASK_DEBUG`. Frontend `.env.example` contains only the API base URL. Never put the Groq key in a `VITE_` variable.

## API

All responses are JSON. IDs are UUID strings.

### `GET /api/health`

```json
{"status":"ok","database":"ok"}
```

Returns 503 and `{"error":{"code":"database_unavailable","message":"The service is temporarily unavailable."}}` if the DB cannot be reached.

### `POST /api/conversations`

Creates a conversation and returns `201`:

```json
{"id":"<uuid>","title":null,"created_at":"<iso-datetime>","updated_at":"<iso-datetime>","messages":[]}
```

### `GET /api/conversations`

Lists conversations, newest updated first. Each item has `id`, `title`, `created_at`, `updated_at`.

### `GET /api/conversations/<conversation_id>`

Returns the conversation and messages in creation order. Missing or malformed IDs return a safe 404/400 JSON error.

### `POST /api/chat`

JSON request (conversation ID is optional; omitted creates a conversation):

```json
{"message":"What should I feed my puppy?","conversation_id":"<uuid>"}
```

Returns `200`:

```json
{"conversation_id":"<uuid>","message":{"id":"<uuid>","role":"assistant","content":"...","created_at":"<iso-datetime>"}}
```

To attach a record, send `multipart/form-data` with fields `message` (optional if a file is attached), `conversation_id` (optional), and `attachment` (one PDF, TXT, MD, or CSV file up to 5 MB). PDFs must contain selectable text; scanned pages and image files are not supported. Extracted text is limited to 18,000 characters. The AI uses the attachment for that answer. The app does not retain the extracted text or original file; the conversation stores the question and attachment filename. Extracted text is sent to Groq as prompt context, so avoid uploading records you do not want sent to the configured AI provider.

Empty/non-string messages return 400; message size is capped by `MAX_MESSAGE_LENGTH` (default 4000). Groq/service failures return a generic 503; details and keys are never sent to the browser. If the AI call fails, the user turn is not saved, so retrying does not duplicate it. File contents can be misread by any AI model; answers label what the file says separately from general guidance and must not be treated as a diagnosis or treatment plan.

## Tests and checks

From `backend/`, run `python -m unittest discover -s tests -v`. Tests use SQLite in-memory only as an isolated test database and mock the AI service; the running application requires PostgreSQL and a real Groq API key. A live end-to-end response requires both of those external configurations.

The frontend has no separate test runner configured. Run `npm run build` to verify production compilation.

## Troubleshooting

- **Database connection refused:** confirm the PostgreSQL URL, network access, credentials, and SSL options in `DATABASE_URL`.
- **`password authentication failed` / database missing:** create the role/database and update the URL.
- **Groq unavailable or unauthorized:** check `GROQ_API_KEY`, model access, account billing/limits, and network connectivity. The UI shows a safe error; backend logs omit prompt content.
- **CORS error:** keep the Vite origin at `http://localhost:5173` or set matching `FRONTEND_ORIGIN` and restart Flask.
- **Port occupied:** stop the other process or change the local run port; update the frontend API base only if Flask moves.

## Security and next steps

No authentication is implemented, so anyone who can reach this API can read or continue any conversation by ID. Do not expose this deployment publicly. Before production, add authentication and per-user authorization, HTTPS, managed secrets, strict origins, request rate limiting (for example Flask-Limiter), abuse monitoring, retention controls, and database migrations. Avoid storing sensitive personal details in chat. The app does not log message contents.

## Learning stages

1. Environment configuration and project layout.
2. PostgreSQL models and safe schema initialization.
3. Conversation and chat API with validation.
4. Groq service and safety instruction.
5. React chat and conversation history.
6. Automated backend tests and local configuration.


