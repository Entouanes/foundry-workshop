# Lab 1 — Deploy the classic RAG baseline

> ⏱ 45 minutes. Goal: get a working RAG app running in Azure so we have something to compare Foundry IQ against.

By the end of this lab you will have:

- Deployed this repository to Azure with `azd up`.
- Ingested the workshop PDFs into Azure AI Search.
- Asked three benchmark questions and **recorded the answers** so we can compare them after Lab 3.

## 1. Confirm the data folder

From the repo root:

```bash
ls data/init/*.pdf
```

You should see eight PDFs (the same list as in [README.md](./README.md)). If you see PDFs inside `Json_Examples/` or `Multimodal_Examples/`, ignore them — they are not used in this workshop.

> **Why only the root-level PDFs?** Foundry IQ Blob ingestion (Lab 2) will be configured to read from a single Blob container, flat — keeping the file set small and identical between Lab 1 and Lab 2 means our comparisons in Lab 4 are fair.

## 2. Make sure agentic retrieval is OFF for the baseline

```bash
azd env set AZURE_RESOURCE_GROUP <resource_group>
azd env set AZURE_LOCATION <resource_group_location>
azd env set USE_AGENTIC_KNOWLEDGEBASE false
azd env set USE_WEB_SOURCE false
azd env set USE_SHAREPOINT_SOURCE false
```

This guarantees Lab 1 uses **classic** RAG, so the contrast with Lab 3 is meaningful.

## 3. Deploy

```bash
azd up
```

This will:

- Provision Azure resources (Search, Storage, OpenAI, App Service or Container App).
- Build and deploy the frontend + backend.
- Run [`scripts/prepdocs.sh`](./azure-search-openai-demo/scripts/prepdocs.sh) to upload PDFs, chunk them, generate embeddings, and populate the Search index.

Expect **15–25 minutes** the first time.

> **Facilitator note:** while `azd up` runs, walk attendees through [`app/backend/approaches/chatreadretrieveread.py`](./azure-search-openai-demo/app/backend/approaches/chatreadretrieveread.py) — show the single `search_client.search()` call that defines classic RAG.

## 4. Open the app

When `azd up` finishes it prints an `Endpoint` URL. Open it in your browser.

Click **"Chat"** in the left navigation.

## 5. Run the three benchmark questions

Ask **exactly** these three questions in a fresh chat session and record the answer text somewhere you can find it later (a sticky note, a Markdown file, anywhere):

| # | Question | Why we picked it |
|---|---|---|
| Q1 | *What was Valora's total revenue in 2021?* | **Single-fact lookup.** Classic RAG handles this well — answers should be near-identical between the two systems. |
| Q2 | *How did Valora's profitability compare between 2020 and 2021, and what were the key factors behind the change?* | **Multi-document comparison.** Needs information from two annual reports. Classic RAG may only surface one year's data. |
| Q3 | *Based on the Valora 2020 and 2021 annual reports, how did the company's strategy evolve year over year?* | **Multi-hop reasoning across years.** This is the question where agentic retrieval (Lab 3) should shine. |

**Save the answer to each** — exact wording matters for the comparison in Lab 4. A screenshot is fine.

## 6. Inspect a thought process (optional)

Click the 💡 lightbulb icon on any answer. Note that for classic RAG, the **"Thought process"** panel shows a *single* search query. Remember this — it changes dramatically in Lab 3.

## 7. Note the names you will reuse

Run:

```bash
azd env get-values | grep -E "AZURE_SEARCH_SERVICE|AZURE_STORAGE_ACCOUNT|AZURE_RESOURCE_GROUP|AZURE_LOCATION"
```

Copy the four values to a scratch pad. You will need them in Lab 2 when you connect the Foundry portal to this Search service.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `azd up` fails with "quota" error | See [00-prerequisites.md](./00-prerequisites.md) §3 — you need OpenAI quota in your region |
| App returns "no results" | Re-run ingestion: `./scripts/prepdocs.sh` from the repo root |
| Deployment hangs >30 min | Cancel, run `azd provision` and `azd deploy` separately |

---

✅ **Done?** You should have a working chat app and the answers to Q1–Q3 saved somewhere.

**Next:** [02-lab-create-knowledge-base.md →](./02-lab-create-knowledge-base.md)
