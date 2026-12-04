# DocsQA

**Ask a question about scikit-learn or pandas and get an answer that cites the exact documentation section it came from.**

DocsQA is a retrieval-augmented generation (RAG) assistant built over the official scikit-learn and pandas User Guides. The goal is answers you can check: every answer links back to the source section.

> **Status: in progress.** The ingestion stage (parsing and chunking the docs) is built and tested. Retrieval, the answer step with an LLM, evaluation and a web UI are next. See the [roadmap](#roadmap).

## How it works

```
 .rst docs ──► parse_rst ──► sections.jsonl ──► chunk ──► chunks.jsonl ──► retrieval index ──► LLM answer + citations
                 (done)                          (done)                     (next)               (planned)
```

1. **Parse** (`ingest/parse_rst.py`): splits each User Guide page at its headings into sections. Each section keeps its library, heading path, cleaned text and a citation URL that points to that heading on the live docs.
2. **Chunk** (`ingest/chunk.py`): turns sections into retrieval-sized chunks (up to 400 words). Long sections are split at paragraph breaks with about 60 words of overlap, so code examples stay whole. Every chunk starts with its heading path (for example `pandas > Group by > Aggregation`) so it still makes sense on its own.
3. **Retrieve** (next): embed the chunks and search them with a FAISS index.
4. **Answer** (planned): pass the top chunks to an LLM and return an answer with numbered citations.
5. **Evaluate** (planned): measure retrieval hit rate and answer faithfulness on a question set.

## Design choices

- **Regex parsing instead of Sphinx/docutils.** The docs use Sphinx-only roles and directives that break a plain docutils parse, so the parser reads the `.rst` structure directly.
- **Word counts instead of tokens.** Chunk sizes are counted in words, so ingestion needs no tokenizer dependency.
- **Citations from the start.** Every chunk carries the URL of its section, so the answer step can cite sources without extra lookups.

## Run it

Requires Python 3.12.

```bash
git clone https://github.com/Swagaat/Docsqa.git
cd Docsqa
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest              # run the tests
ruff check .        # lint
```

To build the corpus, place sparse clones of the scikit-learn and pandas repositories in `data/raw/scikit-learn` and `data/raw/pandas`, then run:

```bash
python -m ingest.parse_rst   # docs -> data/sections.jsonl
python -m ingest.chunk       # sections -> data/chunks.jsonl
```

## Project layout

| Folder | Stage |
| --- | --- |
| `ingest/` | Parse and chunk the docs (built) |
| `retrieval/` | Embedding and FAISS index (next) |
| `app/` | Question answering entry point (planned) |
| `eval/` | Retrieval and answer quality evaluation (planned) |
| `tests/` | pytest tests |

## Roadmap

- [x] Project setup, linting and tests
- [x] `.rst` parser with citation URLs
- [x] Chunker with paragraph overlap
- [ ] Embeddings and FAISS index
- [ ] LLM answer step with citations
- [ ] Evaluation set and metrics
- [ ] Web UI

## License

MIT
