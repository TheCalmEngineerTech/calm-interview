<p align="center">
  <img src="docs/images/banner.png" alt="Calm Interview: tech interview questions, explained from zero" width="100%">
</p>

# Calm Interview

**Tech interview questions, explained from zero, so you understand them instead of memorising them.**

Most interview prep hands you an answer to memorise. Then the interviewer asks *"why?"* or *"what if…?"* and the memorised answer falls apart.

This repo works differently. Every question is explained from the very beginning:

1. **What is actually happening** under the hood, with a picture you can hold in your head.
2. **Real code** you can run, so it stops being abstract.
3. **A shape for your answer, not a script.** Once you understand it, you say it in your own words.

> If you can explain it to a friend who has never heard of it, you can explain it to an interviewer.

Made by [The Calm Engineer](https://www.youtube.com/@TheCalmEngineerTech). Every part has a matching video: 10 questions per part, and each question is also its own Short.

---

## How to answer any question: What · How · Why · Example

Don't memorise sentences. Memorise this **shape**, and fill it with what you understand:

| Step | What you say | Roughly |
|---|---|---|
| **What** | One plain line: what it is | 1 sentence |
| **How** | The mechanism: what actually happens, step by step | 2–3 sentences |
| **Why** | Why it matters, when you'd use it, the trade-off | 1–2 sentences |
| **Example** | A real case, ideally from your own work or a project | 1–2 sentences |

That's 30–60 seconds, which is the length interviewers like. Then **stop** and let them ask the follow-up. Full guide: [HOW-TO-ANSWER.md](HOW-TO-ANSWER.md).

---

## Topics

| # | Topic | What's inside | Status |
|---|---|---|---|
| 01 | [AI & LLM engineering](01-ai-llm/) | Tokens, attention, embeddings, RAG, agents, evals | **Part 1 ready (10 questions)** |
| 02 | [Machine learning & deep learning](02-ml-deep-learning/) | Overfitting, gradient descent, backprop, metrics | Coming next |
| 03 | [System design](03-system-design/) | Caching, queues, sharding, URL shortener | Coming soon |
| 04 | [Cloud (AWS / GCP / Azure)](04-cloud/) | Regions, IAM, VPCs, autoscaling, serverless | Coming soon |
| 05 | [Backend basics](05-backend-basics/) | HTTP, DNS, TCP, databases, Docker, Kubernetes | Coming soon |
| 06 | [Hot topics (2026)](06-hot-topics/) | Coding agents, MCP, reasoning models, AI security | Coming soon |

Each topic folder has its own README with the full question list, so you can see what's coming.

---

## How every question is laid out

Every question file follows the same layout, so you always know where to look:

| Section | What it gives you |
|---|---|
| **Why they ask this** | What the interviewer is really testing |
| **Picture it first** | A simple everyday analogy, before any jargon |
| **What is actually happening** | The real mechanism, step by step |
| **See it in code** | A small runnable example |
| **Say it in your own words** | The What · How · Why · Example shape, filled in as a sample |
| **Follow-ups they'll ask** | The next 3–4 questions, with short pointers |
| **Traps** | What weak answers sound like, so you avoid them |
| **Remember it as** | One line to recall the whole idea |

---

## Start here

New to AI? Read the AI & LLM questions **in order**. Each one builds on the last:

1. [What is a token?](01-ai-llm/part-1/01-what-is-a-token.md)
2. [How does an LLM actually generate text?](01-ai-llm/part-1/02-how-an-llm-generates-text.md)
3. [What does temperature do?](01-ai-llm/part-1/03-temperature-and-top-p.md)
4. [What is a context window?](01-ai-llm/part-1/04-context-window.md)
5. [What are embeddings?](01-ai-llm/part-1/05-embeddings.md)
6. [What is attention, in simple terms?](01-ai-llm/part-1/06-attention.md)
7. [Why do LLMs hallucinate?](01-ai-llm/part-1/07-hallucination.md)
8. [RAG or fine-tuning: which one, when?](01-ai-llm/part-1/08-rag-vs-fine-tuning.md)
9. [What is an AI agent?](01-ai-llm/part-1/09-ai-agents-and-tool-calling.md)
10. [How do you evaluate an LLM app?](01-ai-llm/part-1/10-evaluating-llm-apps.md)

---

## Related repos

- [calm-prompts](https://github.com/TheCalmEngineerTech/calm-prompts): 24 prompt templates by use case
- [calm-rag](https://github.com/TheCalmEngineerTech/calm-rag): RAG built from scratch
- [calm-mcp](https://github.com/TheCalmEngineerTech/calm-mcp): an MCP server built from scratch

If this helped you, a ⭐ helps other people find it.

## License

MIT. Use it, share it, study with it.
