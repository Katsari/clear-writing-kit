# Always on

A skill loads when the agent decides it is relevant. A writing style has to be
present while the agent writes, which is not the same thing. This folder holds
the same 19 rules in condensed form, for the file your agent reads at the start
of every session.

`AGENTS.md` is the answer almost everywhere. It is an open format stewarded by
the Linux Foundation's Agentic AI Foundation, it is plain Markdown with no
required fields, and it is read natively by Codex, Cursor, Copilot, Aider, Zed,
Jules, Amp, Factory, JetBrains Junie, Devin and more than twenty other tools.

| Agent | Where the rules go | File |
| --- | --- | --- |
| Codex | repo `AGENTS.md`, or `~/.codex/AGENTS.md` | `AGENTS.md` |
| Cursor | repo `AGENTS.md` | `AGENTS.md` |
| GitHub Copilot | repo `AGENTS.md` | `AGENTS.md` |
| Devin Desktop | repo `AGENTS.md` | `AGENTS.md` |
| Zed, Aider, Jules, Amp, Junie | repo `AGENTS.md` | `AGENTS.md` |
| Gemini CLI | `GEMINI.md` | `AGENTS.md` |
| Claude Code | an output style | `claude-code-output-style.md` |

For a monorepo, agents read the nearest `AGENTS.md` to the file being edited, so
put the rules at the root unless one package needs different ones.

## AGENTS.md

Copy the writing style section of `AGENTS.md` into your own `AGENTS.md`, near
the top. A style rule buried under three hundred lines of project setup competes
with all of them.

Two agents need a different filename. Gemini CLI reads `GEMINI.md`, so paste the
same section there. Reports differ on whether it also reads `AGENTS.md`, so use
`GEMINI.md` if you want it to work today.

## Claude Code

Claude Code reads `AGENTS.md` as well, but an output style is the better route,
and it is the only reason this folder has a second file. An instruction file is
added as a user message after the system prompt, so it competes with a much
longer set of instructions, and in practice it gets ignored. An output style
goes into the system prompt itself.

```bash
mkdir -p ~/.claude/output-styles
cp claude-code-output-style.md ~/.claude/output-styles/read-it-once.md
```

Pick it with `/output-style`. `keep-coding-instructions: true` in the frontmatter
keeps the agent's normal engineering behaviour and changes only how it writes.

## If it does not take effect

Most agents load the instruction file when a session starts, not on every
prompt, so restart the session. Check the filename is exactly `AGENTS.md`, in
uppercase, in the working directory the agent actually opened. Cursor needs its
rules setting enabled before it will read one.

## Cost

The skill costs nothing until it triggers. An always-on file costs its full
length on every turn, which is why these are the condensed 19 rules and the
skill is the long version with examples.
