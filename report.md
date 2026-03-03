    # Multi-Agent AI Research Orchestration System  
    ## Technical System Design and Research Report

    ---

    ## 1. Abstract

    The system is a multi-agent AI research orchestration platform that converts a user topic into a structured, citation-aware, academically formatted research artifact through a staged agent pipeline. Architecturally, it combines a stateless API façade, asynchronous background execution, stage-aware orchestration, and specialized LLM-driven agents for planning, retrieval/synthesis, summarization, insight extraction, and final document construction. The core design philosophy is **agent specialization under centralized control**: each agent solves a constrained transformation problem, while a single orchestrator maintains global state, execution order, progress observability, and failure containment.

    Technical innovation lies in pragmatic hybridization: (1) LLM-first retrieval synthesis with deterministic fallback layers, (2) structured job state transitions with recoverable partial progress, (3) source metadata propagation across stages for traceability, and (4) a quality-constrained formatting stage that attempts to enforce academic writing structure and citation behavior. The system is implemented as an asynchronous Python backend with typed request models, background-task orchestration, Supabase-backed persistence, JWT-gated user-scoped access, and a frontend polling loop for near-real-time execution tracking.  

    ---

    ## 2. Problem Statement

    ### 2.1 Problem Addressed
    The system addresses automated research report generation where users require:
    - Topic decomposition into coherent sections.
    - Content acquisition/synthesis across multiple subtopics.
    - Consolidation into analytically useful findings (trends, gaps, conclusions).
    - Output standardization into academic-style documents with references and export capability.

    ### 2.2 Why Single-Agent LLM Systems Are Insufficient
    Single-turn or monolithic-agent systems fail under research workloads because they conflate heterogeneous tasks:
    - **Planning + retrieval + analysis + writing** are optimized by different prompts, token budgets, and quality constraints.
    - Lack of intermediate structure causes **context dilution**, hallucination propagation, and poor section-level coherence.
    - No deterministic stage boundaries means low inspectability and poor recovery from partial failures.
    - Difficult to enforce traceability when one model call fabricates both content and references.

    ### 2.3 Limitations of Naive Chatbot-Based Research Tools
    Naive chatbot workflows generally exhibit:
    - Unstructured generation (no guaranteed outline quality).
    - Weak provenance: claims not consistently attached to sources.
    - No lifecycle management (no job tracking, no cancellation semantics, no progress states).
    - No robust fallback path under API failure or quota exhaustion.
    - Poor production behavior under concurrent users due to absent per-user controls.

    ### 2.4 Motivation for Multi-Agent Architecture
    The chosen architecture decomposes the research task into specialized transformations:
    1. Plan outline.
    2. Generate/retrieve section content.
    3. Summarize each section.
    4. Cross-section insight analysis.
    5. Final academic synthesis and rendering.

    This improves:
    - **Quality control** (stage-specific prompts and checks),
    - **Resilience** (fallback at each stage),
    - **Observability** (status and progress as first-class state),
    - **Modularity** (replace/upgrade one agent without rewriting pipeline),
    - **Security and governance** (user-scoped jobs, API-level auth/rate control).

    ---

    ## 3. System Overview

    ### 3.1 Overall Architecture
    The system follows a **client-server asynchronous job architecture**:
    - Frontend submits authenticated research requests.
    - Backend creates a persisted job and dispatches background execution.
    - Orchestrator advances through finite stages and updates progress.
    - Client polls for status and fetches final report/PDF upon completion.

    ### 3.2 Multi-Agent Coordination Model
    - **Centralized orchestration** model (single controller).
    - Agents are invoked as pure async functions with narrow signatures.
    - Outputs are normalized into dictionaries/strings and passed forward.
    - State transitions are explicit via enum-like lifecycle statuses.

    ### 3.3 High-Level Workflow
    - Request intake → job creation → planning → per-section synthesis pipeline → insight extraction → full-paper formatting → persistence → client retrieval/export.

    ### 3.4 Modular Design Philosophy & Separation of Concerns
    - API layer: auth, validation, routing.
    - Orchestrator: execution order and state.
    - Agent layer: task-local cognition.
    - Utility layer: model invocation, caching, retry/fallback.
    - Data layer: durable job state and retrieval.
    - Presentation/export: markdown rendering and PDF generation.

    ### 3.5 Agent Specialization Principle
    Each agent implements a single responsibility:
    - Planner: section schema generation.
    - Search/Synthesis: section content acquisition.
    - Summarizer: compression of section material.
    - Insight Agent: cross-section inference.
    - Formatter: document-level coherence and publication-style structure.

    ### 3.6 Architecture Diagram (Mermaid)

    ```mermaid
    flowchart LR
        U[User / Frontend] -->|POST topic + JWT| API[FastAPI Gateway]
        API --> AUTH[JWT Validation + Rate Limit]
        AUTH --> JOB[Job Creation + Persistence]
        JOB --> BG[Background Task Dispatcher]
        BG --> ORCH[Orchestrator FSM]

        ORCH --> PLAN[Planner Agent]
        ORCH --> SEARCH[Search/Synthesis Agent]
        ORCH --> SUMM[Summarizer Agent]
        ORCH --> INS[Insight Agent]
        ORCH --> FMT[Formatter Agent]

        SEARCH --> EXT1[OpenRouter LLM API]
        SEARCH --> EXT2[Wikipedia API Fallback]
        PLAN --> EXT1
        SUMM --> EXT1
        INS --> EXT1
        FMT --> EXT1

        ORCH --> DB[(Supabase + In-Memory Cache)]
        API --> DB
        DB --> API
        API -->|poll status/result| U
        API -->|PDF export| PDF[ReportLab Renderer]
        PDF --> U
    ```

    ---

    ## 4. System Architecture (Deep Technical Section)

    ## 4.1 Orchestrator Agent

    ### Role and Responsibilities
    The orchestrator is a workflow engine that:
    - Manages job lifecycle transitions.
    - Executes agents in deterministic order.
    - Persists progress and results.
    - Handles local and upstream failures.
    - Decides fallback behavior and completion semantics.

    ### Task Decomposition Strategy
    Given topic \(T\):
    1. Generate section set \(S = \{s_1, ..., s_n\}\).
    2. For each section \(s_i\), run:
    - retrieval/synthesis \(r_i\),
    - summarization \(m_i\),
    - section formatting \(f_i\).
    3. Run insight extraction over \(\{m_i\}\).
    4. Produce final paper \(P\) from \(\{f_i\}\), insights, keywords, and source metadata.

    ### Planning Algorithm
    Planner prompt requests exactly \(k\) numbered section titles.
    Parser removes list markers and truncates to max section count.
    Fallback emits deterministic template sections if parsing fails.

    ### Decision Tree / Routing Logic
    - If no topic: hard validation failure.
    - If job not found: orchestration abort.
    - For each section:
    - If retrieval successful and content length threshold met, continue.
    - Else fallback to Wikipedia; if still weak, use structured placeholder.
    - LLM failure during section processing does not kill entire job; section degrades gracefully.
    - Insight/formatter failures fall back to empty insight structures or concatenated sections.

    ### State Tracking
    Lifecycle states: pending → planning → searching/summarizing/formatting (iterative per section) → analyzing → formatting_final → complete/error.  
    Progress object tracks:
    - current step,
    - total section count,
    - completed section count,
    - current section title.

    ### Control Flow Management
    Control is sequential within a job. Cross-job concurrency is possible via separate background tasks and external task scheduling.

    ### Error Handling, Retry, Fallback
    - LLM client handles retry to fallback model for selected failures.
    - Section-level `try/except` prevents global pipeline collapse.
    - On fatal orchestration exception, job marked error with stage-scoped message.
    - DB write failures degrade to in-memory continuity.

    ### Parallel vs Sequential Execution
    - **Current implementation**: sequential section processing inside each job.
    - **Implicit parallelism**: multiple jobs can run concurrently via async background tasks.
    - No internal `gather` for per-section fan-out in production flow.

    ---

    ## 4.2 Task-Specific Agents

    ## 4.2.1 Research/Planning Agent
    - **Input**: topic string, max section count.
    - **Prompt strategy**: strict numbered output contract for parser stability.
    - **Output schema**: ordered list of section titles.
    - **Reasoning structure**: outline synthesis with logical progression bias.
    - **Validation**: parse + non-empty check; deterministic fallback template.

    ## 4.2.2 Retrieval Agent (Search/Synthesis)
    - **Input**: section title + global topic.
    - **Prompt strategy**: domain-expert framing, length target, factual tone, no fabricated references.
    - **Tool integration**:
    - Primary: OpenRouter LLM knowledge synthesis.
    - Secondary: Wikipedia API content extraction.
    - Tertiary: static structured placeholder.
    - **Output schema**:
    - content, source, url, type, accessed_date, placeholder flag.
    - **Internal logic**: hierarchical fallback conditioned on content sufficiency thresholds.
    - **Confidence proxy**:
    - content-length thresholds,
    - source type (LLM vs encyclopedia vs placeholder).
    - **Validation**:
    - minimum content size checks,
    - metadata completion defaults.

    ## 4.2.3 Data Extraction Agent (Summarizer)
    - **Input**: raw section content + section title + max length.
    - **Prompt strategy**: compression-focused academic summary with redundancy suppression.
    - **Output schema**: single summary string.
    - **Token optimization**:
    - upstream truncation of oversized raw content to bounded length.
    - **Validation**:
    - if summary too short, return trimmed original content.

    ## 4.2.4 Verification/Critique Functions (Embedded, Not Fully Separate Agents)
    The system currently does not implement standalone verification or critique agents as independent modules. Instead it uses embedded heuristics:
    - parser checks for section extraction validity,
    - summary minimum-length guard,
    - formatter post-check for weak sections and expansion,
    - fallback substitution on failed insight extraction.

    This is an important design reality: verification is distributed and heuristic-driven rather than explicit adversarial critique or claim verification.

    ## 4.2.5 Insight Agent
    - **Input**: dict of section summaries + topic.
    - **Prompt strategy**: strict headings (`TRENDS`, `GAPS`, `CONCLUSIONS`) and bullet constraints.
    - **Output schema**: dictionary with three lists.
    - **Internal reasoning**: cross-sectional abstraction and gap synthesis.
    - **Validation**:
    - parser maps lines into section buckets,
    - fallback canned items if parser yields empty arrays.

    ---

    ## 4.3 Summarizer Agent (Deep Analysis)

    ### Abstractive vs Extractive
    Current summarization is primarily **abstractive**, with fallback to extractive-like behavior when generation quality is insufficient (trimmed original content).

    ### Hierarchical Summarization Pipeline
    The hierarchy is two-level:
    1. Per-section summarization.
    2. Cross-section synthesis in insight and final formatter stages.

    ### Token Optimization Strategy
    - Input truncation before summarization.
    - bounded max tokens per LLM call.
    - central OpenRouter caching for repeated prompts.
    - lower temperature values for consistency and reduced variance.

    ### Context Compression Methods
    - hard length clipping,
    - semantic compression through prompt constraints,
    - stage-local context rather than full global context in every call.

    ### Multi-Document Synthesis
    Section summaries are concatenated with title delimiters and passed to insight extraction; this creates a pseudo multi-document synthesis layer over section-level artifacts.

    ---

    ## 4.4 Memory System

    ### Short-Term Memory Handling
    - In-memory job cache for active and recently accessed jobs.
    - per-job progress dictionary acts as execution memory.
    - in-process LLM response cache keyed by prompt/model/params.

    ### Long-Term Memory Architecture
    - Supabase table persists jobs, progress, results, and errors.
    - read path checks memory first, then database reconstruction.

    ### Vector Database / Embeddings / RAG
    - No vector database currently.
    - No embedding generation pipeline.
    - No semantic retrieval over prior jobs/documents.
    - Therefore, memory is **transactional and stateful**, not semantic.

    ### Context Injection Strategy
    Context is injected explicitly via stage outputs:
    - topic + section title into retrieval.
    - retrieved content into summarizer.
    - summaries into insight/keywords.
    - formatted section content + insight artifacts + sources into final formatter.

    ### Memory Pruning / Decay
    - LLM cache is bounded FIFO.
    - In-memory jobs can be manually cleared.
    - No TTL-based decay, retention policy engine, or archive compaction beyond DB persistence defaults.

    ---

    ## 4.5 Tool Integration Layer

    ### External API Calls
    - OpenRouter chat completion endpoint for all LLM cognition.
    - Wikipedia API fallback for retrieval.
    - Supabase for persistence/auth-related backend client operations.

    ### Structured Data Parsing
    - Planner parses numbered list output.
    - Insight parser extracts bullets under section headers.
    - Reference source metadata normalized into dict structure.

    ### File Handling
    - Markdown generation for final paper.
    - PDF rendering with ReportLab:
    - markdown-style parsing,
    - heading mapping,
    - references formatting,
    - downloadable binary response.

    ### Error Propagation
    - Tool failures are wrapped or normalized:
    - OpenRouter errors converted to stage fallback behavior.
    - DB failures logged and tolerated where possible.
    - PDF failures surfaced as API errors.
    - Error boundaries are predominantly stage-local.

    ---

    ## 5. End-to-End Workflow

    ### 5.1 Stepwise Processing
    1. User sends authenticated topic request.
    2. Auth middleware validates Bearer JWT and applies per-user rate limit.
    3. Job record is created with initial status/progress.
    4. Background task triggers orchestrator.
    5. Planner creates section plan.
    6. For each section: retrieval/synthesis → summarization → section formatting.
    7. Insight extraction aggregates section summaries.
    8. Keyword extraction runs from summary corpus.
    9. Final formatter generates full academic markdown.
    10. Job result persisted and status set complete/error.
    11. Frontend polls until terminal state, then renders report or exports PDF.

    ### 5.2 Sequence Diagram (Mermaid)

    ```mermaid
    sequenceDiagram
        participant UI as Frontend
        participant API as FastAPI
        participant AUTH as Auth Middleware
        participant ORCH as Orchestrator
        participant LLM as OpenRouter
        participant WIKI as Wikipedia
        participant DB as Supabase
        participant PDF as PDF Renderer

        UI->>API: POST /api/research {topic} + JWT
        API->>AUTH: validate token + rate check
        AUTH-->>API: user context
        API->>DB: store job (pending)
        API-->>UI: job_id + initial status
        API->>ORCH: background execution(job_id, topic)

        ORCH->>LLM: plan sections
        LLM-->>ORCH: section list

        loop for each section
            ORCH->>LLM: synthesize section content
            alt LLM insufficient/fails
                ORCH->>WIKI: fetch article extract
                alt still weak
                    ORCH->>ORCH: generate placeholder
                end
            end
            ORCH->>LLM: summarize section
            ORCH->>DB: update progress/status
        end

        ORCH->>LLM: extract insights + concepts
        ORCH->>LLM: format complete paper
        ORCH->>DB: store final result + complete

        UI->>API: GET /api/research/{job_id} (poll)
        API->>DB: read/cached job
        API-->>UI: status + result

        UI->>API: GET /api/research/{job_id}/pdf
        API->>PDF: render markdown to PDF
        PDF-->>API: binary
        API-->>UI: downloadable file
    ```

    ---

    ## 6. Data Flow Architecture

    ### 6.1 Inter-Agent Data Transformations
    - Topic \(string\) → sections \(list[string]\).
    - section+topic → retrieval payload \(dict with content+metadata\).
    - content → summary \(string\).
    - summaries \(dict\) → insights \(dict[list]\) + keywords \(list\).
    - sections+insights+keywords+sources → final markdown paper.

    ### 6.2 Communication Schemas (Representative)
    - Research request: topic, optional max sections.
    - Job envelope: job id, topic, status, progress, result, error, user id.
    - Progress: current_step, total_sections, completed_sections, current_section.
    - Result: sections, summaries, insights, final_paper.

    ### 6.3 State Persistence Model
    - Write-through style updates at each stage transition.
    - memory-first read path with DB fallback reconstruction.
    - durable result and error payloads for post-hoc inspection.

    ### 6.4 Logging and Traceability
    - Stage-level logging with job IDs.
    - section index and name logging in per-stage loop.
    - fallback path logging for degraded execution transparency.

    ### 6.5 Token Usage Tracking
    - Explicit token accounting per request is not currently persisted.
    - Indirect observability exists via:
    - model parameters,
    - cache stats endpoint,
    - stage logs.
    - Recommendation: add per-call token usage capture from LLM API responses into job telemetry.

    ---

    ## 7. Algorithms and Reasoning Strategy

    ### 7.1 Reasoning Pattern
    The system uses staged externalized reasoning rather than a monolithic hidden chain:
    - plan reasoning (outline synthesis),
    - section reasoning (content generation),
    - compression reasoning (summary),
    - meta-reasoning (insight synthesis),
    - rhetorical reasoning (document formatting).

    ### 7.2 Tree-of-Thought Applicability
    No explicit tree search or branch scoring exists. The structure approximates a shallow tree:
    - root: topic,
    - children: sections,
    - aggregation node: insights,
    - final synthesis node: full paper.

    ### 7.3 Self-Reflection Loops
    Implemented as lightweight heuristics:
    - insufficient output length triggers fallback.
    - weak formatted sections trigger expansion helper.
    - parser failure triggers deterministic defaults.

    ### 7.4 Multi-Agent Debate Model
    No explicit debate protocol among agents is currently present. All interactions are orchestrator-mediated one-pass transformations.

    ### 7.5 Confidence Scoring
    No probabilistic confidence score is produced. Operational confidence is inferred via:
    - source type quality tier,
    - content length thresholds,
    - fallback activation rate.

    ### 7.6 Redundancy Reduction
    - summary stage removes repetition from retrieval content.
    - insight stage enforces structured bullets.
    - formatter prompt requires non-generic prose and section depth constraints.

    ### 7.7 Error Detection Heuristics
    - parse failure checks,
    - empty/short generation checks,
    - exception type handling (LLM/network/unknown),
    - status transition to error with stage annotation.

    ### 7.8 Pseudocode (Orchestration Core)

    ```pseudo
    function orchestrate(topic, job_id):
        assert topic not empty
        job = get_job(job_id)
        assert job exists

        update(job, PLANNING)
        sections = planner(topic) or fallback_sections(topic)

        init summaries, formatted_sections, sources

        for each section in sections:
            try:
                update(job, SEARCHING, section)
                result = search_agent(section, topic)   // LLM -> Wiki -> placeholder
                content = result.content
                sources[section] = result.metadata

                update(job, SUMMARIZING, section)
                summaries[section] = summarizer(content, section)

                update(job, FORMATTING, section)
                formatted_sections[section] = format_section(section, summaries[section])

            except error:
                summaries[section] = degraded_summary(error)
                formatted_sections[section] = degraded_format(error)

        update(job, ANALYZING)
        insights = insight_agent(summaries, topic) or default_insights
        keywords = concept_extractor(summaries, topic) or default_keywords(topic)

        update(job, FORMATTING_FINAL)
        paper = formatter(title(topic), formatted_sections, insights, keywords, sources)
            or join(formatted_sections)

        job.result = build_result(topic, sections, summaries, insights, paper)
        update(job, COMPLETE)
        return job
    ```

    ---

    ## 8. Scalability and Performance Engineering

    ### 8.1 Horizontal Scaling Strategy
    Current design is compatible with API-layer horizontal scaling but has caveats:
    - in-memory job cache and rate-limit state are process-local,
    - true multi-instance scaling requires centralized cache/queue/rate-limit store (e.g., Redis).

    ### 8.2 Async Execution Model
    - Async I/O for external API calls.
    - background task execution decouples request latency from job runtime.
    - section loop inside a job remains sequential; this limits intra-job throughput.

    ### 8.3 Load Balancing
    Stateless API endpoints can be load balanced, but sticky behavior may appear if clients rely on memory-cached state not yet persisted.

    ### 8.4 Caching Mechanisms
    - LLM response cache: bounded FIFO keyed by prompt+model+params.
    - reduces duplicate generation for repeated requests.
    - no distributed cache coherence across replicas.

    ### 8.5 Rate Limit Handling
    - global LLM call interval in utility client.
    - per-user API request window limit in middleware.
    - current rate-limit implementation is in-memory and non-distributed.

    ### 8.6 Cost Optimization
    - fallback/default model strategy,
    - moderate token bounds,
    - content truncation before summarization,
    - cache-first response reuse.

    ### 8.7 Latency Bottlenecks
    - multi-stage serial LLM calls dominate latency.
    - final formatting call can be high-token and expensive.
    - Wikipedia fallback introduces extra network RTT.
    - PDF generation is synchronous per export request.

    ---

    ## 9. Robustness and Fault Tolerance

    ### 9.1 Failure Modes
    - LLM provider timeout/quota/invalid key.
    - malformed model outputs (parser mismatch).
    - database write/read failures.
    - partial section failures.
    - frontend polling race conditions across status labels.

    ### 9.2 Agent Failure Isolation
    Section-level exceptions are isolated; failed sections degrade without aborting full job by default.

    ### 9.3 Circuit Breaker Patterns
    No explicit circuit breaker is implemented; resilience relies on exception handling and fallback substitution.

    ### 9.4 Recovery Mechanisms
    - status and progress persistence allow re-query after transient failures.
    - errors are attached to job object for post-mortem.
    - graceful degradation through placeholders/default insight blocks.

    ### 9.5 Validation Agent Checks
    Formal validation agent is absent; validation is embedded in orchestrator and formatter helper heuristics.

    ### 9.6 Hallucination Mitigation
    Mitigation is partial:
    - source metadata propagation,
    - prompt constraints against fabricated references,
    - fallback to known source (Wikipedia),
    - but no claim-level external verification or citation-grounding audit currently.

    ---

    ## 10. Security and Safety Architecture

    ### 10.1 Prompt Injection Prevention
    Current implementation does not include a dedicated prompt injection firewall. Prompts are mostly system-authored from user topic and internal content, reducing but not eliminating risk.

    ### 10.2 Tool Sandboxing
    External tools are bounded to HTTP calls and deterministic libraries; no arbitrary code execution from model output in pipeline stages.

    ### 10.3 Input Validation
    - Typed request models validate required fields and email format.
    - explicit empty-topic checks.
    - auth header format validation.

    ### 10.4 Output Filtering
    No dedicated toxicity/safety output classifier is present; output moderation depends on model behavior and prompt controls.

    ### 10.5 Secure API Key Handling
    Keys are sourced from environment configuration and not hardcoded in business logic paths. JWT signing uses configured service role secret fallback for dev contexts.

    ### 10.6 Access Control Model
    - Bearer JWT required for protected endpoints.
    - user-scoped job visibility enforced.
    - intended DB-level RLS policy design in schema.

    ### 10.7 Security Observations
    There are identity-field inconsistencies (`id` vs `user_id`) in some endpoints, which can create authorization logic defects in edge paths. This should be normalized through a single canonical user identity contract.

    ---

    ## 11. Evaluation and Benchmarking

    ### 11.1 Core Evaluation Metrics
    - **Topical accuracy**: claim correctness vs trusted references.
    - **Coverage**: proportion of planned sections with substantive content.
    - **Coherence**: inter-section logical continuity.
    - **Citation quality**: source presence, relevance, and traceability.
    - **Robustness**: completion rate under injected API failures.
    - **Latency/cost**: end-to-end runtime and token cost per job.

    ### 11.2 Human Evaluation Methodology
    Recommended rubric:
    1. Domain expert rates each section on factuality (1–5).
    2. Academic writing quality (1–5).
    3. Structural completeness (1–5).
    4. Citation trustworthiness (1–5).
    Aggregate mean and inter-rater agreement.

    ### 11.3 Automated Scoring
    - section length compliance checks,
    - lexical redundancy ratio,
    - readability and discourse marker continuity,
    - source metadata completeness ratio,
    - fallback activation frequency.

    ### 11.4 Response Consistency Testing
    For repeated runs on same topic:
    - outline overlap score,
    - insight set stability,
    - major claim drift detection.

    ### 11.5 Single-Agent Baseline Comparison
    Benchmark against one-shot prompt baseline:
    - expected improvements in coverage and structure,
    - expected tradeoff: higher latency and cost,
    - key hypothesis: multi-agent pipeline yields higher factual organization and better section granularity.

    ---

    ## 12. Limitations

    - Strong dependency on external LLM availability and quota.
    - No true semantic long-term memory (no vector store/RAG).
    - No explicit claim verification or citation-grounding checker.
    - Intra-job processing is sequential, limiting throughput.
    - In-memory rate limiting and cache are not multi-instance safe.
    - Token telemetry is not persisted for detailed cost analytics.
    - Some endpoint-level contract mismatches (`complete` vs `completed`, identity key inconsistency) reduce robustness.
    - Cancellation semantics are underpowered in current control flow and need stricter state mutation handling.

    ---

    ## 13. Future Enhancements

    ### 13.1 Self-Improving Agents
    - feedback loop from evaluator scores to prompt/version registry.
    - automatic prompt A/B routing by topic domain.

    ### 13.2 Reinforcement Learning for Orchestration
    - learn policy for stage skipping, model selection, and fallback thresholds.
    - optimize objective \(J = \alpha \cdot quality - \beta \cdot cost - \gamma \cdot latency\).

    ### 13.3 Adaptive Agent Creation
    - spawn domain-specific micro-agents on-demand from topic ontology.
    - dynamic section planner that adjusts depth by uncertainty.

    ### 13.4 Distributed Agent Clusters
    - queue-backed orchestration with worker pools.
    - per-stage horizontal workers with idempotent task keys.

    ### 13.5 Domain-Specialized Expert Agents
    - dedicated verification agent (fact-check + citation validator).
    - critique/debate agent for contradiction detection.
    - method agent for quantitative sections (equations, benchmark tables).

    ### 13.6 Fine-Tuning Strategies
    - supervised fine-tuning on high-quality research report corpora.
    - toolformer-style training for retrieval/citation behavior.
    - evaluator-guided distillation for consistent formatting quality.

    ### 13.7 Memory and RAG Upgrade
    - embedding pipeline over prior jobs and curated corpora.
    - vector retrieval conditioned on section intent.
    - context packing with relevance and novelty scoring.

    ---

    ## 14. Conclusion

    The implemented system demonstrates a strong practical foundation for multi-agent research orchestration: modular stage design, explicit job-state lifecycle, resilient fallback behavior, and production-oriented API integration with auth and persistence. Its architecture is materially superior to monolithic chatbot generation for structured research tasks because it enforces decomposition, stage-specific reasoning, and observable progress.  

    As a research contribution, the project validates that centralized orchestration plus specialized cognitive transforms can produce more controllable and inspectable long-form outputs than single-agent flows, while also exposing the real engineering tradeoffs: latency, cost, and the need for stronger verification and distributed-state infrastructure. With targeted upgrades in semantic memory, verification agents, and distributed execution, this platform can evolve from a robust academic project into a scalable research-grade AI composition system.

    ---

    If you want, I can generate a second companion document next: a **formal “Implementation-to-Report Traceability Matrix”** mapping every section in this report to concrete modules, functions, and endpoint contracts for professor review.
