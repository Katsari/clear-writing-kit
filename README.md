# Read it once

Read it once is a writing style for coding agents. It covers every word a person
reads: chat replies, documents, commit messages, code comments, and docstrings.
It does not cover the code itself.

One test decides all of it. The reader understands each sentence as fast as they
can read it, and never stops to work out what it means.

The rules exist for failures like these:

- The answer arrives in the third paragraph.
- A word is chosen because it sounds better than the plain one.
- A metaphor from earlier in the conversation is used as the name of a real
  file, field, or function.
- A comment restates the line below it.
- A comment narrates the chat that produced the code instead of saying why the
  code exists.

There are 19 rules, and `references/examples.md` has a before and after for each
one.

## Install

```bash
npx skills add https://github.com/Katsari/read-it-once --skill read-it-once
```

Or clone the repository and copy `skills/read-it-once` into your agent's skills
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
the same 19 rules in condensed form. `AGENTS.md` covers Codex, Cursor, Copilot,
Devin, Zed, Aider and twenty more. Claude Code gets an output style instead, for
the reason explained in `always-on/README.md`.

Run both. The always-on file sets the voice for every session. The skill carries
the reference files and handles work that is specifically about writing, such as
"rewrite this README" or "fix the docstrings in this module".

## The rules, in short

Prose: answer first, common words, no em dashes, no idioms or figurative phrasal
verbs, one idea per sentence, name the thing you mean, define a term or drop it,
describe the thing rather than a picture of it, no filler, no AI sentence
shapes, attribute every claim, plain formatting.

Comments: say why not what, write for a future reader rather than for the
current conversation, comment only the surprising, assume the reader knows the
language but not the codebase, use the project's own names, give the docstring a
real contract with units and side effects, keep comments true.

The rules hold for the whole session and switch off when you say "normal mode".
`SKILL.md` also lists the cases where they lose, such as teaching, quoted
output, and error messages that have to be reproduced exactly.

## Structure

```
skills/read-it-once/
├── SKILL.md                    # 19 rules, loaded when the skill triggers
└── references/
    ├── examples.md             # before and after for each rule
    └── docstrings.md           # docstring formats per language

always-on/
├── AGENTS.md                   # paste into your AGENTS.md
└── claude-code-output-style.md # Claude Code output style
```

The two reference files load only when the instructions in `SKILL.md` call for
them, so they cost nothing on a normal run.

## Credit

Two earlier skills shaped this one. `ayghri/i-have-adhd` gave the idea of
deriving rules from how a reader actually reads, plus the session persistence
and the off switch. `docwriter-org/plain-writing-skill` gave the before and
after format and several of the prose rules.

## License

Released under the MIT license.
