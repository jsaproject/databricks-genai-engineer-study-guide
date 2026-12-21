# Databricks Certified Generative AI Engineer Associate study guide

Exam domain weights, RAG and Mosaic AI Vector Search reference, MLflow evaluation checklist, and self-check questions for the Databricks Generative AI Engineer Associate exam.

> Want to test your Databricks GenAI skills? Try [20 free practice questions on PassIT](https://passitstudy.com/en/certifications/databricks_genai/) with no sign-up, instant explanations, and domain score breakdown. Also available in [Spanish](https://passitstudy.com/certifications/databricks_genai/) and [Portuguese](https://passitstudy.com/pt-br/certifications/databricks_genai/).

## Exam snapshot

| Field | Details |
| :--- | :--- |
| Exam | Databricks Certified Generative AI Engineer Associate |
| Questions | 45 scored multiple-choice (plus unscored pilot items) |
| Time limit | 90 minutes |
| Passing score | ~70% estimated (pass/fail) |
| Official page | [databricks.com/learn/certification/genai-engineer-associate](https://www.databricks.com/learn/certification/genai-engineer-associate) |

## Domain weights

Application Development (30%) and Assembling & Deploying Apps (22%) together make up over half the exam. Know how Mosaic AI Vector Search sync modes, Unity Catalog model registration, MLflow `pyfunc`/LangChain logging, and Model Serving endpoints fit together.

| Domain | Weight | Core focus |
| :--- | :---: | :--- |
| 1. Design applications | 14% | Prompt design, RAG vs fine-tuning trade-offs, system architecture, latency/cost sizing |
| 2. Data preparation | 14% | Document extraction, chunking strategies, embedding models, Delta Lake Change Data Feed, Vector Search indexes |
| 3. Application development | 30% | Chains, tool calling, agents, Unity Catalog functions, guardrails, context assembly |
| 4. Assembling and deploying apps | 22% | MLflow logging and signatures, Unity Catalog Model Registry, Mosaic AI Model Serving, Foundation Model APIs |
| 5. Governance | 8% | Data masking, Unity Catalog permissions, PII filtering, prompt/output safety, compliance |
| 6. Evaluation and monitoring | 12% | `mlflow.evaluate()`, LLM-as-a-judge metrics, retrieval recall/precision, inference tables, Lakehouse Monitoring |

See [CHEATSHEET.md](./CHEATSHEET.md) for Vector Search index types, chunking trade-offs, serving tiers, and MLflow metrics.

## High-signal exam distinctions

1. Delta Sync Index vs Direct Vector Access Index. A Delta Sync Index automatically syncs from a source Delta table (requires Change Data Feed enabled) and can either compute embeddings via Databricks-managed endpoints or read precomputed embedding columns. A Direct Vector Access Index gives manual REST/SDK upsert control when embeddings live outside Delta.
2. Triggered vs Continuous sync in Vector Search. Triggered sync updates on demand or via a scheduled job and costs less for batch-updated knowledge bases. Continuous sync keeps latency to seconds at higher always-on compute cost.
3. Pay-per-token vs Provisioned Throughput Foundation Model APIs. Pay-per-token fits prototyping and variable low-volume workloads without reserved capacity. Provisioned Throughput guarantees consistent latency, supports fine-tuned/custom models, and meets production SLA and compliance isolation needs.
4. RAG vs fine-tuning. Use RAG when answers depend on fresh, proprietary, or access-controlled facts that change frequently. Use fine-tuning to adapt tone, formatting, domain style, or specialized task behavior on stable patterns.

## Quick self-check questions

### 1. Prerequisite for a Delta Sync Vector Search index
A GenAI engineer creates a Delta table containing document chunks and wants Mosaic AI Vector Search to sync updates automatically into a Delta Sync Index. Which table property must be enabled on the source Delta table?

- A) `delta.enableChangeDataFeed = true`
- B) `delta.appendOnly = true`
- C) `delta.deletedFileRetentionDuration = '0 hours'`
- D) `delta.autoOptimize.optimizeWrite = false`

<details>
<summary>Show answer and explanation</summary>

Correct answer: A.

Delta Sync Indexes read incremental inserts, updates, and deletes from the source Delta table's Change Data Feed (CDF). Without `delta.enableChangeDataFeed = true`, creating the Delta Sync Index fails.

</details>

### 2. Fixing poor retrieval recall on long technical manuals
A RAG chatbot frequently misses answers buried across paragraphs of long PDF manuals because chunks cut tables and procedural steps in half, losing surrounding headers. Which data-preparation fix helps most?

- A) Reducing chunk overlap to zero and shrinking chunks to 25 tokens
- B) Using structure-aware chunking (splitting by headings/sections with overlap) and attaching section title metadata to each chunk
- C) Increasing LLM temperature to 1.2
- D) Removing the retriever and relying on base model weights

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Preserving semantic boundaries (headings/paragraphs), keeping moderate overlap, and prepending structural metadata give the embedding model coherent context and lift retrieval precision and recall.

</details>

### 3. Auditing production RAG quality and latency
After deploying a RAG chain on Databricks Model Serving, the team wants to log every incoming request and model output into a Delta table automatically for offline evaluation and drift tracking. Which feature should they enable?

- A) Cluster init scripts
- B) AI Gateway / Inference Tables on the Model Serving endpoint
- C) Manual CSV exports from driver stdout
- D) Auto Loader on `/tmp`

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Inference Tables automatically capture serving endpoint request/response payloads into a Unity Catalog Delta table, feeding directly into Lakehouse Monitoring and `mlflow.evaluate()` offline checks.

</details>

## Suggested 3-week study plan

- Week 1: Chunking, embedding sizing, Delta CDF, Mosaic AI Vector Search (Delta Sync vs Direct, Triggered vs Continuous, Hybrid Search).
- Week 2: Prompt engineering, tool calling with Unity Catalog functions, agent loops, guardrails, and MLflow logging + Unity Catalog Model Registry (`@champion` aliases).
- Week 3: Model Serving (Pay-per-token vs Provisioned Throughput, External Models, AI Gateway), `mlflow.evaluate()` LLM-as-a-judge metrics, Inference Tables, and timed 45-question mocks.

## Practice more

- Explained sample questions (no sign-up): [Read Databricks GenAI practice questions](https://passitstudy.com/en/certifications/databricks_genai/practice/) ([ES](https://passitstudy.com/certifications/databricks_genai/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/databricks_genai/practice/))
- Free 20-question timed mock exam: [Start free Databricks GenAI practice exam](https://passitstudy.com/en/demo/databricks_genai/#demo)
- Full Databricks GenAI study pack (554 explained questions, 120 flashcards, 68 cheatsheet cards, and 6-chapter guide in EN/ES/PT, EUR 2.99 one-time): [PassIT Databricks GenAI page](https://passitstudy.com/en/certifications/databricks_genai/)

## Related free study guides

[CompTIA SecAI+ (CY0-001)](https://github.com/jsaproject/comptia-secai-plus-study-guide) | [ISACA AAISM](https://github.com/jsaproject/isaca-aaism-study-guide) | [ISACA AAIA](https://github.com/jsaproject/isaca-aaia-study-guide) | [ISO/IEC 42001 Lead Implementer](https://github.com/jsaproject/iso-42001-lead-implementer-study-guide) | [IAPP CIPP/E](https://github.com/jsaproject/iapp-cippe-study-guide) | [Snowflake SnowPro Core (COF-C03)](https://github.com/jsaproject/snowflake-snowpro-core-cof-c03-study-guide) | [HashiCorp Terraform Associate (004)](https://github.com/jsaproject/hashicorp-terraform-associate-004-study-guide) | [IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) | [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide)
