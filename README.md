# Solve the Case — Evidence-First Agentic RAG Investigation

An interactive system for investigating a bounded corpus of Enron emails. It combines lexical and semantic retrieval with a bounded Investigator workflow, an independent Fact-Checker, and a traceable evidence graph.

**Live demo:** [Streamlit UI](https://dc180-agentic-rag-investigation-ui.onrender.com) · [FastAPI health endpoint](https://dc180-agentic-rag-investigation.onrender.com/health)

## Problem

Investigative questions are easy to answer confidently and hard to answer responsibly. This project treats email records as evidence rather than truth: claims are linked to retrieved document IDs, and source records remain marked as unverified unless an external process verifies them.

## What the system does

- Loads Enron-style RFC 822 emails into a consistent JSONL format.
- Retrieves evidence using TF-IDF, semantic embeddings, or a weighted hybrid of both.
- Runs a bounded Investigator loop that gathers evidence, forms a theory, checks whether the evidence is sufficient, and reformulates its search when needed.
- Runs a separate Fact-Checker that searches for contradictions, timeline changes, and alternative explanations using fresh retrieval queries.
- Builds an inspectable NetworkX evidence graph whose evidence-derived edges retain source document IDs.
- Exposes the workflow through a FastAPI backend and a Streamlit interface.

## Architecture

```text
Enron maildir / sample JSONL
        |
        v
Preprocessor ---> canonical JSONL ---> lexical TF-IDF retriever
                                ----> FastEmbed semantic retriever
                                             |
                                             v
                                    hybrid evidence retrieval
                                      |                 |
                                      v                 v
                                  Investigator     Fact-Checker
                                  (bounded loop)  (fresh searches)
                                      |                 |
                                      +---- FastAPI ----+
                                             |
                                        Streamlit UI

JSONL documents ---> NetworkX evidence graph ---> graph inspection
```

The graph is an inspection layer, not a retrieval index. Retrieval, retry enforcement, score calculation, graph construction, and citation validation are handled in Python; language-model reasoning is optional.

## Data and preprocessing

The project supports the public CMU/CALO Enron Email Dataset format: an extracted `maildir` where each file is an RFC 822 email. `preprocessing/enron_loader.py` walks files in deterministic path order, can filter by path, extracts `text/plain` content, normalizes whitespace, preserves selected headers, and writes one JSON object per line.

Each processed document contains a stable `document_id`, source path, sender/recipient/date metadata, cleaned body, searchable text, and an `unverified` verification status. For raw maildir records, the ID is derived from the relative source path. A small committed sample corpus at `examples/sample_enron_emails.jsonl` makes local runs and the deployed demo reproducible. The integration tests also exercise the pipeline against a public Enron dataset endpoint when network access is available.

```powershell
python -m preprocessing.enron_loader `
  --input-dir C:\data\maildir `
  --include-path allen-p `
  --output-file data\processed\enron_emails.jsonl `
  --max-documents 200
```

## Retrieval

### Lexical

`retrieval/lexical.py` implements TF-IDF cosine similarity. It works well when the query shares terms with the source evidence; log-scaled term frequency prevents repeated words from dominating a result.

### Semantic

`retrieval/semantic.py` uses FastEmbed's ONNX implementation of `sentence-transformers/all-MiniLM-L6-v2`. Document and query vectors are L2-normalized, so their dot product is cosine similarity. The model is loaded lazily on the first semantic or hybrid request and shared by the API.

### Hybrid

`retrieval/hybrid.py` runs both retrievers, min-max normalizes their scores per query, and combines them:

```text
hybrid = lexical_weight * normalized_lexical
       + (1 - lexical_weight) * normalized_semantic
```

The default lexical weight is `0.5`. These scores are ranking signals, not probabilities or measures of factual confidence.

## Investigation and grounding

The Investigator retrieves evidence, asks a reasoning policy to assess it and propose a theory or next query, validates cited IDs against the retrieved documents, and retries until the evidence is sufficient or the retry limit is reached. Each attempt is retained in a Pydantic `InvestigationState` for inspection. A claim is retained as grounded only when it is a verbatim excerpt of cited evidence.

Two reasoning policies are available:

- **Offline rule policy:** deterministic fallback used by the deployed demo, so the basic workflow works without an API key.
- **OpenAI policy:** optional structured Responses API output. Python still controls retrieval, retry limits, and grounding validation.

The Fact-Checker is a separate stage. It derives contradiction, timeline, and alternative-explanation queries from the Investigator report, retrieves new hybrid evidence, and validates its citations against that fresh evidence. It does not simply repeat the Investigator's original sources.

## Evidence graph

`evidence_graph/builder.py` constructs a deterministic NetworkX `MultiDiGraph`. Nodes represent documents, email-address people, domains/organizations, subject-derived events, and conservatively recognized corpus objects. Edges represent sender/recipient/CC, document-event, and document-entity relationships. Each edge stores `source_document_ids` so a relationship can be traced back to its source records.

## API and interface

FastAPI exposes the core workflow through Pydantic request and response models.

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Service and corpus status |
| `POST /ingest` | Convert a local maildir to JSONL and reload the index |
| `POST /search_evidence` | Lexical, semantic, or hybrid evidence search |
| `POST /interrogate` | Evidence search through the interrogation interface |
| `POST /investigate` | Bounded Investigator workflow |
| `POST /fact_check` | Fresh-evidence Fact-Checker workflow |
| `POST /submit_verdict` | Record a user prediction as `not_evaluated` |
| `GET /graph/{node_id}` | Inspect traceable graph relationships |

The Streamlit app is a frontend-only HTTP client. It provides evidence search, investigation, fact-checking, graph inspection, and verdict submission. It does not access or display `OPENAI_API_KEY`.

## Local setup

Requires Python `3.12.12` (pinned in `.python-version`).

```powershell
python -m pip install -r requirements.txt

# Terminal 1: API
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000

# Terminal 2: UI
python -m streamlit run ui/app.py
```

Open Streamlit's local URL and use the sidebar connection check. The UI defaults to the offline rule policy. To enable the optional OpenAI policy, configure the key only in the backend environment:

```powershell
$env:OPENAI_API_KEY = "..."
$env:OPENAI_MODEL = "gpt-5-mini"  # optional
```

| Variable | Used by | Default | Purpose |
| --- | --- | --- | --- |
| `EVIDENCE_CORPUS` | API | `examples/sample_enron_emails.jsonl` | JSONL corpus path |
| `API_BASE_URL` | UI | `http://127.0.0.1:8000` | FastAPI base URL |
| `OPENAI_API_KEY` | API only | unset | Optional OpenAI reasoning and fact-check policy |
| `OPENAI_MODEL` | API only | `gpt-5-mini` | Optional model selection |

## Deployment

`render.yaml` defines separate Render web services for FastAPI and Streamlit. Set the UI service's `API_BASE_URL` to the public API URL. The committed sample corpus is used for the deployed demo because free-service disk is ephemeral; `/ingest` is primarily intended for local development.

FastEmbed/ONNX keeps the semantic retrieval runtime lighter than the previous PyTorch/SentenceTransformers setup. A first semantic request may still download and load the ONNX model on a fresh instance.

## Tests

Run the test suite with:

```powershell
python -m unittest discover -s tests -v
```

The tests cover API health/search/ingestion/verdict flow, Investigator and Fact-Checker behavior, graph traceability, citation-status propagation, the public-Enron pipeline (skipped only when the external dataset is unreachable), lazy shared semantic-model loading, and the Streamlit HTTP client.

## Design choices and limitations

- The Fact-Checker uses fresh adversarial retrieval rather than relying only on self-critique.
- Python validates citations and verbatim claim support.
- Evidence status such as `unverified` and `misleading` is propagated rather than silently treated as fact.
- The graph retains source document IDs on relationships.
- The retry loop is bounded and its intermediate state is inspectable.
- The deployed corpus is deliberately small and illustrative; it does not establish real-world ground truth.
- Offline policies are deterministic fallbacks, not substitutes for nuanced LLM reasoning.
- Min-max-normalized hybrid scores are query-relative ranking values, not calibrated confidence.
- Graph extraction uses conservative pattern and metadata rules.
- There is no persistent database or long-term verdict storage; Render disk is ephemeral.

## AI tools

OpenAI Codex was used as a coding assistant during implementation, debugging, test support, and documentation. The architecture, evidence constraints, and final behavior should be understood from the code and tests; AI assistance does not replace being able to explain the implementation.
 
## Technical report

See [the technical report](docs/TECHNICAL_REPORT.md) for a more detailed description of the system.
