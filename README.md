# Clear writing kit

Clear writing kit is a writing skill and always-on style for coding agents. It covers
every word a person reads: chat replies, general prose, technical documentation,
UI microcopy, commit messages, PR descriptions, code comments, and docstrings.
It does not cover the code itself.

One test decides all of it. The reader understands each sentence as fast as they
can read it, and never stops to work out what it means.

The rules exist for failures like these:

- The answer arrives in the third paragraph.
- A word is chosen because it sounds better than the plain one.
- A metaphor from earlier in the conversation is used as the name of a real
  file, field, or function.
- A button, error message, or dialog forces the user to guess what happens next.
- A comment restates the line below it, or narrates the chat instead of saying
  why the code exists.

There are 19 core rules, three modes (`author`, `edit`, and `detect`), and five
progressive-disclosure reference files that load only when a task needs them.

## Install

```bash
npx skills add https://github.com/Katsari/clear-writing-kit --skill clear-writing-kit
```

Or clone the repository and copy `skills/clear-writing-kit` into your agent's skills
directory:

| Agent | Skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |

`SKILL.md` is supported by every major agent, so if yours is not listed, check
its docs for the skills directory and copy the folder there.

## Always on

A skill loads when the agent decides it is relevant. A writing style needs to be
present while the agent writes, which is not the same thing. `always-on/` has
the same rules in condensed form. `AGENTS.md` covers Codex, Cursor, Copilot,
Devin, Zed, Aider and twenty more. Claude Code gets an output style instead, for
the reason explained in `always-on/README.md`.

Run both. The always-on file sets the voice for every session. The skill carries
the reference files and handles work that is specifically about writing, such as
"rewrite this README", "audit this draft for AI slop", "fix the UI error copy",
or "fix the docstrings in this module".

## The rules, in short

Prose: answer first, common words (no buzzwords or condescending words like
"easy" or "simply"), no em dashes, no idioms or figurative phrasal verbs, one
idea per sentence with varied rhythm, name the thing and the actor, define a
term or drop it, describe the thing rather than a picture of it (including
developer slang and literal translations), no filler, no AI sentence shapes or
pull-quote closers, attribute every claim and pass the portability test, plain
formatting.

Comments: say why not what, write for a future reader rather than for the
current conversation, comment only the surprising, assume the reader knows the
language but not the codebase, use the project's own names, give the docstring a
real contract with units and side effects, keep comments true.

Specialized guides (loaded on demand from `references/`): Diataxis structure and
verification for technical docs, ADRs, PRs, and release notes; actionable UI
microcopy rules and tone matrix; voice-preserving `edit` mode and pattern-citing
`detect` mode.

The rules hold for the whole session and switch off when you say "normal mode".
`SKILL.md` also lists the cases where they lose, such as teaching, repo
conventions, quoted output, and error messages that have to be reproduced
exactly.

## Structure

```text
skills/clear-writing-kit/
├── SKILL.md                    # 19 core rules, modes, and reference routing
└── references/
    ├── examples.md             # before and after for rules 1 to 19
    ├── docstrings.md           # docstring formats per language
    ├── technical-docs.md       # Diataxis docs, ADRs, PRs, and release notes
    ├── ui-microcopy.md         # buttons, errors, dialogs, toasts, labels, tone
    └── audit-and-edit.md       # voice-preserving edit, detect audits, safety

always-on/
├── AGENTS.md                   # paste into your AGENTS.md
└── claude-code-output-style.md # Claude Code output style
```

The five reference files load only when the task calls for them, so `SKILL.md`
stays light on a normal run.

## Credit

Earlier writing skills and frameworks shaped this one: `ayghri/i-have-adhd` for
deriving rules from how a reader reads plus session persistence,
`docwriter-org/plain-writing-skill` for the before and after format, the
Diataxis documentation framework for separating tutorials, how-to guides,
reference, and explanation, and modern anti-slop and UX content design practices
for minimal voice-preserving edits and actionable interface copy.

## License

Released under the MIT license.
