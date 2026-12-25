---
name: new-project
description: >-
  Start a new personal project from a one-line idea: create the folder in
  ~/dev/wellguimaraes, init git, create a private GitHub repo on the user's
  account, register the project in the host app (Floripa Code / T3 Code),
  then hand the task to a new top-level thread on the model the user named.
  Use when the user runs /new-project or $new-project, or asks to start,
  bootstrap, or spin up a new project and have a given model work on it.
---

# New project

Turn "I want X, use model Y" into a ready repo and a running agent on it.
You only set the project up. The new agent does the work.

## 1. Parse the request

- **Task**: what the user wants built. Keep their words. It becomes the
  brief for the new agent.
- **Model**: the model the user named (`sol`, `astra`, `opus`, `sonnet`,
  `fable`, `gemini neon`, `gpt-6.3-astra`, ...). If no model is named, ask.
  Do not pick one yourself.
- **Effort**: only when the user names one (`low` … `max`, or a host level
  such as `ultra`, `ultrathink`). Otherwise leave the model's default.
- **Name**: the name the user gave, or a short kebab-case name you derive
  from the task (2–3 words, no `app`/`project` suffix unless it helps). The
  same name is used for the folder, the repo, and the project title.

## 2. Resolve the model

Never pick the model id from memory. Call `orchestrator_capabilities` (the
name may have a prefix such as `mcp__floripa_code__`).

- Use only providers with no `constraints` (enabled and installed).
- Match the named family against model ids and labels. When the user names
  only the family (`sol`, `opus`), take the highest version
  (6.3 > 6.2 > 6.1 > 6 > 5.6). When they name an exact version, use it.
- Effort option id comes from the model's `options` (`reasoningEffort` on
  Codex, `effort` on Claude, `thinkingEffort` on ACP). If the requested level
  is not offered, use the closest lower one and say so.
- If no model matches, or two different families match, stop and ask.

Keep the result as a model selection:
`{instanceId: <providerInstanceId>, model: <id>, options: [{id: <effort option id>, value: <effort>}]}`
(drop `options` when no effort was named).

## 3. Check the name is free

```bash
OWNER=$(gh api user -q .login)
NAME=<name>
DIR=~/dev/wellguimaraes/$NAME
test -e "$DIR" && echo "folder exists"
gh repo view "$OWNER/$NAME" >/dev/null 2>&1 && echo "repo exists"
```

Also call `t3_project_list` (page through `nextCursor`) and look for a
project with that `workspaceRoot`. If anything is taken, pick another name
and tell the user, or ask if no good name is left. Never reuse or overwrite
an existing folder or repo.

## 4. Create the folder, git, and the private repo

```bash
mkdir -p "$DIR" && cd "$DIR"
git init -b main
```

Write a short `README.md`: `# <name>` and the task in one or two plain
sentences. Add a `.gitignore` with `.DS_Store` and `.env*`. Nothing else:
no scaffold, no stack choice. That is the new agent's job.

```bash
git add -A
git commit -m "chore: initial commit"
gh repo create "$OWNER/$NAME" --private --source . --remote origin --push
```

Follow the host's commit attribution rules for the commit message. Check
that `git remote -v` shows `origin` and `gh repo view` reports
`visibility: PRIVATE`.

## 5. Register the project in the host app

Call `t3_project_create`:

```json
{
  "title": "<name>",
  "workspaceRoot": "<absolute DIR>",
  "defaultModelSelection": <model selection from step 2>
}
```

Keep the returned project id. If the call fails because the workspace is
already registered, use that project's id from `t3_project_list`.

## 6. Hand off to the new agent

Call `t3_thread_launch`:

```json
{
  "projectId": "<project id>",
  "title": "<short task title>",
  "modelSelection": <model selection from step 2>,
  "workspaceStrategy": {"type": "root"},
  "message": "<brief>"
}
```

The brief is all the new agent knows. Write it like this:

```
<the user's request, in their words>

Context:
- Fresh project at <DIR>, on branch main. It holds only README.md and
  .gitignore.
- Private GitHub repo: https://github.com/<OWNER>/<NAME> (remote origin).
- You pick the stack and structure unless the request above says otherwise.

Work in small conventional commits and push to main as you go. When it
works, update README.md with what the project does and how to run it.
```

Add any detail the user gave in this conversation (stack, constraints,
references). Do not add your own design choices.

`t3_thread_launch` has no retry key. If the call errors or the response is
lost, check `t3_thread_list` before you launch again.

## 7. Report

One short block: folder path, repo URL, model id (and effort), and a link to
the new thread as `[<title>](t3-thread://v1/<threadId>)`. Then end the turn.
Do not follow or poll the new thread unless the user asks.

## Without Floripa Code / T3 Code

If the `t3_*` tools are missing (after one direct call attempt, since some
hosts attach them late), still do steps 1, 3, and 4. Then tell the user the
project is ready and that the hand-off needs Floripa Code or T3 Code. Do not
start the work yourself on a different model.
