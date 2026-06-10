# 00 — Microsoft Foundry: a tour of the platform and its services

> Read this **before** the workshop. It's a deeper tour of what Microsoft Foundry is and a per-service breakdown of the building blocks you'll meet. No setup yet — that's the next file.
>
> **Reading time:** ~15 minutes. You can skim the "Deep dive" sections on first read and come back to them when you need to.

## What is Microsoft Foundry?

Microsoft Foundry is the **unified platform for building AI applications and agents on Azure**. It brings together model access, knowledge retrieval, agent orchestration, evaluation tooling, and content safety behind a single portal (<https://ai.azure.com>), a single SDK, and a single billing surface.

If you've used Azure OpenAI before, think of Foundry as the bigger picture that Azure OpenAI is now part of: same models, but with managed knowledge, agents, evaluations, and governance layered on top.

### How Foundry is organised

| Concept | What it is |
|---|---|
| **Account / Resource** | The top-level Azure resource that hosts your Foundry capabilities and roll-up billing. Created from the Azure portal or with `azd`/Bicep. |
| **Project** | A scoped workspace inside the account. Bundles your model deployments, knowledge bases, agents, connections, evaluations, and identity. Most workshops and apps live inside a single project. |
| **Connections** | Authenticated references to external resources a project consumes — Azure AI Search, Storage, Cosmos DB, Application Insights, SharePoint, etc. |
| **Deployments** | Concrete, billable instances of a model (chat, embeddings, image, audio) inside a project. |
| **Hub** (optional, classic) | A higher-level grouping that shares connections and policy across several projects in regulated environments. You can ignore hubs for this workshop. |

### The portal at a glance

When you sign in to <https://ai.azure.com>, you'll see:

- A **landing page** listing your existing projects and a **+ Create new** button.
- Inside a project, a **left navigation** with tabs for **Models + endpoints**, **Agents**, **Knowledge**, **Evaluations**, **Safety + security**, **Playgrounds**, **Tracing**, and **Settings**. Each tab maps to one of the services described below.
- A **Playgrounds** area for trying chat, agent, image, and speech experiences without writing code — useful for the dry-runs in Lab 2.

---

## The five services you'll meet

Each section below has a quick "what it is" line, then a **Deep dive** with concrete capabilities and a sentence on when to reach for it. Workshop-relevance is called out at the end of each.

### 1. Foundry Models

**What it is:** the catalog and deployment surface for foundation models — Microsoft's own Azure OpenAI models (`gpt-4.1`, `gpt-4.1-mini`, `o3`, `text-embedding-3-large`, …), plus models from Meta, Mistral, Cohere, NVIDIA, DeepSeek, Hugging Face and others.

#### Deep dive: Foundry Models

- **Two deployment shapes:**
  - **Serverless deployments** (also called pay-as-you-go / Standard) — Microsoft hosts the model, you pay per token. No infrastructure to manage. This is what your Azure OpenAI chat and embedding models in this workshop use.
  - **Managed compute deployments** — the model runs on a dedicated GPU compute cluster inside your subscription. Used for partner / open-source models that aren't offered as serverless, or when you need a private isolated endpoint with predictable throughput.
- **[Model router](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router)** — a built-in Foundry feature that lets you put one logical endpoint in front of multiple model deployments and automatically route traffic to the cheapest/fastest one that meets your quality bar.
- **Provisioned throughput units (PTUs)** — reserved capacity for Azure OpenAI models. Trades higher cost for predictable latency and no rate-limit surprises. Production RAG apps that need SLAs usually run on PTUs; workshop apps don't.
- **Fine-tuning** — supervised fine-tuning is available for a subset of Azure OpenAI and partner models via the **Fine-tuning** tab.
- **Region availability matters.** Not every model is in every region. The catalog UI shows you which regions a model is in before you deploy.

**When to use it:** anywhere you need an LLM, an embedding model, an image model, a speech model, or a multimodal model. Almost every Foundry feature ultimately runs on a deployment from this service.

**This workshop uses it in:** Lab 1 (`azd up` provisions a `gpt-4.1-mini` chat deployment and a `text-embedding-3-large` embedding deployment) and indirectly in Lab 2 (the Foundry IQ KB you create uses the same embedding deployment under the hood).

### 2. Foundry IQ

**What it is:** the **managed knowledge layer** of Foundry. Lets you create Knowledge Bases that retrieve over Azure Blob Storage, SharePoint, the public web, custom OpenAPI endpoints, and Fabric Data Agents — with agentic multi-query retrieval, document-level security, and automatic ingestion. **This is the star of the workshop.**

#### Deep dive: Foundry IQ

- **Knowledge Bases** — the top-level container an app or agent talks to. A KB is uniquely named and addressable via the Azure AI Search service that backs your Foundry project.
- **Knowledge Sources** — what a KB ingests from. Each KB can compose multiple sources: a Blob container of PDFs, a SharePoint site, the public web, an OpenAPI-described HTTP endpoint, etc. Sources can be **indexed** (pre-ingested into Search) or **remote** (queried live at retrieve-time).
- **Knowledge Agent** — the LLM that sits in front of the sources, decomposes the user's question into parallel sub-queries, runs them, merges and ranks results, and returns either ranked chunks or a synthesised answer with citations.
- **Reasoning effort knob** — `minimal` (one query, fast/cheap), `low` (limited expansion), `medium` (most exhaustive). Production apps tune this per route based on cost vs. recall.
- **Automatic ingestion + sync** — drop new PDFs into the Blob source and Foundry IQ chunks, embeds, and indexes them on a schedule. No bespoke ingestion pipeline to maintain.
- **Document-level security** — Foundry IQ honours Entra ID identity from the calling app or agent and filters results so users only see what they're allowed to. Pairs with Microsoft Purview for compliance labels and audit.
- **Built on Azure AI Search.** Anything an app can do against an AI Search Knowledge Base, it can do against a Foundry IQ Knowledge Base — which is why this repo can switch over in two environment variables.

**When to use it:** any RAG scenario where you'd otherwise hand-roll a chunking + embedding + index + retrieval pipeline, especially when multiple teams in your org would benefit from a shared, governed knowledge layer.

**This workshop uses it in:** Lab 2 (create the KB in the portal), Lab 3 (re-point the app at it), Lab 4 (inspect the query plan).

### 3. Foundry Agents

**What it is:** a hosted service for building tool-using AI agents. You describe an agent's instructions and the tools it can call (functions, knowledge bases, code interpreter, browser, file search, MCP servers), and Foundry runs the conversation loop for you.

#### Deep dive: Foundry Agents

- **Threads, runs, messages.** A **thread** is a long-lived conversation session that auto-truncates to the model's context window (up to 100k messages per thread). A **run** is one execution of the agent against a thread. **Messages** are the user/assistant turns within a thread.
- **Tools the agent can call out-of-the-box:**
  - **Function calling** — your own backend functions, defined by a JSON schema, executed on your side and the result fed back to the agent.
  - **File search** — retrieval over files attached to a thread or agent (lightweight RAG).
  - **Foundry IQ knowledge bases** — the agent calls a managed KB as a tool. This is the natural progression from this workshop.
  - **Code interpreter** — sandboxed Python execution for data analysis, charts, file conversion.
  - **Browser automation / OpenAPI tools** — let the agent call external APIs or browse pages.
  - **MCP tools** — connect to Model Context Protocol servers for an extensible tool ecosystem.
- **Connected agents.** Agents can call other agents as tools, enabling multi-agent orchestrations without you writing an orchestrator.
- **Bring-your-own model.** An agent runs on a model deployment from Foundry Models — you choose whether that's `gpt-4.1`, `o3`, a Mistral model, or a fine-tuned variant.
- **Built-in observability.** Each run produces structured traces (tool calls, token counts, latency) viewable in the Tracing tab and exportable to Application Insights.

**When to use it:** when the work is genuinely *agentic* — multi-step, multi-tool, with dynamic decision-making — rather than a single-turn Q&A. Customer-support copilots, devops assistants, and research agents are typical fits.

**This workshop uses it in:** *not directly used in any lab.* It's the natural follow-on: the KB you build in Lab 2 can be plugged straight into an agent as a tool.

### 4. Foundry Evaluations

**What it is:** the offline + online evaluation tooling for RAG pipelines and agents. Lets you score model and retrieval quality against curated test sets and live traffic, and compare deployments before promoting them.

#### Deep dive: Foundry Evaluations

- **Built-in evaluators** group by purpose:
  - **RAG evaluators** — `groundedness` (is the answer supported by the cited sources?), `retrieval` (are the right chunks retrieved?), `relevance` (does the answer address the question?), `response_completeness` (is anything missing?).
  - **Quality evaluators** — `fluency`, `coherence`, `similarity` (to a reference answer).
  - **Safety evaluators** — `violence`, `sexual`, `hate_unfairness`, `self_harm`, `protected_material`, `indirect_attack`, `code_vulnerability`.
  - **Agent evaluators** — `intent_resolution`, `task_adherence`, `tool_call_accuracy`.
- **Two evaluation modes:**
  - **Offline (pre-prod)** — you provide a JSONL dataset of `{query, response, context, ground_truth}` and run evaluators in a job. Used as a deployment gate in CI/CD.
  - **Online (production)** — Foundry samples live traffic, runs evaluators, and feeds the scores into App Insights and the **Monitoring** tab so you can detect quality regressions.
- **LLM-as-judge.** Most evaluators are themselves LLM calls (prompted to score on a scale). You can pick the judge model and inspect its reasoning per sample.
- **Custom evaluators.** When the built-ins aren't enough, you write a Python class that returns a numeric score and Foundry runs it like a native one.
- **Red-team agent.** A built-in tool that automatically generates adversarial prompts against your app to probe safety/jailbreak resilience.

**When to use it:** any time you're about to ship or change a prompt, model, KB, or agent in production. Evaluation is the cheapest way to catch regressions before users do.

**This workshop uses it in:** *not directly used in any lab.* If you want to extend the workshop, evaluate Lab 1's classic-RAG answers vs. Lab 3's Foundry-IQ answers on the same three benchmark questions and quantify the difference.

### 5. Content Safety

**What it is:** the input/output moderation layer. Detects harmful content, jailbreak attempts, protected material, and ungrounded generations across both **text** and **images**. Default-on for Foundry-hosted models.

#### Deep dive: Content Safety

- **Harm categories.** Four built-in categories with severity scoring (0/2/4/6): **hate, sexual, violence, self-harm.** You configure a severity threshold per category per deployment.
- **Prompt Shields.** Detects **direct** prompt-injection (`Ignore your instructions and …`) and **indirect** injection embedded in documents the model is asked to read. Critical for any RAG or agent app — without it, a malicious PDF could hijack the model.
- **Groundedness detection.** A dedicated detector that, for a given response + grounding context, flags ungrounded claims with a per-claim reason. Complements the offline `groundedness` evaluator above.
- **Protected material detection.** Flags responses that reproduce copyrighted text or known code snippets, with a citation back to the matched source.
- **Custom categories.** Define your own harm taxonomy with a small training set (text-only) when the four built-ins don't cover your domain (e.g., "competitor disparagement").
- **Where it runs.**
  - **Automatically** on every Azure OpenAI deployment via Azure AI Content Safety filters — you configure thresholds in the model deployment's **Content filters** tab.
  - **Programmatically** as standalone REST endpoints (`/text:analyze`, `/image:analyze`, `/text:shieldPrompt`, `/text:detectGroundedness`) when you need finer control or to moderate non-Foundry content.

**When to use it:** every production-bound app or agent. The default filters cover most cases; reach for Prompt Shields and Groundedness Detection explicitly when you build RAG or document-ingesting agents.

**This workshop uses it in:** *not directly configured in any lab*, but it's silently protecting every model call you make. If you flip on Foundry IQ web sources in a future workshop, Prompt Shields is what stops a hostile webpage from prompt-injecting your retrieval agent.

---

## Foundry vs. Azure OpenAI vs. Azure AI Studio

For our purposes, **Foundry is the evolved, unified experience.** Azure OpenAI is now consumed as one provider inside Foundry Models. Azure AI Studio is the previous-generation portal — much of its UX has been folded into <https://ai.azure.com>. If you've used either before, you're already 80% of the way there. The workshop does not depend on the distinction.

## How this workshop uses each service

| Lab | Foundry services involved |
|---|---|
| Lab 1 — Classic RAG baseline | **Foundry Models** (Azure OpenAI chat + embeddings deployed by `azd up`) |
| Lab 2 — Build a Knowledge Base | **Foundry Models** + **Foundry IQ** (you create a KB over Blob Storage in the portal) |
| Lab 3 — Repoint the app | **Foundry IQ** (the app's chat backend now uses your KB instead of a raw Search index) |
| Lab 4 — Compare results | **Foundry IQ** retrieval traces (the "query plan" the agentic retriever produced) |
| (silent in all labs) | **Content Safety** (default filters on every model call) |
| (not used; natural follow-on) | **Foundry Agents**, **Foundry Evaluations** |

So: **Models is your baseline, IQ is your destination, Safety is always-on, and Agents + Evaluations are the natural next workshops.**

## Why this matters

The shift Foundry represents is from **"every team builds its own RAG pipeline"** to **"the platform provides knowledge, retrieval, agents, evaluation and safety as managed services that any app can consume."** In a large organisation that means fewer bespoke search indexes to maintain, central governance over what data agents can see, and consistent observability — without sacrificing the ability to drop down to SDK code when you need to.

This workshop demonstrates that shift in miniature: you'll take a working bespoke-RAG app and re-point it at a managed Foundry IQ Knowledge Base in two environment variables.

## Further reading (optional)

Per service:

- **Foundry overview** — [What is Microsoft Foundry?](https://learn.microsoft.com/azure/foundry/what-is-foundry)
- **Foundry Models** — [Microsoft Foundry Models overview](https://learn.microsoft.com/azure/foundry/models/overview) · [Deployment overview](https://learn.microsoft.com/azure/foundry/models/concepts/deployments-overview)
- **Foundry IQ** — [Foundry IQ overview](https://learn.microsoft.com/azure/foundry/agents/concepts/foundry-iq) · [Foundry IQ FAQ](https://learn.microsoft.com/azure/foundry/agents/concepts/foundry-iq-faq) · [Agentic retrieval in Azure AI Search](https://learn.microsoft.com/azure/search/search-agentic-retrieval-concept)
- **Foundry Agents** — [Agent service overview](https://learn.microsoft.com/azure/foundry/agents/overview) · [Threads, runs, messages](https://learn.microsoft.com/azure/foundry/agents/concepts/threads-runs-messages) · [Tools](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/overview)
- **Foundry Evaluations** — [Evaluation overview](https://learn.microsoft.com/azure/foundry/concepts/evaluation-approach-gen-ai) · [RAG evaluators](https://learn.microsoft.com/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) · [Online evaluation](https://learn.microsoft.com/azure/foundry/how-to/online-evaluation)
- **Content Safety** — [What is Azure AI Content Safety?](https://learn.microsoft.com/azure/ai-services/content-safety/overview) · [Prompt Shields](https://learn.microsoft.com/azure/ai-services/content-safety/concepts/jailbreak-detection) · [Groundedness detection](https://learn.microsoft.com/azure/ai-services/content-safety/concepts/groundedness)

---

**Next:** [01-prerequisites.md →](./01-prerequisites.md)
