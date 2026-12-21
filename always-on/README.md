# Always on

A skill loads when the agent decides it is relevant. A writing style has to be
present while the agent writes, which is not the same thing. This folder holds
the same 19 rules in condensed form, for the file your agent reads at the start
of every session.

| Agent                         | Where the rules go                        | File                          |
| ----------------------------- | ----------------------------------------- | ----------------------------- |
| Codex                         | repo `AGENTS.md`, or `~/.codex/AGENTS.md` | `AGENTS.md`                   |
| Cursor                        | repo `AGENTS.md`                          | `AGENTS.md`                   |
| GitHub Copilot                | repo `AGENTS.md`                          | `AGENTS.md`                   |
| Devin Desktop                 | repo `AGENTS.md`                          | `AGENTS.md`                   |
| Zed, Aider, Jules, Amp, Junie | repo `AGENTS.md`                          | `AGENTS.md`                   |
| Gemini CLI                    | `GEMINI.md`                               | `AGENTS.md`                   |
| Claude Code                   | an output style                           | `claude-code-output-style.md` |

## AGENTS.md

Copy the writing style section of `AGENTS.md` into your own `AGENTS.md`, near
the top.

## Claude Code

Claude Code reads `AGENTS.md` as well, but an output style is the better route.
An instruction file is added as a user message after the system prompt, so it
competes with a much longer set of instructions, and in practice it gets ignored.
An output style goes into the system prompt itself.

```bash
mkdir -p ~/.claude/output-styles
cp claude-code-output-style.md ~/.claude/output-styles/clear-writing-kit.md
```

Run `/config` and pick "Clear writing kit" under output style.

Doing that inside a repo writes `outputStyle` to `.claude/settings.local.json`,
which applies to that project only. For every project, put it in
`~/.claude/settings.json` instead:

```json
{
  "outputStyle": "Clear writing kit"
}
```

`keep-coding-instructions: true` in the frontmatter keeps the agent's normal
engineering behaviour and changes only how it writes.

## Cost

The skill costs nothing until it triggers. An always-on file costs its full
length on every turn, which is why these are the condensed 19 rules and the
skill is the long version with examples.
