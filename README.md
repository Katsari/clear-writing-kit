# Clear writing kit

> Agent skill and always-on style guide for prose, technical documentation, UI copy, and code comments.

Coding agents often bury the answer under filler, overuse em dashes and buzzwords like "robust" or "seamlessly", write vague UI labels like "Submit", and leave comments that narrate the chat instead of explaining why. Clear writing kit replaces those habits with 19 rules and five on-demand guides covering replies, docs, UI copy, commit messages, and docstrings.

## Before and after

| Kind | Before | After |
| --- | --- | --- |
| **Prose** | It is worth noting that this robust middleware seamlessly leverages caching to elevate performance. | `server/middleware/cache.ts` caches `GET /api/items` responses for 60 seconds in Cloudflare KV. |
| **UI copy** | Something went wrong. Please click OK to submit. | Could not save your profile. Check your connection and select **Save profile** again. |
| **Comment** | `// Increment retry counter as requested` | `// Upstream drops the first handshake after idle timeouts (OPS-412).` |

> [!TIP]
> Install the **skill** for writing tasks and domain guides, and add [`always-on/`](./always-on/README.md) if you want the condensed rules loaded on every turn in `AGENTS.md` or a Claude Code output style.

## What it covers

- ✍️ **Plain prose (rules 1 to 12):** Answer first, common words, no em or en dashes, no idioms or developer-slang metaphors, one idea per sentence, and claims verified against the code.
- 📄 **Technical docs ([`technical-docs.md`](./skills/clear-writing-kit/references/technical-docs.md)):** Diataxis structure (tutorials, how-to guides, reference, and explanation) for READMEs, ADRs, PRs, and release notes.
- 🎛️ **UI microcopy ([`ui-microcopy.md`](./skills/clear-writing-kit/references/ui-microcopy.md)):** Verb-plus-object buttons, actionable two-sentence errors, clear destructive confirmations, empty states, toasts, and consistent terms.
- 💬 **Comments and docstrings (rules 13 to 19, [`docstrings.md`](./skills/clear-writing-kit/references/docstrings.md)):** Explain why rather than what, write for a future reader, use the codebase's real names, and document units, side effects, and edge cases.
- 🔍 **Three modes ([`audit-and-edit.md`](./skills/clear-writing-kit/references/audit-and-edit.md)):** `author` drafts from scratch, `edit` makes the smallest change that keeps the writer's voice, and `detect` lists defects without rewriting.

## Install

```bash
npx skills add https://github.com/Katsari/clear-writing-kit --skill clear-writing-kit
```

## Usage

Ask your agent to draft, revise, or audit text:

```text
Write the README for this package using clear-writing-kit.
Audit docs/onboarding.md and list writing defects without rewriting it.
Review the button labels and error messages in app/pages/settings.vue.
```

---

<details>
<summary><strong>Manual install by agent</strong></summary>

Clone this repository and copy `skills/clear-writing-kit` into your agent's skills directory:

| Agent | Skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |

Any agent that reads `SKILL.md` can load `skills/clear-writing-kit` from its own skills folder.

</details>

<details>
<summary><strong>Always-on setup (AGENTS.md and Claude Code)</strong></summary>

Skills load only when an agent decides a task matches. To apply the condensed 19 rules on every turn, copy the matching file from [`always-on/`](./always-on/README.md):

- **Codex, Cursor, Copilot, Devin, Zed, Aider, Gemini CLI:** paste [`always-on/AGENTS.md`](./always-on/AGENTS.md) near the top of your `AGENTS.md` (or `GEMINI.md`).
- **Claude Code:** copy [`always-on/claude-code-output-style.md`](./always-on/claude-code-output-style.md) to `~/.claude/output-styles/clear-writing-kit.md` and select it under `/config`. See [`always-on/README.md`](./always-on/README.md) for the full steps.

</details>

<details>
<summary><strong>Repository structure and reference routing</strong></summary>

The agent reads a file in `references/` only when your request matches that task, so unused guides stay out of context.

```text
skills/clear-writing-kit/
├── SKILL.md                    # 19 core rules, modes, exceptions, and routing
└── references/
    ├── examples.md             # before and after for rules 1 to 19
    ├── docstrings.md           # docstring formats per language
    ├── technical-docs.md       # Diataxis docs, ADRs, PRs, and release notes
    ├── ui-microcopy.md         # buttons, errors, dialogs, toasts, labels, tone
    └── audit-and-edit.md       # minimal edits, detect audits, and safety

always-on/
├── README.md                   # setup guide per agent
├── AGENTS.md                   # condensed rules for AGENTS.md
└── claude-code-output-style.md # condensed rules for Claude Code output style
```

</details>

<details>
<summary><strong>Credit</strong></summary>

This skill builds on ideas from `ayghri/i-have-adhd` (reader-first rules and session persistence), `docwriter-org/plain-writing-skill` (before and after examples), the [Diataxis](https://diataxis.fr/) documentation framework, and standard UX content design practices.

</details>

## License

[MIT](./LICENSE)
