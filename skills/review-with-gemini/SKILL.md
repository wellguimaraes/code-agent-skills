---
name: review-with-gemini
description: >-
  Get an independent review of your current work (diff, branch, PR, plan, or
  named files) from the latest Gemini model (Google). Same provider as you:
  run it as a subagent. Other provider: delegate it through the host app
  (T3 Code, Floripa Code, Orca) or a headless CLI. Effort is high unless the
  user names another level. Use when the user runs /review-with-gemini or
  $review-with-gemini, or asks to have Gemini review, check, or second-opinion
  the work.
---

# Review with Gemini

Send your current work to a fresh reviewer on the **latest Gemini model**.
Then check its findings and act on them.

| Field | Value |
|---|---|
| Family | Gemini (Google) |
| Host provider | Antigravity (`antigravity`) or a Gemini provider |
| Model match | `gemini-<version>-<variant>[-<effort>]`. Skip Flash and Lite variants. Take the highest version. If several variants share that version, take the first one the catalog lists |
| Latest seen 2026-11-24 | `gemini-4-neon-high` (Gemini 4 Neon). A hint only. The live catalog wins |
| Native subagent | none in Claude Code or Codex; a Gemini/Antigravity host uses its own subagent tool |
| Effort setting | In the Antigravity catalog the effort is part of the model id (`-low`, `-medium`, `-high`, `-xhigh`). Pick the id with the requested suffix |
| CLI fallback | `agy -p --model <id> --effort <effort> --mode plan "<brief>"` (list ids with `agy models`), or `gemini -p -m <id> "<brief>"` if the Gemini CLI is installed |

## 1. Parse the request

- **Effort**: `high` by default. Use another level only when the user names
  one: `low`, `medium`, `high`, `xhigh`, `max` (or a host-specific level such
  as `ultra`). Do not guess a level from words like "quick".
- **Scope**: anything else in the request is the target or focus (PR number,
  branch, paths, "the plan", "focus on auth"). With no scope, review the work
  done in this conversation: the current diff against the base branch plus
  uncommitted and untracked files, or the plan if the work is a plan.

## 2. Find the latest model

Never pick the model from memory. Read the live list:

1. T3 Code / Floripa Code: call `orchestrator_capabilities` (the name may have
   a prefix such as `mcp__floripa_code__`). Use only providers with
   `canRunChildTask: true`.
2. Other hosts: the host's own model list, or the CLI (`agy models`,
   `codex` config, `claude --model` aliases).

Match ids as the table says. Compare versions as numbers
(6.2 > 6.1 > 6 > 5.6). If no model of the family is available, stop and tell
the user. Do not swap in another family.

## 3. Choose the route

Find your own vendor from your own model id (`claude-*` is Anthropic, `gpt-*`
is OpenAI, `gemini-*` is Google).

**Same vendor as Gemini (Google)**: use a subagent.
- Use the native subagent tool when it can run the exact latest model and set
  the effort (see the table).
- If the native tool cannot run that exact model or effort, use the host's
  `delegate_task` with the same provider instance. That is also a subagent.

**Other vendor**: delegate it.
1. Host delegation: `delegate_task` with
   `target: {providerInstanceId, model, options: {<effort option id>: <effort>}}`,
   `role: "review"`, `mode: "async"`, and a stable `clientRequestId`.
   Orca or another host: use its own delegate or spawn-agent tool the same way.
2. A native agent type that routes to another vendor (for example Claude Code
   `ocx-*` agents): use it only if its pinned model is the latest model found
   in step 2.
3. CLI fallback (see the table), run in a background shell from the repo
   root. Write the brief to a file and pass it on stdin when the CLI accepts
   stdin.
4. If nothing works, stop and say what is missing. Never write the review
   yourself and label it as Gemini's.

Effort: if the model does not offer the requested level, use the closest lower
level and say so. Keep the shared checkout (no worktree isolation): a worktree
does not copy uncommitted edits.

## 4. Write the brief

The reviewer knows only the brief. Include:

- **Goal**: the user's request in their words, plus constraints and
  conventions that apply.
- **Work done**: what changed and why, key decisions, and the parts you are
  unsure about.
- **Where to look**: base branch and the exact commands to get the diff
  (`git diff <base>`, `git status`, `gh pr diff <n>`), the touched files, or
  the plan text or path.
- **Checks already run**: type check, lint, tests, and their results.
- **Rules**: read-only. Do not edit, commit, or push. Back every finding with
  a file:line or a quoted line. Drop findings that cannot be grounded.
- **What to look for**, as separate axes: mistakes (bugs, edge cases, broken
  callers, missing parts of the request), simplification (extra code or
  abstractions, reuse of existing helpers), cheaper paths to the same result,
  and tests that do not earn their place.
- **Output**: findings ranked by severity (blocker, major, minor, nit). Each
  has location, problem, evidence, suggested fix, and confidence. End with a
  list of areas checked and found clean.

Do not include your own verdict ("I think this is correct"). It anchors the
reviewer.

## 5. Run

Tell the user in one line: model id, effort, and route. Start the reviewer in
the background. If the host wakes you on completion (`delegate_task` async,
native background agents, background shell), end the turn and do not poll.

## 6. Act on the findings

Treat each finding as a claim. Check it against the code before you act.

- **Confirmed and clear**: fix it, unless the user asked for review only. For
  a plan, update the plan, not code.
- **Rejected**: give the reason with evidence.
- **Unclear or a product decision**: list it for the user.

Report: model id, effort, route, what you fixed, what you rejected and why, and
the open questions. For another round, start a new review task with the
original brief, the previous findings, your responses, and the open
objections. Do not continue the old child thread.
