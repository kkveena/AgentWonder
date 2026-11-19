# Email Intent Discovery and Classification Vision

**Audience:** Managers, project managers, and engineering teams  
**Purpose:** Explain how the insight pipeline proposes and validates an intent taxonomy, how that work bootstraps training data, and how we move toward a fast, lower-cost classifier.

## Executive summary

We will run an insight pipeline for at least one quarter over a rolling three-month corpus of unstructured emails and documents. The pipeline deduplicates the corpus and uses Gemini 3.5 to propose two levels of intent:

- **Level 1 (L1):** a broad theme
- **Level 2 (L2):** a more specific root cause

Users review the proposed intents, supporting examples, and directional time/cost heuristics. The workflow produces an Excel workbook for human review and a versioned JSON object for downstream analysis or agentic workflows.

The insight model and the classification model have different roles. **The insight model proposes and refines the taxonomy across historical data. The classifier applies an approved taxonomy to each new email.** Human review and quality-gated feedback turn the first model's proposals into training examples for the classifier; model proposals alone are not ground truth.

The initial SLM plan targets at least 10,000 instruction-tuning examples for a Llama 7B model using PEFT and distillation. A separate 500-example human-annotated set will be held out as the first validation benchmark. Later, after multiple training cycles and a substantial human-verified sample (target: 10,000 examples), we will benchmark encoder-only classifiers such as Fastino against the SLM.

## 1. The two model roles

| Component | Question it answers | Main output |
|---|---|---|
| **Insight / intent discovery model** | Across past emails and documents, what recurring themes and root causes should we consider? | Candidate taxonomy, examples, volumes, and heuristic time/cost prioritization for review. |
| **Classification model** | Given one new email and an approved taxonomy, which L1 theme and L2 root cause apply? | Structured, consistent labels and confidence for analytics or downstream workflows. |

In short, discovery defines the candidate label set; classification applies the reviewed label set. The insight pipeline bootstraps classifier development by surfacing candidate intents, examples, and opportunities to collect feedback.

## 2. Insight pipeline and review workflow

The insight pipeline is an intent-discovery and taxonomy-validation workflow. It is not yet the final low-latency classifier.

```mermaid
flowchart LR
    A[Unstructured emails and documents] --> B[Rolling 3-month window and deduplication]
    B --> C[Gemini 3.5 proposes L1 themes and L2 root causes]
    C --> D[Human review: accept, edit, merge, split, reject, or defer]
    C --> E[Excel workbook for review]
    C --> F[Versioned JSON object]
    D --> G[Approved taxonomy and reviewed examples]
    E --> D
    F --> G
    G --> H[Training data for classifier]
```

### Pilot steps

| Step | Work | Output or decision |
|---|---|---|
| **1. Prepare** | Select the agreed three-month period; normalize and deduplicate near-identical emails, threads, and documents; retain source references. | Traceable corpus and documented deduplication rules. |
| **2. Discover** | Use Gemini 3.5 to propose L1 themes and L2 root causes with representative evidence. | Candidate intent hierarchy with examples. |
| **3. Prioritize** | Apply simple heuristics to estimate effort/time and potential cost impact. | Ranked review queue. Estimates are directional, not realized savings. |
| **4. Review** | Users accept, rename, merge, split, reject, or defer intents and record rationale. | Versioned approved taxonomy and explicit feedback. |
| **5. Publish** | Generate a review workbook and a schema-controlled JSON object. | Analyst review and downstream integration. |

### Two outputs for two audiences

- **Excel workbook:** the human review surface. Include candidate intent, examples, counts, rationale, heuristic estimates, confidence, and reviewer action.
- **JSON object:** the integration contract. Include stable intent IDs, parent/child relationships, definitions, examples, taxonomy version, provenance, and review status. Downstream systems should consume approved intents and validate the schema and version.

## 3. Training record and benchmark

Each instruction-tuning record should connect the source email to both the teacher's proposal and the final accepted answer. Preserve the model-proposed label separately from the reviewer-approved label.

| Field | Value to store | Purpose |
|---|---|---|
| **Raw email** | Deduplicated source email, with thread context where needed | Model input; retain a stable source reference and privacy-safe handling. |
| **Teacher prediction** | Proposed L1 theme and L2 root cause | Capture confidence and model/prompt version. |
| **Accepted label** | Reviewer-approved L1 and L2 labels under the current taxonomy | Gold target for training and evaluation; record correction or rejection status. |
| **Rationale and provenance** | Why the label fits; who or what supplied it; timestamp and taxonomy version | Support audit, error analysis, and source-specific quality measurement. |

### Keep the initial benchmark independent

PMs and developers will manually annotate **500 examples** for an initial validation benchmark. Keep these examples out of training. Include frequent intents, difficult boundaries, rare or high-impact causes, and ambiguous examples. Use the same approved taxonomy version when measuring each model and label source.

The near-term SFT target is **at least 10,000 instruction examples**, which may include quality-gated bootstrap labels. The later encoder benchmark has a stronger proposed gate: **10,000 human-verified examples**. These are different milestones and should be reported separately.

## 4. Bootstrapping labels when expert time is limited

Use three channels to expand the candidate label pool. These channels reduce the amount of expert annotation needed per example; they do not eliminate review or quality controls.

| Channel | Labeling method | Use and limitation |
|---|---|---|
| **User feedback** | Explicit: user accepts or gives a thumbs-up. Implicit: user changes or edits the label. | High-value signal from actual use. Treat a correction as a label only when the user action identifies the corrected intent clearly. |
| **Similarity retrieval** | Seed a vector index with **20–30 reviewed examples per intent**; retrieve similar examples and propose a label. | Fallback when direct feedback is unavailable. Similarity is evidence, not ground truth; route low-margin or conflicting matches to review. |
| **Three-model consensus** | Mistral, Gemma, and Gemini classify independently. Use a label only when all three agree under the same taxonomy and schema. | Candidate high-confidence label, still subject to audit. Agreement can share systematic errors and is not equivalent to human verification. |

```mermaid
flowchart LR
    A[Approved taxonomy] --> B[Label sources]
    B --> B1[User feedback]
    B --> B2[Similarity retrieval]
    B --> B3[Three-model consensus]
    B1 --> C[Quality gates]
    B2 --> C
    B3 --> C
    C --> D[Training record: email, teacher label, accepted label, rationale]
    D --> E[PEFT SLM]
    E --> F[Production outcomes and user corrections]
    F --> B1
```

### Quality gates for training examples

- Preserve label source, confidence, model/prompt version, reviewer action, timestamp, and taxonomy version.
- Keep the 500-example benchmark separate from every training cycle.
- Route low-confidence, out-of-taxonomy, retrieval-conflict, and high-impact cases to human review.
- Allow an “Other / needs new intent” outcome instead of forcing an incorrect label.
- Measure quality separately for human-confirmed, retrieval-derived, consensus, and feedback-derived labels.

## 5. SLM training and serving roadmap

Start with supervised fine-tuning of a Llama 7B base model using **PEFT (for example, LoRA) and distillation** from the stronger teacher. Use the benchmark to compare the baseline, each SLM version, and each label source. Plan for four to six training refresh cycles during the year, subject to data quality and review capacity.

```mermaid
flowchart LR
    A[Quarter pilot and baseline] --> B[Collect reviewed and quality-gated examples]
    B --> C[PEFT plus distillation]
    C --> D[Four to six data and model cycles per year]
    D --> E{Does PEFT meet quality and serving goals?}
    E -->|No| F[Consider full fine-tuning if data and compute justify it]
    E -->|Yes| G[Scale the SLM serving path]
    G --> H{Enough consistent human preferences?}
    H -->|Yes| I[Evaluate human-preference optimization]
    H -->|Not yet| G
    D --> J[At 10K human-verified examples, benchmark encoder-only models]
```

| Stage | Approach | Evidence to advance |
|---|---|---|
| **Baseline** | Measure Gemini 3.5 and the current workflow on the 500-example held-out set. | Per-level precision/recall, exact two-level match, error review, latency, and cost baseline. |
| **PEFT + distillation** | Fine-tune Llama 7B using instruction examples; compare source types and exclude or down-weight uncertain labels. | Improvement over baseline without material regression on critical intents. |
| **Iterate** | Refresh data and model four to six times per year; fix taxonomy drift and recurring errors before retraining. | Versioned releases with repeatable benchmark results. |
| **Expand training** | Consider full fine-tuning if PEFT plateaus and data/compute justify it. | Measured incremental gain and an approved operating plan. |
| **Preference learning** | Use human choices and corrections when the preference signal is sufficiently large and consistent. | Offline evidence that preference optimization improves outcomes. Thumbs-up alone is not a complete preference dataset. |
| **Encoder benchmark** | After multiple cycles and a substantial human-verified set, compare encoder-only models such as Fastino with the SLM. | Comparable intent quality with measured throughput, latency, cost, and operational fit. |

## 6. Serving goals and measurement

The desired SLM serving profile is **5,000 queries per minute** and **sub-second response**, with lower token cost and stronger capture of organizational language. These are targets to benchmark, not assumed outcomes. A 7B model may require batching, quantization, optimized serving, and hardware capacity planning to approach them.

| Area | Measures |
|---|---|
| **Taxonomy quality** | Reviewer acceptance and merge/split rates; coverage of common themes; share of examples that require “Other.” |
| **Classification quality** | Exact L1/L2 match and per-level precision/recall on the held-out benchmark; separate results by label source and intent frequency. |
| **Operational value** | Estimated versus observed handling time and cost after workflow changes. Do not present heuristic estimates as realized savings. |
| **Serving readiness** | Sustained QPM, p50/p95 latency, queueing, failure/abstention rate, and cost per 1,000 emails under representative load. |
| **Learning loop** | Acceptance/correction rate, reviewed-example accumulation, taxonomy change rate, and lift between model versions. |

The classifier can learn stable label definitions, examples, and domain phrasing represented in training data. It should not be treated as a source of current policy, reference data, or case-specific facts; keep those in governed systems or retrieval.

## 7. Operating guardrails

- **Taxonomy ownership:** assign a business owner to approve definitions, merges, splits, and new intents.
- **Label governance:** version the taxonomy and preserve label provenance and model traceability.
- **Escalation:** send uncertain or out-of-taxonomy cases to review rather than forcing a label.
- **Downstream integration:** allow workflows to consume only approved, schema-validated JSON with a known taxonomy version.
- **Feedback capture:** make correction easy and store the corrected label explicitly.
- **Value measurement:** compare heuristic prioritization with observed handling time/cost after workflow changes.

## 8. Decisions to align before launch

1. Confirm the canonical taxonomy: **L1 = theme; L2 = root cause**.
2. Name the taxonomy owner and assign PM/developer reviewers for the 500-example benchmark.
3. Define the acceptance criteria, confidence thresholds, and consensus rules for bootstrap labels.
4. Agree which quality-gated sources may enter the 10,000-example SFT set and how their quality will be reported.
5. Keep the proposed 10,000 human-verified example threshold as a distinct gate for the encoder-only benchmark.
6. Confirm the serving benchmark and operational measures for the 5,000 QPM and sub-second response targets.

**Proposed next step:** run the insight workflow for at least one quarter, capture explicit and implicit feedback, review taxonomy changes and label quality, then decide whether to scale the SLM training path based on measured evidence.
