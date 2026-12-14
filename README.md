# DocSense

Document question answering with a two-stage, dual-model pipeline. One model analyses the query against the retrieved passages; a second writes the answer from that analysis. Retrieval is TF-IDF with keyword boosting over a persistent store, so the system has no embedding-model or GPU dependency.

The current entry point is `app_hybrid_v2.py`. The repository also keeps the first-generation pipeline (`app.py`), described under [Earlier pipeline](#earlier-pipeline).

## Architecture

```
PDF / TXT -> document_engine -> chunks -> TF-IDF vector store (persisted)
                                               |
query -> hybrid retrieval (TF-IDF + keyword boost, top 5)
      -> stage 1: retrieval analysis   (Mistral via OpenRouter)
      -> stage 2: answer generation    (Llama 3.3 via Groq)
      -> table and chart formatting
```

| Stage | Module | Responsibility |
|---|---|---|
| Ingestion | `document_engine.py` | Extracts text, splits it into chunks and builds the vectors. Includes structured extraction for production-metric reports. |
| Retrieval | `vector_store.py` | TF-IDF over unigrams and bigrams with sublinear term frequency. Scores a wide candidate pool, applies keyword boosting, and returns the top five passages. |
| Generation | `hybrid_query_engine.py` | Two stages on two providers: the first model analyses the query and the retrieved context, the second generates the natural-language answer. |
| Presentation | `table_formatter.py` | Detects numerical content in a response and renders it as a table or chart. |
| Persistence | `document_persistence.py` | Stores uploaded documents on disk and reloads them, with their vector store, on startup. |
| Interface | `app_hybrid_v2.py` | Streamlit UI with a chat mode (no retrieval) and a document mode (retrieval-grounded). |

Splitting analysis from generation keeps each prompt narrow: the first model only decides what the passages say about the question, and the second only writes.

## Running it

```bash
pip install -r requirements.txt
export GROQ_API_KEY="<your key>"
export OPENROUTER_API_KEY="<your key>"
streamlit run app_hybrid_v2.py
```

Keys are read from the environment or a local `.env` file, which is ignored by git. `GROQ_MODEL` and `OPENROUTER_MODEL` override the default models.

## Earlier pipeline

`app.py` is the first-generation design and remains in the repository:

- **Retrieval:** ChromaDB with embeddings from an OpenAI-compatible endpoint, managed by `chromadb_manager.py`, which recovers from index errors and rebuilds automatically.
- **Auto-detected modes** (`document_mode.py`): cited narrative analysis, and a strict numeric-extraction mode that returns tables or JSON only, always includes units, and reports missing values as null instead of inventing them.
- **Tabular sources** (`structured_data_parser.py`): Excel, CSV and tabular PDFs are parsed directly, bypassing embeddings, so cell values are preserved exactly.
- **Entity extraction** (`entity_extractor.py`): proximity-based matching of entity names to numeric values and units.

This path needs packages that are not in `requirements.txt`: `chromadb`, `langchain-openai`, `PyMuPDF` and `pdfplumber`. `.env.example` documents its variables.

## Repository notes

- `docs/` holds the design notes, guides and release notes written during development.
- Files named `*_old*`, `*_backup*` and `app_hybrid.py` are superseded entry points kept for reference.
- `test_*.py` are standalone check scripts for extraction, persistence and vector search.

## Licence

MIT. See [`LICENSE`](LICENSE).
