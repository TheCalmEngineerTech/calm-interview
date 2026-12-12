# How to answer any interview question

## Why memorised answers fail

A memorised answer works until the first follow-up. The interviewer says *"why?"*, *"what happens if…?"* or *"how would you do that in production?"*, and there is nothing behind the sentence.

Interviewers know this. That's why the follow-up is where they actually decide.

So the goal of this repo is simple: **understand the mechanism once, and you can answer any version of the question.**

## The shape: What · How · Why · Example

| Step | Say | Example (Q: "What is a token?") |
|---|---|---|
| **What** | One plain line | "A token is the small chunk of text a language model actually reads and writes, often a word or part of a word." |
| **How** | What actually happens | "Before the model sees your text, a tokenizer splits it into these chunks and turns each one into a number. The model only ever works with those numbers." |
| **Why** | Why it matters / trade-off | "It matters because everything is measured in tokens: the price, the speed and the context limit." |
| **Example** | A real case | "When I built a chatbot, long PDFs hit the context limit, so I chunked them and only sent the relevant parts." |

Then **stop talking**. A crisp 40-second answer followed by a good follow-up discussion beats a 3-minute monologue.

## Five habits that make you sound senior

1. **Start simple, then go deep.** Give the one-line version first. Go deeper only if they lean in.
2. **Say the trade-off.** "It depends" is weak. "It depends on X: if X, I'd do A, otherwise B" is strong.
3. **Use your own example.** A small real example beats a perfect textbook one.
4. **Say "I don't know, but here's how I'd reason about it."** Guessing confidently is worse than reasoning out loud.
5. **Draw it.** If there's a whiteboard, draw boxes and arrows. It slows you down and shows structure.

## If you blank

Say: *"Let me think about what has to happen step by step."* Then walk through the mechanism from the beginning. Because this repo teaches mechanisms, walking through it out loud usually brings the answer back.
