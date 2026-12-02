# Evidence Investigator

An interactive, evidence-first application for investigating a bounded collection of Enron emails. It combines lexical and semantic retrieval with a multi-step investigation workflow, a separate fact-checking pass, and a traceable evidence graph.

The system helps a person examine records and challenge a hypothesis. It does not treat retrieved emails or model-generated explanations as verified facts.

## What it does

- Converts RFC 822 email files into a consistent JSONL corpus.
- Searches the corpus with TF-IDF, sentence embeddings, or a weighted hybrid retriever.
- Runs an Investigator that can reformulate a query when the available evidence is insufficient.
- Runs a separate Fact-Checker using fresh searches for contradictions, timeline changes, and alternative explanations.
- Validates citation IDs against retrieved records and accepts grounded claims only when they are verbatim excerpts.
- Builds a NetworkX graph whose relationships retain the IDs of their source documents.
- Exposes the workflow through FastAPI and Streamlit.

## Project structure

```text
api/                 FastAPI routes and application setup
preprocessing/       Email parsing and JSONL corpus creation
retrieval/            TF-IDF, semantic, and hybrid search
investigation/        Bounded investigation loop and reasoning policies
fact_checking/        Independent adversarial fact-checking
evidence_graph/       Traceable NetworkX evidence graph
ui/                   Streamlit frontend and HTTP client
tests/                Unit and integration tests
examples/             Sample corpus and example output
docs/                 Technical report
```

## Architecture

```text
Email files
    |
    v
Preprocessing ------> JSONL corpus
                          |
             +------------+------------+
             |                         |
             v                         v
        TF-IDF search             Embedding search
             |                         |
             +------------+------------+
                          |
                    Hybrid retrieval
                          |
                 +--------+--------+
                 |                 |
                 v                 v
            Investigator      Fact-Checker
                 |                 ^
                 +------ report --+
                          |
                 Citation validation
                          |
                    FastAPI API
                          |
                    Streamlit UI

JSONL corpus ------> NetworkX evidence graph
```

The graph is an inspection layer, not a retrieval index. Retrieval, retry limits, score calculation, graph construction, and citation checks are handled in Python. A reasoning policy can propose a theory and follow-up query, but it does not control those safeguards.

## Retrieval

**Lexical search** uses TF-IDF cosine similarity and works well when query terms overlap with the email text.

**Semantic search** uses FastEmbed with `sentence-transformers/all-MiniLM-L6-v2`. Embeddings are L2-normalized, so their dot product is cosine similarity. The model is loaded only when semantic search is requested and is shared by the API's semantic and hybrid retrievers.

**Hybrid search** min-max normalizes the two result-score sets for each query and combines them:

```text
score = lexical_weight * normalized_lexical
      + (1 - lexical_weight) * normalized_semantic
```

The default lexical weight is `0.5`. These values are ranking scores, not probabilities or measures of factual confidence.

## Investigation and fact-checking

The Investigator follows a bounded loop:

1. Retrieve relevant records.
2. Ask the selected reasoning policy for a theory and sufficiency assessment.
3. Validate the theory's cited document IDs.
4. Keep a claim only if it is a verbatim excerpt from cited evidence.
5. If evidence is insufficient, try a reformulated query until the retry limit is reached.

Each attempt is stored in an `InvestigationState`, making the queries, evidence, theory, and assessment inspectable.

The Fact-Checker is a separate step. It creates new searches focused on contradiction, timeline changes, and alternative explanations. Its citations are checked against the evidence returned by those fresh searches rather than simply reusing the Investigator's citations.

Two reasoning policies are available:

- **Rule-based policy:** a deterministic fallback for local demonstrations and tests.
- **OpenAI policy:** optional structured output through the Responses API. The API key is read by the backend only.

## Evidence handling

Email content is marked `unverified` by default. A retrieved record is evidence from the corpus, not proof that its contents are true.

The Investigator checks that cited IDs belong to the retrieved evidence and that accepted claims appear verbatim in the cited excerpts. The evidence graph is a NetworkX `MultiDiGraph`; its edges retain `source_document_ids` so a relationship can be traced back to the email records that produced it.

The graph currently extracts relationships from email headers, subject lines, and a small set of conservative text patterns. It is not a general-purpose entity extraction system.

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Service and corpus status |
| `POST /ingest` | Convert a local maildir into JSONL (disabled unless explicitly enabled) |
| `POST /search_evidence` | Lexical, semantic, or hybrid search |
| `POST /interrogate` | Search for evidence related to a question |
| `POST /investigate` | Run the bounded Investigator |
| `POST /fact_check` | Run the independent Fact-Checker |
| `POST /submit_verdict` | Acknowledge a prediction; it is not stored or evaluated |
| `GET /graph/{node_id}` | Inspect traceable graph relationships |

## Run locally

Requires Python `3.12.12` (see `.python-version`).

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Local corpus ingestion is disabled by default. If you are running the API on a trusted local machine and need the `/ingest` endpoint, set `ALLOW_LOCAL_INGEST=true` before starting the backend. Do not enable it on a public deployment.

Start the API:

```bash
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000
```

In a second terminal, start the interface:

```bash
python -m streamlit run ui/app.py
```

The UI defaults to the rule-based policy. To use the optional OpenAI policy, set the key in the backend environment:

```bash
export OPENAI_API_KEY="your-key"
export OPENAI_MODEL="gpt-5-mini"
```

On PowerShell, use `$env:OPENAI_API_KEY` and `$env:OPENAI_MODEL` instead.

## Corpus

The repository includes a small illustrative email corpus at `examples/sample_email_corpus.jsonl` so the application can run without downloading external data. These four records are synthetic examples for the demo, not original Enron emails. The loader and integration test can also process records from the public Enron email dataset.

To process an extracted Enron maildir:

```bash
python -m preprocessing.enron_loader \
  --input-dir /path/to/maildir \
  --output-file data/processed/enron_emails.jsonl \
  --max-documents 200
```

The loader preserves selected email headers, extracts plain-text bodies, assigns stable document IDs, and marks records as unverified. The integration test also exercises the pipeline with a small public Enron dataset sample when network access is available.

## Tests

Run the test suite with:

```bash
python -m unittest discover -s tests -v
```

Tests cover API routes, ingestion, retrieval, investigation, citation grounding, fact-checking, graph traceability, semantic-model loading, and the Streamlit HTTP client. The public-dataset integration test is skipped when the external dataset cannot be reached.

## Deployment

`render.yaml` defines separate web services for the FastAPI backend and Streamlit frontend. The frontend connects to the backend through `API_BASE_URL`. The sample corpus is used for the deployed demo because free-service disks may be ephemeral.

## Limitations

- The committed corpus is small and illustrative; it is not a ground-truth benchmark.
- The rule-based policies are fallbacks, not substitutes for nuanced reasoning.
- Hybrid scores are query-relative ranking values and are not calibrated confidence.
- The graph uses conservative pattern and metadata extraction.
- Submitted predictions are acknowledged for the current request but are not stored or evaluated. The application has no persistent database for verdicts or long-term investigation history.
- The optional OpenAI policy requires a valid backend-side API key.

See [the technical report](docs/TECHNICAL_REPORT.md) for a more detailed description.
