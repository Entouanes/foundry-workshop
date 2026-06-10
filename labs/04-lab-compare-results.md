# Lab 4 — Compare classic RAG vs. Foundry IQ

> ⏱ 30 minutes. Goal: re-run the three benchmark questions from Lab 1 against the Foundry-IQ-powered app from Lab 3, and discuss the differences.

By the end of this lab you will have:

- Side-by-side answers (classic vs. Foundry IQ) for Q1, Q2, Q3.
- A clear sense of when agentic retrieval helps — and when it doesn't.

## 1. Re-run the three benchmark questions

In a **fresh** chat session in the now-Foundry-IQ-powered app, ask the same three questions from Lab 1:

| # | Question |
|---|---|
| Q1 | *What was Valora's total revenue in 2021?* |
| Q2 | *How did Valora's profitability compare between 2020 and 2021, and what were the key factors behind the change?* |
| Q3 | *Based on the Valora 2020 and 2021 annual reports, how did the company's strategy evolve year over year?* |

Capture the answer to each, plus a screenshot of the **Thought process** panel.

## 2. Score the comparison

Fill in this table from your saved Lab 1 answers and your fresh Lab 4 answers:

| # | Classic answer quality | Foundry IQ answer quality | Notes |
|---|---|---|---|
| Q1 | | | Expect both to be good — single-year fact |
| Q2 | | | Expect Foundry IQ to draw from both annual reports; classic may only surface one year |
| Q3 | | | Expect Foundry IQ to weave 2020 + 2021 reports; classic may miss one |

Quality rubric (subjective, that's fine):

- ✅ Fully answered, correctly cited
- 🟡 Partially answered or under-cited
- ❌ Missed key information

## 3. Inspect the query plans

Open the **Thought process** panel on Q3's answer in **both** versions of the app (you can keep the Lab 1 deployment open in a separate browser tab if you saved its URL):

- **Classic RAG** Q3 thought process: a single search query, top-k chunks.
- **Foundry IQ** Q3 thought process: a **plan** with several sub-queries (e.g., "Valora 2020 strategy", "Valora 2021 strategy", "Valora year-over-year changes"), each with its own results.

Notice the **token usage** field — Foundry IQ uses the planning model in addition to the chat model, which costs more per turn. That's the trade-off: better recall on complex questions, higher per-turn cost.

## 4. Discussion prompts

Spend the remaining time discussing as a group (or with your facilitator):

1. **Which class of question benefited most from Foundry IQ?** What does that tell you about when to enable agentic retrieval in production?
2. **What did you *not* have to do** to switch from classic to Foundry IQ? (Hint: no code, no Bicep, no rebuild.)
3. If you added a **SharePoint** knowledge source to the same Foundry IQ KB tomorrow, what would you have to change in this application? (Answer: `azd env set USE_SHAREPOINT_SOURCE true`, then `azd deploy` — and that's it.)
4. Where would **Microsoft Purview** and **Entra ID document-level security** fit into this picture?

> **Facilitator note:** Q3 sometimes produces near-identical answers if the underlying ranking happens to pull both Valora PDFs into the single classic query. If that happens, point attendees at the *query plan itself* — that's the more reliable demonstration of what agentic retrieval is doing.

## 5. Save your work

Take a screenshot of your scored comparison table. You'll want it as a souvenir, and it makes great fodder when you go pitch Foundry IQ to your team next week.

---

✅ **Done?** You've completed the workshop's hands-on portion.

**Next:** [05-cleanup-and-next-steps.md →](./05-cleanup-and-next-steps.md)
