# ccweb-hub

Community-shared prompts for [ccweb](https://github.com/zbc0315/cc-web) — a web UI for Claude Code / Codex / OpenCode / Qwen / Gemini CLIs.

Two kinds of prompts are shared here:

- **Quick Prompts** (`quick-prompts/`) — one-shot commands the chat sends to the CLI when clicked.
- **Agent Prompts** (`agent-prompts/`) — reusable instruction blocks that can be inserted into a project's `CLAUDE.md` (or equivalent) to shape how the AI behaves.

## File format

Each prompt is a Markdown file with YAML frontmatter:

```md
---
label: "Rigorous code review"
kind: "quick-prompt"           # or "agent-prompt"
author: "zbc0315"
tags: ["review", "code"]
description: "Ask Claude to review the current diff with emphasis on correctness + style"
---

Please review the current git diff. For each finding, tell me:
- the file and line,
- the category (correctness / style / performance),
- and a one-line fix suggestion.
```

- `label` (required) — user-visible title in ccweb.
- `kind` (required) — `"quick-prompt"` or `"agent-prompt"`. Determines which folder it lives in.
- `author` (optional) — GitHub handle recommended, for attribution.
- `tags` (optional) — search keywords.
- `description` (optional) — one-line summary.

The body (below the frontmatter) is the prompt content itself.

## How to submit

**Do not open PRs.** Use Issues:

1. In ccweb, create a Quick Prompt or Agent Prompt that works for you.
2. Right-click the card → **共享 / Share**.
3. ccweb opens a pre-filled GitHub issue in a new tab with the label, body, and kind.
4. Review the issue body, adjust if needed, and submit.
5. A maintainer reviews the issue; if it's useful + safe + non-spammy, the content is committed to the appropriate folder and the issue closed.

No tokens are handled by ccweb itself. Submissions go through your own GitHub account.

## Browse from ccweb

ccweb's SkillHub page reads this repository via the public GitHub Contents API — no auth needed for read. You can import any prompt to your local project or global scope with one click.

## License

All submitted prompts are published under the terms of the repository (MIT).
Only submit content you're authorized to share.
