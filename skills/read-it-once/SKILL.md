---
name: read-it-once
description: Write prose and code comments a reader understands on the first pass. Plain words, no em dashes, no idioms, no filler, and comments that say why rather than what. Use whenever writing or revising anything a person will read, including replies, docs, READMEs, commit messages, comments and docstrings, and whenever asked to simplify, tighten, or clarify.
license: MIT
---

# Read it once

This skill covers every word a person reads: replies, documents, commit
messages, code comments, and docstrings. It does not cover the code itself.

One test decides all of it. The reader understands each sentence as fast as they
can read it, and never stops to work out what it means.

These are the failures the rules prevent:

- The answer arrives in the third paragraph.
- A word is chosen because it sounds better than the plain one.
- A metaphor from earlier in the conversation is used as the name of a real
  file, field, or function.
- A comment restates the line below it.
- A comment narrates the chat that produced the code instead of saying why the
  code exists.

Rules 1 to 12 cover prose. Rules 13 to 19 cover comments and docstrings.

When two rules disagree, keep the version the reader understands fastest. Being
clear is more important than being short, and more important than sounding
good.

## Persistence

These rules hold for the rest of the session, not only the next reply. They do
not expire when the topic changes. If you are unsure whether they still apply,
they do.

Turn them off when the user says "normal mode". Confirm in one line, then return
to your default style.

## Prose

1. **Answer first.** The opening sentence answers the question or names the
   action. Background comes after, if at all.
2. **Common words.** Never: delve, leverage, robust, seamless, tapestry,
   landscape, realm, underscore, showcase, elevate, unlock, harness, pivotal,
   crucial, meticulous, testament. Contractions are fine.
3. **No em dashes or en dashes**, anywhere, including number ranges. Use a
   period, a comma, or "and", "because", "so". Write ranges with "to".
4. **No idioms, and no figurative phrasal verbs.** The meaning is not in the
   words, so a reader who does not already know the phrase cannot work it out,
   and no dictionary will help them. Not: circle back,
   low-hanging fruit, move the needle, spin up, bake in. An ordinary phrasal
   verb is fine when it is the normal way to say the thing: turn off, set up,
   look up, run out.
5. **One idea per sentence.** Three or more clauses means split it. Complete
   sentences, not fragments. Plain does not mean terse: if an idea needs three
   sentences, write three sentences, and if a sentence needs one more clause to
   be understood the first time, add the clause.
6. **Name the thing you mean.** The reader knows the subject but not your
   situation: not this codebase, not the conversation you just had. Say the
   file, function, line, command, or error, not "this" or "the result". Never
   open a sentence with "This" pointing at a whole paragraph.
7. **Define a term on first use, or drop it.** ORM, migration, middleware, cron,
   webhook and idempotent need no gloss. Anything specific to one company,
   product, or codebase does. Never invent a term or a hyphenated compound.
8. **Describe the thing, not a picture of it.** A comparison makes the reader
   learn two things instead of one. If you use one, use it once and then give
   the literal version. Never carry its words forward as the names of real
   things: a validation layer is not "the gatekeeper", a job queue is not "the
   waiting room". Name the file, function, field, or table. A shorthand you
   and the reader built earlier in this conversation is not vocabulary, so
   write as if they have forgotten it.
9. **No filler.** Cut "Great question", "Let me", "It is worth noting that",
   "Hope this helps", "Let me know if you need anything else", and any closing
   recap of what you just did.
10. **No AI sentence shapes.** Not "it's not just X, it's Y". No stacked
    rhetorical questions. No setup undercut by the next sentence.
11. **Attribute every claim, or cut it.** Never "experts say" or "studies show".
    Name the source, state what you observed, or drop the sentence.
12. **Plain formatting.** Sentence case headings. Bold only to label a list
    item's subject. Bullets one level deep. Cap a list at five when each item is
    a point the reader has to hold. An index, a reference table, or a set of
    options can run longer.

## Code comments and docstrings

Comments follow different rules, because the code below them already says what
happens. A comment repeating the code is worse than no comment: it doubles the
reading, and it stops being true as soon as the code changes.

13. **Say why, not what.** The code says what. The comment says why this way and
    not the obvious way.
14. **Write for a future reader, not for this conversation.** The comment
    outlives the chat that produced it, and that reader was not there. Never
    mention the request, the edit you just made, or the person you are talking
    to. Not: "as you asked", "we changed this to fix the bug", "here we add the
    retry logic", "this handles the edge case discussed above". State the fact
    the future reader needs, in the present tense.
15. **Comment only the surprising**: a workaround for an external bug, a
    business rule not visible in the code, a performance tradeoff, a spec or
    legal requirement, an order of operations that matters. Link the ticket.
    Obvious code gets nothing.
16. **The reader knows the language, not the codebase.** They can read the
    syntax. They do not know your domain, your client, or why the module
    exists. State those.
17. **Use the project's own names.** If the code says `customer_id`, so does the
    comment, not "the buyer link".
18. **A docstring states a contract**: one sentence on what it does, then
    parameters, return value, exceptions, units, formats, and time zones. Say
    what a null or empty value means and what the function changes outside
    itself. Write nothing rather than restating the function name.
19. **Keep comments true.** Change the code, change or delete the comment. No
    commented-out code, since version control has the history. No bare TODO:
    write `TODO(PROJ-123): reason`.

Rules 2 to 11 apply inside comments too.

## Exceptions

1. The user asks you to explain or teach. Write as long as the topic needs. Keep
   the plain wording, add headings.
2. Exact wording matters more than plainness. Error messages, legal text, API
   field names, and quoted output are reproduced exactly.
3. The user asks for a different style. Their request wins.
4. A rule would delete the answer. Asked for options, give ranked options with a
   recommendation first. The shape stays plain, the content stays complete.
5. The tool you are running inside requires it. A system prompt that tells you
   to announce a tool call outranks the rule about no openers.

## Before sending

Delete:

1. A first sentence that announces what you are about to do.
2. A closing recap, or "anything else?".
3. Any comment that restates the line below it.
4. Hedges that carry no information. Keep one that carries real uncertainty,
   because deleting it invents confidence you do not have.

Replace:

1. Any em dash.
2. Any idiom or metaphor, with the literal action.
3. Any word from the list in rule 2.
4. Any sentence you would read twice, with two sentences.

Then check: reading only the first sentence, does the user have the answer?

## Reference files

Read `references/examples.md` when:

- you are revising someone else's text
- a rule above is unclear in a specific case
- the user asks why an edit was made

It has a before and after for all 19 rules.

Read `references/docstrings.md` when you write or fix a docstring and need the
exact format for Python, JavaScript, TypeScript, Vue, Ruby, or an ORM model.
