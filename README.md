# Claude Code templates for solo developers

Two free templates I use every day to run client projects and my own SaaS products with about five Claude Code sessions at once.

## Why use these

Claude Code tends to fail in one of two ways: it asks permission for everything, so work stops whenever you look away, or it asks for nothing, so one bad command can reach real users. These templates draw a clear line between the two.

- **Stop being the bottleneck.** Routine work (code on a feature branch, tests, refactors, docs, pull requests) goes ahead without asking you.
- **Keep the risky things behind your approval.** Production, money, deletion, anything sent to the outside world, and paid services always stop and wait for you.
- **Leave sessions running.** Approvals happen on the ticket, so you can check in from your laptop or phone, and the decision stays recorded for the next session.
- **Keep the project consistent across sessions.** Specs, docs and help pages are updated in the same commit as the change, so a new session doesn't work from stale information.

What changed for me after setting this line: work stopped waiting on me for routine steps, I was asked to confirm far less often, and I worried less about what the AI might break.

## What's inside

| File | What it gets you |
| --- | --- |
| [`CLAUDE.md.template`](CLAUDE.md.template) | One file that tells every session what it must never do, what must stay consistent, and when to ask you first (**Never / Keep consistent / Rules / Ask me first**) |
| [`APPROVAL_RULES.md`](APPROVAL_RULES.md) | A default line for what the AI can do alone, so you're asked less often and only about things that matter |

## How to use

1. Copy `CLAUDE.md.template` to the root of your project as `CLAUDE.md`.
2. Fill in the `[brackets]`. Delete anything that does not fit your project.
3. Keep the "Never" and "Ask me first" sections short and strict. Those are the lines the AI must not cross.
4. Read `APPROVAL_RULES.md` and adjust the five categories to your own risk.

The examples use Laravel, PHP and Pest, but the structure works with any stack.

## Want the full workflow?

These two files are part of a bigger setup: splitting sessions by project and task, one coordinator session that manages the others, choosing a model by the cost of being wrong, TDD + CI + agent review, and working from your phone.

**[Claude Code for Solo Developers](https://homiebridge.gumroad.com/l/claude-code-solo-dev)** is a 9-chapter PDF guide with a hands-on Laravel repository (a tagged checkpoint for each chapter). Pre-orders also get a handoff-note template and a model cheat sheet right away.

Read **[Chapter 1: Split sessions by project and by task](sample-chapter-01.md)** free.

**$29 early-bird now, $49 after the full release** (by January 31, 2027).

## About

Written by Yuki (Homie Bridge LLC), a web engineer in Japan.

This is an independent project. It is not affiliated with or endorsed by Anthropic.

## License

[MIT](LICENSE)
