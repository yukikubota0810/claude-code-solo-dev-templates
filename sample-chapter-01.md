# Chapter 1 — Split sessions by project and by task

> Free sample chapter from **Claude Code for Solo Developers** by Yuki (Homie Bridge LLC).
> Full guide: https://homiebridge.gumroad.com/l/claude-code-solo-dev

I have used Claude Code every day since early 2026. I run client projects and my own SaaS products side by side, usually with about five sessions open at once.

People expect the most useful habit to be a clever prompt or a hidden feature. It isn't. The rule that has done the most work for me is plain and a little boring:

1. **One project, one session.** Never mix projects in the same conversation.
2. **One kind of task, one session.** Inside a project, split again by the kind of work.
3. **When a session gets long, hand off.** Ask for a handoff note, then continue in a fresh session.

This chapter explains why each rule exists, how I apply it day to day, and the exact prompts I use.

---

## 1.1 The accident that made the first rule non-negotiable

Early on, I worked on several products in one long session. It felt efficient. "This pattern from project A would also work in project B" is a natural thought, and the AI happily follows you from one to the other.

Then something went wrong in production. While working on one of my sister products, the session and I ran an operation against production using the IDs and assumptions of the local development data. The record we touched belonged to a completely different, unrelated project.

Nothing in the code was "wrong". The context was. Neither I nor the AI noticed that the conversation had quietly crossed from one project into another.

What I learned:

- **Context crosses over far more easily than you expect.** Both the human and the AI lose track of "which project are we talking about right now?"
- **You can't fix this with more care.** You fix it by removing the possibility. If a session only ever knows about one project, it cannot confuse that project with another one.

Since then, every project has its own session, its own folder and its own `CLAUDE.md`. Projects never share a conversation, even for "just a quick question".

---

## 1.2 Why split again by task

Even inside one project, these are very different jobs:

- implementing a new feature
- discussing a design decision
- handling a production incident
- writing documentation or a blog post

If they all happen in one session, assumptions pile up. A constraint you agreed on while debugging ("let's not touch the sync command for now") quietly shapes a design discussion an hour later, where it no longer applies. The AI isn't being careless. It is doing exactly what it should: using everything in the conversation.

A new session per task starts from a clean slate. It only knows what the project files say and what you give it.

Think of it the way you would with people. If one person is "wearing a different hat", it helps to start a separate meeting.

### How I split in practice

| Kind of work | Session | Where it works |
| --- | --- | --- |
| A new feature or fix with a ticket | One session per ticket | Its own git worktree, named after the ticket and date (for example `AYU-53-0714`) |
| Design discussion | A separate session, no code changes | The main checkout, read-only by habit |
| Production incident | A fresh session, top model, high effort | The main checkout; anything touching production waits for my approval |
| Docs, blog posts, release notes | A separate session | Its own branch |

The worktree detail matters more than it looks. When each task has its own folder, two sessions can work on the same project at the same time without stepping on each other's files, and the folder name tells you at a glance what that session is for.

> Chapter 2 covers the one exception to "sessions don't talk to each other": a coordinator session that shares information between projects through a ticket board, without ever mixing their code.

---

## 1.3 Why hand off when a session gets long

Conversations with AI agents seem to lose quality after a certain length. The longer the context, the more the conversation leans toward whatever just happened, and the more it forgets decisions made early on.

You will feel it before you can measure it:

- The AI repeats a suggestion you already rejected.
- It "fixes" something back to the way it was before a decision.
- Answers get vaguer, or it asks about things that were settled an hour ago.

When I notice any of these, I don't argue with the session. I stop it, ask for a handoff note, and continue in a new one.

### The prompt to end a session

```text
This session is getting long, so please write a handoff note for the
next session. Include, as bullet points:
- The goal of this session and what's been completed so far
- Any spec/direction decisions made along the way (with enough context
  that the reason still makes sense later)
- What's still left to do, and what to do next
- Which files/references the next session should read first
Be specific: file paths, ticket IDs, commands.
Do not include anything we decided to drop.
```

### A real example of what comes back

```markdown
## Handoff Note (2026-07-27)

### Goal
Make the blog's tag feature generate a safe slug even for Japanese names.

### Completed
- Identified the cause of the production 500: Str::slug() returns an
  empty string for Japanese input
- Implemented Tag::makeSlug(), TDD'd with 3 Pest scenarios (all green)
- I fixed the one affected record in production myself

### Decisions made
- Fallback is based on an 8-char md5 hash (not random: it needs to be
  reproducible for debugging)
- Removed the sync command's one-off logic; consolidated into the
  model's makeSlug()

### Remaining work
- Publish as a blog post (draft is under scratchpad)
- Create the eyecatch image

### What to read first
- makeSlug() in app/Models/Tag.php
- tests/Feature/TagSlugTest.php
```

Notice what is in there: the reason behind each decision. "8-char md5 hash" alone invites the next session to "improve" it to a random string. "Not random: it needs to be reproducible" stops that.

The template in the appendix adds one more section, "Watch out for", for surprises the next session should know about.

### The prompt to start the next session

```text
Please read the handoff note below and continue from it.
Start by reading the files listed under "What to read first",
then confirm the next step with me before you change anything.

[paste the note]
```

That one extra step, summarizing before you switch, keeps what's lost by splitting small.

---

## 1.4 Make the handoff part of the project, not just the chat

Pasting a note works. For projects I come back to often, I go one step further and keep the handoff in files that live in the repository:

- **`HANDOFF.md`** — the latest handoff note, overwritten each time
- **`NEXT_SESSION_PROMPT.md`** — the exact prompt to start the next session
- **`WORK_LOG.md`** — a running log, one heading per day: what was done, with ticket IDs

My `CLAUDE.md` tells every session to update `WORK_LOG.md` and to write `HANDOFF.md` before stopping. That way the next session, or I, a week later, can pick up the thread without scrolling through an old conversation.

---

## 1.5 Common objections

**"Isn't it slower to keep starting new sessions?"**
Starting one takes seconds. Untangling a session that has drifted, or recovering from a cross-project mistake, takes hours. In my experience splitting is faster overall.

**"Won't the new session miss important context?"**
That is what the handoff note and `CLAUDE.md` are for. Long-lived knowledge goes in `CLAUDE.md` and the docs. Short-lived state goes in the handoff note. If something keeps getting lost between sessions, that is a sign it belongs in one of those files.

**"How long is too long?"**
There is no magic number. I go by the symptoms in 1.3. A natural break, such as a merged pull request or a finished ticket, is also a good moment to hand off even if nothing feels wrong yet.

---

## Checklist for this chapter

- [ ] Each project has its own folder, its own `CLAUDE.md` and its own sessions
- [ ] I never ask about project B inside a project A session, even "quickly"
- [ ] Each task has its own session, and ideally its own git worktree
- [ ] I know the signs of a session that has gone on too long
- [ ] I have a handoff prompt ready, and the next session reads the note before changing anything
- [ ] Long-lived rules live in `CLAUDE.md`; short-lived state lives in `HANDOFF.md`

---

**Next in the full guide:** Chapter 2, "A coordinator session that manages the others". One session sits above the project sessions, shares what they all need to know, prepares the research I need for approvals, and passes work to and from marketing, all through one ticket board.

*An independent guide, not affiliated with or endorsed by Anthropic.*
