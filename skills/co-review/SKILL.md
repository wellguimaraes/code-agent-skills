---
name: co-review
description: >-
  Review a PR, branch, or working tree with a human. Brief the reviewer,
  hear their concerns, then walk through the code and assess the change.
  Use when the user runs /co-review, asks to co-review, or says "review this with me".
disable-model-invocation: true
---

# Co-review

Scale the review to the risk. A small fix may take a few paragraphs.
Spend time where the reviewer needs to make a judgment.

Read the change with fresh context. If you helped implement it in this
session, disclose that and recommend a fresh session for an independent review.

Write in plain English. Use `simple-english` in Plain mode with its Document
rules when available. Use `show-me` for diagrams only when requested or when
a visual makes a complex relationship easier to follow. If either skill is
missing, continue in plain text without asking to install it. Keep code inline.

## 1. Brief the reviewer

Resolve the target from context. Ask only if it's unclear. Read the PR
description, linked ticket, and diff when available. For a branch, compare
HEAD with the merge base of the target branch. For a working tree, include
staged, unstaged, and untracked files.

Explain the intended outcome, how the relevant code works today, and who
depends on it. Trace changed symbols through callers, consumers, and tests.
Summarize the affected paths that matter to the reviewer. Flag any gaps in
what you could trace.

Hold back the implementation and findings. Ask once and wait for a reply.

> What would you like clarified about the current behavior? Anything you
> suspect this change might break?

Answer context questions from the code. Record the reviewer's concerns.
Move on when they're ready, even if they have no concerns. This is the
only routine pause.

## 2. Walk through the change

Group related changes by behavior. Explain what changed and show the smallest
diff or excerpt that proves each important point. Cite file and line numbers
for supporting details. Skip mechanical edits unless they affect behavior.

Cover relevant failure paths, edge cases, retries, and cleanup. Pause again
only if a decision affects how to continue or the reviewer asks to stop.
Show any requested code directly, including a raw spot-check on request.

## 3. Assess the change

- Lead with the most serious findings. For each, show what triggers it,
  the impact, the code evidence, and a suggested fix. Say if you found none.
- Revisit each concern. Investigate any you haven't addressed and explain
  what the evidence confirms, rules out, or leaves open. Avoid repeating findings.
- Run or fetch type checks, lint, tests, and PR CI where applicable. Report
  each result once. Quote the relevant failure lines and distinguish regressions
  from unrelated failures or checks you couldn't run.
- Briefly name important paths you checked that looked sound and any remaining
  gaps in coverage.

Leave the verdict to the reviewer. End without requiring a reply or nudging
toward approval.
