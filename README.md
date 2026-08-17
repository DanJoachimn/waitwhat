# /waitwhat

A slash command for Claude Code. When an answer doesn't land, you type `/waitwhat`
and it re-explains from a different angle in plain English — instead of just
shortening the same confusing explanation, which is what models do by default.

## Install

```bash
mkdir -p ~/.claude/commands && curl -fsSL https://raw.githubusercontent.com/DanJoachimn/waitwhat/main/waitwhat.md -o ~/.claude/commands/waitwhat.md
```

No restart needed. Type `/waitwhat` and it's there.

## Use it

```
/waitwhat
```

Re-pitches the last answer.

```
/waitwhat "the sentence that made no sense"
```

Re-pitches **only that**. This version works much better — it tells the model exactly
where it lost you, instead of making it guess.

## What it actually enforces

The failure mode it exists to prevent: an explanation gets compressed rather than
rewritten, so you end up with a shorter version of the same confusion.

So the command insists on:

- **Re-explain, don't re-shorten.** Different starting point, analogy, or consequence
  instead of mechanism.
- **One line of context first.** You may have lost the thread several messages ago.
- **Plain words, not shallow content.** A sharp 12-year-old can follow a hard idea in
  words they know. Simplify the language, keep the thinking.
- **Define or drop.** Any term you haven't used yourself gets defined in the same
  sentence or replaced.
- **Mirror your vocabulary.** Your words for your own world, not the model's.
- **No preamble.** No "let me rephrase" — every word before the explanation is a word
  you read while still confused.

And if you fire it twice in a row, it escalates instead of repeating: it drops to a
worked example, or asks one narrow question to find where the break is.

## Credit

Built on top of [Matt Pocock's `wait-what`](https://github.com/mattpocock/skills),
which is his own `.claude` directory made public. His is aimed at Opus verbosity;
this one is rewritten around a smart-12-year-old register and adds the
fire-it-twice escalation. Go get his other twenty while you're there.

MIT.
