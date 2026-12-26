# Postgres Pinecone AI

A local RAG (Retrieval-Augmented Generation) application for asking natural-language questions about e-commerce customer data.

The project combines PostgreSQL for structured data, Pinecone for vector search, a local Sentence Transformers embedding model, Ollama for response generation, FastAPI for the API, and React for the chat interface.

## Features

- Imports a CSV customer dataset into PostgreSQL
- Converts customer records into text documents
- Generates 384-dimensional embeddings locally with `all-MiniLM-L6-v2`
- Stores and searches embeddings in a Pinecone serverless index
- Retrieves relevant customer records and sends them to an Ollama model
- Provides a React chat UI and FastAPI `/api/chat` endpoint

## Architecture

```text
React UI
   |
   | POST /api/chat
   v
FastAPI
   |
   v
RAG Retriever -> Sentence Transformer -> Pinecone
   |                                      |
   |                                      v
   +------------------------------- Customer context
   |
   v
Ollama (Llama 3.2)
```

## Project Structure

```text
api/                    FastAPI application
app/config/             Environment configuration
app/database/           PostgreSQL connection
app/data/               PostgreSQL document conversion
app/embeddings/         Local Sentence Transformers embeddings
app/ingestion/          CSV and embedding ingestion scripts
app/llm/                Ollama client
app/rag/                Retrieval and prompt-building logic
app/search/             Pinecone semantic search
app/vector_store/       Pinecone index management
datasets/               Source CSV dataset
docker/                 Backend Dockerfile
frontend/               React and Vite chat interface
```

## Prerequisites

- Docker and Docker Compose
- A Pinecone account and API key
- Node.js 20 or later for the React frontend
- Python 3.12 or later for local backend runs

## Configuration

Create or update `.env` in the project root:

```dotenv
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=ecommerce_ai
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

PINECONE_API_KEY=your-pinecone-api-key
PINECONE_INDEX_NAME=ecommerce-rag

OLLAMA_HOST=http://ollama:11434
OLLAMA_MODEL=llama3.2:3b
```

The default Docker setup uses these PostgreSQL credentials:

- Database: `ecommerce_ai`
- User: `postgres`
- Password: `postgres`

Keep `.env` private and do not commit API keys.

## Run with Docker Compose

Build and start PostgreSQL, Ollama, and the FastAPI backend:

```bash
docker compose up --build -d
```

Pull the Ollama model:

```bash
docker compose exec ollama ollama pull llama3.2:3b
```

Import the customer CSV into PostgreSQL:

```bash
docker compose exec ai python app/ingestion/csv_import.py
```

Generate embeddings and upload them to Pinecone:

```bash
docker compose exec ai python app/ingestion/embedding_pipeline.py
```

The backend API will be available at `http://localhost:8000`.

## Run the Frontend

From a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The frontend sends chat requests to `http://localhost:8000/api/chat`.

## API

### Health check

```http
GET /api/health
```

Response:

```json
{
  "status": "healthy"
}
```

### Chat

```http
POST /api/chat
Content-Type: application/json

{
  "question": "How many customers spent more than $100?"
}
```

Response:

```json
{
  "question": "How many customers spent more than $100?",
  "answer": "Generated answer based on retrieved customer records"
}
```

FastAPI also provides interactive API documentation at `http://localhost:8000/docs`.

## Local Backend Development

A virtual environment is recommended for running Python scripts outside Docker:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python app/ingestion/csv_import.py
python app/ingestion/embedding_pipeline.py
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

When running outside Docker, update `POSTGRES_HOST` and `OLLAMA_HOST` in `.env` to use values reachable from your host machine, for example:

```dotenv
POSTGRES_HOST=localhost
OLLAMA_HOST=http://localhost:11434
```

## Useful Commands

Check container status:

```bash
docker compose ps
```

View backend logs:

```bash
docker compose logs -f ai
```

Stop the services:

```bash
docker compose down
```

Remove the PostgreSQL and Ollama volumes:

```bash
docker compose down -v
```

## Troubleshooting

- **Pinecone API key missing:** Set `PINECONE_API_KEY` in `.env`.
- **Pinecone index not found:** The backend automatically creates `ecommerce-rag` with 384 dimensions and cosine similarity when a valid API key is configured.
- **PostgreSQL connection failure:** Make sure the PostgreSQL container is healthy and that `.env` matches the Compose database settings.
- **Ollama model unavailable:** Run `docker compose exec ollama ollama pull llama3.2:3b` and confirm `OLLAMA_MODEL` matches the installed model.
- **Frontend cannot reach the API:** Make sure the backend is running on port `8000` and that port `8000` is not blocked.
