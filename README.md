# Viktor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Viktor is a **RAG (Retrieval-Augmented Generation) AI assistant** built with FastAPI. It indexes your Notion workspace into a vector database and answers questions by retrieving the most relevant content before calling an LLM — so responses are always grounded in your own knowledge base.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Indexing pipeline                   │
│  Notion API → extract text → chunk (1024 tokens)        │
│            → embed (mistral-embed) → store in Supabase  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                     Query pipeline (RAG)                │
│  POST /ask  →  embed question (mistral-embed)           │
│            →  vector search in Supabase (pgvector)      │
│                  top-5 chunks, threshold 0.7            │
│            →  build prompt with retrieved context       │
│            →  Mistral LLM (mistral-small-latest)        │
│            →  return answer                             │
└─────────────────────────────────────────────────────────┘
```

### Components

| File | Role |
|------|------|
| `indexer.py` | Reads all Notion pages, chunks them with LangChain, embeds and upserts into Supabase |
| `main.py` | FastAPI server — exposes the `/ask` endpoint |

### Stack

- **LLM** — [Mistral AI](https://mistral.ai/) (`mistral-small-latest`)
- **Embeddings** — Mistral (`mistral-embed`)
- **Vector store** — [Supabase](https://supabase.com/) with `pgvector` (`match_documents` RPC)
- **Knowledge source** — Notion workspace (via `notion-client`)
- **Text splitting** — LangChain `RecursiveCharacterTextSplitter` (chunk size 1024, overlap 128)
- **API framework** — FastAPI + Uvicorn

---

## Installation

### 1. Clone & create a virtual environment

```bash
git clone https://github.com/Seiya380/Viktor.git
cd Viktor
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install fastapi uvicorn mistralai supabase python-dotenv \
            notion-client langchain-text-splitters
```

### 3. Configure environment variables

Create a `.env` file at the project root (it is already listed in `.gitignore` and will never be committed):

```env
MISTRAL_API_KEY=your_mistral_api_key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_service_role_key
NOTION_TOKEN=your_notion_integration_token
```

### 4. Set up Supabase

Enable the `pgvector` extension in your Supabase project and create a `documents` table with an embedding column, then expose a `match_documents` RPC function for cosine-similarity search.

---

## Usage

### Step 1 — Index your Notion workspace

Run the indexer once (or on a schedule) to populate the vector store:

```bash
python indexer.py
```

Output:
```
Indexé : <page-id> (12 chunks)
Indexé : <page-id> (5 chunks)
...
```

### Step 2 — Start the API server

```bash
uvicorn main:app --reload
```

The server starts on `http://localhost:8000`.

### Step 3 — Ask a question

```bash
curl -X POST http://localhost:8000/ask \
     -H "Content-Type: application/json" \
     -d '{"text": "What is the project timeline?"}'
```

Response:
```json
{
  "answer": "According to the project notes, the timeline is..."
}
```

---

## API Reference

### `POST /ask`

Ask a question answered from your Notion knowledge base.

**Request body**
```json
{ "text": "string" }
```

**Response**
```json
{ "answer": "string" }
```

---

## License

MIT — see [LICENSE](LICENSE).
