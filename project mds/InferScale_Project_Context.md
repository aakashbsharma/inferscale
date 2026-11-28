# InferScale --- LLM Inference Engineering Platform

**Project context and working brief**\
**Status:** Proposed project; implementation has not started.\
**Last updated:** 28 November 2026

------------------------------------------------------------------------

## 1. Executive summary

InferScale is an inference-engineering platform for serving open-weight
large language models to multiple concurrent users. Its purpose is to
explore, implement, measure, and explain the engineering mechanisms that
make LLM inference reliable and efficient under load.

This is not intended to be a chatbot wrapper or a thin proxy around a
hosted model API. The project should expose the real serving path:
request admission, scheduling, batching, memory management, token
generation, streaming, failure handling, and performance measurement.

The inference runtime will use **vLLM** rather than a hand-written
PyTorch inference engine. The project will build the surrounding
platform and integration layers in **Java, Python, and React**:

-   **Java / Spring Boot:** platform API, authentication, tenant and
    API-key management, quotas, request governance, and gateway
    responsibilities.
-   **Python / FastAPI:** inference-facing orchestration,
    benchmark/control endpoints, experiment utilities, and integration
    with the model-serving runtime where a Python service is useful.
-   **vLLM:** actual model execution and inference scheduling, exposed
    through its OpenAI-compatible API.
-   **React / TypeScript:** user-facing dashboard, playground, benchmark
    views, and operational observability.

The project will be developed from a clean, deliberate architecture.
Existing ModelSLF code is not a constraint. Reuse is allowed only after
review; there is no obligation to preserve the old Java backend, GPT-2
visualizer, PyTorch experiments, or earlier multi-service plan.

## 2. Motivation and engineering goals

The project is intended to build demonstrable knowledge of applied LLM
inference engineering. It should answer questions such as:

-   What happens between an HTTP request and the first generated token?
-   How does an inference server serve many requests while sharing GPU
    resources?
-   Why does the KV cache become a major memory constraint?
-   How do continuous batching and PagedAttention affect throughput and
    latency?
-   What happens when requests arrive faster than the server can process
    them?
-   How should streaming, cancellation, timeouts, and overload be
    handled?
-   How do quantization, prefix caching, and speculative decoding affect
    quality, memory, and speed?
-   How can performance claims be supported by reproducible benchmarks?

The objective is not to claim an arbitrary production scale. It is to
build a credible system, run controlled experiments, record the results,
explain trade-offs, and show how behaviour changes as concurrency and
workload increase.

## 3. Scope

### In scope

1.  Serving real open-weight LLMs through vLLM.
2.  Multi-user and multi-tenant request handling.
3.  Request lifecycle management and streaming responses.
4.  Concurrency, scheduling, batching, and overload behaviour.
5.  KV-cache and GPU-memory concepts.
6.  Prefix caching and speculative decoding experiments.
7.  Quantization comparisons.
8.  Fault isolation and service resilience patterns.
9.  A Java platform API integrated with Python and vLLM.
10. A React dashboard for interactive use and performance analysis.
11. Reproducible load tests, benchmark reports, and experiment metadata.
12. Docker-based local development and later GPU-cloud deployment.

### Out of scope unless explicitly reconsidered

-   Building a transformer architecture or model from scratch.
-   Training a foundation model.
-   Rebuilding vLLM's internal scheduler or CUDA kernels as the primary
    project.
-   Including the separate advanced RAG project inside this repository.
-   Restoring the former risk-scoring and recommendation services.
-   Claiming millions of users or production capacity without
    measurements.

## 4. Core architecture

### Logical request path

1.  A user interacts with the React application or calls the platform
    API.
2.  The Java Spring Boot API authenticates the caller and applies
    tenant, API-key, quota, and request policies.
3.  Java forwards an authorized inference request to the Python
    integration layer or directly to the vLLM OpenAI-compatible
    endpoint, according to the final design.
4.  The Python layer performs inference-specific orchestration when
    required; it must not duplicate vLLM's core scheduling.
5.  vLLM tokenizes the prompt, schedules the request, manages model
    execution and KV-cache allocation, and generates tokens.
6.  Tokens stream back through the selected gateway path to the client.
7.  Usage and performance metadata are recorded for observability and
    benchmarking.

The exact division between Java gateway and Python orchestration is an
architecture decision to make before implementation. Keep the request
path as short as practical and avoid unnecessary service hops.

### Component responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibilities
  ----------------------------------- -----------------------------------
  React + TypeScript                  Login, tenant/admin views, model
                                      playground, streaming UI, benchmark
                                      dashboard, request history and
                                      metrics

  Java + Spring Boot                  Authentication, authorization,
                                      tenant isolation, API keys, quotas,
                                      validation, request IDs, policy
                                      enforcement, usage records, gateway

  Python + FastAPI                    Optional inference adapter,
                                      benchmark/control API, experiment
                                      utilities, health and model
                                      metadata integration

  vLLM                                Model loading, token generation,
                                      batching/scheduling, KV-cache
                                      management and inference execution

  PostgreSQL                          Users, tenants, API keys (hashed),
                                      plans/quotas, request metadata,
                                      experiment and benchmark records

  Redis (only where justified)        Distributed coordination, ephemeral
                                      state, rate-limit counters or
                                      caching; avoid adding it without a
                                      concrete need

  GPU host                            Model weights and inference
                                      execution

  Docker                              Repeatable local and deployment
                                      environments
  -----------------------------------------------------------------------

### Conceptual architecture

``` text
React Dashboard
      |
      v
Java Spring Boot Platform API
  - Authentication / Authorization
  - Tenants / API keys / quotas
  - Validation / request governance
  - Usage and request metadata
      |
      v
Python Integration Layer (where justified)
  - Inference adapter / orchestration
  - Benchmark and experiment utilities
      |
      v
vLLM OpenAI-Compatible Server
  - Model execution
  - Scheduling / continuous batching
  - KV cache / PagedAttention
      |
      v
Open-weight LLM on GPU
```

Supporting components: PostgreSQL for durable platform data; Redis only
for justified ephemeral/distributed needs; Docker for packaging; GPU
cloud for realistic inference experiments.

## 5. Technical concepts to study and implement

### 5.1 KV cache and the KV-cache effect

Understand how autoregressive generation reuses previously computed keys
and values rather than recomputing the entire prompt at every token.

Investigate: - KV-cache memory growth with context length, batch size,
layers, attention heads, and dtype. - How KV-cache pressure limits
concurrent sequences. - The relationship between available GPU memory,
model weights, activations, and KV cache. - Cache allocation,
reclamation, fragmentation, and preemption behaviour as exposed by the
serving runtime. - How workload shape changes the number of
simultaneously served requests.

Experiments: - Vary prompt length and output length independently. -
Vary concurrent sequence count. - Observe GPU memory, throughput, TTFT,
and TPOT. - Compare supported cache dtypes or runtime settings where
hardware and model support them.

### 5.2 Continuous batching

Understand the difference between static batching and
iteration-level/continuous batching. Requests should be able to enter
and leave the active generation batch as their token-generation progress
changes.

Investigate: - Scheduling and admission behaviour. - Prefill versus
decode workload. - Head-of-line blocking and sequence-length variance. -
Throughput/latency trade-offs. - Fairness between short and long
requests.

Use vLLM's implementation and configuration; do not claim to have
implemented its scheduler yourself.

### 5.3 PagedAttention

Study the motivation for block-based KV-cache management and how it
reduces the need for large contiguous allocations. Relate the conceptual
mechanism to vLLM's implementation and observable memory behaviour.

Measure memory use and serving behaviour under varying sequence lengths
and concurrency. Be precise about which results are measured and which
are inferred from runtime documentation.

### 5.4 Prefix caching

Study reuse of KV-cache state for shared prompt prefixes. Evaluate
workloads with repeated system prompts, templates, or common prefixes.

Measure: - TTFT with caching enabled and disabled. - Cache hit/miss
behaviour if exposed by the runtime. - Memory overhead and eviction
behaviour. - Impact of prefix length and request repetition.

Do not assume every request can share a prefix: token-level prefix
identity and runtime constraints matter.

### 5.5 Speculative decoding

Study how a smaller draft model can propose tokens that a target model
verifies, potentially reducing decoding latency.

Evaluate: - Supported vLLM speculative-decoding modes and model
compatibility. - Output correctness / distributional guarantees as
provided by the implementation. - Acceptance rate, TTFT, TPOT,
throughput, and GPU-memory overhead. - Workloads where speculative
decoding helps or hurts.

Treat this as an optional advanced experiment gated by model and
hardware compatibility.

### 5.6 Quantization

Compare supported model formats and quantization approaches, such as
FP16/BF16 baselines and compatible 8-bit or 4-bit formats (for example
AWQ or GPTQ where supported by the selected runtime, model, and
hardware).

Measure: - Model memory footprint. - KV-cache memory separately from
weight memory where possible. - TTFT, TPOT, throughput, and
concurrency. - Task-quality or output-quality changes using a fixed
evaluation set. - Startup time and compatibility limitations.

Never compare performance without recording the exact model revision,
quantization format, runtime version, GPU, and configuration.

### 5.7 Backpressure and overload management

Backpressure is the system's response when incoming work exceeds
downstream processing capacity.

Implement and test: - Bounded admission queues where the application
layer owns queueing. - Maximum queue wait and request deadlines. -
Explicit overload responses rather than unbounded memory growth. -
Cancellation when clients disconnect, where supported end-to-end. -
Request-size and output-token limits. - Queue depth, rejection count,
timeout count, and queue-wait metrics. - Fairness and tenant-aware
admission policies.

Do not create a second unbounded queue in front of vLLM. Determine which
layer owns admission and how that interacts with vLLM's own scheduler.

### 5.8 Bulkhead pattern

Isolate failures and resource consumption so one workload or tenant
cannot consume all application-level capacity.

Possible experiments: - Separate limits for interactive and batch
workloads. - Per-tenant concurrency limits. - Isolated worker pools or
inference deployments for workloads that genuinely need isolation. -
Circuit breakers and timeouts around downstream calls. - Failure
injection and recovery tests.

A bulkhead must represent a real resource boundary; separate code
packages alone do not provide isolation.

### 5.9 Streaming and request lifecycle

Implement end-to-end streaming and explicitly define: - Request
accepted, queued, started, streaming, completed, cancelled, timed out,
and failed states. - Stable request/correlation IDs. - Client disconnect
handling. - Idle and total timeouts. - Partial output and error
semantics. - Whether the browser receives SSE and how Java relays
upstream streaming. - Safe cleanup of request and usage state.

Choose one public streaming protocol deliberately. SSE is a reasonable
browser-facing default; upstream vLLM compatibility and cancellation
behaviour must be verified.

## 6. Platform capabilities

The platform should eventually provide:

-   User registration/login and authenticated access.
-   Tenant and membership model.
-   API-key creation, hashing, revocation, and scoped access.
-   Plans and configurable request/token quotas.
-   Model selection from an allowlisted set.
-   Prompt and generation parameter validation.
-   Streaming playground.
-   Request status and usage history.
-   Per-tenant usage and quota views.
-   Admin-level operational dashboard.
-   Benchmark runs and comparison reports.
-   Model/runtime configuration metadata.

Security requirements: - Store secrets and API keys securely; never
commit credentials. - Hash API keys at rest and show the secret only at
creation. - Enforce tenant ownership at every data-access boundary. -
Apply request-size, prompt-token, output-token, and timeout limits. -
Avoid logging raw prompts or completions by default; define
privacy-aware logging. - Keep internal vLLM endpoints inaccessible to
untrusted clients. - Authenticate service-to-service calls.

## 7. Benchmarking and numerical evidence

Performance is a first-class deliverable. Every benchmark should record
its environment and workload.

### Required metrics

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  TTFT                                Time from request submission to
                                      first generated token

  TPOT                                Average time per output token after
                                      the first token

  End-to-end latency                  Total request duration

  Output tokens/sec                   Generation speed for a request or
                                      aggregate, clearly labelled

  Request throughput                  Completed requests per second

  Aggregate token throughput          Input/output token throughput,
                                      reported separately

  p50 / p95 / p99                     Latency distribution percentiles

  Queue wait                          Time spent waiting before inference
                                      begins, if measurable

  GPU memory                          Allocated/used GPU memory and peak
                                      memory

  GPU utilization                     Utilization over the benchmark
                                      window

  Error/rejection rate                Failed, timed-out, or rejected
                                      requests

  Quality                             Fixed evaluation-set results for
                                      model/quantization comparisons
  -----------------------------------------------------------------------

### Benchmark dimensions

-   Concurrency: 1, then increasing controlled levels.
-   Prompt length: short, medium, long.
-   Output length: short, medium, long.
-   Workload mix: uniform and mixed sequence lengths.
-   Repeated-prefix versus unique-prefix prompts.
-   Model size and quantization format.
-   Runtime settings and batching limits.
-   Warm versus cold model/server state.

### Benchmark discipline

Each run must record: - Model name and immutable revision. - Runtime and
library versions. - GPU model, VRAM, driver, and CUDA environment. -
Quantization and dtype. - vLLM configuration. - Prompt dataset/workload
generator and random seed. - Concurrency and request count. - Warm-up
policy and measurement duration. - Raw results plus summary statistics.

Do not publish invented performance numbers. Results should be generated
by the project and labelled with the hardware on which they were
obtained.

## 8. Testing strategy

-   Java unit and integration tests for authentication, tenant
    authorization, quotas, request validation, and streaming relay.
-   Python unit/integration tests for adapters, request lifecycle,
    benchmark utilities, and error handling.
-   Contract tests for Java/Python/vLLM boundaries.
-   End-to-end tests for authenticated streaming.
-   Load tests for concurrency, overload, timeouts, and recovery.
-   Security tests for tenant isolation, API-key misuse, and
    unauthorized direct access to vLLM.
-   Regression tests for benchmark and model configuration.

Use mocks for fast tests and a real vLLM/model environment for a smaller
set of integration tests.

## 9. Proposed repository structure

This is a starting proposal, not a frozen design:

``` text
inferscale/
├── frontend/                 # React + TypeScript dashboard
├── platform-api/             # Java + Spring Boot
├── inference-api/             # Python + FastAPI adapter/tools, if needed
├── benchmarks/                # Load generators and benchmark harness
├── contracts/                 # API schemas and shared contracts
├── infra/
│   ├── docker/
│   └── compose/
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

The vLLM server may be a separately configured container rather than
application code in this repository. Keep model weights and large
benchmark artifacts out of Git.

## 10. Hardware and deployment approach

Development should be split between local application work and
GPU-backed inference experiments.

Known available hardware from project context: - Main laptop: RTX 2050
with 4 GB VRAM and 8 GB system RAM. - Secondary laptop: RTX 3050 with 6
GB VRAM and 16 GB system RAM. - Google Colab T4 access has previously
been available.

These GPUs are constrained for realistic vLLM experiments, especially
with larger models and concurrent workloads. Use them only for
compatible small-model experiments after checking vLLM, CUDA, driver,
and model requirements. Plan to rent a suitable cloud GPU for meaningful
batching, KV-cache, and throughput experiments.

Deployment progression: 1. Local Java/Python/frontend development with
mocked inference. 2. Small compatible local or remote vLLM test. 3.
GPU-backed benchmark environment. 4. Dockerized reproducible deployment.
5. Later AWS deployment with appropriate GPU instances, networking,
secrets, logs, and monitoring.

## 11. Proposed implementation phases

The exact phase boundaries will be finalized after architecture
planning.

1.  **Project foundation:** repository, ADRs, API contracts, local
    development setup.
2.  **Inference baseline:** deploy vLLM with one real open-weight model;
    verify health, generation, and streaming.
3.  **Baseline benchmark:** establish reproducible single-user and
    concurrent baselines.
4.  **Java platform gateway:** authentication, API keys, tenant model,
    validation, request relay.
5.  **React playground:** authenticated streaming UI and request
    history.
6.  **Concurrency and backpressure:** bounded admission, deadlines,
    overload handling, cancellation.
7.  **KV cache and PagedAttention study:** controlled memory/concurrency
    experiments and report.
8.  **Prefix caching:** repeated-prefix experiments and comparison.
9.  **Quantization:** compatible model variants, memory/latency/quality
    comparison.
10. **Speculative decoding:** compatibility assessment and controlled
    experiment.
11. **Bulkheads and resilience:** tenant/workload isolation, fault
    injection, recovery.
12. **Observability:** metrics, dashboards, structured logs, benchmark
    records.
13. **Load and stress testing:** repeatable workloads, percentile
    reports, capacity analysis.
14. **Deployment:** GPU cloud, containerization, secrets, operational
    runbook.

## 12. Learning and documentation standard

For every major feature: 1. Explain the problem it solves. 2. Understand
the underlying mechanism. 3. Identify what vLLM or another dependency
already implements. 4. Identify what this project itself implements. 5.
Build the integration and tests. 6. Run an experiment with a baseline.
7. Record measurements and trade-offs. 8. Document limitations and
interview-ready explanations.

The project should distinguish clearly between: - Concepts studied. -
Features configured in vLLM. - Features implemented in the platform. -
Behaviours directly measured. - Behaviours inferred from documentation
or architecture.

## 13. Resume positioning

Potential resume positioning after the work is implemented and measured:

**InferScale --- Multi-Tenant LLM Inference Engineering Platform**\
Built a multi-tenant LLM serving platform integrating vLLM with a Java
Spring Boot gateway, Python inference tooling, and a React dashboard.
Implemented request governance, streaming, bounded
admission/backpressure, and workload isolation; benchmarked continuous
batching, KV-cache behaviour, prefix caching, quantization, and
speculative decoding using TTFT, TPOT, throughput, GPU memory, and
p95/p99 latency.

Only retain claims that are supported by completed implementation and
reproducible results.

## 14. Open decisions for the planning stage

-   Which open-weight model and size should be the initial baseline?
-   Which GPU/cloud provider and budget are available for experiments?
-   Should Java call vLLM directly, or through a thin Python adapter?
-   Which streaming protocol should be exposed to React?
-   Which metrics stack should be used?
-   Which multi-tenant quota model is appropriate for the first version?
-   Which vLLM features are supported by the chosen model, runtime
    version, and GPU?
-   Which features should be implemented in application code versus
    configured in vLLM?

These decisions should be made deliberately before writing
implementation prompts.

------------------------------------------------------------------------

## 15. Project success criteria

InferScale is successful when it demonstrates, with working code and
measured evidence, that:

-   A real open-weight model is served through vLLM.
-   Authenticated users can submit and stream inference requests through
    the Java platform.
-   Tenant and API-key boundaries are enforced.
-   The system handles concurrent requests and overload predictably.
-   KV-cache, batching, prefix caching, quantization, and speculative
    decoding are understood and experimentally evaluated where
    supported.
-   Benchmark results are reproducible and include p50/p95/p99 latency,
    TTFT, TPOT, throughput, and GPU memory.
-   The architecture, implementation boundaries, limitations, and
    trade-offs can be explained clearly in a technical interview.
