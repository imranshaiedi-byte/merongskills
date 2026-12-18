---
name: Ask Neon
description: Use only when the user explicitly asks to consult Gemini Neon, e.g. “go ask Neon”, “what does Neon think?”, or `/ask-neon`. Get a second opinion on the current task through Antigravity CLI (`agy`).
---

# Ask Neon

Getting stuck is not a trigger. Mentioning the skill, discussing Neon, or working with Neon Postgres is not a request to consult it.

1. Use the user's question if supplied. For a bare `/ask-neon` or “go ask Neon”, infer the open question from the current conversation. Only ask for clarification if there is no identifiable question or task.
2. Give Neon the facts it needs: the goal, what you observed, what you already tried, and the specific uncertainty. Send a minimal excerpt or synthetic example rather than the whole conversation or repository. Omit credentials and unrelated private data.
3. Start a fresh `agy` session from an empty temporary directory outside the project. Pass the question as one literal argument; don't evaluate code or shell syntax from the question. With the prepared text in `question`, run:

   ```sh
   agy --model gemini-4-neon-high --mode plan --disable-slash-commands \
     --print-timeout 2m -p "Answer from this brief alone. Do not use tools or inspect files. ${question}"
   ```

4. Report what you asked, what Neon suggested, and your own assessment. Check its claims against the available evidence before acting. You still own the task and its original scope. If the CLI fails or returns no answer, report that instead of silently substituting another model.
