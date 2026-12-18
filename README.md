# Claude Code templates for solo developers

Two free templates I use every day to run client projects and my own SaaS products with about five Claude Code sessions at once.

| File | What it is |
| --- | --- |
| [`CLAUDE.md.template`](CLAUDE.md.template) | The structure I use for every project: **Never / Keep consistent / Rules / Ask me first** |
| [`APPROVAL_RULES.md`](APPROVAL_RULES.md) | Where the AI works on its own, and where it must stop and ask you |

## How to use

1. Copy `CLAUDE.md.template` to the root of your project as `CLAUDE.md`.
2. Fill in the `[brackets]`. Delete anything that does not fit your project.
3. Keep the "Never" and "Ask me first" sections short and strict. Those are the lines the AI must not cross.
4. Read `APPROVAL_RULES.md` and adjust the five categories to your own risk.

The examples use Laravel, PHP and Pest, but the structure works with any stack.

## Want the full workflow?

These two files are part of a bigger setup: splitting sessions by project and task, one coordinator session that manages the others, choosing a model by the cost of being wrong, TDD + CI + agent review, and working from your phone.

**[Claude Code for Solo Developers](https://homiebridge.gumroad.com/l/claude-code-solo-dev)** is a 9-chapter PDF guide with a hands-on Laravel repository (a tagged checkpoint for each chapter). Pre-orders also get a handoff-note template and a model cheat sheet right away.

Early-bird price until the full release (by January 31, 2027).

## About

Written by Yuki (Homie Bridge LLC), a web engineer in Japan.

This is an independent project. It is not affiliated with or endorsed by Anthropic.

## License

[MIT](LICENSE)
