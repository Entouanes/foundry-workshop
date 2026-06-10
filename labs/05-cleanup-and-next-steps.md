# 99 — Cleanup & next steps

> ⏱ 15 minutes. Don't skip the cleanup — leftover Azure AI Search + Storage resources will quietly accrue cost.

## 1. Tear down the workshop resources

### Delete the Foundry project and Knowledge Base

1. Open <https://ai.azure.com>.
2. Open your **`foundry-iq-workshop`** project.
3. Project settings (gear icon) → **Delete project**. This removes the Knowledge Base, Knowledge Agent, and project-only resources.
4. Confirm by typing the project name.

> The Foundry project did **not** create a new Search service (you used "Use existing" in Lab 2 step 2), so deleting the project leaves your `azd`-provisioned Search service untouched. That gets torn down next.

### Delete the workshop Blob container (optional)

Only needed if you plan to keep the rest of the `azd` deployment running:

```bash
STORAGE_ACCOUNT=<your AZURE_STORAGE_ACCOUNT>
az storage container delete \
  --account-name "$STORAGE_ACCOUNT" \
  --name foundry-iq-workshop \
  --auth-mode login
```

### Delete the whole `azd` deployment

If you don't need the chat app any more, the cleanest option is:

```bash
azd down --purge --force
```

This removes the resource group **and** purges soft-deleted resources (Key Vault, OpenAI) so you can re-deploy later without name collisions.

## 2. Verify nothing is left running

```bash
az resource list \
  --resource-group <your AZURE_RESOURCE_GROUP> \
  --output table
```

Expected: `ResourceGroupNotFound` or an empty table.

## 3. What you just learned

You should now be able to explain, in your own words:

- **Why** Foundry IQ exists: it gives organisations a managed, governed, portal-driven knowledge layer rather than asking every team to build their own retrieval pipeline.
- **How** Foundry IQ relates to Azure AI Search: it's the productized UX on top of Search Knowledge Bases and Knowledge Agents.
- **What** changes in an application when you swap classic RAG for Foundry IQ: ideally, just two environment variables.

## 4. Where to go next

### Deepen your RAG knowledge

- [Repo: `docs/agentic_retrieval.md`](./azure-search-openai-demo/docs/agentic_retrieval.md) — the underlying knob you flipped in Lab 3
- [Repo: `docs/login_and_acl.md`](./azure-search-openai-demo/docs/login_and_acl.md) — turn on Entra-based auth and document-level ACLs
- [Repo: `docs/data_ingestion.md`](./azure-search-openai-demo/docs/data_ingestion.md) — how `prepdocs.py` works under the hood

### Go deeper on Foundry IQ

- [Foundry IQ overview](https://learn.microsoft.com/azure/foundry/agents/concepts/foundry-iq)
- [Foundry IQ FAQ](https://learn.microsoft.com/azure/foundry/agents/concepts/foundry-iq-faq)
- [Agentic retrieval in Azure AI Search](https://learn.microsoft.com/azure/search/search-agentic-retrieval-concept)
- [Create a Blob knowledge source](https://learn.microsoft.com/azure/search/search-knowledge-source-how-to-blob)

### Try the agent angle

This workshop kept the app's frontend exactly as it was. The natural next workshop is to take the same Foundry IQ Knowledge Base and consume it from a **Foundry Agent** instead — so the KB serves both an app and an autonomous agent. See <https://learn.microsoft.com/azure/foundry/agents>.

### Provide feedback

This workshop lives at [`docs/workshop/`](./README.md) in the [`azure-search-openai-demo`](./azure-search-openai-demo/README.md) repository. Issues and PRs welcome.

🎉 Thanks for spending your morning with Microsoft Foundry.
