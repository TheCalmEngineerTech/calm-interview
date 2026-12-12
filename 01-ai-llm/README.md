# 01 · AI & LLM engineering

Questions asked for AI engineer, ML engineer, and "backend engineer who works with LLMs" roles.

Read them **in order**. Each answer uses ideas from the ones before it.

## Part 1: the foundations (ready)

| # | Question | In one line |
|---|---|---|
| 1 | [What is a token?](part-1/01-what-is-a-token.md) | The chunk of text a model actually reads |
| 2 | [How does an LLM actually generate text?](part-1/02-how-an-llm-generates-text.md) | One token at a time, by probability |
| 3 | [What do temperature and top-p do?](part-1/03-temperature-and-top-p.md) | How adventurous the next-token pick is |
| 4 | [What is a context window?](part-1/04-context-window.md) | The model's working memory, measured in tokens |
| 5 | [What are embeddings?](part-1/05-embeddings.md) | Meaning turned into a list of numbers |
| 6 | [What is attention, in simple terms?](part-1/06-attention.md) | Each word looking at the words that matter to it |
| 7 | [Why do LLMs hallucinate?](part-1/07-hallucination.md) | It predicts plausible text, it doesn't check facts |
| 8 | [RAG or fine-tuning: which one, when?](part-1/08-rag-vs-fine-tuning.md) | Knowledge vs behaviour |
| 9 | [What is an AI agent?](part-1/09-ai-agents-and-tool-calling.md) | A model in a loop that can use tools |
| 10 | [How do you evaluate an LLM app?](part-1/10-evaluating-llm-apps.md) | Test sets, graders, and regression checks |

🎥 Video: *AI Engineer Interview Questions, Explained from Zero (Part 1)* on [The Calm Engineer](https://www.youtube.com/@TheCalmEngineerTech).

## Part 2: coming next

- What is a vector database, and how does approximate search work?
- How do you chunk documents for RAG?
- What is a system prompt, and how is it different from a user message?
- What is fine-tuning, LoRA, and why is it cheaper?
- What is quantization?
- What is the KV cache, and why does it make generation faster?
- How do you reduce LLM cost and latency in production?
- What is structured output (JSON mode)?
- What is prompt injection, and how do you defend against it?
- What is RLHF, in simple terms?
