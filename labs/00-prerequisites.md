# 00 — Prerequisites

> Complete every section **before** the workshop starts. Quota and access requests can take hours or days to be approved.

## 1. Tools on your laptop

Install the following:

| Tool | Minimum version | Install |
|---|---|---|
| [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd) | latest | `winget install microsoft.azd` / `brew install azd` / `curl -fsSL https://aka.ms/install-azd.sh \| bash` |
| [Azure CLI (`az`)](https://learn.microsoft.com/cli/azure/install-azure-cli) | latest | per OS |
| [Node.js](https://nodejs.org/) | 20.x | per OS |
| [Python](https://www.python.org/downloads/) | 3.10–3.12 | per OS |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | latest | per OS |
| Git | any | per OS |

> **Tip:** the easiest way to get everything is to open this repository in **GitHub Codespaces** or the **VS Code Dev Container**. Both ship with all tools pre-installed. See [localdev.md](./azure-search-openai-demo/docs/localdev.md).

## 2. Azure subscription

You need an Azure subscription where **you** (or your administrator) have:

- **Owner** or (Contributor + User Access Administrator) at the subscription or resource-group level. Foundry IQ needs to grant role assignments.
- Access to a region where **both** Azure AI Foundry and Azure AI Search agentic retrieval are available. We recommend **East US 2** or **Sweden Central** for this workshop. Stick to the recommendation unless your facilitator says otherwise.

## 3. Azure OpenAI / Foundry model quota

In your chosen region, you need quota for the following model deployments:

| Model | Purpose | Suggested TPM quota |
|---|---|---|
| `gpt-4.1-mini` (or `gpt-4o-mini`) | Chat completion + agentic planning | 100 K |
| `text-embedding-3-large` (or `text-embedding-ada-002`) | Document embeddings | 50 K |

Check your quota:

```bash
az login
az cognitiveservices usage list --location eastus2 --output table
```

If you have **zero** quota, [request it](https://learn.microsoft.com/azure/ai-services/openai/how-to/quota) before the workshop.

## 4. Foundry IQ access

Foundry IQ is part of the Microsoft Foundry portal at <https://ai.azure.com>. Sign in with the same account you'll use for deployment, then confirm you can:

1. Open **Microsoft Foundry** → **Create a project** (you don't need to actually create one yet; just confirm the option is available).
2. See the **Knowledge** tab in the left navigation of a project. This is where Foundry IQ Knowledge Bases live.

If either is missing, your tenant likely needs Foundry enabled — talk to your Azure admin.

## 5. Clone the repository

```bash
git clone https://github.com/Azure-Samples/azure-search-openai-demo.git
cd azure-search-openai-demo
```

## 6. Initialise an azd environment

```bash
azd auth login
azd init --environment foundry-iq-workshop
```

When prompted, pick the **East US 2** location (or whichever region the facilitator confirmed).

## 7. Verify

Run this sanity check — it should print versions and exit 0:

```bash
azd version && az --version && node --version && python --version && docker --version
```

You are ready. See you at the workshop! 🎉

---

**Next:** [01-lab-classic-rag.md →](./01-lab-classic-rag.md)
