# RetrievalX --- Advanced, Large-Scale RAG Engineering Platform

**Project context and working brief**\
**Status:** Proposed project; implementation has not started.\
**Last updated:** 28 November 2026

------------------------------------------------------------------------

## 1. Executive summary

RetrievalX is an advanced Retrieval-Augmented Generation (RAG)
engineering platform built in **Python**. It is intended to move beyond
a basic document-upload → chunk → embed → retrieve → generate pipeline
and explore the engineering problems involved in accurate, secure,
observable, and scalable retrieval systems.

The target is to design for a corpus that could grow to millions of
documents, while validating each stage with realistic datasets,
controlled experiments, and measured results. "Millions of documents" is
a design and scale-testing target, not a claim that the first
implementation will already operate at that scale.

The project will investigate retrieval quality, reranking, hybrid and
multi-stage retrieval, prompt-injection threats, ingestion reliability,
prompt/version rollouts, calibration, uncertainty, privacy, and
distributed workflow patterns.

The system is intended to demonstrate deep practical RAG
engineering---not simply integrate a vector database and an LLM API.

## 2. Motivation and engineering goals

Retrieval quality is often the limiting factor in RAG. A system may
generate fluent answers while retrieving incomplete, irrelevant, stale,
or malicious content. Scaling the corpus also introduces ingestion,
indexing, latency, cost, consistency, and operational challenges.

RetrievalX should answer questions such as:

-   How do we measure the gap between retrieval relevance and answer
    quality?
-   How do query rewriting, HyDE, hybrid retrieval, and reranking affect
    recall and precision?
-   When is ColBERT late interaction useful compared with single-vector
    retrieval?
-   How do we defend against instructions embedded in retrieved
    documents or multimodal content?
-   How do we roll out prompt changes safely and compare versions?
-   How do we detect when the system is uncertain or poorly calibrated?
-   How do we make ingestion and indexing reliable across multiple
    stages?
-   How can privacy constraints be addressed when sensitive data is
    embedded or retrieved?
-   How does the system behave as the corpus, ingestion rate, and query
    concurrency grow?

The objective is to produce a measured and explainable engineering
system. Do not claim million-document scale, privacy guarantees, or
attack resistance without corresponding implementation and testing
evidence.

## 3. Scope

### In scope

1.  Python-first RAG platform and API.
2.  Document ingestion, parsing, normalization, chunking, metadata, and
    indexing.
3.  Hybrid and multi-stage retrieval.
4.  HyDE query expansion.
5.  ColBERT late-interaction retrieval/reranking experiments.
6.  Retrieval evaluation and retrieval-accuracy-gap analysis.
7.  Answer generation grounded in retrieved evidence.
8.  Prompt-injection threat modelling and defensive controls.
9.  Prompt versioning and canary deployments.
10. Calibration and conformal prediction experiments.
11. Reliable multi-stage ingestion workflows using Saga-style
    compensation where appropriate.
12. CQRS-style separation of query and indexing/read models where
    justified.
13. Backpressure and bounded ingestion/query workloads.
14. Differential-privacy research and carefully scoped experiments.
15. Scale testing toward large corpora, including millions of documents
    as a target.
16. Reproducible quality, latency, throughput, and cost measurements.

### Out of scope unless explicitly reconsidered

-   Combining this project with InferScale's Java/React platform.
-   Treating every listed concept as mandatory regardless of relevance.
-   Claiming formal differential-privacy guarantees without a defined
    mechanism, threat model, and privacy accounting.
-   Claiming complete prompt-injection prevention; the goal is layered
    risk reduction and measured resilience.
-   Assuming a single vector database or retrieval algorithm is optimal
    for every workload.

## 4. Proposed architecture

RetrievalX is a Python project. A modular monolith is a reasonable
initial implementation shape, with independently scalable workers and
services introduced when measured workload or isolation requirements
justify them.

### Logical query path

1.  Client submits a query and tenant/context information.
2.  API authenticates and validates the request.
3.  Query preprocessing may normalize, classify, rewrite, or expand the
    query.
4.  Retrieval runs through the selected candidate-generation paths (for
    example lexical, dense-vector, or late-interaction).
5.  Candidate sets are fused and/or reranked.
6.  Retrieved content is checked for trust boundaries and treated as
    untrusted data.
7.  Context assembly applies token budgets, source diversity, metadata
    filters, and evidence selection.
8.  A versioned prompt is sent to the configured LLM.
9.  The answer is returned with source references and relevant
    confidence/abstention signals.
10. Traces and evaluation metadata are recorded without unnecessarily
    retaining sensitive content.

### Logical ingestion path

1.  A source is submitted or discovered.
2.  The ingestion job is registered with an idempotency key.
3.  The document is fetched and parsed.
4.  Text, tables, images, and metadata are extracted as supported by the
    chosen parsers.
5.  Content is normalized, classified, and split into chunks.
6.  Chunks are embedded and indexed in the required retrieval stores.
7.  Metadata and document/version lineage are committed.
8.  The document becomes queryable only when required indexing steps
    have succeeded.
9.  Failures are retried or compensated; partial state is observable and
    recoverable.

### Component responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibilities
  ----------------------------------- -----------------------------------
  Python API                          Query and ingestion APIs,
                                      authentication integration if
                                      required, validation, orchestration

  Ingestion workers                   Fetch, parse, normalize, chunk,
                                      embed, index, retry and recover

  Retrieval layer                     Dense, lexical, hybrid, HyDE,
                                      candidate fusion, ColBERT
                                      experiments

  Reranking layer                     Cross-encoder or late-interaction
                                      reranking, candidate ordering

  Generation layer                    Evidence-aware prompt construction,
                                      LLM calls, citations and abstention

  Evaluation layer                    Dataset management, retrieval
                                      metrics, answer-quality metrics,
                                      attack tests

  Metadata database                   Document versions, tenants, jobs,
                                      prompt versions, experiment records

  Vector/search stores                Dense and/or late-interaction
                                      retrieval indexes

  Queue/stream layer                  Background ingestion and bounded
                                      work distribution

  Observability                       Traces, metrics, structured events,
                                      latency and failure analysis
  -----------------------------------------------------------------------

The exact database, vector engine, queue, model providers, and
deployment topology remain open decisions until workload and evaluation
requirements are clearer.

## 5. Advanced concepts to investigate and implement

### 5.1 Retrieval accuracy gap

Study the difference between retrieving relevant evidence and producing
a correct, grounded answer.

Separate the evaluation stages: - Did the retriever return the relevant
evidence? - Did reranking place it high enough? - Did context assembly
preserve it? - Did the model use the evidence correctly? - Did the final
answer cite the right sources and avoid unsupported claims?

Measure retrieval metrics and answer-quality metrics separately. A
correct answer does not prove retrieval was good; a poor answer does not
automatically prove retrieval was the only failure.

### 5.2 HyDE --- Hypothetical Document Embeddings

Study HyDE as a query transformation approach: generate a hypothetical
passage that could answer the query, embed it, and use it to retrieve
real corpus passages.

Evaluate: - Baseline query embedding versus HyDE. - Recall@K,
Precision@K, MRR, and NDCG. - Query classes where it helps or hurts. -
Latency and generation cost. - Hallucination risk in the hypothetical
passage.

The hypothetical text is a retrieval aid, not evidence. Final answers
must be grounded in actual retrieved corpus content.

### 5.3 ColBERT --- late interaction

Study token-level or multi-vector representations and late-interaction
scoring rather than assuming one embedding per document is sufficient.

Investigate: - Candidate retrieval and indexing requirements. -
MaxSim-style late-interaction scoring at a conceptual and implementation
level. - Quality versus index size, memory, and query latency. - Whether
ColBERT is used for first-stage retrieval, reranking, or a comparison
path. - Comparison against dense single-vector and hybrid baselines.

The selected ColBERT implementation and its scale characteristics must
be verified rather than assumed.

### 5.4 Prompt injection: four threat categories

Treat retrieved documents, web pages, files, images, and user input as
potentially untrusted. The four labels below are the project's
threat-model categories; define precise examples and boundaries during
security design.

**Direct injection** - Malicious instructions supplied directly by the
user in the prompt. - Test attempts to override system policy, extract
secrets, or alter tool use.

**Indirect injection** - Malicious instructions embedded in retrieved
documents, web pages, PDFs, or other external content. - Test whether
the model treats document text as instructions instead of untrusted
evidence.

**Cross-prompt injection** - Instructions or malicious content that
persist or propagate across prompt boundaries, requests, sessions,
retrieved memory, or shared context. - Define the exact attack scenarios
and isolation boundary before implementation; the term can be used
differently in different discussions.

**Multimodal injection** - Malicious instructions embedded in images,
OCR text, audio, video, or other non-text inputs. - Test extraction
pipelines and model handling of content that becomes text or is
interpreted multimodally.

Defensive approach: - Keep system/developer instructions structurally
separate from retrieved content. - Mark retrieved passages as untrusted
evidence. - Apply least privilege to tools and data access. - Do not let
retrieved content authorize actions. - Validate tool arguments and
enforce authorization outside the model. - Use source allowlists,
content scanning, and provenance where appropriate. - Test direct and
indirect prompt attacks in an adversarial evaluation suite. - Log attack
outcomes and false positives safely. - Treat model-based classifiers as
one layer, not a security boundary.

Success is measured as risk reduction on a documented test set, not
"prompt injection solved."

### 5.5 Canary deployments for prompts

Treat prompts as versioned production artifacts.

Implement: - Immutable prompt versions and metadata. - Offline
evaluation before rollout. - A small canary cohort or traffic
percentage. - Shadow evaluation where appropriate. - Metrics for answer
quality, refusal/abstention, latency, token use, and safety. - Rollback
to a known-good prompt. - Traceability from each answer to its prompt
version and model configuration.

Avoid changing prompt text silently in production.

### 5.6 CQRS --- separate read and write/query responsibilities

Investigate Command Query Responsibility Segregation where
ingestion/index updates and low-latency retrieval have different
workloads or data models.

Potential split: - Write side: document ingestion, versioning, parsing,
embedding, index updates. - Read side: query-optimized metadata and
retrieval indexes.

Study consistency, index freshness, replay, rebuilds, and operational
complexity. Do not adopt CQRS merely as a naming exercise; justify it
with different read/write requirements.

### 5.7 Saga pattern

Use Saga-style orchestration for multi-step ingestion workflows that
span systems without a single atomic transaction.

Example stages: 1. Register document version. 2. Store raw artifact. 3.
Parse and extract content. 4. Create chunks. 5. Generate embeddings. 6.
Upsert retrieval indexes. 7. Mark document version queryable.

For each stage define: - Idempotency and retry policy. - Durable state
and status transitions. - Timeout and failure handling. - Compensating
action where feasible. - Reconciliation for partial failures. -
Duplicate-event protection.

A saga does not make all operations atomic; it makes distributed
progress and compensation explicit.

### 5.8 Backpressure

Ingestion and query workloads must not grow unbounded when downstream
parsing, embedding, indexing, or generation capacity is exhausted.

Implement: - Bounded queues and worker concurrency. - Per-tenant
admission limits where needed. - Retry with exponential backoff and
jitter. - Dead-letter handling for poison jobs. - Queue age/depth and
rejection metrics. - Separate resource budgets for expensive parsing,
embedding, and retrieval tasks. - Load shedding and clear overload
responses. - Protection against one tenant monopolizing workers.

Test sustained overload, recovery, and fairness.

### 5.9 Calibration

Study whether confidence or quality scores correspond to actual
correctness.

Possible signals: - Retrieval scores. - Reranker scores. - Evidence
coverage. - Model confidence proxies. - Answer-verification outcomes.

Evaluate calibration on held-out labelled examples using appropriate
metrics such as reliability diagrams, Brier score, or expected
calibration error where applicable. Similarity scores are not
automatically probabilities of correctness.

### 5.10 Conformal prediction

Investigate conformal methods for producing uncertainty-aware prediction
sets or decision thresholds with stated assumptions.

For RAG, define the prediction target carefully---for example
answerability, retrieval sufficiency, or a structured classification
outcome. Use a calibration set separate from training/development data,
and test coverage under distribution shift.

Do not claim a conformal guarantee unless its assumptions,
exchangeability conditions, calibration procedure, and target are
explicit. Conformal prediction is not a generic hallucination detector.

### 5.11 Differential privacy

Study whether and where differential privacy is relevant: user query
telemetry, feedback datasets, sensitive corpus processing, or model
training/fine-tuning.

Define: - Protected unit (user, record, document, or another unit). -
Adversary and threat model. - Mechanism and clipping/noise strategy. -
Privacy parameters (epsilon and delta). - Composition/accounting across
releases. - Utility loss and retrieval/answer-quality impact.

Differential privacy is not achieved by simply removing names or masking
fields. If no defensible mechanism and accounting are implemented,
document it as research rather than claiming privacy protection.

## 6. Retrieval and generation strategy

The system should support comparable retrieval configurations rather
than hard-code one pipeline.

Potential stages: 1. Query normalization and classification. 2. Query
rewriting or HyDE. 3. Dense retrieval. 4. Lexical retrieval (for example
BM25). 5. Candidate fusion. 6. Optional ColBERT late-interaction
retrieval or reranking. 7. Metadata and tenant filtering. 8. Context
selection and deduplication. 9. Evidence-aware generation. 10.
Citation/source validation and answerability decision.

Evaluate each stage through ablations. Keep a simple baseline so
advanced techniques can be compared against it.

## 7. Data and scale strategy

The project targets architecture that can grow toward millions of
documents, but scale should be approached progressively.

Suggested progression: - Small curated dataset for correctness and
debugging. - Tens of thousands of documents for repeatable retrieval
evaluation. - Hundreds of thousands for index and ingestion
experiments. - Larger or million-document corpus when storage, hardware,
and budget permit.

Track: - Total documents and chunks. - Average and percentile chunk
sizes. - Embedding dimensions and storage footprint. - Index build and
update time. - Ingestion throughput. - Index freshness lag. - Query
latency by stage. - Recall/quality at each corpus size. - Cost per
indexed document and query.

Use a stable benchmark corpus and query set with labelled relevant
documents. Preserve dataset versions and splits to prevent evaluation
leakage.

## 8. Evaluation framework and metrics

### Retrieval quality

  Metric        Purpose
  ------------- -----------------------------------------------------
  Recall@K      Fraction of relevant items retrieved in top K
  Precision@K   Fraction of top K retrieved items that are relevant
  MRR           Rank of the first relevant result
  NDCG@K        Ranking quality with graded relevance
  Hit rate@K    Whether at least one relevant item appears in top K

### Answer quality and grounding

-   Faithfulness / groundedness.
-   Context relevance.
-   Answer relevance.
-   Citation correctness and coverage.
-   Answerability and abstention quality.
-   Unsupported-claim rate.
-   Human review on a representative sample.

Automated LLM-as-judge metrics should be validated against
human-labelled examples and should not be treated as unquestionable
ground truth.

### Operational metrics

-   Ingestion documents/sec and chunks/sec.
-   Queue depth and oldest-job age.
-   Parse, embed, index, and end-to-end ingestion latency.
-   Index freshness lag.
-   Query TTFT and end-to-end latency.
-   Retrieval/reranking/generation latency by stage.
-   Queries/sec and concurrent requests.
-   Error, retry, timeout, and dead-letter rates.
-   Storage and compute cost per document/query.

### Security and privacy metrics

-   Attack success rate by prompt-injection category.
-   False-positive and false-negative rates.
-   Unauthorized data-access attempts blocked.
-   Cross-tenant leakage tests.
-   Sensitive-data exposure in logs and outputs.
-   Privacy/utility trade-off measurements for any differential-privacy
    experiment.

All reported numbers must come from recorded runs and include dataset,
model, configuration, and hardware details.

## 9. Testing strategy

-   Unit tests for parsing, chunking, metadata, query transforms,
    fusion, and context construction.
-   Integration tests for database, vector/search store, queue,
    embedding, and LLM boundaries.
-   Ingestion workflow tests for idempotency, retries, partial failures,
    and compensation.
-   Retrieval regression tests on a fixed labelled query set.
-   Prompt-injection red-team tests across the four defined categories.
-   Tenant isolation and access-control tests.
-   Prompt-version canary and rollback tests.
-   Calibration and conformal evaluation on held-out datasets.
-   Load tests for ingestion and query traffic.
-   Fault-injection tests for unavailable parsers, embedding services,
    vector stores, and generation providers.

## 10. Proposed Python repository structure

This is a starting proposal, not a frozen design:

``` text
retrievalx/
├── app/
│   ├── api/
│   ├── core/
│   ├── ingestion/
│   ├── parsing/
│   ├── chunking/
│   ├── embeddings/
│   ├── retrieval/
│   ├── reranking/
│   ├── generation/
│   ├── security/
│   ├── prompts/
│   ├── evaluation/
│   ├── workflows/
│   └── observability/
├── workers/
├── datasets/
│   ├── samples/
│   └── evaluation/
├── benchmarks/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── security/
│   └── evaluation/
├── infra/
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── concepts/
│   └── benchmark-reports/
├── scripts/
├── .env.example
├── .gitignore
└── README.md
```

Keep raw proprietary documents, secrets, large indexes, and generated
embeddings out of Git. Store dataset manifests and reproducible
generation scripts instead.

## 11. Proposed technology choices

Python is the only required application language for this project.
Candidate tools include:

-   **API:** FastAPI, Pydantic.
-   **Orchestration:** explicit Python modules and durable
    workflow/queue tooling selected after design.
-   **Storage:** PostgreSQL for metadata and document lineage.
-   **Retrieval:** a vector/search engine selected through evaluation
    (for example Qdrant or Milvus), plus lexical search where needed.
-   **Embeddings and reranking:** Hugging Face-compatible models and
    suitable inference libraries.
-   **Late interaction:** a compatible ColBERT implementation.
-   **Queue/streaming:** Redis-backed queue or Kafka where the workload
    justifies it.
-   **Parsing:** format-specific parsers and OCR tools selected against
    a test corpus.
-   **Evaluation:** custom reproducible harnesses plus suitable
    evaluation libraries.
-   **Packaging:** Docker and Docker Compose.

These are candidates, not final commitments. Select components based on
measured requirements, operational complexity, licence, compatibility,
and cost.

## 12. Proposed implementation phases

1.  **Problem definition and evaluation design:** define corpus, query
    types, relevance labels, threat model, and success metrics.
2.  **Reliable baseline RAG:** ingestion, chunking, embeddings,
    retrieval, generation, citations, and tests.
3.  **Evaluation harness:** Recall@K, Precision@K, MRR, NDCG,
    faithfulness, citation quality, latency.
4.  **Retrieval accuracy analysis:** identify whether failures originate
    in retrieval, ranking, context assembly, or generation.
5.  **Hybrid retrieval and reranking:** establish strong
    candidate-generation and ranking baselines.
6.  **HyDE experiments:** compare query transformation against baseline.
7.  **ColBERT experiments:** late-interaction quality, storage, and
    latency comparison.
8.  **Prompt-injection security:** define and test direct, indirect,
    cross-prompt, and multimodal attack cases; add layered controls.
9.  **Ingestion reliability:** bounded workers, idempotency, retry,
    dead-letter handling, Saga-style orchestration.
10. **CQRS and scale architecture:** introduce read/write separation
    only where workload evidence supports it.
11. **Prompt lifecycle:** prompt versioning, offline evaluation, canary
    rollout, monitoring, rollback.
12. **Calibration and conformal prediction:** define targets and run
    statistically sound held-out experiments.
13. **Differential-privacy investigation:** define threat model and
    privacy unit; implement only a defensible mechanism if relevant.
14. **Scale and resilience testing:** increase corpus and workload
    sizes, inject failures, measure capacity and cost.
15. **Documentation and deployment:** reproducible environment,
    operational runbook, architecture decisions, benchmark reports.

## 13. Learning and documentation standard

For every concept: 1. Explain the problem and why it matters. 2. Define
the mechanism and assumptions. 3. Establish a simple baseline. 4.
Implement or integrate the technique. 5. Write tests, including failure
and adversarial cases. 6. Run controlled comparisons. 7. Report quality,
latency, throughput, storage, and cost trade-offs. 8. Document
limitations and interview-ready explanations.

Clearly distinguish: - Implemented controls from proposed controls. -
Measured robustness from assumed robustness. - Similarity/confidence
scores from calibrated probabilities. - Privacy research from formal
privacy guarantees. - Designed-for scale from demonstrated scale.

## 14. Resume positioning

Potential positioning after implementation:

**RetrievalX --- Advanced Large-Scale RAG Engineering Platform**\
Built a Python-based RAG platform with multi-stage hybrid retrieval,
HyDE, ColBERT late interaction, reranking, and evidence-grounded
generation. Developed retrieval and answer-quality evaluation,
adversarial prompt-injection tests, reliable ingestion workflows, and
versioned prompt rollouts; benchmarked retrieval quality, latency,
ingestion throughput, and system behaviour across increasing corpus
sizes.

Only include features and numerical results that are implemented,
tested, and reproducible.

## 15. Open decisions for the planning stage

-   Which corpus and domain should be used first?
-   How will relevance labels be created and reviewed?
-   Which document formats and multimodal inputs are required?
-   Which vector/search store best fits the benchmark?
-   Which embedding and reranking models will form the baseline?
-   Which ColBERT implementation is practical?
-   Which LLM provider or local model will be used for generation?
-   What is the initial queue/workflow technology?
-   What is the tenant/security model?
-   What scale can be tested within available compute and budget?
-   Which prompt-injection cases define cross-prompt injection for this
    project?
-   Which calibration target is meaningful?
-   Is differential privacy genuinely needed for the selected data and
    threat model?

These decisions should be made before committing to a complex
distributed architecture.

------------------------------------------------------------------------

## 16. Project success criteria

RetrievalX is successful when it demonstrates, with working code and
reproducible evidence, that:

-   A reliable Python RAG baseline is implemented and evaluated.
-   Retrieval and generation failures can be distinguished using
    stage-level metrics.
-   Hybrid retrieval, HyDE, and ColBERT are compared against clear
    baselines.
-   The four prompt-injection categories have explicit threat models and
    adversarial tests.
-   Ingestion handles retries, duplicate events, partial failures, and
    overload predictably.
-   Prompt changes can be evaluated, canaried, monitored, and rolled
    back.
-   Calibration and conformal prediction are applied only to clearly
    defined targets with valid evaluation methodology.
-   Differential privacy is either implemented with a defensible
    mechanism and accounting or explicitly documented as out of scope.
-   The system's behaviour is measured as corpus size and workload
    increase.
-   Architecture decisions, limitations, quality trade-offs, and
    benchmark results can be explained clearly in a technical interview.
