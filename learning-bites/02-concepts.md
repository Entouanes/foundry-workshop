# 01 — Concepts: From classic RAG to Foundry IQ

> 20-minute facilitated session. Read this before Lab 1.

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is a pattern for grounding a large language model (LLM) on your own data. Instead of fine-tuning the model, you:

1. **Retrieve** relevant snippets from a knowledge store (usually a search index).
2. **Augment** the LLM prompt with those snippets.
3. **Generate** an answer that cites the snippets.

This gives you up-to-date, source-grounded answers without retraining a model.

## Classic RAG — what this repo does today

```text
┌────────────┐    1. user question     ┌────────────┐
│   Browser  │ ──────────────────────► │  Backend   │
└────────────┘                         │  (Quart)   │
                                       └─────┬──────┘
                                             │ 2. one search query
                                             ▼
                                       ┌────────────┐
                                       │ Azure AI   │
                                       │   Search   │  ◄── PDFs ingested
                                       │  (index)   │      by prepdocs.py
                                       └─────┬──────┘
                                             │ 3. top-k chunks
                                             ▼
                                       ┌────────────┐
                                       │ Azure      │
                                       │ OpenAI     │
                                       │ (chat)     │
                                       └─────┬──────┘
                                             │ 4. grounded answer
                                             ▼
                                       (back to browser)
```

Each turn = one search query, top-k chunks, one chat completion. Fast, simple, but limited for complex or multi-hop questions.

## Agentic retrieval — what Azure AI Search added

Agentic retrieval makes the retrieval step itself smarter:

```text
user question  ─►  Knowledge Agent (LLM)
                   │
                   ├─► decomposes into N parallel sub-queries
                   ├─► runs them against 1+ Knowledge Sources
                   └─► merges & ranks results before returning
```

A **Knowledge Agent** plans queries; **Knowledge Sources** are where the data lives (a Search index, a SharePoint site, the public web, etc.). Together they form a **Knowledge Base**.

This repo already supports agentic retrieval via the `USE_AGENTIC_KNOWLEDGEBASE` flag — see [agentic_retrieval.md](../agentic_retrieval.md). When that flag is on, the backend talks to a Knowledge Base instead of doing a single search query.

## Where Microsoft Foundry IQ fits

**Microsoft Foundry** is the unified platform for building AI applications and agents on Azure. **Foundry IQ** is its managed knowledge layer:

- Create and manage Knowledge Bases from the **Foundry portal** — no code, no Bicep.
- Connect multiple Knowledge Sources (Blob Storage, SharePoint, the web, custom APIs) under one Knowledge Base.
- Built-in document-level security via Entra ID, governance via Microsoft Purview.
- Automatic ingestion: drop new PDFs into Blob Storage, Foundry IQ chunks, embeds and indexes them for you.
- Built on top of Azure AI Search — so any app that already knows how to talk to a Search Knowledge Base (including this one!) works against a Foundry IQ Knowledge Base too.

### One-line summary

> **Foundry IQ is the productized, portal-driven, governed version of an Azure AI Search Knowledge Base.**

## What you're going to do in this workshop

| Lab | What happens to retrieval |
|---|---|
| 1. Deploy classic RAG | Backend talks to one Search index, one query per turn |
| 2. Build Foundry IQ KB | You create a managed Knowledge Base in the Foundry portal over the same PDFs |
| 3. Re-point the app | Two `azd env set` commands → backend now talks to the Foundry IQ KB |
| 4. Compare | Same questions, different retrieval — see the multi-step query plan |

Zero application code changes. That's the point.

---

**Next:** [03-lab-classic-rag.md →](./03-lab-classic-rag.md)
