# Technical Report: Evidence Investigator

## Objective

Evidence Investigator is an interactive application for examining a bounded collection of Enron emails. It combines document retrieval, a bounded investigation loop, a separate fact-checking pass, and a traceable evidence graph.

The system supports human review. It does not automatically establish whether an email is true or whether a hypothesis is correct.

## Data preparation

`preprocessing/enron_loader.py` reads an extracted Enron `maildir` in deterministic path order. It parses RFC 822 messages, extracts plain-text content, preserves selected headers, normalizes whitespace, and writes canonical JSONL records.

Each record contains a stable document ID, source path, email metadata, body text, searchable text, and a verification status. Records are marked `unverified` because corpus content is not independently verified. A small synthetic email corpus is committed for local and deployed demonstrations; it is illustrative and is not presented as original Enron correspondence. The loader and integration test can also process records from the public Enron dataset.

## Retrieval

Lexical retrieval uses an in-memory TF-IDF cosine scorer. Semantic retrieval uses FastEmbed with `sentence-transformers/all-MiniLM-L6-v2`; vectors are L2-normalized and ranked by dot product. The embedding model is loaded lazily and shared by semantic and hybrid search.

Hybrid retrieval min-max normalizes each retriever's scores for a query and combines them using a configurable lexical weight:

`hybrid = lexical_weight * normalized_lexical + (1 - lexical_weight) * normalized_semantic`

These scores are ranking signals rather than probabilities or factual confidence.

## Investigator

The Investigator runs a bounded loop: retrieve evidence, obtain a theory and sufficiency assessment from a reasoning policy, validate cited document IDs, and retry with a reformulated query when evidence is insufficient.

Pydantic models preserve each attempt, including its query, evidence, theory, and assessment. Python enforces the retry limit and rejects citations that do not belong to the retrieved evidence. A proposed claim is retained only when it is a verbatim excerpt from a cited evidence excerpt.

A deterministic rule-based policy is available for local demonstrations and tests. An optional OpenAI policy uses structured Responses API output. Retrieval, retry limits, and citation checks remain under Python control.

## Fact-Checker

The Fact-Checker is separate from the Investigator. It generates fresh searches for contradiction, timeline changes, and alternative explanations, retrieves new evidence, and checks returned document IDs against that evidence. This gives the system a distinct challenge step rather than asking the Investigator to simply repeat its own conclusion.

## Evidence graph

The NetworkX `MultiDiGraph` is an inspection layer. It represents documents, email-address entities, email domains, subject-derived events, and a limited set of conservatively detected objects and organizations.

Relationships retain `source_document_ids`, allowing a user to trace an edge back to the records that support it. The graph is not used as a retrieval index.

## API, interface, and deployment

FastAPI exposes endpoints for health checks, evidence search, investigation, fact-checking, prediction acknowledgement, and graph inspection. The local-path ingestion endpoint is disabled by default and can be enabled only for a trusted local instance. The Streamlit frontend communicates with the backend over HTTP and does not handle the OpenAI API key.

Render configuration defines separate backend and frontend services. The committed sample corpus supports a reproducible demo without relying on persistent service storage.

## Testing

The test suite covers API behavior, corpus ingestion, retrieval, investigation and fact-checking flow, citation-status propagation, graph traceability, lazy shared semantic-model initialization, and the Streamlit HTTP client. A public Enron dataset integration test is conditional on network availability.

## Limitations and next steps

The deployed corpus is small and illustrative. Rule-based policies provide a deterministic fallback but do not offer the flexibility of a language model. The graph relies on email metadata and conservative text patterns. Hybrid scores are not calibrated confidence values, and email records remain unverified. Submitted predictions are acknowledged but not stored or evaluated. The application also lacks persistent storage for verdicts and investigation history.

Possible next steps include evaluating retrieval quality on a larger labelled corpus, adding persistent storage, improving entity extraction, and measuring how reliably the fact-checking step finds contradictory evidence.
