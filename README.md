# GroqRAG Turbo: High-Performance PDF Knowledge Engine

A fast, PDF-native Retrieval-Augmented Generation (RAG) repository built with LangChain, Chroma, and FastAPI.

## Project Layout

- `data/pdfs/` - source PDF documents for ingestion
- `vector_store/` - persistent Chroma DB data files
- `src/` - ingestion, chunking, embeddings, retrieval, generation, and evaluation code
- `src/api/` - FastAPI application endpoint
- `frontend/` - Streamlit frontend application
- `tests/` - automated tests

## Tech Stack

- Python 3.13
- FastAPI
- Uvicorn
- LangChain
- ChromaDB
- Sentence-Transformers
- Google Generative AI / Gemini
- Streamlit
- dotenv

## Project Architecture

```
production-rag/
├── data/
│   └── pdfs/                  # Input PDF documents
├── vector_store/              # Persistent Chroma embeddings and index files
├── src/
│   ├── api/                   # FastAPI app and API routes
│   │   └── api.py
│   ├── chunk.py               # PDF text chunking utilities
│   ├── embed.py               # Embedding and vector store creation
│   ├── ingest.py              # Document ingestion logic
│   ├── rag.py                 # Retrieval + LLM answer generation
│   ├── retrieve.py            # Retriever setup and query logic
│   ├── generate.py            # Generation helper utilities
│   └── evaluate.py            # Evaluation / benchmarking script
├── frontend/                  # Streamlit user interface
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
└── .gitignore                 # Ignored files and secrets
```

## Key Features

- PDF ingestion and chunking
- Persistent Chroma vector store
- LangChain-powered retrieval pipeline
- FastAPI query endpoint
- Streamlit frontend for interactive search
- Configurable environment variables via `.env`
- Evaluation support for benchmarking answer quality

## Getting Started

### Prerequisites

- Python 3.13
- Git
- `pip` installed
- Optional: Streamlit for the frontend

### Local Installation

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### Environment Configuration

Create a `.env` file in the repository root with keys such as:

```env
HUGGING_FACE_API_KEY="your_hf_api_key"
GOOGLE_API_KEY="your_google_api_key"
```

### Run the API

```bash
venv\Scripts\python.exe -m uvicorn src.api.api:app --reload
```

### Run the Frontend

```bash
streamlit run frontend/streamlit_app.py
```

## API Endpoints

- `GET /` — health check / home response
- `POST /ask` — ask a question via RAG and return a grounded answer

Example request body for `/ask`:

```json
{
  "q": "What is the main idea of the PDF?"
}
```

## Evaluation

Run evaluation to benchmark retrieval and answer quality:

```bash
python src/evaluate.py
```

## Notes

- Do not commit `.env` or any secrets to Git.
- Keep `vector_store/` and generated `__pycache__` files out of version control.
- The repository currently uses Google Gemini via `google.generativeai` and Hugging Face embeddings.

## Recommended `.gitignore`

```gitignore
.env
__pycache__/
*.pyc
*.sqlite3
vector_store/
api/__pycache__/
src/__pycache__/
frontend/__pycache__/
```
