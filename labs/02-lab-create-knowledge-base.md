# Lab 2 — Create a Foundry IQ Knowledge Base

> ⏱ 60 minutes. Goal: build a managed Knowledge Base in the Microsoft Foundry portal — no code — over the same PDFs Lab 1 ingested.

By the end of this lab you will have:

- A **Microsoft Foundry project** connected to the Azure AI Search service that `azd` provisioned in Lab 1.
- A **Blob container** in your existing storage account holding the eight workshop PDFs.
- A **Foundry IQ Knowledge Base** that ingests those PDFs and can answer questions in the Foundry playground.

> ⚠ **Single highest-risk lab.** Read each step carefully — small portal naming choices in Lab 2 must be reused verbatim in Lab 3.

## 1. Open the Microsoft Foundry portal

Browse to <https://ai.azure.com> and sign in with the **same Azure account** you used for `azd up`.

## 2. Create a project

1. Click **+ Create new** → **Project**.
2. Give it a name: **`foundry-iq-workshop`**.
3. **Resource group:** select the one from Lab 1 step 7 (`AZURE_RESOURCE_GROUP`).
4. **Region:** match `AZURE_LOCATION` from Lab 1 (e.g., `eastus2`).
5. Under **Advanced / Connected resources**, click **Use existing** for Azure AI Search and pick the service whose name matches `AZURE_SEARCH_SERVICE` from Lab 1.
6. Click **Create**. Wait ~2 minutes for the project to be ready.

> **Why "Use existing"?** Connecting Foundry to the same Search service that the repo already provisioned means: ① the app's managed identity already has RBAC on it, and ② in Lab 3 we only have to change a single env var.
>
> **Facilitator note:** if a learner accidentally lets Foundry provision a *new* Search service, they will need to grant their app's managed identity `Search Index Data Reader` + `Search Service Contributor` on the new service before Lab 3 will work. Catch this early.

## 3. Upload the workshop PDFs to Blob Storage

Foundry IQ's Blob knowledge source needs the PDFs sitting in a Blob container. We'll create a new one inside the storage account `azd` already provisioned.

From a terminal (replace the variables with values from Lab 1 step 7):

```bash
# Set the values from Lab 1
STORAGE_ACCOUNT=<your AZURE_STORAGE_ACCOUNT>

# Create a container dedicated to the Foundry IQ workshop
az storage container create \
  --account-name "$STORAGE_ACCOUNT" \
  --name foundry-iq-workshop \
  --auth-mode login

# Upload only the eight root-level PDFs (NOT the subfolders)
for pdf in data/init/*.pdf; do
  az storage blob upload \
    --account-name "$STORAGE_ACCOUNT" \
    --container-name foundry-iq-workshop \
    --file "$pdf" \
    --name "$(basename "$pdf")" \
    --auth-mode login \
    --overwrite
done
```

Verify in the [Azure portal](https://portal.azure.com) → your storage account → **Containers** → `foundry-iq-workshop`. You should see exactly **eight PDFs**, no folders.

## 4. Create the Foundry IQ Knowledge Base

### First, how does Foundry IQ use your Search service?

Before you click anything, it's worth pausing on what's actually happening behind the scenes — it'll make the next steps (and a common error) much easier to understand.

When you chose **"Use existing"** for Azure AI Search back in step 2, you connected your Foundry project to that one search service. From here on, Foundry IQ treats it as the **backing store** for everything knowledge-related. It doesn't spin up a hidden search backend of its own — it uses *yours*. So when you create a Knowledge Base, Foundry IQ provisions the real objects right on that connected service:

- an **index** (your chunked + embedded PDFs),
- a **knowledge source** (the pointer to where the data came from), and
- a **knowledge agent** (the thing that runs the multi-query retrieval).

Later, when an app or agent *queries* the KB, the request goes straight to that same search service.

The part that trips people up is that there are **two separate trust hops**, and each one needs its own role on a *different* resource:

```mermaid
flowchart LR
    A[Agent / app] -->|query the KB<br/>needs Search Index Data Reader| S[Azure AI Search]
    S -->|ingest the PDFs<br/>needs Storage Blob Data Reader| B[Blob container]
```

1. **Ingestion hop** — to *build* the index, Foundry's identity reads your PDFs out of Blob storage. That's the `Storage Blob Data Reader` role you'll grant in a moment.
2. **Query hop** — to *call* the finished KB (especially from an agent), the identity reads from the search index. That's a `Search Index Data Reader` role on the search service.

Both hops use the **same Foundry project managed identity**, but they're roles on different resources — so granting one doesn't cover the other. We'll set up both below.

Back in the Foundry portal (<https://ai.azure.com>):

1. Open your **`foundry-iq-workshop`** project.
2. In the left nav, click **Knowledge** → **+ New knowledge base**.
3. **Name:** `foundry-iq-workshop-kb` — **use this exact name**; you'll set it as an env var in Lab 3.
4. **Description:** *Workshop KB over Northwind / Valora / employee handbook PDFs.*
5. Click **Next**.

### Add a Blob knowledge source

1. **+ Add knowledge source** → **Azure Blob Storage**.
2. **Source name:** `workshop-pdfs`.
3. **Storage account:** your `AZURE_STORAGE_ACCOUNT`.
4. **Container:** `foundry-iq-workshop`.
5. **Authentication:** *Managed identity* (Foundry uses its system-assigned identity, which we'll authorize in the next step).
6. **Embedding model:** use the project default (`text-embedding-3-large` or `text-embedding-ada-002`).
7. **Chunking:** leave defaults.
8. Click **Create**.

### Grant the Foundry identity read access on the container (ingestion hop)

In the Azure portal:

1. Go to the storage account → **Access control (IAM)** → **+ Add role assignment**.
2. Role: **Storage Blob Data Reader**.
3. Members → Managed identity → select the **Foundry project** identity.
4. **Review + assign**.

### Grant the Foundry identity read access on the Search service (query hop)

This step is what makes the **agent scenario** work. If you plan to use the Knowledge Base as a **tool inside an agent** (the playground will call it over an MCP endpoint), the agent authenticates as the **same Foundry project managed identity** — and that identity needs to read the search index. Without this role, the agent fails with a `401 (Unauthorized)` the moment it tries to call the KB.

> **Note:** testing the KB *directly* in its own playground (step 5) may work without this role, but the agent-as-tool scenario always needs it. Grant it now so you don't get blocked later.

The quickest way is to reuse the exact identity you just authorized on storage. From a terminal:

```bash
SEARCH_SERVICE=<your AZURE_SEARCH_SERVICE>
RG=$(az resource list --name "$SEARCH_SERVICE" --query "[0].resourceGroup" -o tsv)
SEARCH_ID=$(az search service show --name "$SEARCH_SERVICE" --resource-group "$RG" --query id -o tsv)

# Read back the identity you gave Storage Blob Data Reader above
STORAGE_ID=$(az storage account show --name "$STORAGE_ACCOUNT" --resource-group "$RESOURCE_GROUP" --query id -o tsv)
FOUNDRY_PRINCIPAL_ID=$(az role assignment list --scope "$STORAGE_ID" \
  --query "[?roleDefinitionName=='Storage Blob Data Reader'].principalId | [0]" -o tsv)

# Grant Search Index Data Reader on the search service
az role assignment create \
  --assignee-object-id "$FOUNDRY_PRINCIPAL_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Search Index Data Reader" \
  --scope "$SEARCH_ID"
```

Prefer the portal? Go to the **search service** → **Access control (IAM)** → **+ Add role assignment** → role **Search Index Data Reader** → Members → Managed identity → select the **Foundry project** identity → **Review + assign**.

### Configure the agent

1. **Default model:** `gpt-4.1-mini` (or whichever chat model is deployed in your project).
2. **Reasoning effort:** `low`. (Beginners — keeps cost and latency reasonable. Production you might raise to `medium`.)
3. **Web source / SharePoint source:** leave OFF for this workshop.
4. Click **Create**.

Foundry IQ will now provision the underlying Knowledge Agent + Knowledge Source on your Azure AI Search service. **Wait until status = Ready.** Budget **up to ~20 minutes** here — not just for the eight PDFs to be ingested, but because the RBAC role assignments you just made can take several minutes to propagate before the KB (and any agent calling it) can read the index. If something fails immediately, it's often worth waiting and retrying before you start debugging.

## 5. Test it in the playground

1. In your KB's page, click **Open in playground**.
2. Ask the **same Q1 / Q2 / Q3** from Lab 1.
3. Notice that the playground shows a **multi-query plan** for Q2 and Q3 — Foundry IQ broke each question into several sub-queries that ran in parallel.

You don't need to copy these answers anywhere; the real comparison happens in Lab 4 inside the chat app.

> **Hit a `401` when using the KB as an agent tool?** If the playground shows something like
> `tool_user_error: Authentication failed when connecting to the MCP server: https://<your-search>.search.windows.net/knowledgebases/foundry-iq-workshop-kb/mcp ... 401 (Unauthorized)`,
> the agent's identity is missing the **query hop** role. Go back and grant **Search Index Data Reader** on the search service (see step 4), then wait up to ~20 minutes for RBAC to propagate before retrying.

## 6. Note the KB name

Confirm the exact name of your Knowledge Base — you'll paste it verbatim in Lab 3.

```text
foundry-iq-workshop-kb
```

---

✅ **Done?** You should have a Foundry IQ KB in **Ready** state and have tested it in the playground.

**Next:** [03-lab-point-app-at-foundry.md →](./03-lab-point-app-at-foundry.md)
