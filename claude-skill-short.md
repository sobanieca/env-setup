---
name: short
description: Give a short answer, one or two sentences, to a question. Use only when the user types /short.
argument-hint: "[question]"
disable-model-invocation: true
---

Question: $ARGUMENTS

If the line above has a question, answer that question. If it is empty, answer the last question that the user asked in this conversation before `/short`.

Rules for the answer:

- Use one or two sentences of plain text. Do not use headers, lists, tables or code blocks, unless the answer itself is a command or a code fragment.
- Start with the answer. Do not repeat the question, add an introduction, or add a summary.
- If the conversation already has the answer, compress it. Do not do the research again.
- If you must use tools to find the answer, use as few as possible and do not describe the steps.
- Include a caveat only if the answer is wrong or dangerous without it.
- If there is no question to answer, say so in one sentence.
