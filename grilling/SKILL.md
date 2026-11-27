---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
metadata:
  source: https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/productivity/grilling/SKILL.md
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Always ask your questions using the environment's question tool. Never write out questions in plain text or markdown instead.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Put the frontier into a single question-tool call (if more decisions are ready than the tool accepts at once, ask the highest-impact ones first and carry the rest into the next round).

Make each question self-contained inside the question tool:

- Present concrete, distinct choices, put your recommended answer first, and mark it clearly as recommended.
- Put all needed context (tradeoffs, examples, or code snippets) inside the tool's fields (the question text, option descriptions, or option previews) rather than in a separate message before the tool call.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's: never ask the user for anything you can look up in the environment (filesystem, tools, etc.). Handle quick or narrow lookups directly yourself. Only dispatch a sub-agent (with a fresh context window) when broader or deeper research is needed, where keeping that investigation separate saves context or time. When you do dispatch a sub-agent, don't block on it: treat the running exploration as an unsettled prerequisite, so only the questions downstream of it wait for the report while you ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
