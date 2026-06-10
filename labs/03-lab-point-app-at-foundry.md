# Lab 3 — Point the app at Foundry IQ

> ⏱ 30 minutes. Goal: re-point the app you deployed in Lab 1 at the Foundry IQ Knowledge Base you built in Lab 2 — by setting **two** `azd` environment variables and redeploying. No code changes.

By the end of this lab you will have:

- Set `USE_AGENTIC_KNOWLEDGEBASE=true` and `AZURE_SEARCH_KNOWLEDGEBASE_NAME=foundry-iq-workshop-kb`.
- Run `azd deploy` to push the new settings to your running app.
- Verified the chat UI is now answering using Foundry IQ.

## 1. Why this works without code edits

The backend in this repo already knows how to talk to an Azure AI Search Knowledge Base via the [`KnowledgeBaseRetrievalClient`](./azure-search-openai-demo/app/backend/app.py) — that's the same primitive Foundry IQ uses under the hood. Setting the two env vars is the entire change:

| Variable | Effect |
|---|---|
| `USE_AGENTIC_KNOWLEDGEBASE=true` | Backend uses the Knowledge Base code path instead of single-shot search |
| `AZURE_SEARCH_KNOWLEDGEBASE_NAME=foundry-iq-workshop-kb` | Tells the backend **which** Knowledge Base on the Search service to call |

Because the Foundry IQ KB lives on the **same Search service** the repo already uses (Lab 2 step 2 — "Use existing"), `AZURE_SEARCH_SERVICE` does not change and RBAC is already correct.

## 2. Apply the two settings

From the repo root:

```bash
azd env set USE_AGENTIC_KNOWLEDGEBASE true
azd env set AZURE_SEARCH_KNOWLEDGEBASE_NAME foundry-iq-workshop-kb
```

Confirm:

```bash
azd env get-values | grep -E "USE_AGENTIC_KNOWLEDGEBASE|AZURE_SEARCH_KNOWLEDGEBASE_NAME"
```

Expected output:

```text
AZURE_SEARCH_KNOWLEDGEBASE_NAME="foundry-iq-workshop-kb"
USE_AGENTIC_KNOWLEDGEBASE="true"
```

## 3. Redeploy the app

You only changed application settings — no infrastructure. So you can run **just**:

```bash
azd deploy
```

Expect **3–5 minutes**.

> **Facilitator note:** beginners often reflexively run `azd up`. Discourage that here — it kicks off a full provision pass and will try to create a *second* Knowledge Base via the post-provision script, which is confusing. `azd deploy` is enough.

## 4. Verify

1. Open the same app URL from Lab 1.
2. Start a **fresh** chat session (refresh, or click "New chat").
3. Ask any question. The answer should arrive normally.
4. Click the 💡 lightbulb on the answer.
5. In the **Thought process** panel you should now see:
   - A `query_plan` array with **multiple** sub-queries.
   - Token usage for the Knowledge Agent's planning step.

If the Thought process shows the old single-query format, the deploy hasn't completed — wait a minute and retry.

## 5. Sanity checks

| Symptom | Likely cause | Fix |
|---|---|---|
| 500 error on first question | Backend can't find the KB | Check the KB name spelling in `azd env get-values` |
| "Forbidden" in logs | Managed identity missing role on Search | Lab 2 step 2 — you let Foundry create a *new* Search service. Either delete the new project and start Lab 2 over with "Use existing", or grant the app's identity `Search Index Data Reader` + `Search Service Contributor` on the new Search service |
| Answers reference no sources | KB still ingesting | Foundry portal → your KB → check **Source status** |

---

✅ **Done?** Your app is now powered by Foundry IQ. Time to compare.

**Next:** [04-lab-compare-results.md →](./04-lab-compare-results.md)
