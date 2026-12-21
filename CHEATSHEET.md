# Databricks Generative AI Engineer Associate cheatsheet

Quick reference for Vector Search, chunking, MLflow, Model Serving, and evaluation on Databricks.

## 1. Mosaic AI Vector Search index choices

| Index type | Source | Embeddings | Sync modes |
| :--- | :--- | :--- | :--- |
| Delta Sync (managed embeddings) | Delta table (CDF enabled) | Computed automatically by Databricks embedding endpoint | Triggered or Continuous |
| Delta Sync (self-managed embeddings) | Delta table (CDF enabled) | Precomputed `ARRAY<FLOAT>` column in Delta | Triggered or Continuous |
| Direct Vector Access | External / REST API upserts | Precomputed by caller | Direct push via API |

- Embedding alignment rule: always use the exact same embedding model (and version) for both document indexing and query embedding.
- Hybrid search (`query_type="HYBRID"`): blends dense vector similarity with keyword matching (BM25), helping on part numbers, error codes, and exact identifiers.

## 2. Chunking trade-offs

| Chunk size | Pros | Cons |
| :--- | :--- | :--- |
| Smaller chunks (e.g. 200-400 tokens) | Higher retrieval precision; less noise in prompt | Risks splitting explanations or losing surrounding context |
| Larger chunks (e.g. 800-1500 tokens) | Preserves full sections and reasoning | Dilutes embedding specificity; consumes more context tokens |
| Overlap (10-20%) | Prevents cutting facts cleanly across boundaries | Slightly increases index storage and duplicate text |

## 3. Model Serving and Foundation Model APIs

| Serving option | Best fit | Billing / SLA |
| :--- | :--- | :--- |
| Pay-per-token | Dev/test, bursty or low-volume endpoints, standard open models | Per input/output token; shared capacity |
| Provisioned Throughput | Production apps, strict latency SLAs, fine-tuned/custom weights | Reserved model units/hour; dedicated capacity |
| External Models (AI Gateway) | Routing to OpenAI, Anthropic, Bedrock, Azure OpenAI with central governance | Rate limits, fallbacks, PII guardrails, payload logging |

## 4. MLflow and Unity Catalog deployment workflow

1. Log chain/agent with `mlflow.langchain.log_model` or `mlflow.pyfunc.log_model`, declaring explicit `resources` (Vector Search index, LLM endpoint, UC functions) for automatic auth passthrough and an explicit `ModelSignature`.
2. Register the model in Unity Catalog (`catalog.schema.model_name`) and assign an alias such as `@champion` (replaces legacy stage names like `Production`).
3. Deploy to Mosaic AI Model Serving with Inference Tables enabled for payload logging.
4. Monitor with Lakehouse Monitoring and evaluate with `mlflow.evaluate()` (`groundedness`, `relevance`, `chunk_relevance`, `safety`, custom LLM-as-a-judge scorers).

Practice these patterns with [20 free Databricks GenAI questions on PassIT](https://passitstudy.com/en/demo/databricks_genai/#demo).
