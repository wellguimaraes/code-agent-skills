# code-agent-skills

Personal agent skills you can install with the [skills CLI](https://skills.sh/).

## Install

```bash
# All skills in this repo
npx skills add wellguimaraes/code-agent-skills

# One skill
npx skills add wellguimaraes/code-agent-skills --skill cleanup-branches
```

## Skills

| Skill | Description |
| --- | --- |
| `cleanup-branches` | Delete local git branches and their worktrees whose GitHub PRs are already merged, with a dry-run first. |
| `co-review` | Agent-paired code review: a fresh agent reads the diff, briefs the reviewer, walks through the implementation with code as proof, and reconciles findings against the reviewer's pre-registered suspicions. |
| `multi-commit` | Split a dirty working tree into focused conventional commits authored as the user, with no agent signature. |
| `new-project` | Start a new project from an idea: folder in ~/dev/wellguimaraes, git, private GitHub repo, Floripa Code project, then hand the task to a new thread on the model you name. |
| `pr-my-way` | Create a GitHub pull request with gh, with a conventional-commit title, a simple-English body with Why first, and one show-me visual. |
| `review-changes` | Review actual code changes for mistakes, misplaced code, simplification, and optimization opportunities, check added tests against a plain comment, then patch clear fixes into the working tree. |
| `review-plan` | Review a plan for mistakes, simplification, and optimization opportunities, then patch the plan without implementing it. |
| `review-with-astra` | Get an independent review of the current work (diff, branch, PR, plan, or named files) from the latest Astra model (OpenAI), as a subagent or through the host app. |
| `review-with-fable` | Get an independent review of the current work (diff, branch, PR, plan, or named files) from the latest Fable model (Anthropic), as a subagent or through the host app. |
| `review-with-gemini` | Get an independent review of the current work (diff, branch, PR, plan, or named files) from the latest Gemini model (Google), as a subagent or through the host app. |
| `review-with-opus` | Get an independent review of the current work (diff, branch, PR, plan, or named files) from the latest Opus model (Anthropic), as a subagent or through the host app. |
| `review-with-sol` | Get an independent review of the current work (diff, branch, PR, plan, or named files) from the latest Sol model (OpenAI), as a subagent or through the host app. |
| `review-with-sonnet` | Get an independent review of the current work (diff, branch, PR, plan, or named files) from the latest Sonnet model (Anthropic), as a subagent or through the host app. |
| `show-me` | Explain a topic visually by rendering a markdown page with diagrams, trees, and diffs, then opening it in the browser instead of dumping diagrams in chat. |
| `simple-english` | Write or rewrite text in plain, layman-readable English in the spirit of ASD-STE100 Simplified Technical English. Adapted from AminBlg/SimpleEnglish (MIT). |
| `skill-candidate` | Audit the current session for work that could become a skill and present ranked candidates for discussion before creating anything. |
| `squash-and-merge` | Squash-merge a GitHub pull request with gh, with an explicit conventional-commit subject and simple-English body instead of the GitHub default message. |
| `sync-skills` | Reconcile personal skills across Cursor, Claude Code, Codex, and Command Code so every skill exists in all agent dirs through symlinks. |
| `tailwind-properly` | Write Tailwind styling inline in components — cn() with boolean condition composition, never cva — breaking long class strings into logical multi-line groups. |

## License

MIT
